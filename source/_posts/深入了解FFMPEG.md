---
title: 深入了解FFMPEG
date: 2026-11-10 14:06:44
categories: [FFmpeg]
tags:
  - FFmpeg
  - 音视频
  - 播放器
---

最近在复盘之前做过的那个基于 Qt 的播放器项目，绕不开 FFmpeg。当时最难受的不是 API 怎么调，而是这些名词到底谁管谁：容器、编码、解码器、时间戳、像素格式，每个词都认识，串起来就乱。项目做完之后再回头看，很多当初靠试错摸出来的东西，现在才想明白为什么。

这篇算是复盘时顺手做的一次梳理，尽量按"数据从文件到屏幕"的顺序走一遍，把概念和代码放在一起看。读它不需要会写编码器，会点 C++ 就够了。重点是把媒体处理管线走通，而不是研究压缩算法本身。

## FFmpeg 到底是什么

FFmpeg 是一套用 C 写的开源音视频框架，做的事情可以概括成四件：解封装、解码、编码、封装。往外还有缩放、重采样、滤镜和一堆网络协议。命令行工具只是它的一层壳，真正干活的是底下那几个 lib。

{% asset_img pipeline.svg 一条典型的媒体处理管线 %}

有两个概念必须一开始就分清：

- **容器格式**：MP4、MKV、FLV、TS。它决定数据怎么装、索引怎么排、里面有几条流。
- **编码格式**：H.264、H.265、AAC。它决定一帧画面或者一段声音怎么压缩。

一个 MP4 文件里完全可以同时有 1 条视频流、2 条音轨和 1 条字幕。容器负责把它们装在一起，顺便记下时间戳和索引。所以解封装只是把压缩数据按流拆开，它不还原画面，也不管这帧该在什么时候显示。

## 七个核心库

| 库 | 负责什么 | 做播放器时的分量 |
| --- | --- | --- |
| libavformat | 封装、解封装、媒体读写 | ★★★★★ |
| libavcodec | 编码、解码 | ★★★★★ |
| libavutil | 内存、时间基、AVFrame、日志、错误码 | ★★★★★ |
| libswscale | 视频缩放、像素格式转换 | ★★★★ |
| libswresample | 音频重采样、格式和声道转换 | ★★★★ |
| libavfilter | 滤镜、水印、裁剪、混音 | ★★★ |
| libavdevice | 摄像头、麦克风等设备采集 | ★★ |

### libavformat：把文件拆成一条条流

{% asset_img demux.svg 解封装只拆包，不解码 %}

常用 API 不多，来回就这几个：

| API | 用途 |
| --- | --- |
| avformat_open_input | 打开文件或者网络流 |
| avformat_find_stream_info | 探测流信息 |
| av_find_best_stream | 找到合适的流并返回索引 |
| av_read_frame | 读出一个压缩包 |
| av_seek_frame | 跳到指定时间附近 |
| avformat_close_input | 关闭输入 |

有个细节容易踩：`avformat_open_input` 成功不代表你知道里面是什么。真正的探测发生在 `avformat_find_stream_info`，它可能要读几帧才能确定帧率和编码参数，所以网络流上这一步会明显变慢。

`av_read_frame` 一次给你一个 AVPacket，包属于哪条流看 `packet->stream_index`。用不上的包（比如你只放视频）也要 `av_packet_unref`，不然引用计数泄漏，跑一会儿内存就上去了。

### libavcodec：压缩数据与原始数据之间的桥

{% asset_img codec.svg 解码就是把 AVPacket 变成 AVFrame %}

现代 API 只有一对：`avcodec_send_packet` 送进去，`avcodec_receive_frame` 取出来。编码方向反过来，是 `send_frame` 和 `receive_packet`。

```cpp
avcodec_find_decoder();            // 按 ID 找解码器
avcodec_find_encoder();            // 按 ID 找编码器
avcodec_alloc_context3();          // 分配上下文
avcodec_parameters_to_context();   // 把流参数拷进上下文
avcodec_open2();                   // 打开，真正初始化
avcodec_send_packet();             // 解码输入
avcodec_receive_frame();           // 解码输出
avcodec_send_frame();              // 编码输入
avcodec_receive_packet();          // 编码输出
avcodec_free_context();            // 释放
```

