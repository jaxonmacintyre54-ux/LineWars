# Line Wars

A self-contained browser strategy game where two teams of stationary AI agents take turns launching animated mathematical curves at one another.

## Run

Open `index.html` in a modern browser. No build step or server is required.

## Features

- 2–5 agents per team, with round-robin turns and elimination.
- Animated equation attacks that travel across the battlefield.
- Defenders can redirect only the not-yet-travelled part of an incoming curve.
- Adjustable simulation speed up to 100×.
- Optional local Qwen 2.5 0.5B dialogue through WebLLM and WebGPU. The battle loop does not wait for model inference.

The optional local model requires a browser with WebGPU support and an internet connection for its initial model download.