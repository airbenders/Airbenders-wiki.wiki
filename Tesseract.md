TESSERACT INSTALLATION GUIDE
-------------------------------------------------------------------------------

Download zlib source code.
http://www.zlib.net/

Then, compile the source code to obtain the library.

NOTE: The procedure for compiling with CMake is the same for all libraries.
Only `cmake` command will be provided after this stage.

    $ cd zlib/
    $ mkdir -p build && cd build/
    $ cmake ..

Linux:

    $ make

Windows:

    $ cmake --build . --config Release

We should obtain the libraries now.
Take care of the relative paths for the following steps.

-------------------------------------------------------------------------------

Download the source code of libpng.
http://www.libpng.org/pub/png/libpng.html

    $ cmake -D ZLIB_INCLUDE_DIR=../../zlib/ \
            -D ZLIB_LIBRARY=../../zlib/build/zlibstatic ..

You may need to rename `zconf.h.in` to `zconf.h`.
For confirmation, check that the executables are created and run without error.

-------------------------------------------------------------------------------

Download source code of Leptonica 1.74.4.
https://github.com/DanBloomberg/leptonica/releases?after=1.75.0

    $ cmake -D ZLIB_INCLUDE_DIR=../../zlib/ \
            -D ZLIB_LIBRARY=../../../zlib/build/zlibstatic \
            -D PNG_PNG_INCLUDE_DIR=../../libpng/ \
            -D PNG_LIBRARY=../../../libpng/build/libpng_static ..

You may need to add the following lines to CMakeLists.txt.

    include_directories(${ZLIB_INCLUDE_DIR})
    include_directories(${PNG_PNG_INCLUDE_DIR})
    include_directories(${PNG_PNG_INCLUDE_DIR}/build)

Note that library directories have one more parent directive.
This became necessary because install directory is `build/src/`.
Alternatively, give absolute paths. (with .lib extension)

-------------------------------------------------------------------------------

Download source code of Tesseract 4.0.0.
https://github.com/tesseract-ocr/tesseract/releases?after=5.0.0-alpha

    $ cmake -D BUILD_TRAINING_TOOLS=OFF \
            -D Leptonica_DIR=/path/to/leptonica/build ..

You may need to add the following lines to CMakeLists.txt.

    include_directories(${Leptonica_DIR}/../src)
    include_directories(${Leptonica_DIR}/src)

And rename `config_auto.h` in `${Leptonica_DIR}/src` to `config_auto_lep.h`.

-------------------------------------------------------------------------------

OpenCV build entries for Tesseract:

- Lept_LIBRARY: leptonica.lib
- Tesseract_INCLUDE_DIR: tesseract/src
- Tesseract_LIBRARY: tesseract.lib

You may need to add the following entry:

- ENABLE_CXX11: ON

Verify
Tesseract:   YES