这里最容易写错的地方，是把 send 和 receive 当成一一对应。实际上不是。送一个包进去，可能一帧都取不出来（返回 `EAGAIN`），也可能取出两帧，因为解码器内部有重排序缓冲。正确的写法是循环 receive 直到拿不到为止，而不是 send 一次就 receive 一次。

支持的编码挺全：H.264、H.265、VP8/VP9、AV1、AAC、MP3、Opus、FLAC 都在里面。不过要注意，解码和编码的支持程度不一样，尤其是比较新的编码，解码器往往比编码器成熟得多。

### libswscale：YUV 转 RGB

解码出来的画面是 YUV，而屏幕和 Qt 要的是 RGB，中间这一层就是 libswscale。它还顺带做分辨率缩放。

```cpp
sws_getContext();   // 建立转换上下文
sws_scale();        // 逐行转换
sws_freeContext();  // 释放
```

实际项目里通常有两条路：

{% asset_img swscale.svg CPU 转换和 GPU 渲染两条路 %}

CPU 方案简单直接，转成 RGB 塞进 QImage 就能显示，先跑通它再考虑优化。GPU 方案是把 Y、U、V 三个平面分别上传成纹理，在 shader 里做色彩转换，省掉了 CPU 那一遍遍历。

但 GPU 不是免费的午餐。纹理上传本身有开销，而且 YUV 纹理的行对齐、奇偶尺寸、色彩标准（BT.601 还是 BT.709）都要自己处理。建议先写 CPU 版，量一下 CPU 占用和单帧渲染耗时，再决定要不要上 OpenGL。

### libswresample：让音频对上声卡的胃口

AAC 解出来的 PCM 通常是 44100 Hz、浮点、双声道，而大多数声卡和 `QAudioSink` 更喜欢 48000 Hz、16 位整型。不转换直接播，要么没声音，要么是噪音。

{% asset_img swresample.svg 重采样把解码输出变成声卡能吃的格式 %}

```cpp
swr_alloc_set_opts2();  // 配置输入输出格式
swr_init();
swr_convert();          // 转换
swr_free();
```

重采样不只是改采样率。声道布局（单声道、立体声、5.1）、样本格式（S16、FLT、FLTP）都在这里统一。转换后的样本数不一定等于输入样本数，返回值要老老实实看，别按输入长度算输出缓冲。

### 剩下三个

`libavutil` 是基础库，AVFrame、AVRational、AVDictionary、错误码、日志全在里面。看着像配角，实际上你天天在用它。

`libavfilter` 是滤镜图，水印、裁剪、倍速播放、音量调整都能做。功能很强，但引入之后管线会复杂一截，当时第一版就直接跳过了。

`libavdevice` 负责采集，摄像头、麦克风、屏幕录制。做播放器用不上，做录制工具才需要。

## 六个核心数据结构

| 结构 | 含义 |
| --- | --- |
| AVFormatContext | 整个容器的上下文，一切的起点 |
| AVStream | 容器里的一条流 |
| AVCodec | 编解码器的描述与能力，只读 |
| AVCodecContext | 一次运行中的编解码器实例 |
| AVPacket | 一般是压缩数据 |
| AVFrame | 一帧原始画面或者一段原始采样 |

这些结构之间的关系不是 C 语言里的包含关系，而是逻辑上的引用关系：

{% asset_img structures.svg 容器、流、包、帧的逻辑关系 %}

`AVCodec` 和 `AVCodecContext` 的区别值得单独说一句。前者描述"这个解码器是什么、支持什么"，全局只有一份，是静态的。后者是"这一次解码的状态"，里面有指针、缓冲、线程池，必须一实例一份。同一个 AVCodec 可以被多个 AVCodecContext 使用，比如同时解两路视频。

几个高频字段，混个脸熟就行：

```cpp
formatContext->nb_streams;  // 流数量
formatContext->streams;     // 流数组
formatContext->duration;    // 容器时长，单位是 AV_TIME_BASE
formatContext->bit_rate;
formatContext->iformat;

stream->index;
stream->codecpar;           // codec_type、codec_id、宽高、采样率都在这
stream->time_base;
stream->avg_frame_rate;
stream->duration;

packet->data;
packet->size;
packet->stream_index;
packet->pts;
packet->dts;
packet->duration;
packet->flags;              // 关键帧标志在这

frame->data;                // 每个平面的指针
frame->linesize;            // 每个平面的行字节数
frame->width;
frame->height;
frame->format;              // 像素格式，比如 AV_PIX_FMT_YUV420P
frame->pts;
frame->nb_samples;          // 音频帧的采样数
```

