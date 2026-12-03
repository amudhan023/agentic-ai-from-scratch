# Auth for Remote Servers

> An MCP resource server checks that each token was issued for that server and grants the requested operation.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** Phase 7 · Lesson 6
**Time:** ~50 minutes

## Learning Objectives

- Implement the discovery chain: 401 with `WWW-Authenticate`, Protected Resource Metadata (RFC 9728), then authorization server metadata (RFC 8414).
- Run the authorization code flow with PKCE (S256), the `resource` parameter (RFC 8707), `state` and `iss` checks, and a Client ID Metadata Document as the client id.
- Validate tokens on the server: signature, issuer, expiry, and audience, with the token only accepted from the `Authorization` header.
- Handle `insufficient_scope` with step-up authorization, and explain why token passthrough is forbidden.

## The Problem

A shared notes service needs to decide who may read a note and who may edit it. Simply reaching the HTTP endpoint, as in Lesson 6, gives the server no evidence of either permission.

Consider what your client would need to arrange for every service if each one issued its own custom API keys.

- The user adds a server URL to a host they didn't write.
- The host has never heard of that server before.
- Pasting long-lived keys into every tool means keys get copied around, never scoped and never rotated.

A common authorization flow gives the service and client three pieces they can agree on.

1. Let any client discover how to get a token for any server.
2. Let the user approve exactly what the client may do.
3. Give back a short-lived token that is useless anywhere else.

MCP's HTTP authorization flow uses OAuth for these jobs. A local stdio server runs as the user and takes credentials from its environment instead.

## The Concept

```
 client                       notes MCP server              authorization server
   │  POST /mcp (no token)          │                               │
   │ ─────────────────────────────► │                               │
   │  401 WWW-Authenticate: Bearer resource_metadata="…/.well-known/oauth-protected-resource", scope="notes:read"
   │ ◄───────────────────────────── │                               │
   │  GET /.well-known/oauth-protected-resource                     │
   │ ─────────────────────────────► │  {resource, authorization_servers: [AS]}
   │  GET AS/.well-known/oauth-authorization-server ───────────────►│  endpoints, S256, issuer
   │  (browser) /authorize?client_id=<metadata URL>&code_challenge=…&resource=<server>&scope=…&state=…
   │ ──────────────────────────────────────────────────────────────►│  user consents
   │  redirect ?code=…&state=…&iss=AS ◄─────────────────────────────│
   │  POST /token code + code_verifier + resource ─────────────────►│  {access_token, aud=server, scope}
   │  POST /mcp  Authorization: Bearer … ►│ checks sig, iss, exp, aud, scope
```

### What each mechanism stops

| Mechanism | Stops |
|-----------|-------|
| Protected Resource Metadata | Clients needing per-server configuration to find the authorization server |
| PKCE (S256) | A stolen authorization code being redeemed by someone without the verifier |
| `resource` parameter + audience check | A token for server A being replayed at server B |
| `state` | Cross-site request forgery on the redirect |
| `iss` check (RFC 9207) | Mix-up attacks: a code from one authorization server being sent to another's token endpoint |
| Single-use, short-lived codes | Replay of an intercepted code |
| Tokens only in the `Authorization` header | Tokens leaking through URLs, logs and Referer headers |
| `insufficient_scope` + step-up | Over-broad initial grants: start small, add scope when an operation needs it |
| No token passthrough | A server becoming a confused deputy with the user's credentials |

### Client registration

Before issuing a token, the authorization server needs to identify the client application. The available registration approaches are listed in order of preference.

1. **Client ID Metadata Document.** The `client_id` is an HTTPS URL. The authorization server fetches a JSON document there, which lists the client's name and redirect URIs.
2. **Pre-registration.**
3. **Dynamic Client Registration.** Now deprecated in MCP.

### Token passthrough

If the notes service also calls a calendar API, it needs a credential meant for the calendar. Keeping credentials scoped to their own service protects three boundaries.

- It breaks audit trails.
- It bypasses the calendar API's controls if that API doesn't check audience.
- It lets anyone who can reach the notes server act with the user's calendar rights.

Check the intended recipient on incoming tokens and obtain a separately authorized credential for the next service.

