# graphicsWall.js

A framework for interactive WebGL backgrounds over fullscreen displays. Grass, water, orbs, and fabric starter walls are included.

![Animated orbs preview](https://djfdm802jwooz.cloudfront.net/misc/orbs.gif)

[Try the live demo](https://kershner.org/graphicsWall)

## How to use

Add the CDN script to your page:

```html
<script src="https://djfdm802jwooz.cloudfront.net/misc/graphicsWall.min.js"></script>
<script>
  GraphicsWall.init({ type: 'water', enabled: true });
</script>
```

This file includes Three.js and all starter walls. To host your own version, rebuild with `npm install` and `npm run build`, then upload `graphicsWall.min.js` to your server or CDN.

To use the source files directly:

Copy this folder into your website and add the script below to your page. Adjust the import path to match where you put it. Keep `core/`, `walls/`, and Three.js r160 at `vendor/three.js/r160/three.min.js` alongside `graphicsWall.js`. No build step; open the page through a web server.

```html
<script type="module">
  import GraphicsWall from './graphicsWall.js';

  const wall = await GraphicsWall.init({
    type: 'water',
    global: { enabled: true, cycleWalls: false },
  });
</script>
```

Choose `grass`, `water`, `orbs`, or `fabric` as the type. Move your mouse, tap, or drag to interact, and open the settings menu to try different effects. Copy the page URL to share your settings. Keep page backgrounds transparent where you want the wall visible.

## How it works

`graphicsWall.js` loads Three.js and the selected wall when enabled. `core/` manages the background canvas, animation, mouse/touch input, resizing, and settings panel. Each wall owns its geometry, materials, and simulation.

Settings are grouped into `global`, `interaction`, and `wall`, and can be changed through the panel, URL, or API (`setCurrentColor()`, `setType()`, and `set()`).

To build your own effect, copy a starter into `walls/` and register its loader in `graphicsWall.js`. Give it defaults and controls, with `update()`, `set()`, and `destroy()` methods for animation, settings, and cleanup.
