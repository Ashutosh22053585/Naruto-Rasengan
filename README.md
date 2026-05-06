# Anime Jutsu Hand Tracker

An interactive web experiment bringing Naruto and Sasuke's powers to your hands using AI hand tracking.

### Quick Start:
- Simply open `index.html` in your favorite web browser.

### Gestures:
- **Right Hand Open:** Activates Naruto's Rasengan power.
- **Left Hand Open:** Activates Sasuke's Chidori power.
- **Skeleton Overlay:** Displays real-time hand tracking points (currently styled with Chakra colors).

### Notes:
- Complex glow effects were simplified to ensure cross-device performance and battery saving.

---

## 🧠 How It Works (FAQ)

### Q: What technology powers the hand tracking?
**A:** The project uses **Google MediaPipe** (`@mediapipe/hands`). It is an AI machine learning library that runs entirely in your web browser. It processes your webcam feed in real-time and identifies 21 3D landmarks (joints and fingertips) on each hand.

### Q: How do the visual effects work without a green screen?
**A:** The magic effects (Naruto and Sasuke powers) are simple `.mp4` video files with black backgrounds, stored in the `assets/` folder. The project uses a clever CSS trick called `mix-blend-mode: screen;`. This blending mode makes all the black pixels in the video completely transparent, leaving only the bright colorful effects visible layered perfectly over your webcam feed.

### Q: How does the code know when I "open" my hand?
**A:** The JavaScript contains a function called `checkOpen(pts)`. It calculates the distance between your wrist (point 0) and your knuckles, and compares it to the distance between your wrist and your fingertips. If your fingertips are further away than your knuckles, it knows your fingers are extended. If at least 3 fingers are extended, the code considers your hand "open".

### Q: How do the glowing powers follow my hands as I move?
**A:** Once your hand is detected as "open", the script calculates the center of your palm by finding the midpoint between your wrist and your middle knuckle. It then continuously updates the CSS `top` and `left` properties of the video effect so that it is "glued" to those coordinates on your screen.

### Q: Why do the effects fade in and out instead of just popping in?
**A:** The code uses a power multiplier variable (`pwr`). When your hand opens, `pwr` smoothly increases by `0.05` every frame up to a maximum of 1. When your hand closes, it decreases by `0.15`. This `pwr` variable is tied directly to the CSS `opacity` of the video, creating a smooth, cinematic fade-in and fade-out transition.

### Q: How are the blue skeletal lines drawn?
**A:** An invisible `<canvas>` element sits perfectly on top of the webcam feed. When MediaPipe detects the 21 hand landmarks, it uses its built-in `drawConnectors` and `drawLandmarks` functions to sketch neon-blue lines between the joints directly onto this canvas.