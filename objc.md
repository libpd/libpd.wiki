# Objective-C bindings for libpd

This document only discusses Objective-C code in the libpd repository.
Further documentation of Xcode and iOS-specific issues can be found in
the [wiki](/libpd/pd-for-ios/wiki) of the pd-for-ios repository.

## Overview

The class PdBase wraps the C API of libpd, converting data types between C and Objective-C and providing basic thread synchronization.  In addition to PdBase, there is PdAudioController, which connects libpd to CoreAudio on iOS devices, and PdDispatcher, which handles messages from Pd to the client code.

Most of the methods in PdBase are straightforward wrappers of functions in the underlying C library; you can find more information in the documentation of the [C API](/libpd/libpd/wiki/libpd).  

## Initializing PdBase

The initialize method of PdBase will be called implicitly the first time you invoke a method in PdBase.  There is no need to explicitly initialize libpd when working with PdBase.

* `+ (void)clearSearchPath`
Clears the search path of Pd.

* `+ (void)addToSearchPath:(NSString *)path`
Adds an entry to the search path of Pd.

## Managing patches

* `+ (void *)openFile:(NSString *)baseName path:(NSString *)pathName`
Reads a patch from a file with the given name in the given folder.  The
return value is an opaque pointer that serves as a handle to the newly
opened patch.

* `+ (void)closeFile:(void *)x`
Closes the patch given by the handle x (as returned by openFile).

* `+ (int)dollarZeroForFile:(void *)x`
Returns the $0 tag of the patch given by the handle x.

## Sending messages to Pd

All send methods return a status value that is zero if and only if the call succeeded.

* `+ (int)sendBangToReceiver:(NSString *)receiverName`
Sends a bang to the given receive symbol in Pd.

* `+ (int)sendFloat:(float)value toReceiver:(NSString *)receiverName`
Sends a float to the given receive symbol in Pd.

* `+ (int)sendSymbol:(NSString *)symbol toReceiver:(NSString *)receiverName`
Sends a symbol (string) to the given receive symbol in Pd.

* `+ (int)sendList:(NSArray *)list toReceiver:(NSString *)receiverName`
Sends a list to the given receive symbol in Pd.  Entries of the list must be integers, floats, or strings.

* `+ (int)sendMessage:(NSString *)message withArguments:(NSArray *)list toReceiver:(NSString *)receiverName`
Sends a typed message to the given receive symbol in Pd.  Entries of the list must be integers, floats, or strings.

## Receiving messages from Pd

In order to receive messages from Pd, you need to register a receiver
object with PdBase and subscribe to messages for symbols in Pd that
you're interested in.  PdBase dispatches message callbacks on the main
thread.  The receiver object must implement the PdReceiverDelegate protocol.

        @protocol PdReceiverDelegate
        @optional
        - (void)receivePrint:(NSString *)message;
        - (void)receiveBangFromSource:(NSString *)source;
        - (void)receiveFloat:(float)received fromSource:(NSString *)source;
        - (void)receiveSymbol:(NSString *)symbol fromSource:(NSString *)source;
        - (void)receiveList:(NSArray *)list fromSource:(NSString *)source;
        - (void)receiveMessage:(NSString *)message withArguments:(NSArray *)arguments fromSource:(NSString *)source;
        @end

* `+ (size_t)setMessageBufferSize:(size_t)size`
Pd messages originate on the audio thread, but they are dispatched to
the main thread through a circular buffer.  The default size of this
buffer should be enough for most purposes, but if your app generates
lots of messages and you find that you lose messages due to insufficient
buffer capacity, you can request a larger buffer with this method.  Note
that this method must be called before a receiver object is registered
with PdBase.

* `+ (void)setDelegate:(NSObject<PdReceiverDelegate> *)newDelegate`
Registers an implementation of PdReceiverDelegate with PdBase.

* `+ (NSObject<PdReceiverDelegate> *)delegate`
Returns the current receiver.

* `+ (void *)subscribe:(NSString *)symbol`
Subscribes to messages sent to the given symbol.  The return value is an
opaque pointer that serves as a handle to the subscription.

* `+ (void)unsubscribe:(void *)subscription`
Cancels the subscription for the given handle.

* `+ (BOOL)exists:(NSString *)symbol`
Returns true if the given string corresponds to a symbol in Pd.

### Receiving messages with PdDispatcher

PdDispatcher is a utility class that implements the PdReceiverDelegate
protocol.  It simplifies the handling of messages from Pd by
automatically taking care of subscriptions.

        @interface PdDispatcher : NSObject<PdReceiverDelegate>
        - (int)addListener:(NSObject<PdListener> *)listener forSource:(NSString *)source;
        - (int)removeListener:(NSObject<PdListener> *)listener forSource:(NSString *)source;
        @end

