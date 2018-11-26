# Welcome to the RG1-v0rtx wiki!

This is a "endless runner" game where you evade stuff while rolling in a tunnel.

## Stuff that I have added:
- Added basic functionality(draw a coordinate system, grid on each axis pair).
- Added Makefile that can use headers from a separate file called 'include' and source code from a separate file 'src'.
- Basic skeleton for gl and glut, registered callback functions for keyboard, display and reshape.
- error handling function for setting sizes, most likely will add an function that will handle gl errors
- added first map and a ball that can move forward 
***

**TODO:**
1. Implement separate code for player and map(and add turning left and right).
2. Implement collision detection(aabb).
3. Implement lightning and shading.



![First Screenshot](https://i.imgur.com/yGbikL4.png)