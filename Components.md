# Components

Several key components act as the hub for using the **AR Face Capture** package in the editor. They are responsible for processing the stream data from the stream source(s) to be used by the connected controllers responsible for driving face movement on a character rig.

There is also a `AR Face Capture Window` that is used to control the device connection, and record & playback captured streams to a character. You are also able to “bake” a stream to a character by creating an animation clip that can be used in the animator or timeline.

## Stream Sources

Both the `Network Stream` and `Playback Stream` components are stream sources and responsible for feeding stream data to a `Stream Reader`.

**Important notes:**
* You can switch between recording and playback without needing to stop any of the internal stream updating
* Streams can only be recorded in play mode and are not available for immediate playback. The recorded streams are processed and saved to the playback buffer when exiting play mode.

### Network Stream
A network-based stream source. Sets up a listen server on the given port to which `Client`s connect.

### Playback Stream
Reads tracking data from a `Playback Data` asset and updates a `Stream Reader`.

## Stream Reader

This is the core component responsible for processing the stream data from the stream source(s) to be used by connected controllers, such as the `Blend Shape Controller` and the `Character Rig Controller`.

## Components for Driving Character Animation
### Blend Shapes Controller
Updates blend shape values from the stream reader to the skinned mesh renders referenced in this script.

### Character Rig Controller
Applies pose values from the Stream Reader to transforms controlling the head, neck, and eyes.

## Scriptable Objects
### Stream Settings
Holds the data needed to process facial data to and from a byte stream. This data needs to match on the server and client side.

### Playback Data
Asset for storing recorded sessions.

## Components for Client Connection
### Client

### ClientGUI


*** 
Why are these separate components? The core reason is to make all this more modular and separate out the functions more. Some of the idea was possibly needing wanting to switch network streams easier for implementing multiple devices. In having both the Network Stream and Playback Stream be providers of the stream data conceptually makes it a little cleaner to know what is going on. You are also able to switch between recording and playback without needing to stop any of the internal stream updating. I also was working on driving multiple characters from the same stream provider. This was to better test a control capture across several characters or versions of the same character all together. Also, the idea is that you could extend just the stream source or stream reader without having to reinvent/extend one master class