In order to use PdDispatcher in your projects, just register an instance
of PdDispatcher with PdBase, then register or unregister listeners for
symbols with the dispatcher, using the addListener and removeListener
methods.  The dispatcher will automatically take care of subscriptions
for you.  Listeners must implement the PdListener protocol.

	@protocol PdListener
	@optional
	- (void)receiveBangFromSource:(NSString *)source;
	- (void)receiveFloat:(float)received fromSource:(NSString *)source;
	- (void)receiveSymbol:(NSString *)symbol fromSource:(NSString *)source;
	- (void)receiveList:(NSArray *)list fromSource:(NSString *)source;
	- (void)receiveMessage:(NSString *)message withArguments:(NSArray *)arguments fromSource:(NSString *)source;
	@end

## Accessing arrays in Pd

* `+ (int)arraySizeForArrayNamed:(NSString *)arrayName`
Returns the size of an array in Pd.

* `+ (int)copyArrayNamed:(NSString *)arrayName withOffset:(int)offset toArray:(float *)destinationArray count:(int)n`
Reads n float values from the given array, starting at the index given
by offset.  Returns zero on success.

* `+ (int)copyArray:(float *)sourceArray toArrayNamed:(NSString *)arrayName withOffset:(int)offset count:(int)n`
Writes n float values to the given array, starting at the index given by offset. Returns 0 on success.

## Sending MIDI messages to Pd

The methods for sending MIDI messages to Pd are quite similar to the methods for sending other messages to Pd.  The Objective-C bindings currently don't offer any support for receiving MIDI messages from Pd, but that may change if there's sufficient demand.

* `+ (int)sendNoteOn:(int)channel pitch:(int)pitch velocity:(int)velocity`
* `+ (int)sendControlChange:(int)channel controller:(int)controller value:(int)value`
* `+ (int)sendProgramChange:(int)channel value:(int)value`
* `+ (int)sendPitchBend:(int)channel value:(int)value`
* `+ (int)sendAftertouch:(int)channel value:(int)value`
* `+ (int)sendPolyAftertouch:(int)channel pitch:(int)pitch value:(int)value`
* `+ (int)sendMidiByte:(int)port byte:(int)byte`
* `+ (int)sendSysex:(int)port byte:(int)byte`
* `+ (int)sendSysRealTime:(int)port byte:(int)byte`

## CoreAudio integration

PdBase contains a number of methods for interaction processing audio with libpd, but most apps will not need to call them.  Instead, they will use a utility class called PdAudioController that configures the audio session and creates an audio unit that processes audio with Pd.  Its interface is quite simple, just two methods and a few properties.

Return values of type PdAudioStatus indicate success (PdAudioOK), failure (PdAudioError), or conditional success (PdAudioPropertyChanged), meaning that audio components were configured but some parameters had to be adjusted.  You can query the properties in order to determine whether the adjusted parameters are acceptable.

* `- (PdAudioStatus)configurePlaybackWithSampleRate:(int)sampleRate * * numberChannels:(int)numChannels inputEnabled:(BOOL)inputEnabled mixingEnabled:(BOOL)mixingEnabled`
Configures an audio session of category Playback or PlayAndRecord, depending on whether you request input channels, as well as an audio unit the runs Pd in its rendering callback.  If you request input channels, then the number of input channels will be the same as the number of output channels.

* `- (PdAudioStatus)configureAmbientWithSampleRate:(int)sampleRate numberChannels:(int)numChannels mixingEnabled:(BOOL)mixingEnabled`
Configures an audio session of category Ambient or SoloAmbient, depending on whether mixing is enabled, as well as an audio unit the runs Pd in its rendering callback.

* `- (PdAudioStatus)configureTicksPerBuffer:(int)ticksPerBuffer`
Request a buffer size in terms of the desired number of Pd ticks of 64 frames per audio buffer.  Most apps will not need to call this method because CoreAudio provides reasonable default buffer sizes.

* `@property (nonatomic, getter=isActive) BOOL active`
The getter returns a flag indicating whether the audio unit is currently active.  The setter enables or disables the audio thread.

The remaining properties should be self-explanatory.

* `@property (nonatomic, readonly) int sampleRate`
* `@property (nonatomic, readonly) int numberChannels`
* `@property (nonatomic, readonly) BOOL inputEnabled`
* `@property (nonatomic, readonly) BOOL mixingEnabled`
* `@property (nonatomic, readonly) int ticksPerBuffer`

