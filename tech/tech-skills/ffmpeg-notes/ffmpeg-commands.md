---
title: ffmpeg 命令
notebook: 专业技能
section: ffmpeg
source: OneNote 本地全文索引导出
---

# ffmpeg 命令

> **一句话**：ffmpeg 的所有命令都是「**输入 → 解码 → 滤镜/处理 → 编码 → 输出**」这条流水线的参数化描述；`-c copy`（不重新编码）最快但只能换容器，`-vf`/`-af` 改画面/声音必须重编码。

ffmpeg 命令

## 零、先看图：ffmpeg 的处理流水线

### 0.1 从输入到输出

```mermaid
flowchart TD
    A[输入 -i 文件/URL] --> B[解封装 demuxer<br/>按容器拆出音视频流/字幕流]
    B --> C[解码 decoder<br/>把压缩码流还原成原始帧]
    C --> D{需要处理吗?}
    D -->|不需要，用 -c copy| E[跳过解码与编码<br/>直接复制码流]
    D -->|需要| F[滤镜图 filtergraph]
    F --> F1[-vf 视频滤镜<br/>转码/缩放/水印/旋转/倒放]
    F --> F2[-af 音频滤镜<br/>变速/倒放/混音/音量]
    F1 --> G[编码 encoder<br/>libx264/libmp3lame/aac...]
    F2 --> G
    E --> H[封装 muxer -f<br/>mp4/mkv/ts/flv/mpegts]
    G --> H
    H --> I[输出文件]
    C -.->|只用 -vn / -an| J[丢弃某一路流]
    J --> H
```

图解说明：

- 流水线有两条路径：**`-c copy` 快路径**（解封装后直接重新封装，不解码不编码，速度极快、无画质损失）与**滤镜慢路径**（必须完整解码 → 处理 → 重新编码）。
- 能不能用快路径，取决于**你是否要改内容**：只换容器（mp4→mkv）、只剪不精确的片段、只抽流，都可以用 copy；一旦要缩放、加水印、旋转、变速、倒放，就必须重编码。
- `-vn` / `-an` 是"丢弃某一路流"：`-vn` 不处理视频（常用于抽音频），`-an` 不处理音频（常用于抽视频或去音轨）。
- 滤镜分视频（`-vf`）与音频（`-af`），复杂的多输入合成（水印、画中画、hstack）用 `-filter_complex`。

### 0.2 copy 与重编码的对照

| 维度 | `-c copy` / `-vcodec copy -acodec copy` | 重新编码（指定 `-vcodec`/`-acodec`） |
| --- | --- | --- |
| 速度 | 极快（不碰像素） | 慢，取决于编码器与分辨率 |
| 画质 | 无损（码流原样保留） | 有损（取决于码率/CRF） |
| 能否换容器 | 能（只要编码与容器兼容） | 能 |
| 能否缩放/水印/旋转 | **不能** | 能 |
| 能否变速/倒放 | 不能 | 能 |
| 剪切精度 | 只能落在关键帧上（可能黑屏/不准） | 精确到帧 |
| 典型命令 | `ffmpeg -i a.mkv -c copy out.mp4` | `ffmpeg -i a.mp4 -vf scale=640:-1 out.mp4` |

图解说明（读表要点）：

- "能换容器"不等于"随便换"：编码格式必须被目标容器支持（例如把 H.264 码流塞进只支持 MPEG-2 的容器就会失败）。
- 剪切场景里 `-c copy` 只能落在**关键帧（I 帧）**上，所以会出现"第一帧黑屏"或"切点略偏"；把 `-ss` 放在 `-i` **之前**可以缓解（更准、更快），但仍有微小误差。
- 画质损失只在重编码时发生，因此"能 copy 就 copy"是基本原则。
- `-c copy` 与 `-c:v copy -c:a copy` 等价，写全更直观。

### 0.3 通用参数速查

