# Marine Drive Scenario (OpenGL GLUT)

A C++ computer-graphics project that draws an animated coastal/river-side scene using OpenGL and GLUT.

## Scene elements

The source code includes drawing and animation logic for:
- Sky, clouds, sun, moon, and stars
- Green landscape, hills, and buildings
- Moving boats and road vehicles
- Animated scene elements controlled through OpenGL transformations

## Technologies

- C++
- OpenGL
- GLUT / FreeGLUT
- Windows multimedia headers (`windows.h` and `mmsystem.h`)

## Project file

The main source file is `main.cpp`.

## Build requirements

Build on Windows with a C++ compiler and OpenGL/GLUT development libraries installed. Configure the project so the compiler can find the OpenGL and GLUT headers and libraries. The source includes Windows-specific headers, so it is intended for a Windows build environment.

## Run

1. Install a C++ toolchain and the required OpenGL and GLUT/FreeGLUT development packages.
2. Open the source in an IDE such as Code::Blocks or configure an equivalent compiler project.
3. Link the required OpenGL and GLUT libraries (and the Windows multimedia library if required by your configured build).
4. Build and run the application.

## Notes

This repository entry contains the uploaded `main.cpp` source file. The original Code::Blocks project configuration and prebuilt executable are not included in this folder.
