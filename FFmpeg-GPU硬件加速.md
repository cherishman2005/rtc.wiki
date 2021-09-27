# FFmpeg GPU硬件加速

GPU加速视频处理集成到最流行的开源多媒体工具中。

FFmpeg是最流行的开源多媒体操作工具之一，它有一个插件库，可以应用于音频和视频处理管道的各个部分，并在世界各地得到广泛采用。

视频编码、解码和转码是FFmpeg最流行的应用之一。由于FFmpeg和libav社区的支持以及NVIDIA工程师的贡献，这两个工具现在都支持本机NVIDIA GPU硬件加速的视频编码和解码，通过整合NVIDIA视频编解码器SDK。

利用FFmpeg的音频编解码器、流muxing和RTP协议，FFmpeg与NVIDIA视频编解码器SDK的集成实现了高性能硬件加速的视频管道。

# FFmpeg uses Video Codec SDK

FFmpeg支持由NVIDIA GPU上的视频硬件加速的以下功能：

H.264和HEVC的硬件加速编码*

H.264、HEVC、VP9、VP8、MPEG2和MPEG4的硬件加速解码***

对编码设置（如编码预设、速率控制和其他视频质量参数）进行精确控制

使用FFmpeg中的内置过滤器创建高性能的端到端硬件加速视频处理、1:N编码和1:N转码管道

能够使用FFmpeg中的共享CUDA上下文实现添加自定义的高性能CUDA过滤器

# cuda驱动

- [https://developer.nvidia.com/cuda-toolkit-archive](https://developer.nvidia.com/cuda-toolkit-archive)

# ffmpeg-cuda性能压测

Telsa T4一张卡转码压测

| 分辨率 |        | 转码路数                 |
| --------- | ------ | --------------------------- |
| 1080p|  | 2个ffmpeg进程，总fps=550，gpu=7%      |
| 720p | 1280x720 | 3个ffmpeg进程，总fps=900，gpu=10%        |

有没有什么办法 压榨 gpu转码性能。gpu利用率没压上去?

# 参考链接
- [FFmpeg集成到GPU](https://www.cnblogs.com/wujianming-110117/p/13235658.html)
- [【视频开发】【CUDA开发】ffmpeg nvenc编码](https://blog.csdn.net/LG1259156776/article/details/73274202)

- [GPU视频编解码及性能质量测试基础](https://blog.csdn.net/Mrhiuser/article/details/50824648)