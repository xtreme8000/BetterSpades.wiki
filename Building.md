# Linux

First, clone the repository and install the requirements:

 - Install `libdeflate` either with your package manager, or directly from the [source](https://github.com/ebiggers/libdeflate)
 - Download [lodepng.h](https://github.com/lvandeve/lodepng/blob/master/lodepng.h) and place it somewhere where it can be found by the compiler (e.g. `/usr/local/include/` or `src/`)
 - Do this for a few other libraries
 - Download [dr_wav.h](https://github.com/mackron/dr_libs/blob/master/dr_wav.h), rename it to `dr_wav.c` and place it in the `src/` folder

Then, Download the resource files from the link in the README and extract them into the `resources` folder.

To build:
 - `cd build`
 - `cmake ..`
 - `make`

To Run:
 - `cd build/bin`
 - `./client` 