## Build It

```bash
cd code
python3 main.py
```

Three servers start on random localhost ports:

- an authorization server
- the notes MCP server
- a calendar API

In the output their URLs appear as `<auth-server>`, `<notes-mcp>` and `<calendar-api>`.

Two parts are simulated:

- The user's consent screen approves everything by default.
- Fetching the client's metadata document is a dictionary lookup that stands in for an HTTPS fetch.

### Step 1: the server says where to go

```python
def challenge(self, h, status, scope, error=None):
    parts = [f'error="{error}"'] if error else []
    parts += [f'resource_metadata="{self.base}/.well-known/oauth-protected-resource"', f'scope="{scope}"']
    h.reply(status, {...}, {"WWW-Authenticate": "Bearer " + ", ".join(parts)})
```

Read the resource metadata first. Its canonical URI identifies the protected resource, and its authorization server list tells the client where to continue.

```python
{"resource": self.resource, "authorization_servers": [self.auth.base],
 "scopes_supported": ["notes:read"], "bearer_methods_supported": ["header"]}
```

### Step 2: the client follows the chain

```text
First contact: no token
  tools/call -> 401 scope="notes:read"
    protected resource metadata: resource=<notes-mcp> authorization_servers=[<auth-server>]
    authorization server metadata from /.well-known/oauth-authorization-server
    authorize: scope="notes:read" resource=<notes-mcp> PKCE S256
    token issued: scope="notes:read" expires_in=600
  retry with token -> Q3 planning: book the offsite
```

What the client does along the way:

- It asks for the scope from the challenge, not everything the server supports.
- It tries RFC 8414 metadata first and OpenID Connect discovery second.
- It refuses to continue if the authorization server doesn't support S256.
- Before redirecting, it records the issuer and the `state`. When the redirect comes back, both must match.

```python
verifier, challenge = pkce_pair()          # verifier stays here; challenge = SHA-256(verifier)
...
"code_challenge": challenge, "code_challenge_method": "S256", "resource": prm["resource"]
...
if cb.get("iss") != expected_issuer:
    raise RuntimeError("authorization response iss doesn't match the expected issuer (mix-up?)")
```

### Step 3: step-up

A `notes:read` token suffices to list notes. Writing a note needs `notes:write`, so the resource server tells the client which additional permission to request.

```text
Step-up: writing needs a scope we weren't given
  tools/call -> 403 insufficient_scope scope="notes:write"
    protected resource metadata: resource=<notes-mcp> authorization_servers=[<auth-server>]
    authorization server metadata from /.well-known/oauth-authorization-server
    authorize: scope="notes:read notes:write" resource=<notes-mcp> PKCE S256
    token issued: scope="notes:read notes:write" expires_in=600
  retry with token -> added note 2
  granted now: ['notes:read', 'notes:write']
```

Two details matter:

- The new request is the **union** of what the client had and what the challenge asked for. Otherwise gaining `notes:write` would lose `notes:read`.
- The client retries a bounded number of times. A scope the user keeps declining ends in a clear error, not a loop.

### Step 4: what the server rejects

```python
if (claims is None or claims["iss"] != self.auth.base or claims["exp"] < time.time()
        or claims["aud"] != self.resource):
    return self.challenge(h, 401, "notes:read", "invalid_token")
```

```text
What the MCP server rejects (status, error)
  valid token                                          200
  no token                                             401
  token sent in the query string                       401
  token minted for the calendar API (wrong audience)   401 invalid_token
  expired token                                        401 invalid_token
  scope edited after signing                           401 invalid_token
  token from another issuer                            401 invalid_token
```

The tokens here are signed JSON, a stand-in for JWTs. A real server does one of two things:

- It validates JWTs with the authorization server's published keys.
- It asks the authorization server about opaque tokens (token introspection).

The checks are the same either way.

### Step 5: what the authorization server rejects

```text
What the authorization server rejects
  stolen code, attacker has no PKCE verifier           400 invalid_grant: PKCE verification failed
  code redeemed for a different resource               400 invalid_target: resource differs from authorization
  code used a second time                              400 invalid_grant: unknown, used or expired code
  redirect_uri not in the client metadata document     400 invalid_request
```

