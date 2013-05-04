# Python API for libpd

This document discusses Python wrapper in the libpd repository, located in the `python` directory.

## Overview

The Python wrapper API is designed to be similar to the [C API](/libpd/libpd/wiki/libpd).

## Building

The Python wrapper is built using the makefile in the `python` dir in the libpd distribution. Before running the makefile, make sure you have the required dependencies.

### Dependencies

You'll need to following dependencies:

* swig: generates Python wrapper from the C code
* portaudio: audio api library
* pyaudio: python portaudio bindings

On Linux, you should be able to install these using your distribution's package manager (apt-get, yum, etc).

On Mac OSX, it is recommended to use the [Homebrew](http://mxcl.github.io/homebrew/) or [MacPorts](https://www.macports.org/) package managers. To install the dependencies using Homebrew, you use:
<pre>
brew install swig portaudio
</pre>

You can install pyaudio using python's `easy_install` package manager script for python packages (.egg's):
<pre>
sudo easy_install pyaudio
</pre>

### Make & Install

Make sure to build libpd (if you haven't already):
<pre>
make
</pre>

Then change to the python directory, build the python wrapper, and install it:
<pre>
cd python
make
sudio make install
sudo easy_install pyaudio
</pre>

You should now be able to run the examples in the `python` dir:
<pre>
python test.py
python echo.py
</pre>

## Detailed API Documentation

Anyone care to elaborate or link here?

## Example Code

See the [Python examples](https://github.com/libpd/libpd/tree/master/python) included with libpd for a detailed usage examples.