---
title: FFmpeg 核心结构体
date: 2026-12-10 19:04:27
categories: [FFmpeg]
tags:
  - FFmpeg
  - 音视频
  - 播放器
  - C++
---

之前写过一篇《深入了解FFMPEG》，那篇是按库和概念铺开的。这篇换个视角，谈谈FFMPEG中的结构体。

真上手写播放器的时候，卡住人的往往不是“什么是解封装”这种问题，而是：这十几个结构体里面，哪个结构体的生命周期是需要我们管理的，哪些是不需要我们管理的。frame 调用 unref 画面怎么就花了。PTS 算出来明明是对的，时间轴却差了半秒。这些都不是看概念能解决的，得知道每个结构体在整条链路里坐哪个位置。

所以下面按数据从文件到屏幕的顺序走一遍，每个结构体四件事：管什么、哪些字段值得看、代码怎么写、哪里容易踩坑。不追求字段列全，只挑真是的业务场景中会用到的。

## 先看全景

| 结构体 | 管什么 | 重要程度 |
| --- | --- | --- |
| AVFormatContext | 一个媒体文件的全局上下文，负责解封装 | ★★★★★ |
| AVStream | 描述一路流（视频/音频/字幕） | ★★★★★ |
| AVCodecParameters | 这路流的编码参数 | ★★★★★ |
| AVCodec | 编解码器的静态描述 | ★★★★★ |
| AVCodecContext | 编解码器的运行实例 | ★★★★★ |
| AVPacket | 压缩数据包 | ★★★★★ |
| AVFrame | 解开的原始帧 | ★★★★★ |
| AVRational | 时间基、帧率 | ★★★★★ |
| SwsContext / SwrContext | 视频格式转换 / 音频重采样 | ★★★★ |
| AVBufferRef | 带引用计数的缓冲区 | ★★★★ |
| AVIOContext | 底层 IO | ★★★ |

{% asset_img overview.svg 会议录制文件：从解封装到显示的完整链路 %}

真正“流动”的数据只有两种：AVPacket 和 AVFrame。其他的要么是说明书（AVStream、AVCodecParameters、AVCodec），要么是运行环境（AVFormatContext、AVCodecContext）。这个区分很重要，后面所有关于“谁分配谁释放”的困惑，基本都是没分清这两类。

顺便澄清一个我当初搞混过的点：**AVStream 不会产生 AVPacket**。包是 `av_read_frame()` 从 AVFormatContext 里读出来的，AVStream 只负责描述“这条流长什么样”。

## AVFormatContext：一个文件一个

`libavformat` 里的头号角色。打开文件、探测流信息、读包，都靠它。它管的是“怎么把文件拆开”，不负责把 H.264 变成 YUV。

值得看的字段：

```cpp
const AVInputFormat *iformat;  // 输入封装格式
const AVOutputFormat *oformat; // 输出封装格式
AVIOContext *pb;               // 底层 IO
unsigned int nb_streams;       // 流数量
AVStream **streams;            // 流指针数组
int64_t duration;              // 微秒，可能未知
int64_t start_time;            // 微秒
int64_t bit_rate;              // bit/s
char *url;
AVDictionary *metadata;
```

| 成员变量 | 含义 |
| --- | --- |
| `iformat` / `oformat` | 输入、输出封装格式 |
| `pb` | 底层 IO 上下文，可以指向内存或网络 |
| `nb_streams` | 流数量 |
| `streams` | 流指针数组 |
| `duration` | 总时长，微秒 |
| `start_time` | 起始时间，微秒 |
| `bit_rate` | 总体码率 bit/s |
| `url` | 文件路径或 URL |
| `metadata` | 元数据 |

以会议录制文件 `meeting.mp4` 为例：Stream 0 是 H.264、1920×1080、30 FPS，Stream 1 是 AAC、48000 Hz 双声道，有时还会多一条字幕流。总体时长、码率这些信息由格式上下文统一给出。

`duration` 的单位容易记错，它用的是 `AV_TIME_BASE`，也就是 1/1000000 秒，即微秒。转秒要除以 `AV_TIME_BASE`，不是除以 1000。

标准打开流程：

