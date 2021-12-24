
# ffmpeg开发指南

## ffmpeg指令

### 查询ffmpeg的版本和支持的编解码库
```
ffmpeg -version
```

### 显示所有可用的硬件加速器
```
ffmpeg -hwaccels
```

```
Hardware acceleration methods:
cuda
cuvid
```

### 查询h264_nvenc硬件编码支持的所有选项

```
ffmpeg -h encoder=h264_nvenc
```
## ffmpeg转码指令

转码指令（将1080p转为720p）
```
ffmpeg -i media2_0.mp4 -r 30 -s hd720 media2_720p.mp4
```

### mp4转flv

将音频视频流从MP4直接转FLV：
```
ffmpeg -i 输入.mp4 -vcodec copy -acodec copy 输出.flv
```

### yuv(-pix_fmt nv12)

在使用FFMpeg时，发现使用选项“-pixel_format nv12”时，得到的文件实际上是yuv420p格式的，不是NV12格式。需要使用选项“-pix_fmt nv12”，才能得到NV12格式的文件。如果格式不对，播放出来的图像是不正确的。

### yuv

1、查看支持的YUV格式
```
ffmpeg -pix_fmts
```

2、对YUV格式进行转换
```
ffmpeg -pix_fmt yuv420p -s 176x144 -i carphone_qcif.yuv -pix_fmt nv12 carphone_qcif_nv12.yuv
```

# ffplay

## ffplay播放

### 播放flv
```
ffplay -i output.flv
```

### 播放yuv

```
ffplay -f rawvideo -video_size 1280x720  2314776959-1280x720.yuv
```

## 播放yuv(nv12)

```
ffplay.exe  -pix_fmt nv12 -f rawvideo -video_size 720x1280 2314776959-720x1280_hw.yuv
```

# FFMPEG 目录及作用

libavcodec： 提供了一系列编码器的实现。

libavformat： 实现在流协议，容器格式及其本 IO 访问。

libavutil： 包括了 hash 器，解码器和各利工具函数。

libavfilter： 提供了各种音视频过滤器。

libavdevice： 提供了访问捕获设备和回放设备的接口。

libswresample： 实现了混音和重采样。

libswscale： 实现了色彩转换和缩放工能。

# 参考链接

- [https://arstech.net/ffmpeg-gpu-transcoding-examples/](https://arstech.net/ffmpeg-gpu-transcoding-examples/)

- [ffmpeg-webrtc开发书籍](https://github.com/mobinsheng/books)

- [https://github.com/mobinsheng](https://github.com/mobinsheng)

- [音视频编解码流程与如何使用 FFMPEG 命令进行音视频处理](https://blog.csdn.net/agora_cloud/article/details/120306803)

- [如何使用FFmpeg filter对YUV进行图像处理](https://www.codenong.com/j5dfe16396fb9a016414/)

- [使用ffmpeg把mp4转换为NV12文件](http://xilinx.eetrend.com/content/2021/100112585.html)

- [ffmpeg解码的基本流程详解](https://www.shuzhiduo.com/A/pRdBqO8n5n/)

- [ffmpeg(1) - Linux man page](https://linux.die.net/man/1/ffmpeg)