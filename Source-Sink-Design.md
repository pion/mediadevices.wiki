# Goal
* Provide a standard way of receiving or sending media data
* Provide an extension to non-webrtc applications
* Easy to use

# Problem
Currently, the design is tightly coupled to webrtc.


# Design

```go
// package mediadevices

type MediaDevicesOption func(*MediaDevices)*MediaDevices
func WithVideoEncoders(encoders ...codec.VideoEncoderBuilder) MediaDevicesOption {}
func WithAudioEncoders(encoders ...codec.AudioEncoderBuilder) MediaDevicesOption {}

func NewMediaDevices(opts ...MediaDevivesOption) *MediaDevices {}

func EnhancePeerConnection(pc *webrtc.PeerConnection) *PeerConnection {}

type PeerConnection struct {}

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

type Source interface {
  Transform(fns ...TransformFunc)
  AddOrUpdateSink(Writer)
  RemoveSink(Writer)
}

// package audio

type Writer interface {
  Write(chunk wave.Audio) error
}

type Source interface {
  Transform(fns ...TransformFunc)
  AddOrUpdateSink(Writer)
  RemoveSink(Writer)
}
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