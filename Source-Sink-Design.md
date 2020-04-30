# Goal
* Provide a standard way of reading media data
* Provide an extension to non-webrtc applications
* Easy to use

# Problem
* The current design is tightly coupled to WebRTC, it feels awkward if being used for other use cases
* The [simple example](https://github.com/pion/mediadevices/tree/e940ad601704eb2751f2d6f5019b1732e1807319/examples/simple) is not actually that simple 😓


# Design

Location: [root](https://github.com/pion/mediadevices/tree/e940ad601704eb2751f2d6f5019b1732e1807319)
```go
package mediadevices

func GetUserMedia(c MediaStreamConstraints) MediaStream {}

type Track interface {
  ID()
  Stop()
  OnEnded(func(error))
}

type VideoTrack interface {
  Track
  VideoSource
}

type AudioTrack interface {
  Track
  AudioSource
}

type VideoSource interface {
  // Transform transforms the underlying video source. When the source is transformed, all of the readers
  // that were created by calling NewReader will get the transformed version.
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

Location: root/pkg/ext/webrtc
```go
// The whole purpose of this package is to experiment with extending mediadevices to webrtc.
// And, hopefully, we can come up with good interfaces which later can be merged to the main webrtc package.
package webrtc

type Option struct {
  videoEncoders []codec.VideoEncoderBuilder
  audioEncoders []codec.AudioEncoderBuilder
}

func WithVideoEncoders(encoders ...codec.VideoEncoderBuilder) func(*Option)*Option {}
func WithAudioEncoders(encoders ...codec.AudioEncoderBuilder) func(*Option)*Option {}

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
package main

import (
       "github.com/pion/webrtc/v2"
       "github.com/pion/mediadevices"
       extwebrtc "github.com/pion/mediadevices/pkg/ext/webrtc"
       "github.com/pion/mediadevices/pkg/codec/x264"
)

func main() {
       ...
       s, err := mediadevices.GetUserMedia(mediadevices.MediaStreamConstraints{
		Audio: func(c *mediadevices.MediaTrackConstraints) {},
		Video: func(c *mediadevices.MediaTrackConstraints) {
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

## Non WebRTC

```go
package main

import (
       "github.com/pion/webrtc/v2"
       "github.com/pion/mediadevices"
)

func main() {
       s, err := mediadevices.GetUserMedia(mediadevices.MediaStreamConstraints{
		Video: func(c *mediadevices.MediaTrackConstraints) {
			c.Width = 640
			c.Height = 480
		},
       })
       
       track := s.GetTracks()[0]
       videoTrack := track.(mediadevices.VideoTrack)
       videoReader := videoTrack.NewReader()
       // Do whatever with this videoReader
}
```

# Reference

* https://w3c.github.io/mediacapture-main/#the-model-sources-sinks-constraints-and-settings
* https://chromium.googlesource.com/external/webrtc/