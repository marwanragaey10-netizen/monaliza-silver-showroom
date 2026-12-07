# Monaliza Silver: 3D showroom demo

A demo storefront for a sterling silver jewelry brand, designed and built by RI3O Studio.
Two products (a cable bracelet and a graduated necklace) shown as interactive 3D models,
with a bag and a simulated checkout (delivery fee by governorate, cash on delivery or card).
No real orders are sent and nothing is charged.

## Stack

- One static `index.html`, no build step.
- [three.js](https://threejs.org) r170, loaded from jsDelivr through an import map.
- Models: `models/bracelet.glb` and `models/necklace.glb` (unmodified originals, real-world scale in metres).

## How the 3D stays fast

- One WebGL canvas for the whole site. It moves to whichever viewer is most visible;
  the others show a still frame of their last render.
- Each chain is drawn as GPU instances: one draw call per link shape instead of one per link.
- Studio lighting is generated in the browser from light panels (no HDR download).
- Models load only when their section is about to scroll into view.
- Rendering pauses when nothing is visible or the tab is hidden, and pixel density drops
  automatically on slower devices. Motion stops under `prefers-reduced-motion`.

## Run locally

Serve the folder with any static server, for example `npx serve .`, then open the printed URL.

## Deploy

Import the repository into Vercel as a static project (framework preset: Other, no build command,
output directory: the repository root).
