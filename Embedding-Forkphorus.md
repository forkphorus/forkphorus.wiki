You can embed the forkphorus player into your site.

## Basic Embedding

1. Load the project in forkphorus
2. Ensure that the project successfully loads and runs without bugs
3. Under the section labeled "Embed this project", select your options
   * Start automatically: will the project start right away or wait for the user to hit the flag?
   * Light controls: will the controls (flag, pause, stop) be colored light instead of dark? (for dark themes)
   * Hide UI: hides the controls, also forces the project to start automatically
4. Copy the embed code to the left of the options.
5. Insert it where you want the player to appear in your site.

## Styling the embed

All embedded players have the `forkphorus-embed` class, so you can style them like so:

```css
.forkphorus-embed {
  border: 10px solid red;
}
```

## postMessage API

TODO, see https://forkphorus.github.io/embedexample.html source for now. Changes expected soon.

## CSP

TODO

<!--
## CSP

If your site uses a Content-Security-Policy (CSP), you may have to make some adjustments to allow forkphorus to run.

 * `connect-src` must include `assets.scratch.mit.edu projects.scratch.mit.edu` (to access the scratch API)
 * `font-src` must include `data: https://fonts.gstatic.com` (to allow fonts to load) (for now this isn't required for Scratch 3 projects)
 * `frame-src` must include `forkphorus.github.io` (to allow loading the `<iframe>`)
 * `img-src` must include `data:` (to allow loading images)
 * `script-src` must include `forkphorus.github.io 'unsafe-eval' https://ajax.googleapis.com/ajax/libs/webfont/1/webfont.js` (to allow loading the embed script and the frame's dependencies, and for forkphorus to evaluate the scripts it generates, and to allow loading fonts)
 * `style-src` must include `forkphorus.github.io https://fonts.googleapis.com/` (to allow forkphorus to load its required CSS and fonts)
-->
