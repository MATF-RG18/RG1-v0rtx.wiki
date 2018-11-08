# Welcome to the RG1-v0rtx wiki!

This is a "endless runner" game where you evade stuff while rolling in a tunnel.

## Stuff that I have added:
- Added basic functionality(draw a coordinate system, grid on each axis pair).
- Added Makefile that can use headers from a separate file called 'include' and source code from a separate file 'src'.
- Basic skeleton for gl and glut, registered callback functions for keyboard, display and reshape.
- error handling function for setting sizes, most likely will add an function that will handle gl errors
***

**TODO:**
1. Fix that hack on Makefile
2. Implement Player(ball), Map(multiple maps if you have the time, multiple maps that are not straight), Collision detection with cubes.
3. Implement lightning and shading.
4. Music
5. Figure out a way so you can place callback functions outside of main.c and to their own respective files

![First Screenshot](https://i.imgur.com/yGbikL4.png)