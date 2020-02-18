## Requirements

```go
import _ "github.com/pion/mediadevices/pkg/driver/camera"
```

## Support

|   OS    |                    Library/Interface                     |
| :-----: | :------------------------------------------------------: |
|  Linux  | [Video4Linux](https://en.wikipedia.org/wiki/Video4Linux) |
|   Mac   |                           N/A                            |
| Windows |                           N/A                            |

|                     Pixel Format                      | Linux | Mac | Windows |
| :---------------------------------------------------: | :---: | :-: | :-----: |
| [YUY2](https://www.fourcc.org/pixel-format/yuv-yuy2/) |  ✔️   | ✖️  |   ✖️    |
| [I420](https://www.fourcc.org/pixel-format/yuv-i420/) |  ✔️   | ✖️  |   ✖️    |
| [NV21](https://www.fourcc.org/pixel-format/yuv-nv21/) |  ✔️   | ✖️  |   ✖️    |
|         [MJPEG](https://www.fourcc.org/mjpg/)         |  ✔️   | ✖️  |   ✖️    |