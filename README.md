# OpenSkydive Voice

**Real-time voice for computer use: stream in, stream out, interrupt any time.**

> **Not affiliated with OpenAI.** This is an independent, community open-source project inspired by the
> public demo of OpenAI's Skydive (livestream "Use your computer at the speed of thought", December 2026).
> "Skydive" is used here only to describe what this project aims to be an open alternative to.

**Status: planning.** This repo holds the plan only; no code yet. Star or watch it to follow along.

## What it is
The real-time voice layer of [OpenSkydive](https://github.com/themanojdesai/openskydive): stream speech in and
out with very low latency so you can talk to your computer like a person sitting next to you.

## Planned features
- Streaming microphone audio to real-time speech models; streaming spoken replies back.
- **Barge-in:** interrupt at any moment and steer ("no, the first one", "faster").
- **Side-talk filtering:** tell commands apart from people talking to each other.
- Voice activity detection, echo cancellation, push-to-talk and always-listening modes.
- Pluggable backends: cloud real-time APIs or local speech models.

## Roadmap
- [ ] Push-to-talk streaming to one cloud backend
- [ ] Barge-in and turn-taking
- [ ] Always-listening with side-talk filtering
- [ ] Local speech backend

## The project family
| Repo | Role |
|---|---|
| [openskydive](https://github.com/themanojdesai/openskydive) | Core engine: the live see-hear-think-act loop |
| [openskydive-desktop](https://github.com/themanojdesai/openskydive-desktop) | Desktop app (macOS first, then Windows/Linux) |
| [openskydive-agent](https://github.com/themanojdesai/openskydive-agent) | Action layer: mouse, keyboard, accessibility, screen grounding |
| [openskydive-voice](https://github.com/themanojdesai/openskydive-voice) | Real-time voice: streaming speech in and out, turn-taking |
| [openskydive-web](https://github.com/themanojdesai/openskydive-web) | Website, docs and demos |
| [freedive](https://github.com/themanojdesai/freedive) | Fully local, offline edition (open-weight models only) |
| [skydive](https://github.com/themanojdesai/skydive) · [open-skydive](https://github.com/themanojdesai/open-skydive) · [skydive-oss](https://github.com/themanojdesai/skydive-oss) | Pointers to the main repo |

## License
Planned: MIT.