### YUV420P 在内存里长什么样

{% asset_img yuv420p.svg YUV420P 的三个平面 %}

一张 1920×1080 的 8 bit YUV420P 图，Y 平面是 1920×1080 个字节，U 和 V 各是 960×540。三个平面分开连续存放，所以总大小正好是宽乘高再乘 1.5。

`linesize` 是个容易被忽略的坑。为了对齐，它经常大于宽度，比如 1920 的宽度可能按 1920 或者 2048 对齐。你按 `width` 去算偏移，画面就会斜着撕裂。上传纹理时也必须把步长传进去，不能假设紧密排列。

顺手算一下数据量，就知道为什么播放器不能随便拷贝：

| 分辨率 | YUV420P 每帧 | 30fps 每秒 | RGB24 每帧 | 30fps 每秒 |
| --- | --- | --- | --- | --- |
| 1280×720 | 1.38 MB | 41.5 MB/s | 2.76 MB | 82.9 MB/s |
| 1920×1080 | 3.11 MB | 93.3 MB/s | 6.22 MB | 186.6 MB/s |
| 3840×2160 | 12.44 MB | 373.2 MB/s | 24.88 MB | 746.5 MB/s |

1080p30 的原始数据每秒接近 100 MB，4K 直接翻四倍。这还只是裸数据，没有算对齐和额外缓冲。所以帧队列里传指针和引用，别传值，也别在热路径上做无谓的格式转换。

## 完整解码流程

把上面的东西串起来，一个视频解码器大概是这样跑起来的：

{% asset_img decode-flow.svg 从打开文件到释放资源 %}

下面是一段能编译运行的最小骨架。为了看清主干，我省掉了大部分错误检查：

```cpp
extern "C" {
#include <libavformat/avformat.h>
#include <libavcodec/avcodec.h>
}
#include <cstdio>

int main() {
    AVFormatContext* fmt = nullptr;
    if (avformat_open_input(&fmt, "meeting.mp4", nullptr, nullptr) < 0)
        return 1;
    if (avformat_find_stream_info(fmt, nullptr) < 0) {
        avformat_close_input(&fmt);
        return 1;
    }

    const AVCodec* codec = nullptr;
    int vIdx = av_find_best_stream(fmt, AVMEDIA_TYPE_VIDEO, -1, -1, &codec, 0);
    if (vIdx < 0) {
        avformat_close_input(&fmt);
        return 1;
    }

    AVCodecContext* ctx = avcodec_alloc_context3(codec);
    avcodec_parameters_to_context(ctx, fmt->streams[vIdx]->codecpar);
    ctx->pkt_timebase = fmt->streams[vIdx]->time_base;
    if (avcodec_open2(ctx, codec, nullptr) < 0) {
        avcodec_free_context(&ctx);
        avformat_close_input(&fmt);
        return 1;
    }

    AVPacket* pkt = av_packet_alloc();
    AVFrame* frame = av_frame_alloc();

    while (av_read_frame(fmt, pkt) >= 0) {
        if (pkt->stream_index == vIdx) {
            if (avcodec_send_packet(ctx, pkt) == 0) {
                while (avcodec_receive_frame(ctx, frame) == 0) {
                    printf("%d x %d, pts = %lld\n",
                           frame->width, frame->height, (long long)frame->pts);
                    av_frame_unref(frame);
                }
            }
        }
        av_packet_unref(pkt);
    }

    // 输入结束，把解码器里压着的帧全部取出来
    avcodec_send_packet(ctx, nullptr);
    while (avcodec_receive_frame(ctx, frame) == 0) {
        printf("drain %d x %d\n", frame->width, frame->height);
        av_frame_unref(frame);
    }

    av_frame_free(&frame);
    av_packet_free(&pkt);
    avcodec_free_context(&ctx);
    avformat_close_input(&fmt);
    return 0;
}
```

这段代码同步执行，读一包解一包，没有音视频同步，也没有多线程。它唯一的作用是验证环境和理解流程。真写播放器的时候，读包、解码、渲染会分到不同线程，中间用队列缓冲。

### 旧 API 与现代 API

网上大量教程还是老写法，直接抄会编译不过。对照一下：

