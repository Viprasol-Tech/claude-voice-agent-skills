<div align="center">

<img src=".github/social-preview.png" alt="Claude Voice Agent Skills: Claude Code skills for AI phone agents that answer fast, sound human and stay legal." width="100%">

# Claude Voice Agent Skills: AI Phone Calls That Work

Claude Code skills for building AI phone and voice agents.

**Architecture · Twilio / Plivo / Exotel · Pipecat & LiveKit · prompting for speech · latency · testing · TCPA / TRAI / EU AI Act · mu-law audio**<br>
The things that make voice agents fail on real calls, handled while you build.

[![Stars](https://img.shields.io/github/stars/Viprasol-Tech/claude-voice-agent-skills?style=for-the-badge&logo=github&color=d9ae58)](https://github.com/Viprasol-Tech/claude-voice-agent-skills/stargazers)
[![License: MIT](https://img.shields.io/badge/license-MIT-25342f?style=for-the-badge)](LICENSE)
[![Claude Code](https://img.shields.io/badge/Claude_Code-skills_%2B_plugin-d97757?style=for-the-badge)](https://code.claude.com/docs/en/skills)
[![Skills](https://img.shields.io/badge/skills-7-765820?style=for-the-badge)](#-whats-inside)
[![CI](https://img.shields.io/github/actions/workflow/status/Viprasol-Tech/claude-voice-agent-skills/ci.yml?branch=main&style=for-the-badge&label=tests)](https://github.com/Viprasol-Tech/claude-voice-agent-skills/actions/workflows/ci.yml)

[Quick start](#-quick-start) · [What's inside](#-whats-inside) · [Examples](#-just-ask) · [Scripts](#-bundled-scripts) · [Questions](#-questions-people-ask) · [Changelog](CHANGELOG.md)

</div>

---

## 💬 Just ask

Install once, then talk to Claude Code normally. The right skill loads by itself.

```text
> Should we use OpenAI Realtime or Deepgram + GPT + ElevenLabs for a Hindi support line?
> Wire our Pipecat agent to Twilio. It talks over callers when they interrupt.
> Connect the agent to Exotel - the audio has gaps every few seconds.
> Our agent takes 2 seconds to answer. Here are the call logs - where is the time going?
> Rewrite this system prompt so it sounds natural on the phone and confirms phone numbers.
> Build a test suite for our appointment-booking agent before we launch.
> We're starting outbound reminder calls in the US and India. What do we need to comply with?
> Convert our TTS output to 8 kHz mu-law for Twilio on Python 3.13 (audioop is gone).
```

## 📦 What's inside

| Skill | What it does |
| --- | --- |
| 🏗️ **`voice-agent-architecture`** | Cascaded STT→LLM→TTS vs. speech-to-speech (OpenAI Realtime, Gemini Live), Pipecat vs. LiveKit vs. hosted platforms, media streams vs. SIP, endpointing, barge-in, tools, handoff and hosting. |
| ☎️ **`telephony-integration`** | Twilio Media Streams (`media`, `mark`, `clear`), Plivo (`playAudio`, `checkpoint`, `clearAudio`), Exotel Voicebot (PCM16, 320-byte chunk rule), SIP, DTMF, transfers and a troubleshooting table for choppy, robotic or silent audio. |
| 🗣️ **`voice-prompting`** | Prompts for the ear: short spoken replies, read-back of digits and names, one question at a time, interruptions and silence, safe tool calls, human handoff, Hindi-English code-switching. |
| ⚡ **`latency-tuning`** | Per-stage budgets (Twilio's published targets), model-based endpointing, streaming everywhere, co-location, filler speech, and a script that turns call logs into p50/p95 per stage. |
| 🧪 **`voice-agent-testing`** | Text tests, simulated callers, audio pipeline tests, real test calls, scenario suites as data, regression on every change, production monitoring. |
| ⚖️ **`calling-compliance`** | TCPA (AI voices = artificial voice, consent, 8am-9pm, DNC, 2-second opt-out, the November 2026 revocation rules, STIR/SHAKEN), state recording and AI-disclosure laws, TRAI DLT, 140/1600 series and the 2026 A2P rule for AI calls, EU AI Act Art. 50, PECR, PCI on calls, voiceprints. |
| 🎚️ **`audio-formats`** | mu-law vs. PCM16, 8/16/24 kHz, frame and base64 sizes, resampling, and a G.711 converter that works without `audioop` on Python 3.13+. |

Provider and legal facts were checked against Twilio, Plivo, Exotel, OpenAI,
Google, Pipecat, LiveKit, FCC, TRAI, EU and UK sources in **November 2026**,
with links inside each skill.

## ⚡ Quick start

**Option A: Claude Code plugin (recommended)**

```bash
claude plugin marketplace add Viprasol-Tech/claude-voice-agent-skills
claude plugin install voice-agents@claude-voice-agent-skills
```

Skills are then available as `/voice-agents:<skill>` and load automatically
when your request matches.

Want every Viprasol plugin? Add the [Viprasol marketplace](https://github.com/Viprasol-Tech/claude-plugins) once:
`claude plugin marketplace add Viprasol-Tech/claude-plugins`, then
`claude plugin install <plugin>@viprasol`.

**Option B: the open `skills` installer** ([skills.sh](https://skills.sh), needs Node.js)

```bash
npx skills add Viprasol-Tech/claude-voice-agent-skills --agent claude-code
```

Choose all skills when it asks: some of them share a script.

**Option C: installer** (copies the skills to `~/.claude/skills`)

```bash
git clone https://github.com/Viprasol-Tech/claude-voice-agent-skills
cd claude-voice-agent-skills
bash install.sh                                        # macOS / Linux
powershell -ExecutionPolicy Bypass -File install.ps1   # Windows
```

No API keys, no accounts, no network calls. The scripts need only Python 3.10+.

## 🧰 Bundled scripts

**`latency_report.py`** - where do the milliseconds go?

```text
$ python latency_report.py events.jsonl --slow 1500
40 turns

stage                           n     p50     p90     p95   (ms)
endpointing + STT final        40     334     426     427
LLM time to first token        40     500     854     876
TTS time to first audio        40     216     278     284
transport / playout            40      77     114     116
VOICE-TO-VOICE                 40    1061    1492    1613
```

**`voice_audio.py`** - telephony audio without `audioop`:

```text
$ python voice_audio.py to-mulaw prompt.wav prompt.ulaw
wrote 8000 bytes (1.00 s of 8 kHz mu-law)
$ python voice_audio.py frames --rate 8000 --ms 20
20 ms of 8000 Hz mulaw = 160 bytes (216 chars base64)
```

## ❓ Questions people ask

### Does the US TCPA apply to AI voice agents making phone calls?

Yes. FCC Declaratory Ruling FCC 24-17 of February 2024 treats AI voices as artificial or prerecorded voice, so every robocall rule applies. Telemarketing needs prior express written consent. Solicitation calls are limited to 8 am to 9 pm in the called party's local time. Damages are $500 per call, up to $1,500 if wilful.
[More on this](plugins/voice-agents/skills/calling-compliance/SKILL.md)

### How quickly must an AI voice agent honour a TCPA opt-out or consent revocation?

Within 10 business days, and consent can be revoked by any reasonable means. FCC Report and Order FCC 26-67, effective around 25 November 2026, lets callers designate an exclusive revocation method if clearly disclosed. A further proposal would shorten 10 to 7 business days, as of November 2026.
[More on this](plugins/voice-agents/skills/calling-compliance/SKILL.md)

### Why does my Twilio Media Stream audio sound like static?

Static usually means PCM was sent where mu-law is expected, or a WAV header was left in the payload. Twilio Media Streams audio is `audio/x-mulaw`, 8000 Hz, mono. When sending audio back, use raw mu-law bytes only, with no WAV header.
[More on this](plugins/voice-agents/skills/telephony-integration/SKILL.md)

### Do AI voice calls in India need to be declared to the telecom operator?

Yes. Under the Third Amendment 2026 to the TRAI rules, notified 18 September 2026, autodialled, prerecorded and AI-voice calls are A2P and must be declared in advance, with their number ranges, to the originating operator. Undeclared automated calls count as spam. 5 or more flagged numbers in 10 days can trigger restriction or disconnection.
[More on this](plugins/voice-agents/skills/calling-compliance/SKILL.md)

Answers come from the linked skills, checked in November and December 2026. Rules, fees and limits change, so confirm one before you rely on it.

## 🗂️ Repository layout

```text
.claude-plugin/marketplace.json          marketplace manifest
plugins/voice-agents/
  .claude-plugin/plugin.json             plugin manifest
  skills/<skill>/SKILL.md                one folder per skill
  skills/audio-formats/scripts/voice_audio.py
  skills/latency-tuning/scripts/latency_report.py
tests/validate_repo.py                   CI: manifests, frontmatter, links, scripts
```

## ⚠️ Disclaimer

These skills are **engineering guidance**, not legal advice. Calling, recording
and AI-disclosure laws differ by country and state and are changing quickly;
confirm your obligations with counsel before making automated calls. Model
names and provider APIs change often; check current documentation. Never paste
real call recordings, personal data or API keys into a chat. Viprasol Tech is
not affiliated with Twilio, Plivo, Exotel, OpenAI, Google, Pipecat, LiveKit,
Anthropic or any regulator mentioned here.

## 🤝 Contributing

Corrections with a link to the provider docs or regulation are the most
valuable contribution. See [CONTRIBUTING.md](CONTRIBUTING.md) and run
`python tests/validate_repo.py` before opening a PR. More free Claude Code
packs from Viprasol:
[claude-image-editing-skills](https://github.com/Viprasol-Tech/claude-image-editing-skills) ·
[claude-youtube-analytics-skills](https://github.com/Viprasol-Tech/claude-youtube-analytics-skills) ·
[claude-mt5-skills](https://github.com/Viprasol-Tech/claude-mt5-skills) ·
[claude-trading-risk-skills](https://github.com/Viprasol-Tech/claude-trading-risk-skills) ·
[claude-execution-tca-skills](https://github.com/Viprasol-Tech/claude-execution-tca-skills) ·
[claude-discord-bot-skills](https://github.com/Viprasol-Tech/claude-discord-bot-skills) ·
[claude-freqtrade-skills](https://github.com/Viprasol-Tech/claude-freqtrade-skills) ·
[claude-whatsapp-business-skills](https://github.com/Viprasol-Tech/claude-whatsapp-business-skills) ·
[claude-telegram-bot-skills](https://github.com/Viprasol-Tech/claude-telegram-bot-skills) ·
[claude-broker-api-skills](https://github.com/Viprasol-Tech/claude-broker-api-skills) ·
[claude-backtesting-skills](https://github.com/Viprasol-Tech/claude-backtesting-skills) ·
[claude-prediction-market-skills](https://github.com/Viprasol-Tech/claude-prediction-market-skills) ·
[claude-audio-editing-skills](https://github.com/Viprasol-Tech/claude-audio-editing-skills) ·
[claude-ml-trading-skills](https://github.com/Viprasol-Tech/claude-ml-trading-skills) ·
[claude-ai-trading-agent-skills](https://github.com/Viprasol-Tech/claude-ai-trading-agent-skills) ·
[claude-market-data-skills](https://github.com/Viprasol-Tech/claude-market-data-skills) ·
[claude-prop-firm-skills](https://github.com/Viprasol-Tech/claude-prop-firm-skills) ·
[claude-options-trading-skills](https://github.com/Viprasol-Tech/claude-options-trading-skills) ·
[claude-tradingview-automation-skills](https://github.com/Viprasol-Tech/claude-tradingview-automation-skills) ·
[claude-crypto-bot-skills](https://github.com/Viprasol-Tech/claude-crypto-bot-skills) ·
[claude-india-stack-skills](https://github.com/Viprasol-Tech/claude-india-stack-skills) ·
[claude-fintech-skills](https://github.com/Viprasol-Tech/claude-fintech-skills) ·
[claude-trading-skills](https://github.com/Viprasol-Tech/claude-trading-skills) ·
[claude-video-editing-skills](https://github.com/Viprasol-Tech/claude-video-editing-skills).

## 📬 Contact — Viprasol Tech Private Limited

Need an AI voice agent for support, sales, collections or appointments - in
English, Hindi or Hinglish? We build and run them.

- 🌐 Website: [viprasol.com](https://viprasol.com)
- ✉️ Email: [support@viprasol.com](mailto:support@viprasol.com)
- 💬 Telegram: [t.me/viprasol_help](https://t.me/viprasol_help) · 📱 WhatsApp: +91 96336 52112
- 🐙 GitHub: [@Viprasol-Tech](https://github.com/Viprasol-Tech) · 💼 [LinkedIn](https://www.linkedin.com/in/viprasol/) · 𝕏 [@viprasol](https://twitter.com/viprasol)

## License

[MIT](LICENSE) © 2026 Viprasol Tech Private Limited