```cpp
AVFormatContext *formatCtx = nullptr;
int ret = avformat_open_input(&formatCtx, "meeting.mp4", nullptr, nullptr);
if (ret < 0) return;

ret = avformat_find_stream_info(formatCtx, nullptr);
if (ret < 0) {
    avformat_close_input(&formatCtx);
    return;
}

if (formatCtx->duration != AV_NOPTS_VALUE) {
    double seconds = formatCtx->duration / (double)AV_TIME_BASE;
}

av_dump_format(formatCtx, 0, "meeting.mp4", 0);  // 调试时非常好用
avformat_close_input(&formatCtx);
```

两个坑。第一，`avformat_find_stream_info()` 失败也要 `avformat_close_input()`，不然前面打开的资源就漏了。第二，这个函数内部会试读一段数据来猜参数，本地文件没什么感觉，网络流上会明显卡一下；如果知道大概格式，可以调小 `probesize` 和 `max_analyze_duration` 来换启动速度。

## AVStream：一路流一份

一个 mp4 里有几路流，就有几个 AVStream。视频、音频、字幕各算一路，统一挂在 `formatCtx->streams` 数组里。

{% asset_img stream-tree.svg AVFormatContext 与媒体流的关系 %}

```cpp
int index;                     // 在 streams 数组里的下标
int id;
AVCodecParameters *codecpar;   // 编码参数
AVRational time_base;          // 这路流的时间基
int64_t start_time, duration, nb_frames;
AVRational avg_frame_rate, r_frame_rate;
AVDictionary *metadata;
```

| 成员变量 | 含义 |
| --- | --- |
| `index` | 流索引 |
| `codecpar` | 编码参数 |
| `time_base` | 流时间基 |
| `start_time` | 起始时间戳 |
| `duration` | 流持续时间，用流时间基 |
| `nb_frames` | 总帧数，0 可能表示未知 |
| `avg_frame_rate` | 平均帧率 |
| `r_frame_rate` | 推测的基础帧率 |

`nb_frames` 为 0 不代表流里没帧，很多封装格式根本不写这个字段。要总帧数，老老实实 `duration * avg_frame_rate` 估一个，或者自己数。`r_frame_rate` 是推测出来的基础帧率，跟平均帧率不一定相等。

找流有两条路。最土的是自己遍历，好处是能看清每一步：

```cpp
int videoStreamIndex = -1;
int audioStreamIndex = -1;
for (unsigned i = 0; i < formatCtx->nb_streams; ++i) {
    AVStream *stream = formatCtx->streams[i];
    if (stream->codecpar->codec_type == AVMEDIA_TYPE_VIDEO)
        videoStreamIndex = i;
    else if (stream->codecpar->codec_type == AVMEDIA_TYPE_AUDIO)
        audioStreamIndex = i;
}
```

更省事的是 `av_find_best_stream()`，它会考虑默认流标记和分辨率，比自己遍历靠谱：

```cpp
int videoStreamIndex = av_find_best_stream(
    formatCtx, AVMEDIA_TYPE_VIDEO, -1, -1, nullptr, 0);
int audioStreamIndex = av_find_best_stream(
    formatCtx, AVMEDIA_TYPE_AUDIO, -1, -1, nullptr, 0);
// 返回负数表示没找到，或者格式有问题
```

AVStream 归 AVFormatContext 管，`avformat_close_input()` 的时候一起没了。自己千万别 free。

## AVCodecParameters：给解码器的参数清单

它只描述“这路流是怎么编的”，不执行任何解码。字段和解码器要的输入基本一一对应：

```cpp
enum AVMediaType codec_type;
enum AVCodecID codec_id;
uint8_t *extradata;  // 编码额外配置，例如 AVC 配置记录
int extradata_size;
int format;          // 像素格式或采样格式，可能未知
int64_t bit_rate;
int width, height;
int sample_rate;
AVChannelLayout ch_layout;
int profile, level;
```

| 成员变量 | 含义 |
| --- | --- |
| `codec_type` | 媒体类型 |
| `codec_id` | 编码类型 |
| `extradata` | 额外编码配置，比如 SPS/PPS |
| `extradata_size` | 额外数据大小 |
| `format` | 像素格式或采样格式 |
| `width / height` | 视频分辨率 |
| `sample_rate` | 音频采样率 |
| `ch_layout` | 声道布局 |
| `profile / level` | 编码档次与级别 |

