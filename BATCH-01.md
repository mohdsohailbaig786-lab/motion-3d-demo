# Batch 01 — Fikr-e-Akhirat robot motion library

Manual, review-gated phased build. **Do not start Batch 02 until owner go-ahead.** Target: 100+ total clips across future batches.

## Reuse
Start a static server at port 8000, install package.json dependencies and Playwright Chromium, and install ffmpeg/ffprobe. Then:

`node generate-batch.cjs INDEX [ANIMATION] [CAMERA] [THEME] [TEXT]`

INDEX 0–11 selects the first batch. Pass an empty TEXT argument for a clean render. Cameras: orbit, dolly, low-pan, crane. Themes: gold, emerald, midnight, champagne. Parameters can be recombined for later approved batches. No audio, music, religious figures, or posting integrations.

The generator derives a scene from the preserved original render.html and render.cjs without modifying either. Fixed 1/30 second simulation steps, 240 frames, 1080×1920 viewport, H.264 yuv420p, 2500 kb/s CBR target (~2.5 MB per clip), no audio. RobotExpressive CC0 model at the same pinned Three.js r160 asset path as the first demo; Three.js/font licenses remain those documented in render.html.

## Batch matrix
|Index|Animation|Theme|Camera|Text|
|---|---|---|---|---|
|0|Idle|gold|orbit|FIKR-E-AKHIRAT|
|1|Walking|emerald|dolly|clean|
|2|Running|midnight|low-pan|clean|
|3|Dance|champagne|crane|clean|
|4|Jump|gold|orbit|clean|
|5|Wave|emerald|dolly|FIKR-E-AKHIRAT|
|6|Yes|midnight|low-pan|clean|
|7|No|champagne|crane|clean|
|8|Punch|gold|orbit|clean|
|9|ThumbsUp|emerald|dolly|clean|
|10|Sitting|midnight|low-pan|FIKR-E-AKHIRAT|
|11|Standing|champagne|crane|clean|

The workflow runs four parallel jobs at a time over a twelve-entry matrix. Every job fails on missing animation, wrong duration/resolution/codec/frame rate, any audio stream, or all-frame luma below threshold. Each stores ffprobe metadata, per-second animation/camera state, a middle-frame preview, and the actual glTF animation inventory. The collect job requires all twelve successful jobs before committing clips/batch-01. Consult manifest.json and repo-size.txt for actual results, not targets. Git directory size is the local clone storage measurement (not GitHub billing); flag threshold is 500,000,000 bytes. Keep previews/reports with the clips. Git history retains old MP4 versions, so avoid repeatedly rerendering unchanged batches.
