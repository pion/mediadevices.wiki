# Goal
* Provide a standard way of receiving or sending media data
* Provide an extension to non-webrtc applications
* Easy to use

# Problem
Currently, the design is tightly coupled to webrtc.


# Design

Location: [root](https://github.com/pion/mediadevices/tree/e940ad601704eb2751f2d6f5019b1732e1807319)
```go
package mediadevices

func GetUserMedia(c mediadevices.MediaStreamConstraints) {}

type Track interface {
  ID()
  Stop()
  OnEnded(func(error))
}

type VideoTrack interface {
  Track
  Source() video.Source
}

type AudioTrack interface {
  Track
  Source() audio.Source
}

type VideoSource interface {
  Transform(fns ...video.TransformFunc)
  NewReader() video.Reader
  RemoveReader(video.Reader)
}

type AudioSource interface {
  Transform(fns ...audio.TransformFunc)
  NewReader() audio.Reader
  RemoveReader(audio.Reader)
}
```

Location: [root/pkg/io/video](https://github.com/pion/mediadevices/tree/e940ad601704eb2751f2d6f5019b1732e1807319/pkg/io/video)
```go
package video

type Writer interface {
  Write(frame image.Image) error
}
```

Location: [root/pkg/io/audio](https://github.com/pion/mediadevices/tree/e940ad601704eb2751f2d6f5019b1732e1807319/pkg/io/audio)
```go
package audio

type Writer interface {
  Write(chunk wave.Audio) error
}
```

Location: root/pkg/ext/webrtc
```go
package webrtc

// The whole purpose of this package is to experiment with extending mediadevices to webrtc. And, hopefully, we can come up with good interfaces which later can be merged to the main webrtc package.

type Option struct {
  videoEncoders []codec.VideoEncoderBuilder
  audioEncoders []codec.AudioEncoderBuilder
}

func WithVideoEncoders(encoders ...codec.VideoEncoderBuilder) func(*Option)*Option
func WithAudioEncoders(encoders ...codec.AudioEncoderBuilder) func(*Option)*Option

type PeerConnection struct {
  pc *webrtc.PeerConnection
  opt *Option
}

func NewPeerConnection(pc *webrtc.PeerConnection, ...func(*Option)*Option) *PeerConnection {}

func (pc *PeerConnection) AddTransceiverFromTrack(track mediadevices.Track, ...) {
  // step 1: cast track to either VideoTrack or AudioTrack

  // step 2: find common supported codec from pc.opt and mediaengine

  // step 3: get a new reader from track and create an encoder based on it

  // step 4: create an internal track and write samples to it
}

// Overlay some other methods and hide some methods that we can't support
```

# Example

## WebRTC

```go
import (
  "github.com/pion/webrtc"
  extwebrtc "github.com/pion/mediadevices/pkg/ext/webrtc"
)

func main() {
       ...
       s, err := mediadevices.GetUserMedia(mediadevices.MediaStreamConstraints{
		Audio: func(c *mediadevices.MediaTrackConstraints) {},
		Video: func(c *mediadevices.MediaTrackConstraints) {
			c.FrameFormat = frame.FormatYUY2
			c.Width = 640
			c.Height = 480
		},
	})

        x264Params, _ := x264.NewParams()
        extpc = extwebrtc.NewPeerConnection(pc, extwebrtc.WithVideoEncoders(x264Params))

        for _, tracker := range s.GetTracks() {
		_, err = extpc.AddTransceiverFromTrack(t,
 			webrtc.RtpTransceiverInit{
				Direction: webrtc.RTPTransceiverDirectionSendonly,
			},
		)
	}
}
```