| 参数 | 作用 | 备注 |
| --- | --- | --- |
| `-i` | 指定输入 | 可重复使用多次表示多输入 |
| `-f` | 指定输出格式（封装） | 如 `-f mp4`、`-f mpegts`、`-f image2`、`-f flv` |
| `-y` | 覆盖已有输出文件 | 不加会交互询问，脚本里必加 |
| `-ss` | 起始时间 | 放在 `-i` **前** = 先定位（快、较准）；放在后 = 解码后裁（慢、精确） |
| `-t` | 持续时长 | 与 `-ss` 配合做剪切 |
| `-to` | 结束时间 | 与 `-ss` 配合 |
| `-map` | 选择/映射输入流 | `-map 0` 表示保留全部流；`-map 0:v` 只取视频 |
| `-c` / `-codec` | 编解码器 | `copy` = 不重编码；也可写具体编码器名 |
| `-vn` / `-an` | 丢弃视频 / 丢弃音频 | 抽流、去音轨 |
| `-sn` | 丢弃字幕 | |
| `-metadata` | 写入元数据 | 如 `-metadata:s:v rotate="90"` |
| `-movflags +faststart` | 把 moov 提到文件头 | 网页播放/边下边播必需 |
| `-bsf:a aac_adtstoasc` | 码流过滤器 | m3u8/ts 转 mp4 时让 AAC 码流符合 mp4 封装要求 |

图解说明：

- `-ss` 的**位置**是 ffmpeg 最容易搞错也最影响体验的参数：前置时 ffmpeg 直接跳到最近关键帧再解码少量数据，速度快；后置时要把前面全部解码一遍，精确但慢。
- `-map` 是"多输入/多流"场景的枢纽：不写默认只取各输入的第一路视频+第一路音频，这也是"合并后只保留 input1 音频"的原因。
- `-movflags +faststart` 不改变画质，只调整 mp4 的索引位置，让播放器可以边下边播——发到网上的视频强烈建议加。
- `-bsf:a aac_adtstoasc` 是 ts/m3u8 转 mp4 的常见伴侣，缺少它可能报 AAC 码流格式不兼容。

### 0.4 视频参数与音频参数

```text
视频参数
  -b:v / -b      视频码率，如 640k、200k；不加时由编码器按 CRF 或默认码率决定
  -r             帧率，如 25；也可用于抽帧频率（-r 1 表示每秒取 1 帧）
  -s             画面尺寸，如 176x144、350x240；也可用 -vf scale=宽:高
  -aspect        画面宽高比，如 16:9、4:3
  -vcodec / -c:v 视频编码器；copy 表示不重编码
  -vn            不处理视频（丢弃视频流）
  -crf           恒定质量因子（libx264 等），数值越小画质越高、体积越大

音频参数
  -ar            采样率，如 8000、22050、44100
  -ac            声道数，如 1（单声道）、2（立体声）
  -ab / -b:a     音频码率，如 32、64、128
  -acodec / -c:a 音频编码器；copy 表示不重编码
  -an            不处理音频（丢弃音频流）
  -af            音频滤镜，如 atempo=2、areverse

常见编码器名
  视频：libx264、libx265、h263、mpeg4、xvid、copy
  音频：aac、libmp3lame、mp3、copy
```

图解说明：

- `-b`、`-vcodec`、`-acodec` 是老写法，`-c:v`、`-c:a`、`-b:v`、`-b:a` 是更明确的写法，两者等价，新脚本建议用后者。
- `-r` 有两种语义：作为输出参数是"输出帧率"，配合 `-f image2` 时则是"抽帧频率"（本篇"提取图片"命令就靠它）。
- `-crf`（恒定质量）与 `-b`（固定码率）是两种码控思路：前者更省事且质量更稳，后者适合有明确带宽限制的场景。
- 抽音频时务必同时加 `-vn`；抽视频时务必同时加 `-an`，否则会多一路流出来。

### 0.5 滤镜链的写法

```text
简单单输入滤镜（-vf / -af，一条链）
    -vf hflip                          水平翻转
    -vf vflip                          垂直翻转
    -vf transpose=1                    顺时针旋转 90°
    -vf reverse                        视频倒放
    -af areverse                       音频倒放
    -af atempo=2                       音频变速（不改变音调），范围约 0.25~4
    -vf "scale=640:-1"                 缩放，-1 表示按比例自动算高

多输入合成（-filter_complex，用标签连接）
    -filter_complex "[0:v][1:v]overlay=10:10"          视频叠加图片水印
    -filter_complex "[0:v]reverse[v]" -map "[v]"       滤镜输出单独打标签再映射
    -lavfi hstack / vstack                            横排 / 竖排合并
    -lavfi hstack=inputs=3                             三个视频横排

老写法（movie 滤镜加载外部图片）
    -vf "movie=logo.png [logo]; [in][logo] overlay=10:10:1 [out]"
```

