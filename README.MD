# GLU for GL4ES
The original repo didn't have a README so you get this.

This is just a bunch of helper functions that make your life easier when using OpenGL.

# Building

I only went through the time and effort to build for emscripten so unless you are doing emscripten you are on your own. Also it only works on linux.

### Emscripten
```
# First, clone https://github.com/bImPatman/GLU.git
git clone https://github.com/bImPatman/GLU.git

# then go into the directory
cd GLU

# then configure your build environment
emconfigure ./configure --enable-static --disable-shared

# then compile
emmake make
```
Tada!
Your libGLU.la will be at the root of the repo