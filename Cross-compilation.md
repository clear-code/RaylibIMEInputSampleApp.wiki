# Cross-compilation with CMake and MinGW

The way to build and run Windows-exe from Ubuntu using external GLFW is as follows.

Refer to https://www.glfw.org/docs/3.3/compile.html#compile_mingw_cross

1. Prepare tools

Install `mingw-w64` and `wine`.

```sh
$ sudo apt install mingw-w64 wine
```

Clone freetype binaries: https://github.com/ubawurinna/freetype-windows-binaries

```sh
$ git clone https://github.com/ubawurinna/freetype-windows-binaries.git
```
2. Clone and add some fixes to the forked GLFW in which we are developing IME support: https://github.com/clear-code/glfw/tree/im-support

Clone the repository.

```sh
$ git clone --branch=im-support https://github.com/clear-code/glfw.git
$ cd glfw
```

3. Build the GLFW
    - Specify `CMAKE_TOOLCHAIN_FILE` as follows for cross-build

```sh
$ cmake -B build \
  -DCMAKE_TOOLCHAIN_FILE=CMake/x86_64-w64-mingw32.cmake \
  -DCMAKE_INSTALL_PREFIX=bin
$ make -C build -j$(nproc) install
```

4. Build the forked raylib in which we are developing IME support: https://github.com/clear-code/raylib/tree/better-ime-support
    - Specify the path of `x86_64-w64-mingw32.cmake` to `CMAKE_TOOLCHAIN_FILE`
        - We can use the file in GLFW repo (the same file as step-3)
        - Ex: `/test/glfw/CMake/x86_64-w64-mingw32.cmake`
    - Set `USE_EXTERNAL_GLFW` `ON`
    - Specify the path of GLFW built in step-1 to `CMAKE_PREFIX_PATH`
        - Ex: `-DCMAKE_PREFIX_PATH=/test/glfw/bin`

```sh
$ git clone --branch=better-ime-support https://github.com/clear-code/raylib.git
$ cd raylib
$ cmake -B build \
  -DCMAKE_TOOLCHAIN_FILE="{path of GLFW repo}/CMake/x86_64-w64-mingw32.cmake" \
  -DCMAKE_INSTALL_PREFIX=bin \
  -DUSE_EXTERNAL_GLFW=ON \
  -DCMAKE_PREFIX_PATH="{path of GLFW built in step-3}"
$ make -C build -j$(nproc) install
```

5. Build and run this app
    - Specify the path of `x86_64-w64-mingw32.cmake` to `CMAKE_TOOLCHAIN_FILE`
        - We can use the file in GLFW repo (the same file as step-3)
        - Ex: `/test/glfw/CMake/x86_64-w64-mingw32.cmake`
    - Specify the path of raylib built in step-4 to `RAYLIB`
        - Ex: `-DRAYLIB="/test/raylib/bin"`
    - Specify the path of freetype to `FREETYPE`
        - Ex: `-DFREETYPE="/test/freetype-windows-binaries"`
    - Set `USE_EXTERNAL_GLFW` `ON`
    - Specify the path of GLFW built in step-3 to `GLFW`
        - Ex: `-DGLFW="/test/glfw/bin"`
    - Use `wine` to run the exe

```sh
$ cmake -B build \
  -DCMAKE_TOOLCHAIN_FILE="{path of GLFW repo}/CMake/x86_64-w64-mingw32.cmake" \
  -DCMAKE_INSTALL_PREFIX=bin \
  -DRAYLIB="{path of raylib built in step-4}" \
  -DFREETYPE="{path of freetype windows binaries}" \
  -DUSE_EXTERNAL_GLFW=ON \
  -DGLFW="{path of GLFW built in step-3}"
$ make -C build -j$(nproc) install
$ cd bin
$ wine RaylibIMEInputSampleApp.exe
```
