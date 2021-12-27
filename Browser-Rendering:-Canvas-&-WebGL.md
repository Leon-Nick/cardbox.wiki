### Summary

The project's user-facing side is pretty much a 2D sandbox, where the user's mouse and keyboard input moves and rotates graphical elements. The only sensible way to accomplish this is to use a graphical rendering engine. Luckily modern browsers come with two -- Canvas, and WebGL. Both of these renderers can be used to draw and animate graphical elements inside of an HTML `<canvas>` tag. The basic difference between them is that Canvas is 2D-only, and much faster to learn and easier to use; while WebGL is 2D *or* 3D, and uses hardware acceleration, making it potentially much, much faster. Thankfully, for this project it doesn't matter -- instead of dealing with either of these directly, it uses the [PixiJS](pixijs) library.

### Links

- Canvas: <https://www.youtube.com/watch?v=3GqUM4mEYKA>
- WebGL: <https://www.youtube.com/watch?v=f-9LEoYYvE4>