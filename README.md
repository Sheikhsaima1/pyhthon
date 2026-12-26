# PortalFX Studio — Hand-Gesture AR Filter Portal

Real-time browser-based **Hand-Gesture AR Filter Portal** (`render_portal(frame, p1, p2, p3, p4, FILTROS[filtro_index])`).

- **Live Demo (HTTPS):** https://billguard-teal.vercel.app/hand-portal-studio/

## Features
- **Dual-Hand 4-Corner Tracking:** Uses `getUserMedia` + MediaPipe Hands (`@mediapipe/hands`) to track Thumb (`#4`) and Index (`#8`) tips across both hands (`p1..p4`) and warp the portal quadrilateral in real time.
- **7 Live Filters (`FILTROS`):**
  1. **Pink Halftone** (perspective dot matrix)
  2. **Perspective Grid** (3D bilinear wireframe mesh)
  3. **Pop-Art Duotone** (high-contrast 3-band posterize)
  4. **B&W Halftone** (monochrome dot matrix)
  5. **CRT RGB Glitch** (RGB split + horizontal scanlines)
  6. **Thermal Heatmap** (false-color infrared map)
  7. **Frosted Glass** (blurred translucent pane clipped to the quad)
- **Open-Palm Filter Switch & Fallback Mode:** Spread 4+ fingers on a hand (or press `Space` / `←` / `→`) to cycle filters, drag the `p1`–`p4` corner handles manually, or use **Interactive Demo Mode** without a webcam.

## Run Locally
Serve `index.html` from any local HTTP server (required for browser webcam `getUserMedia` permissions):

```bash
npx serve .
```