| 旧 API | 现在怎么做 |
| --- | --- |
| av_register_all / avcodec_register_all | 不需要手动注册了 |
| avcodec_decode_video2 / avcodec_decode_audio4 | avcodec_send_packet + avcodec_receive_frame |
| av_free_packet | av_packet_unref |
| AVStream::codec | AVStream::codecpar |
| avcodec_close | 一般直接用 avcodec_free_context |

所以当你看到 `av_register_all` 报"未声明"，不是环境坏了，是这个函数在新版本里被删掉了。

## 几个绕不开的概念

### PTS 与 DTS

PTS 是显示时间戳，告诉播放器这帧该在什么时候出现在屏幕上。DTS 是解码时间戳，告诉解码器这帧该在什么时候被送进去解码。

两者为什么会不一样？因为 B 帧。B 帧要参考它后面的帧，所以解码器必须先把后面的 P 帧解出来，再回头补 B 帧。

{% asset_img pts-dts.svg 显示顺序和解码顺序的差别 %}

送进解码器的顺序按 DTS 排，因为解码器得先拿到参考帧。解出来的帧则按显示顺序交给你，每帧身上还带着自己的 PTS。做同步的时候只认 PTS，DTS 只在解封装到解码这一段有意义。

### Time Base：时间戳的单位

时间戳本身没有单位，得配合时间基才有意义。换算公式很简单，实际秒数等于时间戳乘以 `num / den`。

FFmpeg 用 AVRational 存这个分数，两个整数，不做除法。这样设计是为了避免浮点误差累积，所以你也不要用 double 去存时间戳。

| 时间基 | 时间戳 180000 对应的实际时间 |
| --- | --- |
| 1/90000 | 2 秒 |
| 1/48000 | 3.75 秒 |
| 1/1000 | 180 秒 |
| 1/30 | 6000 秒 |

```cpp
AVRational timeBase = stream->time_base;
double seconds = frame->pts * av_q2d(timeBase);

// 跨流换算必须走 av_rescale_q，别自己乘除
int64_t newPts = av_rescale_q(oldPts, oldTimeBase, newTimeBase);
```

注意每个流的时间基可能都不一样。视频常见 1/90000，音频常见 1/48000 或者采样率本身，容器层的 `duration` 又用 AV_TIME_BASE（1/1000000）。比较两个流的时间戳之前，先换算到同一个时间基，不然差出来的量级能吓死人。

### GOP 与 Seek

{% asset_img gop.svg 一个典型的 GOP 结构 %}

| 帧类型 | 特点 |
| --- | --- |
| I 帧 | 帧内编码，不依赖其他帧就能解出来 |
| P 帧 | 参考前面已解码的帧做预测 |
| B 帧 | 参考前后两个方向的帧做预测，压缩率最高 |

GOP 就是一组有参考关系的帧，从 I 帧开始，到下一个可以独立解码的点之前结束。

Seek 之所以麻烦，是因为"跳到第 30 秒"这个需求，解码器没法直接从第 30 秒开始。它必须先找到一个关键帧，从那里开始解码，一路丢到第 30 秒。而且不是所有 I 帧都能当随机访问点，只有 IDR 帧才是完全独立的。

一次精确 seek 大概是这个流程：

1. 调 `av_seek_frame` 定位到目标时间之前最近的关键帧
2. 清空 packet 队列和 frame 队列，丢掉旧数据
3. 调 `avcodec_flush_buffers` 清理解码器内部状态
4. 从关键帧开始往后解码，目标时间之前的帧直接丢
5. 重置播放时钟，避免音频和视频对不上

漏掉第 3 步是最常见的 bug：seek 之后画面花屏或者卡住，就是因为解码器还记着旧的参考帧。

## FFmpeg 和 x264 是什么关系

这几个名字经常被混着说，其实层次完全不同：

| 名字 | 本质 |
| --- | --- |
| H.264 / H.265 | 视频编码标准，一份文档 |
| x264 / x265 | 对应标准的软件编码器实现，一个库 |
| FFmpeg | 通用的音视频处理框架，一个工具箱 |
| MP4 | 容器格式，一个盒子 |

FFmpeg 自己不实现 H.264 编码，它是通过调用 libx264 来完成的。所以如果你的 FFmpeg 编译时没开 `--enable-libx264`，`avcodec_find_encoder_by_name("libx264")` 就会返回空指针。

