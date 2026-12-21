# VYRO Controller Storefront

A fresh React + Vite + Three.js concept storefront for VYRO.

## Run locally
```bash
npm install
npm run dev
```

## Build
```bash
npm run build
```

Vite output is `dist`. For Cloudflare Pages, connect this repository with build command `npm run build` and output directory `dist`. Set the root directory to `/` because `package.json` is at the repository root.

## Included
- Interactive Three.js VYRO X and VYRO P5 controller viewer. Drag to rotate; model changes rebuild the scene.
- Responsive product catalog with controller concepts and accessory concepts.
- Thumbstick height/profile configurator.
- No checkout or payment processing.

## Important product notes
VYRO X and VYRO P5 are design concepts. Compatibility, latency, audio quality, durability, materials, and all hardware claims require prototyping and validation. Customer reviews are intentionally not fabricated; the site uses product-design explanations instead.
