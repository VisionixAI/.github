# VisionixAI

Uses an existing CCTV camera as an occupancy sensor. The frame is split into a grid of zones, and when a zone has been empty for a few seconds it sends an OFF signal for that zone's lights and fans. When someone walks back in, it sends ON.

Site: [visionix.sreecharandesu.in](https://visionix.sreecharandesu.in) · CLI: [`@visionix/cli`](https://www.npmjs.com/package/@visionix/cli) on npm

| Repo | What's in it |
|---|---|
| [app](https://github.com/VisionixAI/app) | Node CLI (`visionix analyze video.mp4`) that runs the Python vision core and prints per-zone ON/OFF triggers |
| [core-ml](https://github.com/VisionixAI/core-ml) | YOLOv8 person detection, grid manager and tracker, with a demo notebook |
| [web](https://github.com/VisionixAI/web) | Next.js project site |
| [docs](https://github.com/VisionixAI/docs) | Setup and usage docs |

**Stack:** Python, YOLOv8 (Ultralytics), OpenCV, Node.js CLI, Next.js.

**Status:** Built as a college academic project in 2025, now archived. The CLI works on recorded video and prints the ON/OFF signals. It never got as far as controlling real hardware.
