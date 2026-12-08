# TSL Ocean

A real-time ocean in the browser, built with three.js r187, the WebGPU renderer and TSL (Three.js Shading Language).

**Live demo:** https://madobld.github.io/tsl-ocean/

## What's inside

- **FFT ocean on WebGPU compute**: a Phillips wind spectrum (two cascades, 287 m and 41 m tiles, 256² each) is advanced every frame and inverted with 16 Stockham FFT passes written as TSL compute kernels. Output goes to storage textures with `textureStore()`.
- **Physical sky**: a Preetham `SkyMesh`, also rendered into a cube map for reflections and horizon haze.
- **Subsurface glow**: backlit, thin crests scatter teal light.
- **Lingering foam**: born where the surface folds (Jacobian), decays slowly in a persistent buffer, shredded with MaterialX noise.
- **LOD**: one radial mesh that follows the camera, dense near and sparse far; normals and foam sampled per pixel.
- **Fallback**: browsers without WebGPU get a 12-wave Gerstner ocean on WebGL 2 with the same sky and shading.

## Run locally

It's a single HTML file that loads three.js from jsDelivr. Serve the folder with any static server, for example:

```sh
npx serve .
```

## Controls

Presets (Gulf noon, Open ocean, Golden hour), wind, wave height, crest sharpness, speed, foam, subsurface glow and sun elevation. Drag to orbit, scroll to zoom.
