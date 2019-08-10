You can embed the forkphorus player into your site. See [embedexample.html](https://forkphorus.github.io/embedexample.html) for some examples.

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

### Embed -> Parent API

Messages that the project player will send to your website for monitoring events. You could use these for implementing your own progress bar, controls, or error reporting.

```javascript
window.addEventListener("message", function(event) {
  // Ignore messages that are not coming from forkphorus
  if (e.origin !== 'https://forkphorus.github.io') {
    return;
  }

  var data = event.data; // { id: string, type: string }
  var id = data.id; // The unique ID of the project player that sent this message. Can usually be ignored.
  var type = data.type; // The type of message this is

  switch (type) {
    case "hello":
      var version = data.version;
      if (version !== 1) console.warn("Unexpected API version: " + version);
      break;
    // TODO finish
  }
});
```


### Parent -> Embed API

## Content-Security-Policy considerations

Forkphorus pretty much requires `unsafe-inline`, `unsafe-eval`, `data:`, maybe `blob:`, and loads images, sounds, fonts, and other types of data from many different domains. It's best to just give up a CSP.