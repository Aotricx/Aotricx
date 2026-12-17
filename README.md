<img src="assets/harness.jpg" alt="A harness node dispatching work to nine coding agents, each in its own git worktree, merging back into main" width="100%">

### Hi, I'm Hunter.

I build tools for AI coding agents: proxies, harnesses, and the plumbing that lets several agents work on one codebase without stepping on each other. DevOps engineer by day.

Right now I'm running GPT-6.3 Astra inside Claude Code, and orchestrating groups of coding agents that each work in their own git worktree. Off the clock, I'm building PiPlayer, a music player and visualizer for the Raspberry Pi 5.

## Projects

### [Clodex](https://github.com/Aotricx/Clodex) · Go

Run OpenAI's GPT models inside Claude Code on the ChatGPT subscription you already have. A local proxy translates Anthropic Messages into Codex Responses and back, so tool calls, reasoning effort, token counts and real upstream errors survive the round trip. One static binary, no API keys, MIT.

<img src="assets/clodex-demo.gif" alt="Real run: GPT-6.3 Astra inside Claude Code finds and fixes a bug until the tests go from 3/6 to 6/6" width="100%">

<sub>Real run, only idle time trimmed: GPT-6.3 Astra in Claude Code fixes a failing parser and takes the tests from 3/6 to 6/6.</sub>

### [Clodex-Rust](https://github.com/Aotricx/Clodex-Rust) · Rust · in progress

The same proxy rebuilt on the Rust standard library alone. Zero third-party crates: TLS 1.3, HTTP/1.1, JSON and the tokenizer are written in-house, and the release binary is about 3.8 MB.

### [PiPlayer](https://github.com/Aotricx/Raspberry-Pi-Music-Visualizer) · C · GLSL

Turns a Raspberry Pi 5, a screen and a speaker into a music player with live visuals. Cast from YouTube Music, Spotify Connect, AirPlay, Bluetooth or DLNA, and it reacts to whatever's playing. Mix 45 visualizers with 48 backgrounds (66 built-in presets). It boots straight into the visualizer, with no desktop.

<a href="https://github.com/Aotricx/Raspberry-Pi-Music-Visualizer"><img src="assets/piplayer-orb.gif" alt="PiPlayer's Classic preset: an audio-reactive nebula orb, with the track title and album art along the bottom" width="100%"></a>

<sub>Output from the real renderer (orb/orb.c), recorded headless. <a href="https://github.com/Aotricx/Raspberry-Pi-Music-Visualizer/blob/main/docs/GALLERY.md">See all 66 presets →</a></sub>

## Tools I use

Go · Rust · TypeScript · Electron · Google Cloud · Firebase · GitHub Actions · Claude Code · Codex

## Elsewhere

[X / @Aotricx](https://x.com/Aotricx) · [LinkedIn](https://www.linkedin.com/in/hunter-moore-5bab47233/)
