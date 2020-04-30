# Goal
* Provide a standard way of receiving or sending media data
* Provide an extension to non-webrtc applications
* Easy to use

# Problem
Currently, the design is tightly coupled to webrtc.


# Design

```go
// package mediadevices
func GetUserMedia(...) {}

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

// package video

type Writer interface {
  Write(frame image.Image) error
}

// package audio

type Writer interface {
  Write(chunk wave.Audio) error
}

// package pipeline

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

// ext/webrtc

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
  // step 1: find common supported codec from pc.opt and mediaengine

  // step 2: get source from track and create an encoder based on it

  // step 3: create an internal track and write samples to it
}

// Overlay some other methods and hide some methods that we can't support
```

Example
```go
       s, err := md.GetUserMedia(mediadevices.MediaStreamConstraints{
		Audio: func(c *mediadevices.MediaTrackConstraints) {},
		Video: func(c *mediadevices.MediaTrackConstraints) {
			c.FrameFormat = frame.FormatYUY2
			c.Width = 640
			c.Height = 480
		},
	})

        x264Params, _ := x264.NewParams()
        webrtcSinkGen := NewWebrtcSinkGen(pc, x264Params)
        

        for _, tracker := range s.GetTracks() {
		sink := webrtcSinkGen(tracker)
		_, err = peerConnection.AddTransceiverFromTrack(t,
 			webrtc.RtpTransceiverInit{
				Direction: webrtc.RTPTransceiverDirectionSendonly,
			},
		)
	}
```

```go
func UpdatableVideoReader(src video.Reader) (r video.Reader, update func(video.TransformFunc)) {
  transformed := src
  update = func(t video.TransformFunc) {
    transformed = t(src)
  }

  return video.ReaderFunc(func() (image.Image, error) {
    return transformed.Read()
  })
}
```