{% asset_img codecpar.svg 视频和音频的编码参数示例 %}

`extradata` 里装的是解码器初始化必须的那点东西，比如 H.264 的 SPS/PPS。它由 FFmpeg 解析出来，你只管用，不要手动改。

一个实用点：**查分辨率不需要打开解码器**，直接看 codecpar 就行。

```cpp
QSize WeAVCodecHandler::getMediaWidthHeight()
{
    if (!m_formatContext || m_videoStreamIndex < 0 ||
        m_videoStreamIndex >= static_cast<int>(m_formatContext->nb_streams))
        return QSize();
    auto *par = m_formatContext->streams[m_videoStreamIndex]->codecpar;
    return QSize(par->width, par->height);
}
```

不过播放中的实际分辨率要以 AVFrame 为准。有些流会中途切分辨率，codecpar 里的值只是第一帧的。

## AVCodec：编解码器的“类”

它更像一份注册表里的条目，描述“有这么一种实现”，没有状态，也不能直接拿来解码。

```cpp
const char *name;
const char *long_name;
enum AVMediaType type;
enum AVCodecID id;
int capabilities;
```

| 名字 | 用途 |
| --- | --- |
| h264 / hevc / aac | 内置软解，最稳 |
| libx264 / libx265 | 编码器，不是解码器 |
| h264_qsv / h264_cuvid | 硬件实现，取决于编译选项和机器 |

```cpp
const AVCodec *codec = avcodec_find_decoder(codecpar->codec_id);
// 或者按名字找：avcodec_find_decoder_by_name("h264")
```

AVCodec 是 FFmpeg 内部管理的全局对象，不需要也不应该释放。同一个 AVCodec 可以开出无数个 AVCodecContext，彼此互不影响。

{% asset_img codec-instances.svg 同一解码器实现可以创建多个运行实例 %}

## AVCodecContext：真正的解码实例

前面三个都是“描述”，到这儿才开始干活。解码状态、参考帧、线程池、硬件设备，全挂在它身上。

```cpp
const AVCodec *codec;
enum AVMediaType codec_type;
enum AVCodecID codec_id;
int64_t bit_rate;
int width, height;
enum AVPixelFormat pix_fmt;      // 解码输出格式，open2 之后才准
int sample_rate;
enum AVSampleFormat sample_fmt;
AVChannelLayout ch_layout;
AVRational time_base, pkt_timebase, framerate;
int thread_count, thread_type;
AVBufferRef *hw_device_ctx, *hw_frames_ctx;  // 硬解设备与帧池
```

| 成员变量 | 含义 |
| --- | --- |
| `codec` | 编解码器描述 |
| `width / height` | 分辨率 |
| `pix_fmt` | 像素格式 |
| `sample_rate` | 采样率 |
| `sample_fmt` | 采样格式 |
| `ch_layout` | 声道布局 |
| `pkt_timebase` | 输入包的时间基 |
| `thread_count` | 线程数量 |
| `thread_type` | 线程方式 |
| `hw_device_ctx` | 硬件设备上下文 |
| `hw_frames_ctx` | 硬件帧上下文 |

这三个结构体的分工可以这么理解：

{% asset_img codec-triangle.svg 三个 Codec 结构体的关系 %}

初始化是固定四步，顺序不能乱：

```cpp
AVStream *stream = formatCtx->streams[videoStreamIndex];
const AVCodec *codec = avcodec_find_decoder(stream->codecpar->codec_id);
if (!codec) return -1;

AVCodecContext *codecCtx = avcodec_alloc_context3(codec);
if (!codecCtx) return -1;

int ret = avcodec_parameters_to_context(codecCtx, stream->codecpar);
if (ret < 0) {
    avcodec_free_context(&codecCtx);
    return ret;
}

codecCtx->pkt_timebase = stream->time_base;  // 很容易忘
codecCtx->thread_count = 0;                  // 0 = 自动选线程数

ret = avcodec_open2(codecCtx, codec, nullptr);
if (ret < 0) {
    avcodec_free_context(&codecCtx);
    return ret;
}
```

