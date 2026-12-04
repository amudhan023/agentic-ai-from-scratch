# Voice Agents

> A voice agent has to decide when you’ve finished a turn, how soon it can start answering and when to stop so you can interrupt.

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

You call to change a delivery date. You pause after “change my order” while you find the date. In a text box you could finish composing the message. On the phone, the agent already has to decide whose turn it is.

Three timing decisions shape the conversation.

1. **Pauses are ambiguous.** Take "I'd like to change my order… to arrive on Thursday." The half-second pause in the middle is not the end of the turn.
2. **Silence feels broken.** In human conversation, the gap between one person stopping and the other starting is usually a few hundred milliseconds.
3. **People interrupt.** "No wait, Wednesday!" If the agent keeps talking, it seems deaf. If it stops, but its history says it delivered the whole reply, its next turn refers to things the user never heard.

## The Concept

### The pipeline and its budget

Follow a turn from the microphone to the first sound of the reply. Each stage uses some of the time the caller spends waiting.

```text
mic ─▶ VAD ─▶ end of turn? ─▶ STT final ─▶ agent (LLM TTFT + generation) ─▶ TTS ─▶ speaker
          wait for silence      ~150 ms        ~400 ms + tokens              ~180 ms to first audio
```

These are timings for the simulator. Use them to work out which stages delay the first sound someone hears.

Some work can overlap. A speech-to-text system can produce partial text while someone talks, and text-to-speech can start on a sentence while the model generates the next one.

### End of turn

One simple rule is to wait for a stretch of silence after speech. Its length determines which pauses the agent mistakes for a finished turn.

| Silence threshold | Effect |
|-------------------|--------|
| Too short | Thinking pauses end the turn. The agent answers half a question. |
| Too long | Every reply has dead air before it. |
| Better | A threshold plus a check on *what* was said. A trailing "to…" or "and…" suggests they're not done. This is called semantic endpointing. |

### Barge-in

Barge-in is the caller taking a turn while audio from the agent is still playing. The microphone may also pick up the speaker or a brief noise, so the detector needs a way to tell them apart.

| Signal | Should it stop the agent? |
|--------|---------------------------|
| The agent's own voice, echoing into the mic | No. Use echo cancellation and a threshold. |
| A cough or a short noise | No. Require about 200 ms of continuous speech. |
| The user speaking | Yes. Stop the audio, cancel the rest of the generation, and listen. |

When playback stops, save the words that reached the speaker and mark the turn as interrupted. Otherwise the next reply might refer back to a delivery date the caller never heard.

## Build It

```bash
cd code
python3 main.py
```

### Step 1: end of turn

Start with the sequence of microphone energy readings. After speech begins, the function counts consecutive quiet frames and declares the turn over once their duration reaches the threshold.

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

Look for the `heard` flag. Without it, a quiet line before the first word could finish a turn nobody started.

### Step 2: first audio

Now measure from the detected end of the turn to the first sound played. Try the two schedules with the same generation and synthesis times.

- **Whole reply.** TTS starts after the last token is generated.
- **Sentence by sentence.** TTS starts as soon as the first sentence is complete. The next sentences are synthesised while the first one plays.

### Step 3: barge-in

During playback, count sustained speech at the microphone. If it lasts long enough, stop and work out which words have already played.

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

The timestamps answer three different questions: when the turn ended, when playback began and what was heard before it stopped.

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

Check the conversation history on a real interruption. The model should see the same partial sentence the caller heard, even if synthesis had already finished the whole reply.

## Ship It

Use `outputs/skill-voice-agent-tuning.md` when listening to sample calls. It covers delays at each stage, pause thresholds, interruptions and the transcript left behind after playback stops.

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
