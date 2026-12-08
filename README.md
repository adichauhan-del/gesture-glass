# Gesture Glass

An interactive webcam web app that tracks your hands in real time using MediaPipe Hands, renders a frosted glass quadrilateral between both hands, and triggers a floating **"Huss"** effect with sound on fast hand swipes.

## Features

- **Mirrored Fullscreen Webcam**: Aspect-ratio-preserving (`cover`-fit) live camera feed on an HTML5 `<canvas>`.
- **Real-Time Hand Tracking**: Detects up to 2 hands via MediaPipe Hands (CDN) with all 21 landmark dots and fingertip labels (`Thumb`, `Index`, `Middle`, `Ring`, `Pinky`).
- **Frosted Glass Quadrilateral**: When both hands are visible, draws a smoothed, translucent pink-to-blue frosted glass quad anchored to each hand's thumb tip and index fingertip with a glowing border.
- **Dual Swipe Detection + `"Huss"` Effect**: Combines landmark tracking (position range, tilt angle, and reappearance) with a `64x36` video-motion detector (`600 ms` shared cooldown) to spawn a bold, drifting, fading `"Huss"` word cycling through green, pink, and yellow.
- **Sound & Mute Controls**: Plays `public/huss.mp3` when present (or a synthesized Web Audio API whoosh fallback), with a mute/unmute button and `M` keyboard shortcut.
- **Bottom HUD**: Displays live hand count, last detected gesture (`SWIPE LEFT`, `SWIPE RIGHT`, `FRAME ACTIVE`), and FPS.

## Getting Started

1. Install dependencies:
   ```bash
   npm install
   ```
2. Start the development server:
   ```bash
   npm run dev
   ```
3. Open the local URL printed by Vite (typically `http://localhost:5173/`) in your browser.
4. **Allow camera access** when prompted, and click the **"Click to enable sound"** button at the top of the screen to unlock Web Audio.

*(Optional)* Place a custom audio clip at `public/huss.mp3` to use it instead of the synthesized whoosh sound.

## Troubleshooting

- **Hands aren't detected or flicker**: Make sure you are in **good lighting** and keep your **whole hand inside the camera frame** (including your wrist and fingertips).
- **Camera permission error**: Browsers require a secure context (`http://localhost` or `https://`) for `getUserMedia`. Ensure no other app is locking your webcam.
- **No sound on swipe**: Click **"Click to enable sound"** once after loading the page, and check that you haven't muted audio with the `M` key or top-right speaker icon.