`pkt_timebase` 这行特别容易漏。不设的话，某些流解出来的帧时间戳会莫名其妙，或者日志里刷 “invalid pts” 的警告。它的意思是“我喂给你的包用的是这个时间基”，跟输出的 time_base 不是一回事。

`thread_count = 0` 让 FFmpeg 按 CPU 核数自己定，比手写 `std::thread::hardware_concurrency()` 稳妥。如果要帧级多线程，还得设 `thread_type`，但注意帧级多线程会引入额外延迟，做实时播放时未必划算。

## AVPacket：压缩数据的最小单位

`av_read_frame()` 一次给你一个包，包上带着 `stream_index`，告诉你这是哪一路的。

```cpp
AVBufferRef *buf;
uint8_t *data;        // 压缩数据
int size;
int64_t pts, dts, duration;
int stream_index, flags;
int64_t pos;          // 文件里的字节偏移，可能未知
```

| 成员变量 | 含义 |
| --- | --- |
| `data` | 压缩数据指针 |
| `size` | 字节数 |
| `stream_index` | 流索引 |
| `pts` | 显示时间戳 |
| `dts` | 解码时间戳 |
| `duration` | 包持续时间 |
| `flags` | 关键帧等标记 |
| `pos` | 文件位置 |
| `buf` | 引用计数缓冲区 |

读包分发的基本套路：

```cpp
AVPacket *packet = av_packet_alloc();
if (!packet) return;

while (av_read_frame(formatCtx, packet) >= 0) {
    if (packet->stream_index == videoStreamIndex) {
        // 送视频解码器
    } else if (packet->stream_index == audioStreamIndex) {
        // 送音频解码器
    }
    bool key = (packet->flags & AV_PKT_FLAG_KEY) != 0;
    av_packet_unref(packet);   // 每轮必须调
}
av_packet_free(&packet);
```

`av_packet_unref()` 忘了调，内存会一路涨，而且涨得很隐蔽——因为包本身不大，得跑几分钟才看得出来。循环里复用同一个 packet 对象是标准做法，unref 之后它会重置，下次 `av_read_frame()` 直接往里填。

{% asset_img packet-order.svg 音视频包在文件里是交错存放的 %}

文件里是 V0、A0、A1、V1 这样交错的，`av_read_frame()` 不区分类型，读出来之后靠 `stream_index` 分流：

{% asset_img packet-dispatch.svg 交错数据包按 stream_index 分发 %}

关键帧的判断就一行，Seek 的时候用得上：

```cpp
bool isKeyFrame = (packet->flags & AV_PKT_FLAG_KEY) != 0;
```

注意别默认“一个包出一帧”。解码器可能一个包出零帧（还在攒参考帧），也可能出一个或多个（B 帧重排、某些封装把多帧塞一个包）。这个假设一旦写进代码，后面同步逻辑基本要重写。

## AVFrame：解开的原始数据

到这一步才是能直接画的东西：视频是 YUV/RGB，音频是 PCM。硬件解码时，帧里可能只是一份 GPU 表面的引用。

```cpp
uint8_t *data[8];          // 各平面指针
int linesize[8];           // 每行字节数，注意不是像素数
uint8_t **extended_data;   // 音频多声道时用它
int width, height, format;
enum AVPictureType pict_type;
int64_t pts, best_effort_timestamp;
int nb_samples, sample_rate;
AVChannelLayout ch_layout;
AVBufferRef *buf[8];       // 数据真正的归属
```

| 成员变量 | 含义 |
| --- | --- |
| `data` | 各平面指针 |
| `linesize` | 视频行跨度，或音频缓冲区大小 |
| `extended_data` | 扩展数据指针，多声道音频用它 |
| `width / height` | 实际帧分辨率 |
| `format` | 像素或采样格式 |
| `pict_type` | 图像类型（I/P/B） |
| `pts` | 显示时间戳 |
| `best_effort_timestamp` | 估算的显示时间戳 |
| `nb_samples` | 每声道采样数量 |
| `sample_rate` | 采样率 |
| `buf` | 引用计数缓冲区 |

### YUV420P 在内存里长什么样

{% asset_img yuv-layout.svg YUV420P 的三个平面 %}

