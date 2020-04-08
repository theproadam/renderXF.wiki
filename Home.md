## What is renderXF?

renderXF was designed with the ultimate goal of delivering high performance software rendering, all while being written in in a managed and interpreted language. 

renderXF utilizes parallelization, unsafe code, stackalloc, memory pointers, bitwise operations, platform invoke and nearly every other trick possible to ensure maximum performance. While this was implemented, it was important to keep the users experience easy. Although many aspects were inspired by OpenGL, it was very important to keeps things extremely simple and easy for the end user to use. Unfortunately in certain cases, this is not possible and the user must deal with memory pointers. Luckily, these memory pointers are extremely simple to use.

###### renderXF was originally going to be renderX2. However, since the majority of the code was rewritten to a usable point, it was designated as the '**F**inal' version of renderX. So unless explicitly stated, just assume that: **renderX** (v1) = **renderX2** (v2) = **renderXN** (New) = **renderXF** (Final)