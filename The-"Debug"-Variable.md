#Overview
The "Debug" variable allows you to quickly visualize what a variable is across the screen. You simply assign your variable inside the global vec3 "Debug", enable debugging mode, and then set the "Debug Shader View" setting to whatever fragment shader you're working inside of.

#How it works
You assign your variable to **Debug** in the **working shader**. At the end of the working shader, ["/lib/Debug.glsl"](https://github.com/BruceKnowsHow/Ebin-Shaders/blob/master/shaders/lib/Debug.glsl) is called. In order to get Debug through the shading pipeline and onto the screen without being edited, special operations must be performed in all fragment shaders following the working shader. The shaders (also referred to as stages) following the working shader can be broken up into 2 categories:

1. Primary Passthrough Stages: Drawbuffer arrangement requires that the Debug variable be read and re-written to the current shader-stage's primary fragment buffer (gl_FragData[0])

2. Nonprimary Passthrough Stages: Drawbuffer output does not conflict with previous stage's primary fragment buffer (the drawbuffer of the previous primary stage)