# C++ Wrapper for libpd

This document discusses C++ code in the libpd repository.

## Overview

The C++ wrapper API is designed to be similar to the Java API. All classes use the "pd" namespace.

The class PdBase wraps the C API of libpd, converting data types between C and C++, and adding a << C++ style stream interface for message sending. It does *not* currently provide thread synchronization.

In addition to PdBase, there are a number of helper classes, the main of which are:

* **Patch**: patch instance pointer wrapper, easy access to per instance $0
* **List**: a multiple data type message with type checking and access
* **Message**: a simple struct-like class for handling messages when manually polling

Most of the methods in PdBase are straightforward wrappers of functions in the underlying C library; you can find more information in the documentation of the [C API](/libpd/libpd/wiki/libpd).

## Building

libpd is "plain C" and the C++ wrapper only uses the C++ Standard Template Library, so any C++ compiler should be able to build it. As with the C library, you will need to set a number of defines in your C flags, see the C api [Build Settings](https://github.com/libpd/libpd/wiki/libpd) section.

### std::mutex

Locking libpd function calls in PdBase using C++11 std::mutex is available as a conditional compilation option using the `LIBPD_USE_STD_MUTEX` define.

## Detailed API Documentation

Currently, detailed documentation for the C++ implementation can be found in the source header files, starting mainly with [PdBase.hpp](https://github.com/libpd/libpd/blob/master/cpp/PdBase.hpp).

## Example Code

See the [cppTest sample source code](https://github.com/libpd/libpd/tree/master/samples/cppTest/src) for a detailed usage example.

## Adding Externals

For adding externals and calling their C setup functions in C++, see [this section](https://github.com/danomatika/ofxPd#adding-pure-data-external-libraries-to-ofxpd) in the [ofxPd](https://github.com/danomatika/ofxPd) readme.