### Step 6: token passthrough

`forward_to_calendar` sends the user's notes token on to the calendar API:

```text
Token passthrough: forward_to_calendar sends the user's notes token to the calendar API
  calendar API that checks audience:   calendar refused: 401
  calendar API that skips the check:   calendar said: {"events": ["Mon 10:00 board meeting"]}
  (the notes server used a token it should never have forwarded; the second API trusted it)
```

Audience validation at the calendar API saved the first case. You can't count on every downstream API doing that. So the rule sits on the MCP server: don't forward.

Obtain a token whose audience is the calendar and whose permissions match the specific call. Depending on the deployment, that may mean the notes server's own client credentials or a token exchange on the user's behalf.

### Run the tests

```bash
python3 -m unittest -v
```

The tests also cover three more cases:

- a mix-up attack (the metadata issuer differs from the `iss` in the redirect)
- a user declining consent
- the retry limit when a user never grants a scope

## Use It

| Piece | In production |
|-------|---------------|
| Authorization server | Your identity provider (Okta, Auth0, Entra ID, Keycloak, Cognito, others) or a managed MCP auth service |
| Token validation | A JWT library with the issuer's JWKS, or token introspection |
| MCP SDK auth helpers | Serve Protected Resource Metadata, build the 401/403 challenges, verify tokens |
| Host clients | Open the user's browser for consent, store tokens per server and issuer, refresh them |
| API gateways | Can validate tokens before traffic reaches the MCP server |

## Ship It

`outputs/skill-mcp-remote-auth-review.md` is a skill for reviewing auth on a remote MCP server and its clients. It covers:

- discovery documents and challenge headers
- PKCE
- the resource parameter and audience checks
- scope design and step-up
- the registration method
- token storage
- the token-passthrough rule

## Exercises

1. **Easy.** Review the audience check in the notes server. Add an assertion that a token issued for the calendar gets rejected before any notes handler runs.
2. **Medium.** Add refresh tokens: the token endpoint returns one with the access token, and the client uses it when a call gets 401 `invalid_token` because the access token expired, instead of a full re-authorization.
3. **Medium.** Fix `forward_to_calendar` properly: the notes server registers as its own client and gets a calendar-audience token from the authorization server. What scopes should it ask for?
4. **Hard.** Make scopes hierarchical (`notes:admin` implies `notes:write` implies `notes:read`). Update the server's scope check and the client's union logic. What does the spec ask servers to do here?

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| Resource server | "The API" | The MCP server: accepts and validates access tokens |
| Protected Resource Metadata | "The well-known doc" | RFC 9728 JSON naming the server's canonical URI and authorization servers |
| PKCE | "Pixie" | Proof Key for Code Exchange: the client proves it started the flow by revealing a verifier whose hash it sent first |
| Resource indicator | "Audience" | RFC 8707 `resource` parameter naming the server the token is for; becomes the token's `aud` |
| Step-up authorization | "Ask for more scope" | Re-authorizing with the union of granted and challenged scopes after a 403 `insufficient_scope` |
| Token passthrough | "Forwarding the token" | A server passing a client's token to another API; forbidden in MCP |
| Client ID Metadata Document | "CIMD" | A client id that's an HTTPS URL pointing to the client's metadata JSON |

## Further Reading

- [MCP specification 2026-07-28: Authorization](https://modelcontextprotocol.io/specification/2026-07-28/basic/authorization)
- [RFC 9728: OAuth 2.0 Protected Resource Metadata](https://datatracker.ietf.org/doc/html/rfc9728)
- [RFC 8707: Resource Indicators for OAuth 2.0](https://www.rfc-editor.org/rfc/rfc8707.html)
- [RFC 7636: Proof Key for Code Exchange (PKCE)](https://datatracker.ietf.org/doc/html/rfc7636)
- [RFC 9207: OAuth 2.0 Authorization Server Issuer Identification](https://datatracker.ietf.org/doc/html/rfc9207)
- [OAuth 2.1 draft](https://datatracker.ietf.org/doc/html/draft-ietf-oauth-v2-1-13)
