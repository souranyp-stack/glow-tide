# Glow Tide

A night shore of glowing plankton that you can touch. Write on the wet sand with light and let the next wave take it, build a sand castle and watch the sea melt it, or skip a stone down the moon's path. Every wave, every glint of plankton and every grain of light is computed live in your browser.

## ▶ Play it live

**[souranyp-stack.github.io/glow-tide](https://souranyp-stack.github.io/glow-tide/)**: one link for a computer and a phone.

![Writing "hello" on the sand with light](docs/share.jpg)

<p>
  <img src="docs/castle.jpg" width="49%" alt="A sand castle built with the Castle tool, a wave rolling in">
  <img src="docs/stone.jpg" width="49%" alt="A stone skipping across the sea with the Stone tool">
</p>

## Try it

- **Write:** drag on the sand to write with light. Drag through the water and it bends the light around your hand.
- **Castle:** tap the sand for a tower, drag to build a wall. Then send a wave and watch it melt.
- **Stone:** tap the sea to skip a stone. Aim far for more skips.
- **Send a wave** (or press <kbd>Space</kbd>): the next wave flares as it hits your writing and drags the light back out to sea.

<img src="docs/phone.jpg" width="240" align="right" alt="Glow Tide on a phone">

On a phone the shore fills the screen and the tools sit under your thumb. The page never makes a sound, pauses when it is off screen, and respects reduced motion (no automatic waves, a still glowing shore).

## How it is made

One hand-written HTML file, [`index.html`](index.html), with no libraries and no 3D models:

- The water is a damped wave equation on a small grid laid out in perspective. How hard it moves drives the plankton light.
- Waves roll in, break in blue, run up the sand and drain back, leaving a wet sheen that reflects the moon.
- Castles are signed distance fields, ray-marched with soft moon shadows, and they slump into mounds as the water reaches them.
- The sky, the moon, the clouds and the far shore lights are drawn in the same WebGL shader, with a Canvas 2D fallback.

It is also a custom element, `<glow-tide>`, with `intensity` and `tide` attributes, a `wave()` method and `wave`, `stir`, `write` and `wash` events, so it can sit behind any headline.

## Run it

Open `index.html` in a browser, or serve the folder (`npx serve .`). It needs WebGL; any recent Chrome, Safari, Edge or Firefox has it.
