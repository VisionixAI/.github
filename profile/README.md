# VisionixAI

Uses an existing CCTV camera as an occupancy sensor. The frame is split into a grid of zones, and each zone gets an ON or OFF state: OFF once it's been empty for a set time, ON again when someone is back in it.

Site: [visionix.sreecharandesu.in](https://visionix.sreecharandesu.in)

| Repo | What's in it |
|---|---|
| [core-ml](https://github.com/VisionixAI/core-ml) | YOLOv8 tracking, the zone grid and its ON / PENDING / OFF states, with a demo notebook |
| [web](https://github.com/VisionixAI/web) | Next.js project site with a grid demo and docs page |

**Stack:** Python, YOLOv8 (Ultralytics), OpenCV, Next.js.

**Status:** Built as a college academic project in 2025, now archived. It works on a webcam or a recorded video and shows the zone states. It never got as far as controlling real hardware.
