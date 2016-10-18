# The C# API for LibPd

## Installation and Compilation

Pre-compiled packages are available from [NuGet](https://www.nuget.org/packages/LibPDBinding). The package includes instructions for usage of packages and native dll.

The README contains a [section on compilation](https://github.com/libpd/libpd/blob/master/README.md#c).

## Example

The code includes an [example of integrating LibPD with NAudio](https://github.com/libpd/libpd/tree/master/samples/csharp/naudio). This example uses LibPD as a custom `NAudio.Wave.IWaveProvider`.

## The API

The [low level C API](libpd) has been abstracted into the static class `LibPdBinding.LibPd`. All methods are static methods on that class, properties are static properties.

### Opening and Closing Patches

- `public static void ReInit()`: Reinitializes LibPD. It is called automatically on startup and is usually not needed.
- `public static void AddToSearchPath(string sym)`: Adds `sym` to the Pd search path.
- `public static void ClearSearchPath()`: Clears the Pd search path. Is usually not needed.
- `public static int OpenPatch(string filepath)`: Opens a patch and returns `$0` for that patch. May throw exceptions, if the file does not exist or no handle is returned from LibPD.
- `public static bool ClosePatch(int p)`: Closes the patch with `$0 == p`.

### Audio Processing
- `public static int BlockSize`: Gets the blocksize of Pd (default: 64).
- `public static int OpenAudio(int inputChannels, int outputChannels, int sampleRate)`: Initializes audio rendering for the specified number of input and output channels and the sample rate. The method returns 0 iff audio initialization succeeds.
- `public static void ComputeAudio(bool state)`: Turns Pd audio computation on and off.
- `public static int Process(int ticks, short[] inBuffer, short[] outBuffer)`, `public static int Process(int ticks, float[] inBuffer, float[] outBuffer)`, `public static int Process(int ticks, double[] inBuffer, double[] outBuffer)`: Read one buffer of input samples from `inBuffer`, process them with Pd, and write one buffer of output samples to `outBuffer`. In order to reduce the overhead of functions calls, libpd offers the option of processing more than one Pd tick per audio rendering call. For minimal latency, choose one tick. If you run into performance issues, try a larger number. The size of each buffer must be the product of the number of channels, the number of ticks, and the number of samples per tick. (The number of samples per tick is the value returned by `Blocksize`, i.e., 64.) Samples will be interleaved in the buffer, i.e., if there are two input channels, then `inBuffer[0]` is the first sample for the left channel, `inBuffer[1]` is the first sample for the right channel, `inBuffer[2]` is the second sample for the left channel, etc. The return value is 0 if and only if the call succeeded.
- `public static int ProcessRaw(float[] inBuffer, float[] outBuffer)`: Process one Pd tick and copy the contents of the buffers directly to/from Pd, without striping. 

### Sending Messages to Pd
- `public static int SendMessage(string receiver, string message, params object[] args)`: Sends `message` to `receiver` in Pd. 
- `public static int SendList(string receiver, params object[] args)`: Sends a list message to a `receiver` in Pd. 
- `public static int SendBang(string recv)`, `public static int SendFloat(string recv, float x)`, `public static int SendSymbol(string recv, string sym)`: Send bang, float and symbol messages to `recv`.

### Receiving Messages from Pd

Before receiviong messages, you must subscribe to the correspondents receiver. Pd will then emit events, that include the receiver as first parameter.
- `public static bool Subscribe(string sym)`: Subscribes to messages on receiver `sym`. This method returns true, if subscription was successful.
- `public static bool Unsubscribe(string sym)`: Unsubscribes from messages on receiver `sym`. This method returns true, if unsubscription was successful. 
- `public static event LibPDPrint Print`: Delegate for Pd print messages, defined by `public delegate void LibPDPrint(string text)`
- `public static event LibPDBang Bang`: Delegate for Pd bang messages, defined by `public delegate void LibPDBang(string recv)`, where `recv` is the subscribed receiver name.
- `public static event LibPDFloat Float`: Delegate for Pd float messages, defined by `public delegate void LibPDFloat(string recv, float x)`, where `recv` is the subscribed receiver name, and `x` is the float value.
- `public static event LibPDSymbol Symbol`: Delegate for Pd symbol messages, defined by `public delegate void LibPDSymbol(string recv, string sym)`, where `recv` is the subscribed receiver name, and `sym` is the symbol value.
- `public static event LibPDList List`: Delegate for Pd bang messages, defined by `public delegate void LibPDList(string recv, object[] args)`, where `recv` is the subscribed receiver name, and `args` is the list value as an array of floats and strings.
- `public static event LibPDMessage Message`: Delegate for Pd bang messages, defined by `public delegate void LibPDMessage(string recv, string msg, object[] args)`, where `recv` is the subscribed receiver name, `msg` is the name of the message and `args` the list value as an array of floats and strings.

### Accessing Arrays in Pd

- `public static int ArraySize(string name)`: Gets the size of the array `name`.
- `public static int ReadArray(float[] destination, string source, int srcOffset, int n)`: Reads values from Pd array `source` into `destination`. `srcOffset` is the offset of values in the Pd array, `n` the number of values to read. Returns 0 on success. Will return a negative error code if the array in Pd does not exist or if the range given by `n` and `srcOffset` exceeds the range of the array.
- `public static int WriteArray(string destination, int destOffset, float[] source, int n)`: Writes values from `source` into Pd array `destination`. `destOffset` is the offset of values in the Pd array, `n` the number of values to read. Returns 0 on success. Will return a negative error code if the array in Pd does not exist or if the range given by `n` and `destOffset` exceeds the range of the array.

### MIDI

TODO: Describe the thin wrapper.