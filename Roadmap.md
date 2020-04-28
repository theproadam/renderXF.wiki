## v0.3.x
- Add functions written in C++ : Tested 2x performance without parallelization for `Clear()`
- Add `Sample(Vector3 direction)` to `GLCubemap` for cubemap reflections
- Safety checks for `Draw()`
- ~~Add `StretchDIBits()` functionality~~: Very slow: 16+ms
- Add some kind of scaling functionality
- Test direct function pointer calling. (C++ only)
- Finish Face Anti-Aliasing
- Fix weird XYZ to XY transforms. (Edge of viewport pixel skipping)

## v0.3.x
- Add interface for shaders to help with rotation into world space.
- Add deferred shading into demo.
- Add Ambient Occlusion demo.
- Add Screenspace reflection demo.
- Add FastVignette()

## v0.3.3
- Add thick line drawing.
- Add Anti-Aliasing to all line drawing modes.

## v0.3.2 [Done]
- Redo ScanLine() function's data storage method
