# Documentation

## Abstract
This is a graphic application made with OpenGL in C++ where you will see a figure with color and animation that the user defines.

## Code design

### Tools
The tools used to make this application are GLEW and GLFW, in order to use OpenGL as the graphic API to draw the figures.  

#### GLEW
Is an open-source cross-platform C/C++ extension library. This library provides run-time mechanisms for determining which OpenGL extensions are supported on the target platform.<br/>  


[GLEW] (http://glew.sourceforge.net/)

#### GLFW 
Is an open-source multi-platform library for OpenGL, OpenGL ES, and Vulkan development on the desktop. It provides a simple API for creating windows, contexts, and surface, receiving input and events.<br/> 


[GLFW] (https://www.glfw.org/)

#### OpenGL
The version of OpenGL which this application was made in OpenGL 4.6.

### Figure class
The code has a class called Figure that is the father class of all the shapes you can create in this application. This class has all the important variables that define every figure, like size, moving rate, and color. The following classes inherit from Figure:<br/>  

1. Rectangle<br/>  
2. Polygon<br/>    
3. Triangle<br/>  

This is in order to have cleaner code and in the future will be easier to modify. 

### Animator class
The animator class has all the animation methods in it.  