1080P 的 8 bit YUV420P：Y 平面 1920×1080，2,073,600 字节；U、V 各 960×540，各 518,400 字节。加起来约 2.97 MiB。这就是为什么 1080P 视频解码后一帧将近 3 MB，一秒钟 30 帧就是 90 MB 的吞吐量——不做零拷贝，光 memcpy 就能把 CPU 吃满。

```cpp
uint8_t *y = frame->data[0];
uint8_t *u = frame->data[1];
uint8_t *v = frame->data[2];
int yStride = frame->linesize[0];
int uStride = frame->linesize[1];
int vStride = frame->linesize[2];
```

### linesize 为什么不是 width

{% asset_img linesize.svg 每行后面可能有填充，linesize 比 width 大 %}

FFmpeg 分配内存时会按 SIMD 对齐（通常 32 或 64 字节），所以每行末尾会补几个字节。上图里有效宽度是 6，实际行跨度是 8，最后两格是填充，内容是垃圾。

```cpp
// 8 bit YUV420P 的 Y 平面，取第 row 行第 col 列
uint8_t pixel = frame->data[0][row * frame->linesize[0] + col];
// 写成 row * width + col 就错位了
```

往 OpenGL 传纹理时这个问题会放大。三种处理方式：支持的话设 `GL_UNPACK_ROW_LENGTH = linesize`（单位是像素，不是字节，8 bit 时才等价），或者逐行 `glTexSubImage2D`，或者干脆先拷到紧凑缓冲区。`GL_UNPACK_ALIGNMENT` 默认是 4，宽度不是 4 的倍数时也要注意。

还有一种情况：`linesize` 可能是负数。某些解码器输出上下翻转的图像，此时 data 指向最后一行。上传纹理时要么处理符号，要么在 shader 里翻 UV。

音频这边字段不一样，主要看 `nb_samples`（这一帧有多少个采样点）、`sample_rate`、`ch_layout`。planar 格式下 `extended_data[0]`、`extended_data[1]` 分别是左右声道；packed 格式下都在 `data[0]` 里交错。`data` 和 `extended_data` 在声道数 ≤ 8 时指向同一块，超过 8 就必须用 `extended_data`。

### AVPacket 和 AVFrame 差在哪

| AVPacket | AVFrame |
| --- | --- |
| 压缩的 H.264/AAC 数据 | 原始 YUV/PCM 数据 |
| 通常更小，10 KB 量级 | 通常更大，1080P 一帧近 3 MB |
| 带 PTS/DTS | 带 PTS / best_effort_timestamp |

{% asset_img packet-frame.svg 从压缩包到原始帧 %}

## AVRational：所有时间戳的尺子

```cpp
typedef struct AVRational {
    int num;  // 分子
    int den;  // 分母
} AVRational;
```

实际时间（秒）= PTS × num / den。同一个 2 秒，在不同时间基下 PTS 完全不同：

| 时间基 | PTS | 实际时间 |
| --- | --- | --- |
| 1/90000 | 180000 | 2 秒 |
| 1/48000 | 96000 | 2 秒 |
| 1/1000 | 2000 | 2 秒 |

所以**不能直接比较两路流的原始 PTS**。视频流常见 1/90000，音频流常见 1/sample_rate，数字差着几个数量级。

```cpp
if (packet->pts != AV_NOPTS_VALUE) {
    double seconds = packet->pts * av_q2d(stream->time_base);
    int64_t ms = av_rescale_q(packet->pts,
        stream->time_base, AVRational{1, 1000});
}
```

`av_rescale_q()` 用整数运算做换算，比先转 double 再转回来精度好，做进度条、做 seek 都用它。播放进度还要减掉 `start_time`，有些录制文件不是从 0 开始的。

### PTS 和 DTS 差在哪

PTS 是显示时间，DTS 是解码时间。有 B 帧的时候，解码顺序和显示顺序不一样：

```text
显示顺序：I0  B1  B2  P3
解码顺序：I0  P3  B1  B2
```

B1、B2 要参考后面的 P3，所以 P3 得先解出来。这就是为什么调度画面时必须用解码后帧上的 PTS（`best_effort_timestamp` 更稳），而不是包的 DTS。

## SwsContext：YUV 转 RGB

用 QImage 或 QLabel 显示时绕不开它，因为 Qt 不认 YUV420P。它属于 libswscale，既能转像素格式，也能顺便缩放。

