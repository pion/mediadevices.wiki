# Goal
* Provide a standard way of reading media data
* Provide an extension to non-webrtc applications
* Easy to use

# Problem
* The current design is tightly coupled to WebRTC, it feels awkward if being used for other use cases
* The [simple example](https://github.com/pion/mediadevices/tree/e940ad601704eb2751f2d6f5019b1732e1807319/examples/simple) is not actually that simple 😓


# Design

Location: pkg/io/video and pkg/io/audio

```go
type Broadcaster struct {}

func (broadcaster *Broadcaster) Source() Reader {}
func (broadcaster *Broadcaster) ReplaceSource(source Reader) {}
func (broadcaster *Broadcaster) NewReader() Reader {}
```

Location: [root](https://github.com/pion/mediadevices/tree/e940ad601704eb2751f2d6f5019b1732e1807319)
```go
package mediadevices

func GetUserMedia(c MediaStreamConstraints) MediaStream {}

type Track interface {
  ID() string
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
}

type AudioSource interface {
  Transform(fns ...audio.TransformFunc)
  NewReader() audio.Reader
}
```

Location: [root](https://github.com/pion/mediadevices/tree/e940ad601704eb2751f2d6f5019b1732e1807319)
```go
package mediadevices

type PeerConnection struct {
  *webrtc.PeerConnection
}

func EnhancePeerConnection(pc *webrtc.PeerConnection, codecs ...codec.EncoderBuilder) *PeerConnection {}

func (pc *PeerConnection) EnhancedAddTransceiverFromTrack(track Track, ...)
  // step 1: find common supported codecs from pc.opt and mediaengine
  // note 1.1: if there are multiple codecs as the result, try to build in sequential order, if one fail, use the next ones.
 
  // step 2: create a local track using the encoder builder

  // step 2: create a new RTPSender

  // step 3: replace the RTPSender's local track from step 3 with the local track from step 2
}
```

# Example

## WebRTC

```go
package main

import (
       "github.com/pion/webrtc/v2"
       "github.com/pion/mediadevices"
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
        enhancedPC := EnhancePeerConnection(pc, &x264Params)

        for _, tracker := range s.GetTracks() {
		_, err = enhancedPC.EnhancedAddTransceiverFromTrack(tracker),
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
       
       videoTrack := s.GetVideoTracks()[0]
       videoReader := videoTrack.NewReader()
       // Do whatever with this videoReader
}
```

# Reference

* https://w3c.github.io/mediacapture-main/#the-model-sources-sinks-constraints-and-settings
* https://chromium.googlesource.com/external/webrtc/