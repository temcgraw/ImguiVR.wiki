[See the demo video](https://www.youtube.com/watch?v=nlwfn4HJw5E) 

ImguiVR uses OpenVR, OpenGL and ImGui to implement 3D user interfaces for virtual reality applications. The current sample code demonstrates

1. A simple UI on a quad that is attached to the controller (but can be pinned in 3d space) and multiple tabs. The tabs are implemented by creating multiple ImGui contexts and rendering each to a separate texture.

2. A TiltBrush-like UI on a cube. The left controller rotates the cube, and the right controller is a pointer.

Features that are currently working:
Haptic feedback: vibration when mousing over UI items
InputText: summons a virtual keyboard (must be running SteamVR in the background)
Scrolling: right controller emulates mouse scroll wheel
Screenshots
