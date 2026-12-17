<img src="assets/harness.jpg" alt="A harness node dispatching work to nine coding agents, each in its own git worktree, merging back into main" width="100%">

### Hi, I'm Hunter.

I build tools for AI coding agents: proxies, harnesses, and the plumbing that lets several agents work on one codebase without stepping on each other. DevOps engineer by day.

Right now I'm running GPT-6.3 Astra inside Claude Code, and orchestrating groups of coding agents that each work in their own git worktree.

## Projects

### [Clodex](https://github.com/Aotricx/Clodex) · Go

Run OpenAI's GPT models inside Claude Code on the ChatGPT subscription you already have. A local proxy translates Anthropic Messages into Codex Responses and back, so tool calls, reasoning effort, token counts and real upstream errors survive the round trip. One static binary, no API keys, MIT.

<img src="assets/clodex-demo.gif" alt="Real run: GPT-6.3 Astra inside Claude Code finds and fixes a bug until the tests go from 3/6 to 6/6" width="100%">

<sub>Real run, only idle time trimmed: GPT-6.3 Astra in Claude Code fixes a failing parser and takes the tests from 3/6 to 6/6.</sub>

### [Clodex-Rust](https://github.com/Aotricx/Clodex-Rust) · Rust · in progress

The same proxy rebuilt on the Rust standard library alone. Zero third-party crates: TLS 1.3, HTTP/1.1, JSON and the tokenizer are written in-house, and the release binary is about 3.8 MB.

### [Raspberry Pi Music Visualizer](https://github.com/Aotricx/Raspberry-Pi-Music-Visualizer) · GLSL

A Raspberry Pi 5 appliance: an audio-reactive nebula orb on any screen, plus YouTube Music casting, AirPlay and Bluetooth. No desktop, no browser.

## Tools I use

Go · Rust · TypeScript · Electron · Google Cloud · Firebase · GitHub Actions · Claude Code · Codex

## Elsewhere

[X / @Aotricx](https://x.com/Aotricx) · [LinkedIn](https://www.linkedin.com/in/hunter-moore-5bab47233/)
