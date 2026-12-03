# Voice Agents

> In voice, timing is the interface. When to start talking, how soon the first word comes, and when to stop because the other person started: get those wrong, and a smart agent sounds like a broken one.

**Type:** Build
**Languages:** Python 3.10+ (stdlib only)
**Prerequisites:** 14.01 · Streaming UIs for agents; 13.04 · Prompt caching & latency
**Time:** ~55 minutes

## Learning Objectives

- Lay out the voice pipeline (voice activity detection, speech-to-text, the agent, text-to-speech) and its latency budget.
- Choose an end-of-turn silence threshold, and see what too short (cutting people off) and too long (slow replies) look like.
- Cut time to first audio by speaking sentence by sentence while the rest is still being generated.
- Handle barge-in: ignore echo and coughs, stop on real speech, and record in the history only what the user actually heard.

## The Problem

Text chat forgives a lot. A two-second wait is fine. The user can't interrupt mid-reply. Pauses mean nothing.

Voice forgives almost nothing. Three things go wrong:

1. **Pauses are ambiguous.** Take "I'd like to change my order… to arrive on Thursday." The half-second pause in the middle is not the end of the turn.
2. **Silence feels broken.** In human conversation, the gap between one person stopping and the other starting is usually a few hundred milliseconds.
3. **People interrupt.** "No wait, Wednesday!" If the agent keeps talking, it seems deaf. If it stops, but its history says it delivered the whole reply, its next turn refers to things the user never heard.

## The Concept

### The pipeline and its budget

Audio flows through five stages. Each one adds delay.

```text
mic ─▶ VAD ─▶ end of turn? ─▶ STT final ─▶ agent (LLM TTFT + generation) ─▶ TTS ─▶ speaker
          wait for silence      ~150 ms        ~400 ms + tokens              ~180 ms to first audio
```

The numbers in the simulation are illustrative. They are not measurements of any product. The point is how they add up.

Every stage you can stream (STT partials, LLM tokens, TTS by sentence) takes its time off the critical path.

### End of turn

The agent has to decide when you are done talking. The usual rule is "wait for N milliseconds of silence". Picking N is a trade-off.

| Silence threshold | Effect |
|-------------------|--------|
| Too short | Thinking pauses end the turn. The agent answers half a question. |
| Too long | Every reply has dead air before it. |
| Better | A threshold plus a check on *what* was said. A trailing "to…" or "and…" suggests they're not done. This is called semantic endpointing. |

### Barge-in

Barge-in means the user speaks while the agent is talking. Not every sound counts.

| Signal | Should it stop the agent? |
|--------|---------------------------|
| The agent's own voice, echoing into the mic | No. Use echo cancellation and a threshold. |
| A cough or a short noise | No. Require about 200 ms of continuous speech. |
| The user speaking | Yes. Stop the audio, cancel the rest of the generation, and listen. |

After a barge-in, the assistant message in the history must contain **only the words that were played**, marked as interrupted. If it holds the full planned reply, the model believes it said things the user never heard, and refers back to them.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: end of turn

Why: this is the "when do I start talking?" decision. The function walks the audio frames and counts quiet time after the user has spoken. When the quiet time reaches the threshold, the turn is over.

```python
def end_of_turn(energy, silence_ms):
    heard, quiet = False, 0
    for i, e in enumerate(energy):
        if e > SPEECH_THRESHOLD:
            heard, quiet = True, 0
        elif heard:
            quiet += FRAME_MS
            if quiet >= silence_ms:
                return (i + 1) * FRAME_MS
```

The `heard` flag matters. Silence before the user starts talking must not count as an end of turn.

### Step 2: first audio

Why: the user judges the agent by when the first sound arrives, not when the last one does. Two ways to start:

- **Whole reply.** TTS starts after the last token is generated.
- **Sentence by sentence.** TTS starts as soon as the first sentence is complete. The next sentences are synthesised while the first one plays.

### Step 3: barge-in

Why: you need to ignore short noise, stop on real speech, and know how much of the reply was already played.

```python
run = run + FRAME_MS if e > SPEECH_THRESHOLD else 0
if run >= confirm_ms:                                  # 200 ms of continuous speech
    heard = int(stop / 1000 * lat.words_per_s)         # words actually played so far
    return stop, " ".join(agent_words[:heard])
```

1. `run` counts continuous speech. Any quiet frame resets it to 0.
2. Once `run` reaches `confirm_ms` (200 ms), the barge-in is real.
3. The code works out how many words were played by the stop time, and keeps only those.

### Output

