# Cloud Variables (Beta)

https://forkphorus.github.io/?cloud=ws

Enables support for Cloud Variables. Cloud variables will be synced to other forkphorus users that are playing the same project and also have this feature enabled.

Note that all "Rooms" created by this are short lived and all variables are removed once they have been empty for a while (~10 minutes).

The server has the following restrictions:

 - you **can** have multiple connections from the same computer
 - variable changes are sent to the server up to 15 times per second
 - variables can be set to numbers that are very long, much longer than what Scratch 3 currently allows
 - usernames have some strict filters to avoid potential incompatibilities and keep users safe

Test projects:

 - https://forkphorus.github.io/?cloud=ws#12785898

This feature does nothing if the project does not use cloud variables.

<!--
## Local Storage mode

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

Only benefits a few projects that are a) relatively simple and b) are bottlenecked by rendering.

# Legacy Mode

https://forkphorus.github.io/?phost=legacy

This forces the Scratch 2 versions of projects to be loaded instead of the Scratch 3 version. This is only useful for a handful of projects that were broken by the Scratch 2 to Scratch 3 transition and were resaved as a Scratch 3 project. **Projects created in Scratch 3 cannot be played with this enabled.**
