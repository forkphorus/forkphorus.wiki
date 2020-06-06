**WIP - RELEVANT INTERFACE NOT WRITTEN YET**

# WebGL Renderer

Enables a new renderer that fixes many performance issues when there are many sprites or clones to render.

Known to break:

 - "touching color" and "color touching color" blocks
 - some pen projects

# Cloud Variables

Enables support for Cloud Variables. Cloud variables will be synced to other users loading the same project and also have this feature enabled.

Note that all "Rooms" created by this are short lived and removed shortly after all users disconnect (less than a minute).

Additionally, the server powering this will likely be restarted many times as this feature is worked on. Your browser might not reconnect properly.