```cpp
const AVCodec* encoder = avcodec_find_encoder_by_name("libx264");
```

播放场景通常不需要 x264。解码是 FFmpeg 自带的原生实现，跟 x264 没关系。只有录制、转码、推流这类需要编码的场景，才需要确认构建里带上了它。

## 播放器架构长什么样

{% asset_img arch.svg 一个可用的播放器架构 %}

拆开看就是三条线：一条读包，两条解码，最后汇到一个时钟上。

| 技术点 | 要解决的问题 |
| --- | --- |
| 多线程解封装与解码 | 读包、解码、渲染互相不能阻塞 |
| 生产者消费者队列 | 有界缓冲、线程安全、背压、阻塞唤醒 |
| 音视频同步 | 主时钟怎么选，音频设备缓冲延迟怎么算 |
| 内存管理 | 引用计数、减少拷贝、缓冲复用 |
| OpenGL 渲染 | YUV 纹理、shader、颜色空间 |
| 精确 Seek | 关键帧定位、清队列、刷解码器 |
| 播放状态机 | Play/Pause/Seek/Stop 的并发控制 |
| 硬件解码 | D3D11VA、DXVA2、VAAPI 这些后端 |
| 性能优化 | CPU 占用、单帧渲染耗时、丢帧率 |

同步这块多说一句。一般选音频做主轴，因为人对声音的断续比画面更敏感，而且声卡一旦开始播就没法随便改节奏。视频则根据和音频时钟的差值决定：落后太多就丢帧，超前就多等一会儿。音频设备本身的缓冲延迟也要算进时钟里，不然画面会一直比声音慢半拍。

这张图是当时定下的目标形态，实际代码是分好几轮重构才慢慢凑齐的。回头复盘，合理的推进顺序还是：先单线程跑通，再加队列，再拆线程，最后做同步和 seek。中间任何一步想跳过去，后面都得花更多时间补。

## 学习路线

当时那个项目基本就是按这六个阶段走下来的，回头看，按阶段推进确实比东看一点西看一点有效得多。

**第一阶段：打基础**

- 搞清楚容器格式和编码格式的区别
- 过一遍七个核心库的分工
- 记住六个核心数据结构的用途
- 弄懂 PTS、DTS、Time Base

**第二阶段：只做视频解码**

- 打开一个 MP4，打印出编码、分辨率、帧率、时长
- 提取视频 AVPacket，观察 pts、dts、size
- 解码成 YUV AVFrame
- 把 YUV 存成文件，用播放器验证解对了

**第三阶段：把画面显示出来**

- 用 swscale 转成 RGB
- 塞进 QImage 显示
- 换成 OpenGL 直接渲染 YUV420P
- 处理宽高比、linesize、纹理复用

**第四阶段：加上音频**

- AAC 解码
- swresample 转成声卡格式
- 用 QAudioSink 播出来

**第五阶段：补核心架构**

- 多线程解封装和解码
- PacketQueue 和 FrameQueue
- 音视频同步
- 播放、暂停、停止、精确 seek
- 播放器状态机

**第六阶段：优化**

- 用 RAII 把裸指针管起来
- 引用计数与拷贝开销
- CPU 和 GPU 方案对比
- 硬件解码
- 统计 FPS、丢帧率、CPU 占用

## 参考资料与一点复盘

官方文档版本很多，一定挑和自己本地库版本对得上的，不然函数签名对不上会浪费很多时间。

- [FFmpeg 官方 API 文档](https://ffmpeg.org/doxygen/trunk/)
- [官方代码示例](https://github.com/FFmpeg/FFmpeg/tree/master/doc/examples)
- [ffplay.c 源码](https://github.com/FFmpeg/FFmpeg/blob/master/fftools/ffplay.c)
- [官方文档总览](https://ffmpeg.org/documentation.html)

如果只挑一个看，我推荐 ffplay.c。它把解封装、解码、队列、同步全写在一份文件里，虽然风格偏 C，但逻辑完整，是理解播放器最直接的样本。

复盘下来，如果重新做一遍，我还是会从同一件小事开始：打开一个 MP4，把编码格式、分辨率、帧率、时长、采样率、声道数都打印出来，再顺手看看每个 Packet 的 PTS、DTS 和大小。这些信息看着琐碎，但当时调同步、调 seek 的时候，全靠它们判断问题出在哪。基础信息先摸清楚，后面能少踩一半的坑。
