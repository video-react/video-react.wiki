## States

React thinks of UIs as simple state machines. By thinking of a UI as being in various states and rendering those states, it's easy to keep the component's UI consistent.

In React, we simply update the component's state, and then render a new UI based on this new state. React takes care of updating the DOM for us in the most efficient way.

The `Video-React` player component has some states base one the HTML5 video.

- **duration**  
    The duration is the length of the current audio/video, in seconds.
- **currentTime**  
    The currentTime is the current position (in seconds) of the audio/video playback.
- **seekingTime**  
    The seekingTime is the seeking position (in seconds) of the audio/video playback.
- **buffered**  
    The buffered is a TimeRanges object which represents the user's buffered ranges of the audio/video. A buffered range is a time-range of buffered audio/video. The user gets several buffered ranges if he/she skips in the audio/video.
- **waiting**  
    A Boolean value which indicates whether the video needs to buffer the next frame before it can start playing.
- **seeking**  
    A Boolean value which indicates whether the user starts moving/skipping to a new position in the audio/video.
- **paused**  
    A Boolean value which indicates whether the audio/video is paused.
- **ended**  
    A Boolean value which indicates whether the playback of the audio/video has ended.
- **playbackRate**  
    A Float value which indicates the current playback speed of the audio/video.
- **muted**  
    A Boolean value which indicates the setting of the audio contained in the video. If it's true, the audio will be initially silenced.
- **volume**  
    A Float value which indicates the current volume of the audio/video.
- **isFullscreen**  
    A Boolean value which indicates if the player is in full-screen mode. If it's true, the player is in full-screen.
- **videoWidth**  
    The width of the video's display area, in CSS pixels.
- **videoHeight**  
    The height of the video's display area, in CSS pixels.
- **hasStarted**  
    A Boolean value which indicates whether the audio/video has started to play

