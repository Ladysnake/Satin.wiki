*Preamble: this document is not a guide for writing shaders. It only pretends to explain the basic principles behind minecraft's post process shaders.*

When the game is rendered each frame, it is not drawn directly onto your screen. Instead, it is more like it draws shapes onto a canvas, layer over layer, before copying the result onto your screen. Just like the canvas' content can be drawn onto the screen, it can be drawn onto another canvas. A shader lets you give instructions describing how the drawing will get copied from one canvas to another.

A post process shader takes the currently rendered frame, draws it to any number of intermediate buffers, then draws it back to the main framebuffer.