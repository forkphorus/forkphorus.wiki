# Cloud Variables (Beta)

https://forkphorus.github.io/?cloud=ws

Enables support for Cloud Variables. Cloud variables will be synced to other users that are playing the same project and also have this feature enabled.

Note that all "Rooms" created by this are short lived and all variables are removed very shortly (as low as 30 seconds) after being empty.

The server has the following restrictions:

 - you **can** have multiple connections from the same computer
 - variable changes can be sent to the server up to 15 times per second
 - variables can be set to numbers up to at least 1024 characters long (real limit might be higher but try not to overly rely on values >1024 character long)

Test projects:

 - https://forkphorus.github.io/?cloud=ws#12785898

<!--
## Local Storage mode

https://forkphorus.github.io/?cloud=ws

This stores cloud variables in your browser's storage so that you can come back later (even restart your browser) and keep your cloud variables.

Test projects:

 - https://forkphorus.github.io/?cloud=localStorage#402080736
-->

# WebGL Renderer (Alpha)

https://forkphorus.github.io/?webgl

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
