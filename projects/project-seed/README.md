# Project Seed

**An offline-first personal AI assistant.**

Project Seed explores what a useful personal AI assistant can do when its core language model runs locally rather than depending on a hosted AI service.

> Build. Learn. Improve. Repeat.

## Overview

Seed is a standalone assistant project built around local inference, privacy, and practical day-to-day usefulness. The goal is to create an assistant that can operate on a personal computer, remain useful with limited or no internet access, and grow through small, testable improvements.

## Current technical direction

- **Language model:** Phi-3 Mini, using a quantized GGUF model.
- **Inference runtime:** llama.cpp.
- **Execution model:** local model inference on the user's computer.
- **Design priorities:** offline capability, privacy, modest hardware requirements, and a clear separation from the JARVIS project.

## Development focus

- Reliable local model startup and interaction.
- A simple, maintainable assistant runtime.
- Useful offline knowledge and learning resources.
- Clear separation between model runtime, project data, and assistant identity.
- Incremental testing and documentation.

## Status

<em>Active work in progress.</em>

A local model runtime has been brought up and tested. The broader assistant experience is still being developed; features and reliability will evolve as the project is tested.

## Planned improvements

- Improve conversation handling and reliability.
- Add carefully selected offline reference resources.
- Document setup, model requirements, and known limitations.
- Add demonstrations and screenshots as stable features become available.

## Privacy and security

Seed is intended to be local-first. This public page deliberately excludes private prompts, local memory contents, personal files, credentials, and machine-specific paths. No claim is made that every component is already fully offline or production-ready.

[Back to Nondu Labs](../../README.md)
