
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

# 参考链接

- [https://arstech.net/ffmpeg-gpu-transcoding-examples/](https://arstech.net/ffmpeg-gpu-transcoding-examples/)

- [ffmpeg-webrtc开发书籍](https://github.com/mobinsheng/books)

- [https://github.com/mobinsheng](https://github.com/mobinsheng)
