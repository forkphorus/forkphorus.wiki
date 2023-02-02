# Cloud Variables

**Cloud variables are now enabled by default,** so the option was removed. They will be synced to other forkphorus users that are playing the same project.

If you wish to disable cloud variable support, use: https://forkphorus.github.io/?cloud=off

<!--
## Local Storage mode

This stores cloud variables in your browser's storage so that you can come back later (even restart your browser) and keep your cloud variables.

Test projects:

 - https://forkphorus.github.io/?cloud=localStorage#402080736
-->

# WebGL Renderer

https://forkphorus.github.io/?webgl

Enables a new renderer that uses your GPU to greatly accelerate rendering and enable graphic effects such as pixel, mosaic, fisheye, whirl, and color that were not possible or worked poorly with the old renderer.

Current limitations:

 - Projects that use 1 pixel pen dots may not work properly
 - Some collision blocks may not work properly in some projects
 - The "Image smoothing" option does not work

# Legacy Mode

https://forkphorus.github.io/?phost=legacy

This forces the Scratch 2 versions of projects to be loaded instead of the Scratch 3 version. This is only useful for a handful of projects that were broken by the Scratch 2 to Scratch 3 transition and were resaved as a Scratch 3 project. **Projects created in Scratch 3 cannot be played with this enabled.**
