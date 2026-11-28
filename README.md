# mainframe_Portfolio

**Live site → https://anushree-011.github.io/Portfolio/mainframe_Portfolio-main/mainframe_Portfolio-main/**

An immersive, underwater-themed portfolio for **Anushree S**, Software Developer at IBM.
Scroll to dive from the surface to the abyss: a refracting 3D glass droplet, a live water
shader with cursor ripples, scroll-driven animations, and a single ambient track that
muffles as you go deeper.

## Built with

- [Three.js](https://threejs.org/) — glass droplet, water caustics shader, bubbles
- [GSAP ScrollTrigger](https://gsap.com/docs/v3/Plugins/ScrollTrigger/) — scroll animations and pinned horizontal projects
- [Lenis](https://lenis.darkroom.engineering/) — smooth scrolling
- Web Audio API — depth-based low-pass filter on the music

## Run locally

```sh
cd mainframe_Portfolio-main/mainframe_Portfolio-main
python -m http.server 5517
```

Then open http://127.0.0.1:5517/. A local server is needed for the depth-muffled audio; opening `index.html` directly still works, with the music unfiltered.
