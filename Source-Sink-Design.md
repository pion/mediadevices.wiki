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

type LocalTrack interface {
  mediadevices.Track
  ReadRTP() (*rtp.Packet, error)
}

type EncoderBuilder interface {
  Codec() string
  Kind() string // audio/video
  BuildEncoder(mediadevices.Track) (LocalTrack, error)
}

type MediaEngine struct{}

func (m *MediaEngine) WithEncoders(encoders ...codec.EncoderBuilder) {}

type API struct{}

func NewAPI(options ...func(*API) *API) *API {}

func (api *API) NewPeerConnection(webrtc.Configuration) *webrtc.PeerConnection {}

type PeerConnection struct {
  pc *webrtc.PeerConnection
  api *API
}

func (pc *PeerConnection) AddTransceiverFromTrack(track mediadevices.Track, ...)
  // step 1: find common supported codecs from pc.opt and mediaengine
  // note 1.1: if there are multiple codecs as the result, try to build in sequential order, if one fail, use the next ones.
  // note 1.2: as we see here, the EncoderBuilder.BuildEncoder signature is pretty opaque on purpose. 
  //           The idea is to not require the main webrtc package to know the input format from track, 
  //           it only needs to care how to handle the encoded version. This way, we let the users decide
  //           whatever format they wish, which leads to a flexible design. But, since it is opaque, 
  //           it'll be more error-prone and feels more "magical".
 
  // step 2: create a local track using the encoder builder

  // step 2: create a new RTPSender

  // step 3: replace the RTPSender's local track from step 3 with the local track from step 2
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
       
       videoTrack := s.GetVideoTracks()[0]
       videoReader := videoTrack.NewReader()
       // Do whatever with this videoReader
}
```

# Reference

* https://w3c.github.io/mediacapture-main/#the-model-sources-sinks-constraints-and-settings
* https://chromium.googlesource.com/external/webrtc/