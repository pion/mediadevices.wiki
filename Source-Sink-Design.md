# Goal
* Provide a standard way of receiving or sending media data
* Provide an extension to non-webrtc applications
* Easy to use

# Problem
Currently, the design is tightly coupled to webrtc.


# Design

Pipeline
```go
func Rotate(s Source, degree int) (Source, error) {
  // do validations early, so we don't waste time validating in the streaming part
  r, ok := s.(video.Reader)
  if !ok {
    return nil, fmt.Errorf("expected a video source")
  }

  return NewVideoSource(s.Property(), video.ReaderFunc(func() (img image.Image, err error) {
    img, err = r.Read()
    // rotate img
    return
  }))
}
```

```go
type Source interface {
  
}
```

```go
type Tracker interface {
	Track() *webrtc.Track
	LocalTrack() LocalTrack
	Stop()
	OnEnded(func(error))
        Source() Source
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

        for _, tracker := range s.GetTracks() {
		t := tracker.Track()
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