图解说明：

- 单输入用 `-vf`/`-af`（是一条链，可多个滤镜用逗号连接）；多输入必须用 `-filter_complex` 并用 `[标签]` 显式接线。
- `-filter_complex` 的输出标签需要用 `-map "[v]"` 显式映射到输出，否则容易"滤镜算完了但没写进文件"。
- `atempo` 是**保持音调**的变速（范围约 0.25~4）；`setpts=PTS/2` 改的是时间戳，两者配合才能音画同步加速。
- `hstack`（横向/左右，"川"字形）与 `vstack`（竖向/上下，"三"字形）是多视频合拍的核心滤镜，注意默认只保留第一个输入的音频。

### 0.6 常见坑速查

| 现象 | 常见原因 | 处理 |
| --- | --- | --- |
| 剪出来的视频第一帧黑屏 | `-c copy` 剪切只能落在关键帧 | 把 `-ss` 移到 `-i` 之前，或重新编码 |
| 加速后音画不同步 | 只改了视频时间戳 | 视频 `-vf setpts=PTS/2` 配音频 `-af atempo=2` |
| 合并后只有一个视频的音频 | hstack/vstack 默认只保留第一路音频 | 单独抽音频、`amerge` 混音后再合回去 |
| 输出文件比预期大很多 | 码率/CRF 过高 | 用 `-crf` 或显式 `-b:v` 控制 |
| 网页视频不能边下边播 | mp4 索引在文件尾 | 加 `-movflags +faststart` |
| m3u8 转 mp4 报错 | AAC 码流格式不兼容 mp4 | 加 `-bsf:a aac_adtstoasc` |
| 改扩展名"转格式"失败 | copy 只换容器不换编码 | 目标容器不支持该编码时必须重编码 |
| 找不到编码器 | 编译时未启用该编码器 | 用 `ffmpeg -encoders` 查可用编码器 |
| 中文文字水印乱码 | 字体文件不含该字符 | 指定含中文的字体文件 `-vf drawtext=fontfile=...` |
| 命令卡住不动 | 输出覆盖确认/等待 stdin | 加 `-y`，并确认输入不是交互式设备 |

图解说明（读表要点）：

- 前两行（剪切黑屏、加速不同步）是**参数位置与配对**问题，改命令即可，不需要换工具。
- "合并后只有一个音频"不是 bug 而是滤镜默认行为，需要显式做音频合并（见本篇第九节的三步法）。
- `-movflags +faststart` 与 `-bsf:a aac_adtstoasc` 是两个"不改变画质却常被漏掉"的参数，前者管播放体验、后者管封装兼容。
- 排查编码器问题用 `ffmpeg -encoders`（看有哪些编码器）与 `ffmpeg -formats`（看支持哪些容器），比猜命令快得多。



一、获取视频信息

ffmpeg -i video.avi　//查看本地的视频信息

ffmpeg -i http://static.tripbe.com/videofiles/20121214/9533522808.f4v.mp4 //查看远程http视频信息

二、分离视频音频流

ffmpeg -i input_file -vcodec copy -an output_file_video　　//分离视频流

ffmpeg -i input_file -acodec copy -vn output_file_audio　　//分离音频流

ffmpeg -i input.mp4 -an output.mp4 //去掉视频中的音频

ffmpeg -i test.avi -vcodec copy -an output.avi //去掉视频中的音频

三、视频转码相关

ffmpeg -i test.ts -acodec copy -vcodec copy -f mp4 output.mp4//ts视频流转mp4

ffmpeg -i test.h264 -vcodec copy -f mpegts output.ts//h264视频转ts视频流

ffmpeg -i test.h264 -vcodec copy -f mp4 output.mp4//h264视频转mp4

ffmpeg -i test.mp4 -b:v 640k output.flv //mp4转flv

ffmpeg -i test.mp4 -acodec copy -vcodec copy -f flv output.flv //mp4转flv

ffmpeg -i test.flv -b:v 640k output.mp4 //flv转mp4

ffmpeg -i test.mp4 -s 176x144 -vcodec h263 -r 25 -b 12200 -ab 12200 -ac 1 -ar 8000 output.3gp //mp4转3gp

