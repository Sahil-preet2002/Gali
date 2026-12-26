# GALI — The Open World

A mobile-first stylized 3D neighbourhood exploration and letter-delivery game built with Three.js and GSAP.

## Run locally
Open `index.html` through a local static server (ES modules require HTTP):
```bash
python3 -m http.server 8080
```
Then visit http://localhost:8080.

## Controls
- WASD / arrow keys or on-screen directional buttons to move
- Drag the scene to rotate the camera
- Walk near a neighbour and tap TALK / DROP (or press E / Space)

## Current prototype
- Stylized Indian street environment with shops, balconies, rooftops, trees, utility wires and a tuk-tuk
- Third-person follow camera
- Three letter-delivery interactions and completion counter
- Responsive touch controls

## Next development milestones
1. Replace primitive blockout assets with authored low-poly models and hand-painted textures.
2. Add walk/run animation, NPC schedules, dialogue and a larger explorable map.
3. Add mission progression, save state, soundscape and performance testing on Android devices.
