# System Design of the Video-React player component

## Components

The `Video-React` player component is built on top of the React components architecture. The player component and all control components inherit from the React.Component class.

The component structure of the `Video-React` player looks something like this:

```
Player
    LoadingSpinner
    Video
        Source
        HLSSource
        DashSource
        SmoothSource
    PosterImage
    BigPlayButton
    TextTrackDisplay
    ErrorMessageDisplay
    ControlBar
        PlayToggle
        FullscreenToggle
        TimeControls
            CurrentTimeDisplay
            TimeDivider
            DurationDisplay
            RemainingTimeDisplay
        ProgressControl
            SeekBar
                LoadProgressBar
                PlayProgressBar
                MouseTimeDisplay
        VolumeControl
            VolumeBar
                VolumeMenuButton
                VolumeLevel
```

### Player
`Player` is the room component of the `Video-React` player. All the others components should be in this component.

The React jsx:  
```html
    <Player ...>
        ...
    </Player>
```

### LoadingSpinner
There would be a loading spinner to display before the video is loaded.

The React jsx:  
```html
    <LoadingSpinner />
```

### Video
`Video` is the React component for Html5 video, it renders the Html5 video element to embed a video. It also is the container for all video sources. If there are more then one source, it could be failed back.

#### Source
`Source` is used to specify the media resources. It's only for the resources which Html5 supports, like `mp4`, `ogg`, etc.

#### HLSSource
[HTTP Live Streaming](https://developer.apple.com/streaming/) (also known as HLS) is an HTTP-based media streaming communications protocol implemented by Apple Inc. `HLSSource` is the source for HLS.

#### DashSource
[Dynamic Adaptive Streaming over HTTP](https://en.wikipedia.org/wiki/Dynamic_Adaptive_Streaming_over_HTTP) (DASH), also known as MPEG-DASH, is an adaptive bitrate streaming technique that enables high quality streaming of media content over the Internet delivered from conventional HTTP web servers. `DashSource` is the source for Dash.

#### SmoothSource
[Smooth Streaming](https://www.microsoft.com/silverlight/smoothstreaming/) is an IIS Media Services extension that enables adaptive streaming of media to clients over HTTP. `SmoothSource` is the source for Smooth Streaming.

The React jsx:  
```html
    <Player ...>
        <Video>
            <Source type="video/mp4" src="movie.mp4" />
            <HLSSource src="movie.m3u8" />
            <DashSource src="movie.mpd" />
            <SmoothSource src="movie.ism/manifest" />
        </Video>
    </Player>
```

### PosterImage
The `PosterImage` specifies an image to be shown while the video is downloading, or until the user hits the play button. If this is not included, the first frame of the video will be used instead.

The React jsx:  
```html
    <Player ...>
        ...
        <PosterImage src="poster.png" />
    </Player>
```

### BigPlayButton
Initial play button. Shows before the video has played. The hiding of the big play button is done via CSS and player states.

The React jsx:  
```html
    <Player ...>
        ...
        <BigPlayButton position="middle|center" size="middle" />
    </Player>
```

### TextTrackDisplay
The `TextTrackDisplay` component lets you specify timed text tracks (or time-based data), for example to automatically handle subtitles. The tracks are formatted in WebVTT format (.vtt files) — Web Video Text Tracks.

The React jsx:  
```html
    <Player ...>
        ...
        <TextTrackDisplay 
            kind="subtitles" 
            src="sampleSubtitles_de.vtt" 
            srclang="de" 
        />
    </Player>
```

### ErrorMessageDisplay
The `ErrorMessageDisplay` component displays the error message if there is any error occured, like: `Failed to load video`, `Session time out`, etc.

The React jsx:  
```html
    <Player ...>
        ...
        <ErrorMessageDisplay>
            <ErrorMessage type="networkError">
                The media could not be loaded, either because the server or network failed or because the format is not supported.
            </ErrorMessage>
        </ErrorMessageDisplay>
    </Player>
```

### ControlBar
The Html5 video's control bar is hidden, the player offers a customizable control bar to allow the user to control video playback, including volume, seeking, and pause/resume playback.

The React jsx:  
```html
    <Player ...>
        ...
        <ControlBar>
            ...
        </ControlBar>
    </Player>
```


### PlayToggle
A button component to toggle between play and pause.

The React jsx:  
```html
    <Player ...>
        ...
        <ControlBar>
            <PlayToggle />
            ...
        </ControlBar>
    </Player>
```

### FullscreenToggle
A button component to toggle fullscreen video.

The React jsx:  
```html
    <Player ...>
        ...
        <ControlBar>
            <FullscreenToggle />
            ...
        </ControlBar>
    </Player>
```

### TimeControls
The `TimeControls` component has a set of time controls to display the video times.

#### CurrentTimeDisplay
A component to display the current time.

#### TimeDivider
The separator between the current time and duration. Can be hidden if it's not needed in the design.

#### DurationDisplay
A component to display the duration of the video.

#### RemainingTimeDisplay
A component to display the time left in the video.

The React jsx:  
```html
    <Player ...>
        ...
        <ControlBar>
            ...
            <TimeControls>
                <CurrentTimeDisplay />
                <TimeDivider />
                <DurationDisplay />
            </TimeControls>
            ...
        </ControlBar>
    </Player>
```

### ProgressControl
The Progress Control component contains the seek bar, load progress, and play progress.

#### SeekBar
Seek Bar and holder for the progress bars.

#### LoadProgressBar
A component to show load progress.

#### PlayProgressBar
A component to show play progress.

#### MouseTimeDisplay
A component to display the time where the mouse hover on the seekbar.

The React jsx:  
```html
    <Player ...>
        ...
        <ControlBar>
            ...
            <ProgressControl>
                <SeekBar>
                    <LoadProgressBar />
                    <PlayProgressBar />
                    <MouseTimeDisplay />
                </SeekBar>
            </ProgressControl>
            ...
        </ControlBar>
    </Player>
```

### VolumeControl
The component for controlling the volume level.

#### VolumeBar
The bar that contains the volume level and can be clicked on to adjust the level.

#### VolumeMenuButton
Button for volume popup.

#### VolumeLevel
A component to show volume level.

The React jsx:  
```html
    <Player ...>
        ...
        <ControlBar>
            ...
            <VolumeControl>
                <VolumeBar>
                    <VolumeMenuButton />
                    <VolumeLevel />
                </VolumeBar>
            </VolumeControl>
            ...
        </ControlBar>
    </Player>
```