ffmpeg -i test.avi -s aqif -vcodec -acodec mp3 -ac 1 -ar 8000 -r 25 -ab 32 -y output.3gp //avi转3gp

ffmpeg -i test.3gp -f avi -vcodec xvid -acodec mp3 -ar 22050 output.avi //3gp转flv

ffmpeg -i test.flv -s 176x144 -vcodec h263 -r 25 -b 200 -ab 64 -acodec mp3 -ac 1 -ar 8000 output.3gp //flv转3gp

ffmpeg -i test.mp4 output.avi //mp4转avi

ffmpeg -i test.flv -vcodec h264 -r 25 -b 200 -ab 128 -acodec mp3 -ac 2 -ar 44100 output.mp4 //flv转mp4

ffmpeg -i test.mp4 -c:v libx264 -ar 22050 -crf 28 output.flv //mp4转flv

ffmpeg -i test.avi -c copy -map 0 output.mp4 //avi转mp4

ffmpeg -i  http://vfile1.grtn.cn/2018/1542/0254/3368/154202543368.ssm/154202543368.m3u8 -c copy -bsf:a aac_adtstoasc -movflags +faststart test.mp4 //m3u8转mp4

ffmpeg -i test.mkv -y -vcodec copy -acodec copy output.mp4 //mkv转mp4

ffmpeg -i test.mkv -vcodec copy -acodec copy output.avi //mkv转avi

四、图像处理相关

ffmpeg –i test.mp4 -y -f image2 -ss 8 -t 0.001 -s 350x240 testImage.jpg //截取指定时间的缩略图，-ss后跟的时间单位是秒

ffmpeg -i input.mp4 -vf "movie=logo.png [logo]; [in][logo] overlay=10:10:1 [out]" output.mp4//添加图片水印

ffmpeg -i input.mp4 -i logo.png -filter_complex overlay test1.mp4//添加图片水印

ffmpeg –i input.mp4 -acodec copy-vcodec copy -vf "movie=test.png[watermark];[in][watermark]overlay=10:10:1[out]" output.mp4//添加图片水印

ffmpeg -y -i test2.mp4 -ignore_loop 0 -i test.gif -filter_complex overlay=0:H-h test_out2.mp4//添加GIF

ffmpeg -i input.flv -vf "drawtext=fontfile=simhei.ttf: text='抖音':x=100:y=10:fontsize=24:fontcolor=yellow:shadowy=2" drawtext.mp4//添加文字水印

五、视频方向处理相关

ffmpeg -i test.mp4 -metadata:s:v rotate="90" -codec copy out.mp4//旋转90°

ffmpeg -i test.mp4 -vf "transpose=1" out.mp4//顺时针旋转90°

ffmpeg -i test.mp4 -vf "transpose=2" out.mp4//逆时针旋转90°

ffmpeg -i test.mp4 -vf "transpose=3" out.mp4//顺时针旋转90°后再水平翻转

ffmpeg -i test.mp4 -vf "transpose=0" out.mp4//逆时针旋转90°后再水平翻转

ffmpeg -i test.mp4 -vf hflip out.mp4//水平翻转视频画面

ffmpeg -i test.mp4 -vf vflip out.mp4//垂直翻转视频画面

六、视频剪切相关

ffmpeg –i test.avi –r 1 –f image2 image-%3d.jpeg//提取图片

ffmpeg -ss 0:1:30 -t 0:0:20 -i input.avi -vcodec copy -acodec copy output.avi    //-r 提取图像的频率，-ss 开始时间，-t 持续时间

//从10s处开始剪切，持续15秒（此方法有时候会遇到视频第一帧黑屏，就是未播放时候的封面是黑色的，原因是未定位到关键帧I帧）

ffmpeg -i test.mp4 -ss 10 -t 15 -codec copy cut.mp4

//从10s处开始剪切，持续15秒（此方法为优化后的方法，此剪切视频的方法可以解决第一帧黑屏问题，但是可能切割的时间落点稍稍的有一丢丢的不准确，但是应该可以落在误差范围之内）

ffmpeg -ss 10 -t 15 -i test.mp4 -codec copy cut.mp4

七、倒放音视频&加速视频&减速视频

ffmpeg -i inputfile.mp4 -filter_complex [0:v]reverse[v] -map [v] -preset superfast reversed.mp4 //视频倒放，无音频

