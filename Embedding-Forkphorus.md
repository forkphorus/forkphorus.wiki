You can embed the forkphorus player into your site.

## Basic Embedding

1. Load the project in forkphorus
2. Ensure that the project runs successfully
   * If it does not, please use the "Report a problem" section to create a bug report
3. Under the section labeled "Embed this project", select your options:
   * Start automatically: will the project start right away or wait for the user to hit the flag?
   * Light controls: will the controls (flag, pause, stop) be colored light instead of dark? (for dark themes)
   * Hide UI: hides the controls, also forces the project to start automatically
4. Copy the embed code to the left of the options.
5. Insert the code where you want the player to appear in your site.

## Styling the embed

All embedded players have the `forkphorus-embed` class, so you can style them like so:

```css
.forkphorus-embed {
  margin: 20px;
  /* TODO: styling border: might be problematic, maybe use outline: instead */
}
```

## postMessage API

You can control and monitor the player using the postMessage API.

TODO

## Content-Security-Policy considerations

Forkphorus pretty much requires `unsafe-inline`, `unsafe-eval`, `data:`, maybe `blob:`, and loads images, sounds, fonts, and other types of data from many different domains. It's best to just give up a CSP.