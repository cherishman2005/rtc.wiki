# FFmpeg开发入门介绍

FFmpeg的作用：

FFmpeg是一个优秀的多媒体框架；

FFmpeg可以运行在Linux，Mac，Windows等平台；

FFmpeg可以解码，编码，转码，复用，解复用，过滤音视频数据。

播放器基本架构：

![image](https://user-images.githubusercontent.com/17688273/138993009-6da7370d-94da-476f-9716-2177895b7ad8.png)


SDL视频渲染流程：

![image](https://user-images.githubusercontent.com/17688273/138993086-0e7bebc0-e42e-44ed-8db2-be3b7619297a.png)


FFmpeg处理音视频流程：

![image](https://user-images.githubusercontent.com/17688273/138993117-818732a4-f1e1-4f9d-bf05-bc6a86fd5182.png)


FFmpeg命令分类：

![image](https://user-images.githubusercontent.com/17688273/138993330-e04e91ed-7282-4c73-820b-349b31d9e7d5.png)


FFmpeg基本信息查询命令：

![image](https://user-images.githubusercontent.com/17688273/138993405-b06a8901-b5c1-436d-a04b-fdb12d04b5b3.png)


FFmpeg录屏命令：

![image](https://user-images.githubusercontent.com/17688273/138993494-37d0f476-080e-479a-931d-3686e9a4abde.png)


-I：1代表屏幕，0代表摄像头；
具体录制过程实现：

![image](https://user-images.githubusercontent.com/17688273/138993552-0dc6ad22-0ffe-4526-a066-07e5a85fe880.png)


播放实现：

![image](https://user-images.githubusercontent.com/17688273/138993588-8103d8e5-c5e0-4f83-a9a9-5b3bc47c2680.png)


查询avfoundation支持库的命令：

![image](https://user-images.githubusercontent.com/17688273/138993630-da798515-07d7-4a0f-a24d-a9c2e22c12f2.png)


FFmpeg录音命令：

![image](https://user-images.githubusercontent.com/17688273/138993668-1fdc5a62-15a5-4f25-9ab7-70ca73224247.png)


录制实现：

![image](https://user-images.githubusercontent.com/17688273/138993703-05f3d93f-45ee-4f45-91a3-9d09bb2ed3dd.png)


播放实现：

![image](https://user-images.githubusercontent.com/17688273/138993720-8d74023d-d07c-43b6-8e7a-e35ac7592779.png)

FFmpeg分解与复用：

![image](https://user-images.githubusercontent.com/17688273/138993737-9f97c9f3-6107-4ff0-aae7-b3313202d247.png)



多媒体格式转换：

![image](https://user-images.githubusercontent.com/17688273/138993750-8b705626-36db-4ed4-bfa4-0b3e39301f2b.png)


视频数据分离：

![image](https://user-images.githubusercontent.com/17688273/138993782-0fc49e48-d00c-4670-888f-9fef85d56614.png)


音频数据分离：

![image](https://user-images.githubusercontent.com/17688273/138993799-f32a500d-255f-4778-9610-62da2006e0c7.png)



FFmpeg处理原始数据<视频YUV数据，音频PCM数据>

FFmpeg提取YUV数据命令：

![image](https://user-images.githubusercontent.com/17688273/138993815-9e464193-2fb0-4421-84ea-62279c0ba5e4.png)



提取实现：

![image](https://user-images.githubusercontent.com/17688273/138993842-f5369020-64fb-4bbb-9314-40f13baeba6c.png)


播放实现：

![image](https://user-images.githubusercontent.com/17688273/138993890-e45b9178-1534-4301-9528-e97fd925d298.png)


FFmpeg提取PCM数据命令：

![image](https://user-images.githubusercontent.com/17688273/138993922-22b17799-ea9e-4afe-810c-4a47492e6b2c.png)


提取实现：

![image](https://user-images.githubusercontent.com/17688273/138993940-56bd9b67-8b8c-420c-852d-4c0244575d13.png)


播放实现：

![image](https://user-images.githubusercontent.com/17688273/138993964-c4b8e3d4-7cca-4007-92e7-c853f5185151.png)


FFmpeg滤镜：

![image](https://user-images.githubusercontent.com/17688273/138993995-ec747d93-294c-45f5-aab8-d53f3c9a1193.png)



FFmpeg裁剪滤镜命令：

![image](https://user-images.githubusercontent.com/17688273/138994011-3ed07a6f-9584-4133-91e9-739eb3fbe5ca.png)


FFmpeg音视频裁剪：

![image](https://user-images.githubusercontent.com/17688273/138994030-c2d6b29e-65a2-411a-8354-976074f943d4.png)


FFmpeg音视频合成：

![image](https://user-images.githubusercontent.com/17688273/138994043-7b82da0b-7faa-4a14-9ada-e040633b80ac.png)


FFmpeg视频转图片：

![image](https://user-images.githubusercontent.com/17688273/138994061-f3fb8f39-4d29-48b6-9d56-921e50bc5c1c.png)



FFmpeg图片转视频：

![image](https://user-images.githubusercontent.com/17688273/138994080-7461afea-aa68-4b8c-8fc7-18eb7450095a.png)


FFmpeg直播推/拉流：

![image](https://user-images.githubusercontent.com/17688273/138994098-b7bddca0-6269-41ec-a53e-7622a0d2fac7.png)
