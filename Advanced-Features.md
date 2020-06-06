**WIP - RELEVANT INTERFACE NOT WRITTEN YET**

# WebGL Renderer

Enables a new renderer that uses your GPU to greatly accelerate rendering and enable graphic effects such as pixel, mosaic, fisheye, color, that were not possible or worked poorly with the old renderer.

Known to break lots of things:

 - many pen projects
 - most of the "touching" blocks
 - SVG scaling
 - for some reason 1 column of pixels of a texture can wrap around to the other side
 - might work poorly on mobile devices
 - might not properly scale on "Retina" or "High DPI" screens
 - fullscreen might not work
 - combinations of ghost, color, brightness work poorly
 - lots of other various issues

# Cloud Variables

Enables support for Cloud Variables. Cloud variables will be synced to other users loading the same project and also have this feature enabled.

Note that all "Rooms" created by this are short lived and removed shortly after all users disconnect (less than a minute).

Additionally, the server powering this will likely be restarted many times as this feature is worked on. Your browser might not reconnect properly.