ffmpeg -i inputfile.mp4 -vf reverse reversed.mp4//视频倒放，音频不变

ffmpeg -i inputfile.mp4 -map 0 -c:v copy -af "areverse" reversed_audio.mp4//音频倒放，视频不变

ffmpeg -i inputfile.mp4 -vf reverse -af areverse -preset superfast reversed.mp4//音视频同时倒放

ffmpeg -i inputfile.mp4 -vf setpts=PTS/2 -af atempo=2 output.mp4//视频加速，帧速率变为2倍，调整倍速范围【0.25，4】

ffmpeg -i input.mkv -an -filter:v "setpts=0.5*PTS" output.mkv//视频减速播放

八、视频拼接

这里全部以mp4文件为例子，介绍两种方法，如果不是mp4文件，可以尝试先转码为mp4后再拼接起来

1、将 mp4 先转码为 mpeg文件，mpeg是支持简单拼接的，然后再转回 mp4。

ffmpeg -i 1.mp4 -qscale 4 1.mpg

ffmpeg -i 2.mp4 -qscale 4 2.mpg

cat 1.mpg 2.mpg | ffmpeg -f mpeg -i - -qscale 6 -vcodec mpeg4 output.mp4

2、使用ts拼接

先将 mp4 转化为同样编码形式的 ts 流，因为 ts流是可以 concate 的，先把 mp4 封装成 ts ，然后 concate ts 流， 最后再把 ts 流转化为 mp4。

ffmpeg -i 1.mp4 -vcodec copy -acodec copy -vbsf h264_mp4toannexb 1.ts

ffmpeg -i 2.mp4 -vcodec copy -acodec copy -vbsf h264_mp4toannexb 2.ts

ffmpeg -i "concat:1.ts|2.ts" -acodec copy -vcodec copy -absf aac_adtstoasc output.mp4

九、视频的合并

下面通过动手实现抖音合拍功能来演示命令行的使用，首先准备好两个文件input1和input2，都是用手机拍摄的，高度相同；

1、两个视频的合并（注意参数hstack代表是横向合并，也就是左右合并，横向合并的形象类比为“川”；如果是竖向合并，也就是上下合并，用参数vstack，竖向或者纵向合并的形象类比为“三”)

ffmpeg -i input1.mp4 -i input2.mp4 -lavfi hstack output.mp4

注意：经过此命令处理后的视频output.mp4只会保留input1的音频

2、提取视频中的音频并合并音频

ffmpeg -i input1.mp4 -vn -y -acodec copy audio1.m4a

ffmpeg -i input2.mp4 -vn -y -acodec copy audio2.m4a

ffmpeg -i audio1.m4a -i audio2.m4a -filter_complex amerge -ac 2 -c:a libmp3lame -q:a 4 audio3.mp3

3、把audio3.mp3文件合并到output.mp4中去

ffmpeg -i output.mp4 -i audio3.mp3 -c:v copy -c:a aac -strict experimental success.mp4

最后我们得到的success.mp4就是合拍视频，包含了两个视频的音频。

三个视频合并（input=3表示希望合并的视频的个数）

ffmpeg -i input1.mp4 -i input2.mp4 -i input3.mp4 -lavfi hstack=inputs=3 output.mp4

常用参数说明：

命令格式：

ffmpeg -i [输入文件名] [参数选项] -f [格式] [输出文件]

