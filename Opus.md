## Requirements

```go
import _ "github.com/pion/mediadevices/pkg/codec/opus"
```

## Registration

* `webrtc.Opus` or `"opus"`

## Dependencies

[libopus](http://opus-codec.org/) - dynamic library

### Ubuntu

```sh
# libopusfile-dev required at this moment since we're still using https://github.com/hraban/opus
apt-get install libopus-dev libopusfile-dev
```