# The C# API for LibPd

## Building

### General

1. Build the C shared library.
1. Copy the build result into the folder of the C# project.

### Windows

You will need [MinGW](http://www.mingw.org/) installed on your machine

1. Run `mingw_build.bat`. This will build `libpdcsharp.dll` inside the libs folder.
1. Copy `libs/libpdcsharp.dll` into the folder `csharp`.

### Other

1. Run `make csharplib`. This will build `libpdcsharp.so` (on Linux) or `libpdcsharp.dylib` (on Mac OS X).
1. Copy the result from the folder `libs` into the folder `csharp`.
1. Open the solution `libpd_csharp.sln` in MonoDevelop and make the following changes to the LibPdBinding project:
    1. Remove `libpdcsharp.dll` and `libpdGC2.dll`.
    1. Include your copied file into the project (`libpdcsharp.so` or `libpdcsharp.dylib`)
    1. Open the properties of the copied library and set `Copy to Output Directory` to `Copy if newer` or `Copy always`

### .NET & MONO

See the [csharp readme](https://github.com/libpd/libpd/blob/master/csharp/readme.txt) for info.

## Structure

The API has been abstracted into the static class `LibPdBinding.LibPd`.

### Changes from the C API

* You do not need to call `LibPd.ReInit()` on startup, as this is done automatically.
* Sending messages is abstracted into `LibPd.SendMessage()`.