ffmpeg [[options][`-i' input_file]] {[options] output_file}

(1) h264: 表示输出的是h264的视频裸流

(2) mp4: 表示输出的是mp4的视频

(3)mpegts: 表示ts视频流

主要参数：

-i 设定输入流

-f 设定输出格式

-ss 开始时间

视频参数：

-b 设定视频流量，默认为200Kbit/s

-r 设定帧速率，默认为25

-s 设定画面的宽与高

-aspect 设定画面的比例

-vn 不处理视频

-vcodec 设定视频编解码器，未设定时则使用与输入流相同的编解码器，一般后面加copy表示拷贝

音频参数：

-ar 设定采样率

-ac 设定声音的Channel数

-acodec 设定声音编解码器，未设定时则使用与输入流相同的编解码器，一般后面加copy表示拷贝

-an 不处理音频

## 常用场景速查（按需求选命令）

```text
【只换容器，不重编码】最快、无损
    ffmpeg -i in.mkv -c copy out.mp4
    ffmpeg -i in.mp4 -c:v copy -c:a aac out.mkv

【抽音频 / 抽视频】
    ffmpeg -i in.mp4 -vn -c:a copy out.m4a
    ffmpeg -i in.mp4 -an -c:v copy out_video.mp4

【压缩体积（控制质量）】CRF 越小画质越好
    ffmpeg -i in.mp4 -c:v libx264 -crf 28 -preset medium -c:a aac out.mp4

【缩放】
    ffmpeg -i in.mp4 -vf "scale=640:-1" out.mp4          # 宽 640，高按比例
    ffmpeg -i in.mp4 -s 176x144 out.mp4                  # 老写法，强制尺寸

【精确剪切（不黑屏）】-ss 放 -i 之前
    ffmpeg -ss 10 -t 15 -i in.mp4 -c copy cut.mp4
    ffmpeg -i in.mp4 -ss 10 -t 15 -c copy cut.mp4        # 后置更精确但慢

【抽帧成图片序列】
    ffmpeg -i in.avi -r 1 -f image2 image-%3d.jpeg        # 每秒 1 帧
    ffmpeg -i in.mp4 -y -f image2 -ss 8 -t 0.001 -s 350x240 thumb.jpg   # 单张缩略图

【倍速（音画同步）】
    加速 2 倍：ffmpeg -i in.mp4 -vf setpts=PTS/2 -af atempo=2 out.mp4
    减速 0.5 倍：ffmpeg -i in.mp4 -vf setpts=2.0*PTS -af atempo=0.5 out.mp4

【倒放】
    ffmpeg -i in.mp4 -vf reverse -af areverse -preset superfast out.mp4

【水印】
    图片：ffmpeg -i in.mp4 -i logo.png -filter_complex overlay=10:10 out.mp4
    文字：ffmpeg -i in.flv -vf "drawtext=fontfile=simhei.ttf:text='抖音':x=100:y=10:fontsize=24:fontcolor=yellow" out.mp4

【拼接（参数一致）】concat 协议 / concat demuxer
    先转同参数 ts：ffmpeg -i 1.mp4 -c copy -bsf:v h264_mp4toannexb 1.ts
                   ffmpeg -i 2.mp4 -c copy -bsf:v h264_mp4toannexb 2.ts
    再拼：ffmpeg -i "concat:1.ts|2.ts" -c copy -bsf:a aac_adtstoasc out.mp4

【m3u8 下载合并成 mp4】
    ffmpeg -i "http://xxx/xxx.m3u8" -c copy -bsf:a aac_adtstoasc -movflags +faststart out.mp4

【合拍（横排 + 混音）】
    1) 画面：ffmpeg -i in1.mp4 -i in2.mp4 -lavfi hstack out.mp4
    2) 抽音：ffmpeg -i in1.mp4 -vn -c:a copy a1.m4a
             ffmpeg -i in2.mp4 -vn -c:a copy a2.m4a
    3) 混音：ffmpeg -i a1.m4a -i a2.m4a -filter_complex amerge -ac 2 -c:a libmp3lame -q:a 4 a3.mp3
    4) 合回：ffmpeg -i out.mp4 -i a3.mp3 -c:v copy -c:a aac out_final.mp4

【先看信息再动手】不产生任何输出文件
    ffmpeg -i in.mp4
    ffprobe -hide_banner in.mp4
```

图解说明（场景选择要点）：

- 先问自己一句"**要不要动内容**"：不动内容一律 `-c copy`，动内容（缩放/水印/变速/旋转）才重编码。
- 剪切、倍速、拼接这三个场景最容易踩坑，分别对应"参数位置""音画配对""编码参数一致"三个注意点。
- 抽帧有两种语义：`-r 1` 是"每秒取一帧"的序列，`-ss 8 -t 0.001` 是"取某一时刻的单张缩略图"。
- 合拍必须分四步：hstack 只管画面、amerge 负责混音、最后把混好的音频合回去——一步到位往往只保留第一个视频的音频。
- 动手前用 `ffmpeg -i` 或 `ffprobe` 看清楚源文件的编码、分辨率、帧率、是否有多路流，能避免一半以上的报错。

## 相关笔记

- [最常用命令](most-used-commands.md)