```cpp
SwsContext *swsCtx = sws_getContext(
    width, height, AV_PIX_FMT_YUV420P,
    width, height, AV_PIX_FMT_RGB24,
    SWS_BILINEAR, nullptr, nullptr, nullptr);
if (!swsCtx) return;

// dstFrame 的缓冲要自己分配，av_frame_get_buffer 最省事
sws_scale(swsCtx, srcFrame->data, srcFrame->linesize,
    0, srcFrame->height, dstFrame->data, dstFrame->linesize);

sws_freeContext(swsCtx);
swsCtx = nullptr;
```

`sws_scale` 的 `srcSliceH` 传 `frame->height` 表示整帧，传小一点可以分片处理，做多线程转换时有用。目标缓冲区的大小按 `av_image_get_buffer_size()` 算，别自己拍脑袋乘 3。

| 渲染方案 | 是否需要软件 YUV→RGB |
| --- | --- |
| QImage / QLabel | 通常需要 |
| OpenGL Shader | 通常不需要 |
| 硬件帧直接渲染 | 取决于互操作方案 |

如果渲染走 OpenGL，YUV 三个平面直接上传，在 fragment shader 里做矩阵变换，就不需要 sws 了，还省掉一次全帧拷贝。但色彩范围要对上：limited range（16-235）和 full range（0-255）搞错，画面不是发灰就是死黑。这个参数在 `AVFrame` 的 `color_range` 里，也可能在 codecpar 的 `color_range` 里。

## SwrContext：音频重采样

解码出来的 PCM 不一定能直接喂给声卡。采样率、采样格式、声道数、planar/packed，任何一个对不上都要转。它属于 libswresample。

```text
44100 Hz / FLTP / 双声道  →  SwrContext  →  48000 Hz / S16 / 双声道
```

```cpp
SwrContext *swr = nullptr;
AVChannelLayout outLayout = AV_CHANNEL_LAYOUT_STEREO;
swr_alloc_set_opts2(&swr,
    &outLayout, AV_SAMPLE_FMT_S16, 48000,   // 输出
    &inLayout,  AV_SAMPLE_FMT_FLTP, 44100,  // 输入
    0, nullptr);
swr_init(swr);
```

planar 和 packed 的区别值得单独记一下：

```text
Planar（FLTP）：          Packed（S16）：
data[0]: L0 L1 L2 L3      data[0]: L0 R0 L1 R1 L2 R2 L3 R3
data[1]: R0 R1 R2 R3
```

Qt 的 `QAudioSink` 一般要 packed，所以输出格式填 `S16` 或 `F32`；解码器给的 FLTP 是 planar，正好让 swr 一起转了。

常用 API 就五个：`swr_alloc_set_opts2()`、`swr_init()`、`swr_convert()`、`swr_get_delay()`、`swr_free()`。重采样本身有延迟，`swr_get_delay()` 能查出来，做音视频同步时要把这部分算进音频时钟，不然会越播越偏。另外输出格式最好跟 `QAudioSink` 协商出来的 `QAudioFormat` 完全一致，少转一次是一次的性能，也少一层出错的余地。

## AVBufferRef：引用计数

FFmpeg 里几乎所有大块数据都挂在 `AVBufferRef` 上，靠引用计数决定什么时候真正释放。一帧 YUV 在解码线程、帧队列、渲染线程之间传，只要不动数据，就只是加一个引用。

{% asset_img refcount.svg 三个持有者共享同一块内存 %}

最容易写错的地方是“入队之后又 unref 了原帧”：

```cpp
// 错的：队列里存的是指针，帧一 unref 数据就没了
frameQueue.push(frame);
av_frame_unref(frame);

// 对的：clone 出一个独立的 AVFrame 对象，共享底层数据
AVFrame *newFrame = av_frame_clone(frame);
if (newFrame) {
    frameQueue.push(newFrame);
}
av_frame_unref(frame);
// 消费端用完：av_frame_free(&newFrame);
```

`av_frame_clone()` 只复制 AVFrame 这个结构体和其中的引用，像素数据不复制。真正回收发生在最后一个引用 unref 的时候。队列本身仍然要线程安全，入队失败时也得把所有权正确释放掉。

常用的几个：

