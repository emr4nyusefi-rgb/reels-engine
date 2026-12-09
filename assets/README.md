# Reel motion assets

All motion pieces for the reels live here, in one place.

- `lottie/`  Lottie JSON (After Effects / LottieFiles), looping icons and characters
- `svg/`  flat vector shapes, one concept per file
- `png/`  transparent PNG sequences or single stickers
- `backgrounds/`  looping backgrounds (1080x1920)
- `audio/`  sound effects and music beds
- `manifest.json`  list of every asset (id, file, scene, duration, tags)

Rules: 1080x1920 canvas, brand colours bg #EFEEEC, accent #E55A31, ink #282828, 30 fps, name files `concept_variant.ext` in lowercase English.
Nothing here is used by render.py yet; the usage plan will be decided later.
