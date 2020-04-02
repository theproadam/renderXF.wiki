To display an image, we must first clear the drawing buffer. As the both the drawing and depth buffers are allocated with Marshal.AllocHGlobal(), it is very important to clear them, as they are not automatically zeroed out.

```c#
//Clears the drawing buffer with black. ~0.2ms
GL.Clear();

//Clears the drawing buffer with a color. ~0.5ms
GL.Clear(R, G, B);

//Clears the depth buffer. ~0.2ms
GL.ClearDepth();
```
It is suggested to use the Clear(); method as it is much faster than the Clear(R, G, B); method.

## Blitting the drawing buffer
Now to display the drawing buffer on the screen
```c#
GL.Blit();
```