```text
av_buffer_ref()        av_buffer_unref()
av_packet_ref()        av_packet_unref()      av_packet_move_ref()
av_frame_ref()         av_frame_unref()       av_frame_move_ref()   av_frame_clone()
```

`move_ref` 是零拷贝转移所有权：把引用挪过去，源对象置空，比 ref + unref 少一次计数操作。入队这种“我以后不管了”的场景用它更合适。

还有一点得记住：**引用计数不是线程安全**。它只保证数据不会被提前释放，不保证你读的时候别人没在写。队列本身还是得加锁或用无锁队列。

## 完整解码流程

把前面拼起来。这里是已经初始化好 formatCtx、codecCtx 和 videoStreamIndex 之后的单线程版本，只演示解码循环，不含播放时钟和同步。

{% asset_img decode-calls.svg 解码 API 的调用顺序 %}

```cpp
AVPacket *packet = av_packet_alloc();
AVFrame *frame = av_frame_alloc();
if (!packet || !frame) {
    av_packet_free(&packet);
    av_frame_free(&frame);
    return;
}

auto receiveFrames = [&]() -> int {
    while (true) {
        int ret = avcodec_receive_frame(codecCtx, frame);
        if (ret < 0) return ret;          // EAGAIN 或 EOF
        // renderFrame(frame);
        av_frame_unref(frame);
    }
};

int readRet = 0;
bool decodeOk = true;
while ((readRet = av_read_frame(formatCtx, packet)) >= 0) {
    if (packet->stream_index != videoStreamIndex) {
        av_packet_unref(packet);
        continue;
    }
    int ret = avcodec_send_packet(codecCtx, packet);
    if (ret == AVERROR(EAGAIN)) {
        // 解码器还堵着，先把帧收干净再重发
        ret = receiveFrames();
        if (ret == AVERROR(EAGAIN))
            ret = avcodec_send_packet(codecCtx, packet);
    }
    av_packet_unref(packet);
    if (ret < 0) { decodeOk = false; break; }

    ret = receiveFrames();
    if (ret != AVERROR(EAGAIN) && ret != AVERROR_EOF) {
        decodeOk = false;
        break;
    }
}

// 文件正常读完：送一个空包把延迟帧排出来
if (decodeOk && readRet == AVERROR_EOF) {
    if (avcodec_send_packet(codecCtx, nullptr) >= 0)
        receiveFrames();
}
av_frame_free(&frame);
av_packet_free(&packet);
```

`send`/`receive` 这对 API 的核心就一句话：两边都可能返回 `EAGAIN`，返回了就切到另一边去操作。不要写成“发一个包必须收一个帧”，那样在 B 帧和延迟帧面前一定会卡住。

`avcodec_send_packet(codecCtx, nullptr)` 是“我不再发包了”，解码器会把内部攒的帧全吐出来。这个调用在文件结束和 seek 前都用得上。

Seek 之后记得 `avcodec_flush_buffers(codecCtx)`，把参考帧和延迟帧清掉，否则会解出上一段的画面。队列里的旧帧也要一起清，不然 seek 完了先看到的是几帧旧画面。

## 谁分配，谁释放

这张表基本能解决 80% 的泄漏问题：

| 结构体 | 从哪来 | 怎么释放 |
| --- | --- | --- |
| AVFormatContext | `avformat_open_input()` | `avformat_close_input()` |
| AVStream | `formatCtx->streams[i]` | 跟着 FormatContext 走 |
| AVCodecParameters | `stream->codecpar` | 跟着 Stream 走；独立创建才 `avcodec_parameters_free()` |
| AVCodec | `avcodec_find_decoder()` | 不用释放 |
| AVCodecContext | `avcodec_alloc_context3()` | `avcodec_free_context()` |
| AVPacket | `av_packet_alloc()` | `av_packet_free()` |
| AVFrame | `av_frame_alloc()` | `av_frame_free()` |
| SwsContext | `sws_getContext()` | `sws_freeContext()` |
| SwrContext | `swr_alloc()` 系列 | `swr_free()` |
| AVBufferRef | `av_buffer_ref()` 等 | `av_buffer_unref()` |

`unref` 和 `free` 的区别要分清：unref 只放掉当前对象持有的那份数据，对象本身还在，可以继续复用；free 是连对象一起销毁，并把指针置空。