```text
1. END OF TURN: "I'd like to change my order..." (460 ms pause) "...to arrive on Thursday."

  the user actually stops talking at 2860 ms
  silence threshold  300 ms -> turn ends at 1800 ms: CUT OFF mid-sentence
  silence threshold  500 ms -> turn ends at 3360 ms: ok, waited 500 ms after they finished
  silence threshold  700 ms -> turn ends at 3560 ms: ok, waited 700 ms after they finished
  silence threshold 1200 ms -> turn ends at 4060 ms: ok, waited 1200 ms after they finished

2. TIME TO FIRST AUDIO (illustrative component latencies)

  whole reply            1480 ms after the end of turn
  sentence by sentence    880 ms after the end of turn
  add the 700 ms end-of-turn wait: the user hears silence for 1580 ms at best,
  against typical gaps of a few hundred ms between turns in human conversation

3. BARGE-IN: the user talks over the agent

  echo of the agent's own voice only: barge-in triggered? False
  a 100 ms cough: barge-in triggered? False
  the user says "no wait, Wednesday" at 1800 ms: agent stops at 2000 ms
  the user heard:        "Sure, I can change that."
  the agent had planned: "Sure, I can change that. Your order 1042 will now arrive on Thursday instead of Tuesday. Is there anything else you'd like to change?"
  history records: {'role': 'assistant', 'content': 'Sure, I can change that. [interrupted]'}
```

How to read it:

1. **The 300 ms threshold cut the user off at 1800 ms.** The 460 ms thinking pause looked like an end of turn.
2. **500 ms survived the 460 ms pause, but only just.** Users pause longer than that. A silence threshold alone is a fragile way to detect the end of a turn.
3. **Sentence streaming saves 600 ms.** First audio comes at 880 ms instead of 1480 ms.
4. **The gap is still 1.6 seconds** with the 700 ms wait added. Most of it is spent waiting to be sure the user finished. That's why production systems predict the end of turn and start work speculatively, instead of only waiting for silence.
5. **Echo and the 100 ms cough did nothing.** Only real speech stopped the agent, 200 ms after it began (1800 ms to 2000 ms).
6. **After the barge-in, the history says only "Sure, I can change that."** That's all the user heard, so the next turn won't assume they heard "Thursday".

### Run the tests

```bash
python3 -m unittest -v
```

## Use It

| Concern | Here | Production |
|---------|------|------------|
| VAD | Energy threshold | Silero VAD, WebRTC VAD; turn-detection models |
| STT / TTS | Latency numbers | Streaming STT and TTS services, local Whisper and TTS models |
| Orchestration | One function | Voice agent frameworks (Pipecat, LiveKit Agents) |
| Speech-to-speech | — | Realtime speech models, with built-in turn detection and interruption handling |
| Echo | A threshold | Acoustic echo cancellation in the client (WebRTC) |

Whichever stack you use, check what it writes to the conversation history after an interruption. It should be the spoken part only.

## Ship It

`outputs/skill-voice-agent-tuning.md` is a skill for tuning a voice agent: the latency budget per stage, end-of-turn settings, sentence streaming, barge-in rules, history truncation, and what to measure on real calls.

## Exercises

1. **Easy.** Add a trailing-word rule to `end_of_turn`: if the transcript so far ends in "and", "to", "but" or "um", wait twice as long.
2. **Medium.** Speculative generation: start the agent on the partial transcript as soon as a 300 ms silence appears, and throw the result away if the user keeps talking. Measure the time saved and the work wasted.
3. **Medium.** Add a filler: if the agent needs a tool call that takes over a second, say "Let me check that…" first. When does that help, and when does it annoy?
4. **Hard.** Run a real local pipeline: record your voice, transcribe it with a local speech-to-text model, answer with Ollama, synthesise the reply, and log every stage's real latency next to the budget above.

## Key Terms

| Term | What people say | What it actually means |
|------|-----------------|------------------------|
| VAD | "Voice detection" | Voice activity detection: deciding which audio frames contain speech |
| Endpointing | "Turn detection" | Deciding that the user has finished their turn |
| Time to first audio | "Latency" | From the end of the user's turn to the first sound of the reply |
| Barge-in | "Interruption" | The user speaking while the agent is talking, and the agent yielding |
| Echo cancellation | "AEC" | Removing the agent's own voice from the microphone signal |

## Further Reading

- [Stivers et al., Universals and cultural variation in turn-taking in conversation (PNAS, 2009)](https://www.pnas.org/doi/10.1073/pnas.0903616106)
- [Pipecat, open-source framework for voice agents](https://github.com/pipecat-ai/pipecat)
- [LiveKit Agents, turn detection](https://docs.livekit.io/agents/build/turns/)
- [Silero VAD](https://github.com/snakers4/silero-vad)
- [OpenAI, Realtime API: voice activity detection](https://platform.openai.com/docs/guides/realtime-vad)
