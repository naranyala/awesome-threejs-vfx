# Awesome Three.js VFX [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

A curated list of awesome Three.js visual effects (VFX) — shaders, post-processing, particles, lighting, and more to make your web experiences truly mind-blowing.

> Three.js is a cross-browser JavaScript library and application programming interface used to create and display animated 3D computer graphics in a web browser using WebGL.

## Contents

- [Choosing Resources](#choosing-resources)
- [Shaders & Materials](#shaders--materials)
- [Noise & Procedural Generation](#noise--procedural-generation)
- [Post-Processing Pipeline](#post-processing-pipeline)
- [Lighting & Atmospherics](#lighting--atmospherics)
- [Water, Fluids & Volumetrics](#water-fluids--volumetrics)
- [Geometry & Meshes](#geometry--meshes)
- [Particle Systems](#particle-systems)
- [Lines, Trails & Splats](#lines-trails--splats)
- [Distortion, Displacement & Destruction](#distortion-displacement--destruction)
- [Toon, NPR & Stylized Rendering](#toon-npr--stylized-rendering)
- [Raymarching & SDFs](#raymarching--sdfs)
- [Text & Typography](#text--typography)
- [Physics & Dynamics](#physics--dynamics)
- [GPU Computing](#gpu-computing)
- [Animation Libraries](#animation-libraries)
- [Mouse & Pointer Interaction](#mouse--pointer-interaction)
- [Scroll Effects](#scroll-effects)
- [Camera Controls](#camera-controls)
- [Page & Scene Transitions](#page--scene-transitions)
- [Audio Reactive Visuals](#audio-reactive-visuals)
- [2D/3D DOM Blending](#2d3d-dom-blending)
- [React Three Fiber (R3F)](#react-three-fiber-r3f)
- [XR & Immersive Experiences](#xr--immersive-experiences)
- [WebGPU](#webgpu)
- [Assets & Content Pipeline](#assets--content-pipeline)
- [Color Management & HDR](#color-management--hdr)
- [Accessibility & Resilience](#accessibility--resilience)
- [Tools & Editors](#tools--editors)
- [Performance & Debugging](#performance--debugging)
- [Articles & Tutorials](#articles--tutorials)
- [Inspiration & Community](#inspiration--community)

---

## Choosing Resources

The projects below vary in maintenance, licensing, browser support, and integration style. Before adopting one, check its latest release, license, supported Three.js version, and whether it targets vanilla Three.js, React Three Fiber, WebGL, or WebGPU. Prefer a small focused dependency when it meets your needs; profile effects on target devices and provide a reduced-effects or fallback path where appropriate. Links are starting points, not endorsements or guarantees of current compatibility.

## Shaders & Materials

- [three-custom-shader-material](https://github.com/FarazzShaikh/THREE-CustomShaderMaterial) - Extend Three.js standard materials with your own vertex/fragment shaders.
- [lamina](https://github.com/pmndrs/lamina) - Layer-based shader material for building complex effects like gradients, noise, and lighting layers.
- [ShaderPark](https://github.com/shaderpark/shader-park-core) - Interactive procedural 3D shaders in the browser.
- [use-shader-fx](https://github.com/FunTechInc/use-shader-fx) - React hooks for shader effects with minimal GLSL.
- [vite-plugin-glsl](https://github.com/UstymUkhman/vite-plugin-glsl) - Import, inline, and minify GLSL/WGSL/Slang shader files in Vite.
- [three-shader-material-plus](https://github.com/makio-ma/three-shader-material-plus) - Extended shader materials with built-in lighting and shadow support.
- [lygia](https://github.com/patriciogonzalezvivo/lygia) - Live-coding GLSL shader library with 200+ functions for Three.js shaders.
- [three-stdlib](https://github.com/pmndrs/three-stdlib) - Stand-alone Three.js utilities, shaders, and post-processing adapted from the official examples.
- [ShaderDrop Free](https://github.com/spleyapp/shaderdrop-free) - MIT-licensed 60fps interactive Three.js/R3F GLSL shaders (Iridescent Liquid Silk and 360° Volumetric Aurora Skybox) with live parameter preview.

## Noise & Procedural Generation

- [simplex-noise](https://github.com/jwagner/simplex-noise.js) - Fast simplex noise for procedural generation.
- [three-noise](https://github.com/FarazzShaikh/three-noise) - GPU-based noise functions for Three.js shaders.
- [glsl-noise](https://github.com/jwagner/glsl-noise) - GLSL noise functions (Simplex, Perlin, Voronoi).
- [The Book of Shaders](https://thebookofshaders.com/) - Interactive introduction to fragment shaders, patterns, noise, and color.
- [lygia](https://github.com/patriciogonzalezvivo/lygia) - Modular shader functions for noise, color, shapes, and more.

## Post-Processing Pipeline

- [postprocessing](https://github.com/pmndrs/postprocessing) - High-performance post-processing library with Bloom, DoF, Glitch, God Rays, SSAO, and more.
- [realism-effects](https://github.com/0beqz/realism-effects) - SSGI, Motion Blur, TRAA for photorealistic rendering.
- [three-ssgi](https://github.com/N8python/three-ssgi) - Screen-Space Global Illumination for Three.js.
- [three-bayer-dither](https://github.com/danielesteban/three-bayer-dither) - Bayer dithering for retro PS1 aesthetics.
- [Kuwahara Filter](https://threejs.org/examples/#webgl_postprocessing_kuwahara) - Non-photorealistic oil-painting effect.

## Lighting & Atmospherics

- [three-lensflare](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Lensflare.js) - Official Three.js lens flare object.
- [lensflare-threejs-vanilla](https://github.com/ektogamat/lensflare-threejs-vanilla) - Lens flare effect for vanilla Three.js.
- [R3F-Ultimate-Lens-Flare](https://github.com/ektogamat/R3F-Ultimate-Lens-Flare) - Lens flare post-processing for React Three Fiber.
- [three-sky](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Sky.js) - Atmospheric scattering and sun positioning.
- [three-clouds](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Cloud.js) - Procedural volumetric clouds.
- [three-fog](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Fog.js) - Volumetric fog and atmospheric scattering.

## Water, Fluids & Volumetrics

- [three-water](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/objects/Water.js) - Water shader with reflections, refractions, and animated waves.
- [three-ocean](https://github.com/supereggbert/three-ocean) - Realistic ocean simulation with dynamic waves and foam.
- [WebGL-Fluid-Simulation](https://github.com/PavelDoGreat/WebGL-Fluid-Simulation) - WebGL fluid simulation for integration with Three.js.
- [three-mesh-bvh (Caustics)](https://gkjohnson.github.io/three-mesh-bvh/examples/caustics.html) - Realistic caustics rendering using BVH.

## Geometry & Meshes

- [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) - Bounding Volume Hierarchy for accelerated raycasting and spatial queries.
- [three-bvh-csg](https://github.com/gkjohnson/three-bvh-csg) - Fast Constructive Solid Geometry operations for cutting/slicing meshes.
- [three-subdivision](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/modifiers/BufferSubdivisionModifier.js) - Subdivision surfaces for smooth mesh deformation.
- [three-projected-material](https://github.com/marcofugaro/three-projected-material) - Texture projection mapping for light projections and decals.
- [DecalGeometry](https://threejs.org/examples/?q=decal#webgl_decals) - Official decal projection for splatters and bullet holes.

## Particle Systems

- [three.quarks](https://github.com/Alchemist0823/three.quarks) - High-performance particle system inspired by Unity's Shuriken, with visual editor.
- [three-nebula](https://github.com/creativelifeform/three-nebula) - WebGL 3D particle system designer.
- [three-gpu-particles](https://github.com/supereggbert/three-gpu-particles) - GPU-accelerated particles for millions of particles.
- [FBO Particles Tutorial](https://github.com/simondevyoutube/ThreeJS_Tutorial_FBO_Particles) - Million-particle systems using Framebuffer Objects for GPGPU compute.
- [Boids (Three.js Example)](https://threejs.org/examples/#webgl_geometry_birds) - GPU-based flocking simulation.

## Lines, Trails & Splats

- [three.meshline](https://github.com/pmndrs/three.meshline) - Thick, customizable lines and trails.
- [GaussianSplats3D](https://github.com/mkkellogg/GaussianSplats3D) - 3D Gaussian splatting for photorealistic scanned environments.
- [drei `<Splat />`](https://github.com/pmndrs/drei#splat) - Gaussian Splat integration for React Three Fiber.

## Distortion, Displacement & Destruction

- [flow-shield-effect](https://github.com/cortiz2894/flow-shield-effect) - Real-time force shield effect with custom GLSL shaders.
- [mesh-transition-material](https://github.com/ektogamat/mesh-transition-material) - Transition effect on color change.
- [threejs-vanishing-suzanne](https://github.com/Aqro/threejs-vanishing-suzanne) - Vanishing particle effect with GSAP and custom shaders.
- [mesh-distort-material](https://github.com/pmndrs/drei#meshdistortmaterial) - Wobbly, distorted mesh material (drei).
- [mesh-wobble-material](https://github.com/pmndrs/drei#meshwobblematerial) - Liquid-like wobble material (drei).

## Toon, NPR & Stylized Rendering

- [three-toon-shader](https://github.com/mizchi/three-toon-shader) - Custom toon shading and outlining examples.
- [webgl-outlines](https://github.com/OmarShehata/webgl-outlines) - Post-process outline shader.
- [hello-threejs](https://github.com/KodyJKing/hello-threejs) - 3D pixel-art style shader with clean outlines.

## Raymarching & SDFs

- [three-raymarcher](https://github.com/gkjohnson/three-raymarcher) - Easy raymarching of Signed Distance Fields within Three.js.
- [Raymarching Tutorial](https://blog.maximeheckel.com/posts/refraction-dispersion-and-other-shader-light-effects/) - Combining raymarching with standard Three.js meshes.

## Text & Typography

- [three-msdf-text-utils](https://github.com/leochocolat/three-msdf-text-utils) - Bitmap font rendering using MSDF (multi-channel signed distance fields).
- [three-text](https://github.com/countertype/three-text) - High fidelity 3D font rendering for Three.js, p5.js, and WebGPU.
- [three-text-geometry](https://github.com/gumob/three-text-geometry) - TypeScript bitmap font rendering extending THREE.BufferGeometry.

## Physics & Dynamics

- [rapier](https://github.com/dimforge/rapier) - Fast 2D/3D physics engine in Rust via WebAssembly.
- [cannon-es](https://github.com/pmndrs/cannon-es) - Lightweight 3D physics for rigid body dynamics and destruction.
- [ammo.js](https://github.com/kripken/ammo.js) - Bullet physics compiled to JavaScript (heavier, full-featured).
- [Soft Body Example](https://threejs.org/examples/#webgl_physics_volume) - Volumetric soft bodies and cloth using Ammo.js.
- [Cloth Simulation](https://threejs.org/examples/#webgl_animation_cloth) - Classic cloth simulation with points and constraints.

## GPU Computing

- [gpu-io](https://github.com/amandaghassaei/gpu-io) - GPU-accelerated physics simulations and GPGPU computations.
- [three-compute](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/renderers/ComputeRenderer.js) - GPGPU compute shaders for particles and fluid dynamics.

## Animation Libraries

- [GSAP (GreenSock)](https://greensock.com/gsap/) - Robust animation library with Timeline, ScrollTrigger, and Three.js integration.
- [anime.js](https://github.com/juliangarnier/anime) - Lightweight yet powerful JavaScript animation library.
- [Lottie](https://github.com/airbnb/lottie-web) - Render After Effects animations on the web.
- [Theatre.js](https://github.com/theatre-js/theatre) - Motion design toolset with visual timeline editor for Three.js properties.

## Mouse & Pointer Interaction

- [interactive-repulsive-effect](https://github.com/iondrimba/interactive-repulsive-effect) - Interactive repulsion effect of grid items.
- [StickyImageEffect](https://github.com/Anemolo/StickyImageEffect) - Sticky image effect for slideshows.
- [cursor-effects](https://github.com/ruucm/cursor-effects) - Custom cursor effects for Three.js scenes.

## Scroll Effects

- [GSAP ScrollTrigger](https://greensock.com/scrolltrigger/) - Scroll-based animations integrated with Three.js.
- [lenis](https://github.com/darkroomengineering/lenis) - Smooth scroll library for modern web development.
- [locomotive-scroll](https://github.com/locomotivemtl/locomotive-scroll) - Smooth scroll with parallax support.

## Camera Controls

- [camera-controls](https://github.com/yomotsu/camera-controls) - Camera control with smooth transitions and advanced features.
- [FlyControls](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/controls/FlyControls.js) - Fly-through camera controls.
- [PointerLockControls](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/controls/PointerLockControls.js) - First-person navigation controls.

## Page & Scene Transitions

- [threejs-page-transition](https://github.com/michalzalobny/threejs-page-transition) - Page transitions with Three.js and Next.js.
- [contentgrid](https://github.com/zzy-life/contentgrid) - WebGL transition effects adapted for mobile.
- [awwward-rebuild](https://github.com/MAGGIx1404/awwward-rebuild) - Full webpage transitions, text reveals, and WebGL effects.

## Audio Reactive Visuals

- [threejs-audio-reactive-visual](https://github.com/kekkorider/threejs-audio-reactive-visual) - Audio-reactive visuals with Three.js.
- [arpeggiator](https://github.com/collidingScopes/arpeggiator) - Hand-controlled arpeggiator with mediapipe, Three.js, and tone.js.
- [phase-viz](https://github.com/7g3n/phase-viz) - Audio-reactive 3D visualizer with Web Audio API and MP4 export.

## 2D/3D DOM Blending

- [CSS3DRenderer](https://threejs.org/docs/#examples/en/renderers/CSS3DRenderer) - Apply 3D transformations to HTML/DOM elements.
- [Html (drei)](https://github.com/pmndrs/drei#html) - Declarative HTML overlays synced with 3D objects in React.
- [Stencil Mask Example](https://threejs.org/examples/#webgl_clipping_stencil) - "Magic windows" and portals using stencil buffers.

---

## React Three Fiber (R3F)

*Declarative Three.js for React developers.*

- [@react-three/fiber](https://github.com/pmndrs/react-three-fiber) - React renderer for Three.js.
- [@react-three/drei](https://github.com/pmndrs/drei) - Useful helpers: `<Sparkles />`, `<Trail />`, `<MeshTransmissionMaterial />`, `<MeshDistortMaterial />`, `<MeshWobbleMaterial />`.
- [@react-three/postprocessing](https://github.com/pmndrs/react-postprocessing) - Post-processing wrapper.
- [@react-three/rapier](https://github.com/pmndrs/react-three-rapier) - Rapier physics integration.
- [@react-three/cannon](https://github.com/pmndrs/use-cannon) - Cannon-es physics hooks.
- [@react-three/xr](https://github.com/pmndrs/react-three-xr) - WebXR support for VR/AR.
- [@react-three/a11y](https://github.com/pmndrs/react-three-a11y) - Accessibility helpers.
- [r3f-perf](https://github.com/pmndrs/r3f-perf) - Performance monitor and stats.

## XR & Immersive Experiences

- [three-webxr](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/webxr/) - Official Three.js WebXR helpers.
- [webxr-polyfill](https://github.com/immersive-web/webxr-polyfill) - WebXR API polyfill for older browsers.
- [aframe](https://github.com/aframevr/aframe) - Web framework for VR experiences, built on Three.js.
- [AR.js](https://github.com/AR-js-org/AR.js) - Image tracking, location-based AR, marker tracking.

## WebGPU

- [three-webgpu](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/renderers/webgpu/) - Official Three.js WebGPU renderer.
- [TSL (Three Shader Language)](https://github.com/mrdoob/three.js/blob/dev/examples/jsm/nodes/) - Node-based shader system for WebGPU.

---

## Assets & Content Pipeline

- [glTF](https://www.khronos.org/gltf/) - Khronos standard for efficient transmission of 3D scenes and assets.
- [glTF Transform](https://gltf-transform.dev/) - Optimize, compress, and transform glTF assets for web delivery.
- [KTX-Software](https://github.com/KhronosGroup/KTX-Software) - Create and inspect KTX 2.0 textures, including GPU-friendly Basis Universal compression.
- [gltfpack](https://github.com/meshoptimizer/meshoptimizer) - Optimize glTF geometry and package assets for efficient rendering.
- [Drei loaders](https://github.com/pmndrs/drei) - React Three Fiber helpers for loading models, textures, and other assets.

## Color Management & HDR

- [Three.js color management](https://threejs.org/manual/#en/color-management) - Understand working color spaces, output color spaces, and color conversions.
- [Three.js tone mapping](https://threejs.org/docs/#api/en/constants/Renderer) - Renderer tone-mapping options for mapping high-dynamic-range lighting to displays.
- [Poly Haven](https://polyhaven.com/) - CC0 HDRIs, textures, and 3D assets useful for lighting and look development; check individual asset details.
- [OpenColorIO](https://opencolorio.org/) - Color management framework for consistent workflows across content creation tools.

## Accessibility & Resilience

- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) - Accessibility guidance relevant to contrast, motion, and interaction.
- [prefers-reduced-motion](https://developer.mozilla.org/en-US/docs/Web/CSS/@media/prefers-reduced-motion) - Respect users who request reduced motion; offer a less animated experience.
- [WebGL context loss](https://developer.mozilla.org/en-US/docs/Web/API/HTMLCanvasElement/webglcontextlost_event) - Handle context loss and restore resources when rendering resumes.
- [WebGL compatibility detection](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API) - Detect rendering support and provide a meaningful fallback when unavailable.
- Keep important information and controls available outside the canvas, support keyboard interaction where applicable, and avoid relying on color or motion alone to communicate.

## Tools & Editors

- [Theatre.js](https://github.com/theatre-js/theatre) - Motion design toolset with visual timeline editor.
- [Leva](https://github.com/pmndrs/leva) / [Lil-GUI](https://lil-gui.georgealways.com/) - UI panels for tweaking shader uniforms and effect settings.
- [Shader Frog](https://shaderfrog.com/) - Online shader editor and marketplace.
- [Shadertoy](https://www.shadertoy.com/) - Collaborative GLSL shader editor.
- [GLSL Sandbox](https://glslsandbox.com/) - Live GLSL shader editor with community examples.
- [three.js Editor](https://threejs.org/editor/) - Official web-based scene editor.
- [Blender](https://www.blender.org/) - 3D creation suite for exporting models to Three.js.
- [glTF Viewer](https://gltf-viewer.donmccurdy.com/) - Online glTF 2.0 model viewer.
- [Kodelife](https://hexler.net/kodelife) - Real-time GPU shader editor.

## Performance & Debugging

- [Stats.js](https://github.com/mrdoob/stats.js/) - FPS, MS, and memory usage monitor.
- [WebGL Best Practices (MDN)](https://developer.mozilla.org/en-US/docs/Web/API/WebGL_API/WebGL_best_practices) - Practical guidance for resource management and performance.
- [WebGL Fundamentals](https://webglfundamentals.org/) - Clear explanations of WebGL concepts useful for diagnosing rendering issues.
- [Drei performance helpers](https://github.com/pmndrs/drei) - R3F helpers such as adaptive performance and performance monitoring; see current documentation.
- [Three.js cleanup guide](https://threejs.org/manual/#en/cleanup) - Dispose of geometries, materials, and textures to avoid GPU resource leaks.
- [Spector.js](https://github.com/BabylonJS/Spector.js) - WebGL call inspector and debugger.
- [Chrome DevTools WebGL Inspector](https://developer.chrome.com/docs/devtools/3d-view/) - Built-in WebGL debugging.
- [three-mesh-bvh](https://github.com/gkjohnson/three-mesh-bvh) - Accelerated raycasting and spatial queries.
- [WebGL Memory Info](https://developer.mozilla.org/en-US/docs/Web/API/WebGLRenderingContext/getExtension) - Browser API for monitoring WebGL memory.

## Articles & Tutorials

- [Three.js Journey](https://threejs-journey.com/) - Comprehensive course covering shaders, post-processing, and particles.
- [Maxime Heckel's Blog](https://blog.maximeheckel.com/) - In-depth articles on refraction, raymarching, and particles.
- [Codrops Three.js Tutorials](https://tympanus.net/codrops/category/tutorials/?tag=three-js) - Step-by-step tutorials for award-winning WebGL effects.
- [Yuri Artiukh (akella) YouTube](https://www.youtube.com/user/flimshaw) - Recreating Awwwards-level shaders and effects.
- [Bruno Simon's Blog](https://bruno-simon.com/) - Creative developer experiments and tutorials.
- [The Book of Shaders](https://thebookofshaders.com/) - Beginner-friendly GLSL shader guide.
- [Inigo Quilez's Articles](https://iquilezles.org/articles/) - Advanced raymarching, noise, and procedural generation.
- [Discover Three.js](https://discoverthreejs.com/) - In-depth book about the Three.js library.
- [Three.js Docs](https://threejs.org/docs/) - Official documentation and API reference.
- [WebGL Foundations](https://webglfundamentals.org/) - WebGL fundamentals, perfect foundation before Three.js.

## Inspiration & Community

- [Awwwards - WebGL](https://www.awwwards.com/websites/webgl/) - Pinnacle of WebGL experiences on the web.
- [Godly - WebGL](https://godly.website/websites/webgl) - High-quality 3D and VFX website gallery.
- [Three.js Examples](https://threejs.org/examples/) - Official examples covering shaders, particles, and effects.
- [CodeSandbox - pmndrs](https://codesandbox.io/u/pmndrs) - Open-source sandboxes for pmndrs ecosystem.
- [Shader Park Gallery](https://shaderpark.com/gallery) - Interactive procedural 3D art.
- [WebGL Awards](https://www.webglawards.com/) - Best WebGL projects showcase.
- [Chrome Experiments - Three.js](https://experiments.withgoogle.com/chrome/threejs) - Google's Three.js experiments.
- [CodePen - Three.js](https://codepen.io/search/pens?q=three.js) - Community demos and experiments.
- [r/threejs](https://www.reddit.com/r/threejs/) - Reddit community for Three.js developers.
- [Three.js Discord](https://discord.gg/ZZjjNvJ) - Active Discord community.

---

## Contributing

Contributions are very welcome! Please submit a pull request or open an issue.

## License

[![CC0](https://mirrors.creativecommons.org/presskit/buttons/88x31/svg/cc-zero.svg)](http://creativecommons.org/publicdomain/zero/1.0)
