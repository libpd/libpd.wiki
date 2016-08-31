# C++ Wrapper for libpd

This document discusses C++ code in the libpd repository.

## Overview

The C++ wrapper API is designed to be similar to the Java API. All classes use the "pd" namespace.

The class PdBase wraps the C API of libpd, converting data types between C and C++, and adding a << C++ style stream interface for message sending.

In addition to PdBase, there are a number of helper classes, the main of which are:

* **Patch**: patch instance pointer wrapper, easy access to per instance $0
* **List**: a multiple data type message with type checking and access

Most of the methods in PdBase are straightforward wrappers of functions in the underlying C library; you can find more information in the documentation of the [C API](/libpd/libpd/wiki/libpd).

Receive messages through a subclass of the PdReceiver abstract class and then implement the callback functions for receiving message types aka `receiveBang`, `receiveFloat`, `receiveList`, etc. Create an instance of this class and then set it as the libpd receiver via `PdBase::setReceiver()`. The same is true for receiving MIDI data via the PdMidiReceiver abstract class and `PdBase::setMidiReceiver` function.

Thread synchronization is available through either the queued messaging layer (ring buffer) and calling `PdBase::receiveMessages()` & `Pdbase::receiveMidi()` or via C++11 std::mutex (see below).

## Building

libpd is "plain C" and the C++ wrapper only uses the C++ Standard Template Library, so any C++ compiler should be able to build it. As with the C library, you will need to set a number of defines in your C flags, see the C api [Build Settings](https://github.com/libpd/libpd/wiki/libpd) section.

Build libpd + the cpp wrapper using the Makefile:

    make cpplib UTIL=true EXTRA=true

### std::mutex

Locking libpd function calls in PdBase using C++11 std::mutex is available as a conditional compilation option using the `LIBPD_USE_STD_MUTEX` define.

## Detailed API Documentation

Currently, detailed documentation for the C++ implementation can be found in the source header files, starting mainly with [PdBase.hpp](https://github.com/libpd/libpd/blob/master/cpp/PdBase.hpp).

## Example Code

See the [pdtest sample source code](https://github.com/libpd/libpd/tree/master/samples/cpp/pdtest/src) for a detailed usage example. Also, see `pdtest_jack` and `pdtest_rtaudio` for usage example with various audio apis.

## Adding Externals

The built in pd externals found in `pure-data/extra` are setup by default when LIBPD_EXTRA. For adding additional externals and calling their C setup functions in C++, see [this section](https://github.com/danomatika/ofxPd#adding-pure-data-external-libraries-to-ofxpd) in the [ofxPd](https://github.com/danomatika/ofxPd) readme.