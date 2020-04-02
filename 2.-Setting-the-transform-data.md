To display an image. renderXF needs to know what kind of projection it should use.
renderXF supports only orthographic or perspective projection.

renderXF can take custom vertical and horizontal FOV/Size, or it can take a global FOV/Size. For a global FOV/Size renderXF will automatically scale the hFOV/hSize through the render aspect ratio.
```c#
//Global FOV/Size
GL.SetMatrixData(FOV, Size);

//Individual FOV/Size
GL.SetMatrixData(hFOV, vFOV, hSize, vSize);
```