```cpp
av_packet_unref(packet);  // 释放引用，保留对象
av_packet_free(&packet);  // 释放对象并置空

av_frame_unref(frame);
av_frame_free(&frame);
```

循环解码时 packet 和 frame 都是 alloc 一次、unref 无数次、最后 free 一次。另外 `free_context` 这类函数传的是二级指针，调用后原指针会被置成 nullptr，所以别写成 `avcodec_free_context(codecCtx)`，编译都过不了。

## 落到项目里

一开始不用急着上多线程。我当时的做法是把这些都塞进一个 Handler，先跑通“打开—解码—显示”，确认每一步的返回值和时间戳都对，再拆线程。类大概长这样：

```cpp
class WeAVCodecHandler {
public:
    WeAVCodecHandler();
    ~WeAVCodecHandler();
    void setVideoFilePath(const QString &path);
    QString getVideoFilePath();
    QSize getMediaWidthHeight();
    int initVideoCodec();
    void uninitVideoCodec();
private:
    QString m_videoFilePath;
    AVFormatContext *m_formatContext = nullptr;
    AVCodecContext *m_videoCodecContext = nullptr;
    AVCodecContext *m_audioCodecContext = nullptr;
    int m_videoStreamIndex = -1;
    int m_audioStreamIndex = -1;
    AVPacket *m_packet = nullptr;
    AVFrame *m_videoFrame = nullptr;
    AVFrame *m_audioFrame = nullptr;
    SwsContext *m_swsContext = nullptr;
    SwrContext *m_swrContext = nullptr;
};
```

跑通之后再拆。拆完的结构大概是：

{% asset_img player-arch.svg 多线程会议播放器架构 %}

几个原则：

- 每个 AVCodecContext 只在一个线程里用，别共享。
- 队列要有上限。无界队列在解码快于渲染时会把内存吃光，1080P 一帧 3 MB，堆几百帧就是 GB 级。
- 队列里放 AVFrame 指针，入队用 `av_frame_move_ref()`，出队的一方负责 free。
- 时钟只有一份，视频和音频都对着它等或丢，不要各自算各自的。

## 学习顺序

如果刚开始接触，建议按这个顺序推，每步都能看到东西，不容易半途放弃：

| 阶段 | 重点结构体 | 做到什么程度算过 |
| --- | --- | --- |
| 1 文件解析 | AVFormatContext / AVStream / AVCodecParameters | 打印出时长、分辨率、帧率、编码格式 |
| 2 视频解码 | AVCodec / AVCodecContext / AVPacket / AVFrame | 把 H.264 解成 YUV，存成一张图 |
| 3 视频渲染 | AVFrame / SwsContext | Qt 或 OpenGL 能显示，stride 正确 |
| 4 音频播放 | AVFrame / SwrContext | AAC 转 PCM，能出声 |
| 5 音视频同步 | AVRational / PTS / DTS | 播放、暂停、seek、倍速都正常 |
| 6 性能优化 | AVBufferRef / AVCodecContext | 多线程、有界队列、硬解、少拷贝 |

第 5 步是分水岭。前面几步照着文档抄也能跑，到同步就开始考验对时间基和生命周期的理解：seek 时队列怎么清、时钟怎么重置、flush 之后第一帧的 PTS 从哪算。这些问题没有标准答案，只能自己踩一遍。

先理解七个核心结构体的关系，再啃时间戳、引用计数和播放器架构。结构体本身不难记，字段查文档就行；真正拉开差距的是三件事——时间戳换算、资源生命周期、seek 之后的状态恢复。把这三样理顺，剩下的都是工程量。

---

参考：[FFmpeg Doxygen](https://ffmpeg.org/doxygen/trunk/) · [官方 demuxing_decoding 示例](https://ffmpeg.org/doxygen/trunk/demuxing__decoding_8c.html)

文中字段是教学用的简化摘录，代码是示例，没有在你的项目里编译验证过，具体以本地 FFmpeg 版本为准。Qt 音频部分用的是 Qt 6 的命名（`QAudioSink`），5.1 之后声道统一用 `AVChannelLayout`，更早的版本还是 `channel_layout` + `channels`。
