# JARVIS

**A separate assistant project exploring voice interaction and desktop workflows.**

JARVIS is an independent project focused on making a computer assistant more conversational and hands-free. It has its own project identity, runtime, files, and memory design; it is not an extension of Project Seed.

## Overview

The project explores a practical voice-assistant workflow: recognize spoken input, process a request, and respond with synthesized speech. The longer-term direction includes more natural hands-free interaction and useful desktop assistance.

## Current technical direction

- **Speech recognition:** faster-whisper.
- **Speech output:** Kokoro text-to-speech.
- **Application environment:** Python-based components.
- **Interaction layer:** Backtalk, the voice interaction component.

## Development focus

- Reliable startup and shutdown.
- Speech recognition and spoken responses.
- Improving conversational flow and responsiveness.
- Exploring wake-word / hands-free activation.
- Keeping JARVIS separate from Seed at the project and data levels.

## Status

<em>Active work in progress.</em>

The Backtalk component has been launched and tested. Additional hands-free behavior and broader assistant capabilities remain development goals, not finished product claims.

## Planned improvements

- Improve voice interaction reliability.
- Refine activation and listening behavior.
- Document component setup and dependencies.
- Capture a demonstration once the workflow is stable.

## Privacy and security

This portfolio page does not publish local memory, private prompts, credentials, personal files, or machine-specific configuration. Voice and desktop features should be tested carefully before use in sensitive environments.

[Back to Nondu Labs](../../README.md)
