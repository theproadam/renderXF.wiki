## What is renderXF?

renderXF was designed with the ultimate goal of delivering high performance software rendering, all while being written in in a managed and interpreted language. 

renderXF utilizes parallelization, unsafe code, stackalloc, memory pointers, Platform Invoke and nearly every other trick possible to ensure maximum performance. Because of this, the garbage collector is completely bypassed in many situations, and memory leaks can arise quickly, if components aren't disposed of correctly.

renderXF was originally going to be renderX2. However, since the majority of the code was rewritten to a usable point, it was designated as the '**F**inal' version of renderX, to which every new update would be just stacked on top.<br/>
So unless explicitly stated, just assume that:
**renderX** (v1) = **renderX2** (v2) = **renderXN** (New) = **renderXF** (Final)