# Windows
You will need [MinGW](http://www.mingw.org/) installed on your machine

Run `mingw_build.bat`. This will build `csharplib.dll` inside the libs folder.

Move or copy the file from `libs` to `csharp\bin\Debug`.

You can now open `libpd_win.sln` in SharpDevelop, Visual Studio (and probably Monodevelop) to build the C# wrapper.

# Other
Running `make csharplib` should be enough.