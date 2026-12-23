# Voice Agents

Skills for AI phone and voice agents: choosing a cascaded or speech-to-speech design, Pipecat and LiveKit, connecting
calls through Twilio, Plivo or Exotel, barge-in, prompts that sound natural when spoken, latency budgets per stage,
testing and monitoring, calling rules (TCPA, TRAI, EU AI Act, PECR), and telephone audio formats.

## Try it

1. "Our agent takes 2 seconds to answer. Here is the event log. Where does the time go?"
2. "Convert this 16 kHz WAV to 8 kHz mu-law for Twilio Media Streams."
3. "Rewrite this system prompt so it sounds natural on a phone call."
4. "What do we need before an AI agent can make outbound calls to US numbers?"

## Skills

- **voice-agent-architecture**: cascaded STT, LLM and TTS pipelines versus speech-to-speech models
- **telephony-integration**: Twilio Media Streams, Plivo and Exotel streaming, DTMF and barge-in
- **voice-prompting**: short spoken sentences, numbers, Hinglish and tool design
- **latency-tuning**: voice-to-voice and per-stage budgets, and how to measure them
- **voice-agent-testing**: scenario suites, test calls and monitoring
- **calling-compliance**: an engineering checklist for consent, disclosure and calling hours
- **audio-formats**: G.711 mu-law and A-law, PCM, sample rates and frame sizes

## What it runs, reads and sends

- Runs two Python scripts from this folder: `voice_audio.py` (inspects and converts telephone audio) and `latency_report.py`
  (turns call event logs into per-stage latency figures). They use only the Python standard library (3.10 or newer).
- The scripts read only the files you name. `voice_audio.py` writes the converted file to the path you give; nothing else is
  written.
- Nothing is sent anywhere: the scripts make no network calls, place no calls and need no account or API key.
- It helps you build your own agent. It does not clone voices or generate speech itself.

## Help

Questions and problems: https://github.com/Viprasol-Tech/claude-voice-agent-skills/issues (never paste a token, secret or real user data)
or support@viprasol.com. MIT licence. Made by Viprasol Tech, https://viprasol.com.
The compliance skill is an engineering checklist, not legal advice. Not affiliated with Twilio, Plivo, Exotel, Pipecat or LiveKit.
