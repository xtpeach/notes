---
title: 最常用命令
notebook: 专业技能
section: ffmpeg
source: OneNote 本地全文索引导出
---

# 最常用命令

## 一、ffmpeg 背景与概述

ffmpeg 是一套开源的跨平台音视频处理工具集，几乎所有格式转换、裁剪、提取音频、合并视频、加字幕、录屏等需求都能在命令行完成。Windows、Linux、macOS 通用，官网为 ffmpeg.org，各平台可直接下载静态编译的可执行文件使用。它由三部分组成：

- **ffmpeg**：命令行转码/处理工具，本文的主角；
- **ffprobe**：查看媒体文件详细信息（编码、分辨率、码率、时长、流结构）的工具，排查格式问题前先用它看一眼；
- **ffplay**：基于 SDL 的简易播放器，可用于快速预览。

### 1. ffmpeg 的工作流水线

ffmpeg 处理音视频的基本流程是：**解封装（demux）→ 解码（decode）→ 可选的过滤（filter）→ 编码（encode）→ 封装（mux）**。理解这条流水线，就能明白下文各命令参数的含义：

- **容器与编码是两回事**：avi/mkv/mp4 是“容器”（装数据的盒子），H.264/HEVC/MPEG-4/AAC 才是“编码”（数据本身的压缩格式）。转格式时要分清是换盒子还是换内容——原文这批命令大多是在“换盒子”。
- 如果**重新编码**，速度慢、有损，但可以改分辨率、码率、编码格式；
- 如果只是**换封装**（codec copy，直接拷贝编码数据），速度快、零质量损失，但要求目标容器支持源编码格式——这是选择转换策略的第一判断点。

### 2. 判断依据速记

| 目标 | 策略 | 关键参数 |
|---|---|---|
| 只换容器，不改内容 | 流拷贝 | `-c copy` |
| 改分辨率/码率/编码 | 重新编码 | `-s`、`-b:v`、`-vcodec` |
| 只处理视频，音频原样 | 分流指定 | `-vcodec copy -acodec copy` |
| 多画面拼接 | 滤镜 | `-lavfi hstack/vstack` |
| 多视频顺序连播 | concat | concat demuxer / concat filter |

## 二、常用全局参数速查

原文的示例中用到了不少参数，先把它们集中解释（顺序即命令中书写顺序）：

- `-i 输入文件`：指定输入，可以出现多次（多输入场景见文末合并示例）；
- `-c copy`：视频、音频、字幕全部直接拷贝，不重新编码，即“只换容器”；
- `-vcodec copy` / `-acodec copy`：分别只拷贝视频流/音频流，等价于 `-c:v copy`、`-c:a copy`，便于单独控制某一路（如视频拷贝、音频重编码）；
- `-map 0`：选择第 0 个输入的**所有流**（视频、音频、字幕等）都写入输出；不加时 ffmpeg 默认每个类型只挑一路“最优”流，多条音轨/字幕会丢失；
- `-y`：输出文件已存在时直接覆盖，不再询问；
- `-b:v 8000k`：设置视频码率为 8000 kbps（8 Mbps），码率越高画质越好、体积越大；
- `-s 1920x1080`：设置输出分辨率为 1920x1080（会触发缩放，需要重新编码）；
- `-lavfi`：声明一个滤镜图（libavfilter 的简化入口），复杂多输入滤镜场景等价于 `-filter_complex`。

## 三、原文记录的常用命令（逐条详解）

### 1. 将 avi 转成 mp4（重新编码，指定码率与分辨率）

```bash
ffmpeg -i E:\video\Captures\10.avi -b:v 8000k -s 1920x1080 E:\video\Captures\10.mp4
```

说明：读取 avi 输入，重新编码视频，目标码率 8 Mbps、分辨率 1920x1080，输出 mp4。适用于源文件画质/尺寸不满足要求、需要“边转码边调整”的场景。输出文件质量与体积主要由 `-b:v` 决定，1080p 下 8 Mbps 属于较高画质的设置；如果对体积敏感，可以降到 2~4 Mbps。此命令未指定音频参数，音频会按默认编码器重编码（mp4 容器下通常为 AAC）。

### 2. avi 转 mp4（流拷贝，零转码）

```bash
ffmpeg -i test.avi -c copy -map 0 output.mp4
// avi 转 mp4
```

说明：`-c copy` 表示所有流直接拷贝，`-map 0` 把输入 0 的全部流都带过去。这条命令**不做任何解码/编码**，速度接近文件拷贝，画质无损。前提是 avi 里面的编码格式（如 MPEG-4、H.264）是 mp4 容器所支持的；如果报 “codec not currently supported in container” 之类错误，说明该编码放不进 mp4，需要改用重新编码或换容器（如 mkv）。

### 3. mkv 转 mp4（流拷贝）

```bash
ffmpeg -i test.mkv -y -vcodec copy -acodec copy output.mp4
// mkv 转 mp4
```

说明：`-vcodec copy` 拷贝视频流、`-acodec copy` 拷贝音频流，效果等价于 `-c copy`，只是按流分别指定，便于只转其中一个（例如音频不兼容时改成 `-acodec aac` 强制重编码音频）。`-y` 表示输出同名文件时直接覆盖，不再交互询问。mkv 里常见的 H.264/AAC 组合可以直接放进 mp4；若是 FLAC 音频、PGS 字幕等 mp4 不支持的流，拷贝会失败，需要重编码音频或用 `-map` 排除该流。

### 4. mkv 转 avi（流拷贝）

```bash
ffmpeg -i test.mkv -vcodec copy -acodec copy output.avi
// mkv 转 avi
```

说明：同样是纯换容器。注意 avi 是很老的容器，对现代编码（H.264/HEVC、AAC）的支持有限且方式不规范，能否成功取决于源流编码；实际操作时若失败，请改走重新编码路线（把视频转成 MPEG-4/Xvid 等老编码再装进 avi），或干脆换用 mkv/mp4 作为目标容器。

### 5. 三个视频合并（水平拼接画面，inputs=3 表示希望合并的视频的个数）

```bash
ffmpeg -i input1.mp4 -i input2.mp4 -i input3.mp4 -lavfi hstack=inputs=3 output.mp4
```

说明：这是**画面拼接**而非“顺序连播”——三个视频并排显示在同一画面中（左中右三列），适合对比演示、三机位同屏。要点：

- `-lavfi`（等价 `-filter_complex` 的简化形式）后面接滤镜图，`hstack` 是水平堆叠滤镜，`inputs=3` 表示参与堆叠的输入个数（滤镜默认只收 2 路，三个视频必须显式写 `inputs=3`）；
- 对应的还有 `vstack`（垂直堆叠，上下排列），用法相同；
- `hstack` 要求所有输入的**高度一致且行参数匹配**（vstack 则要求宽度一致），工程上通常先用 `scale` 把所有输入统一到相同分辨率最省事，否则会报 “Inputs do not have the same size” 之类错误；
- 如果想的是“三个视频首尾连播成一个文件”，应该用 concat 方式（concat demuxer 或 concat filter），那是另一类命令，不要和 hstack 混淆。

统一分辨率后再拼接的完整写法：

```bash
ffmpeg -i a.mp4 -i b.mp4 \
  -filter_complex "[0:v]scale=1280:720[a];[1:v]scale=1280:720[b];[a][b]hstack=inputs=2" \
  out.mp4
```

其中 `[0:v]` 表示第 0 个输入的视频流，分号分隔多条滤镜链，方括号里的标签是流的“中转变量”，最后 `hstack` 把两个标签合并输出。顺便补一个“顺序连播”的最小示例以示区别：把多个文件名写进列表文件 `list.txt`（每行 `file 'xxx.mp4'`），然后 `ffmpeg -f concat -safe 0 -i list.txt -c copy out.mp4`，这才是首尾相接的合并。

## 四、扩展：原文之外的常用命令（同类补全）

围绕原文这批“最常用命令”，日常实践中还经常配合使用下面几类（均为业界通用写法，参数细节以所用版本为准）：

```bash
# 查看文件信息：容器、编码、分辨率、时长（处理任何文件前先跑一次）
ffprobe test.mp4

# 提取音频为 mp3（-vn 表示不要视频流）
ffmpeg -i input.mp4 -vn -acodec libmp3lame output.mp3

# 从视频里截取一段（-ss 起始时间，-t 持续 10 秒；放在 -i 前为关键帧快速定位，放在 -i 后为精确解码定位）
ffmpeg -ss 00:01:30 -i input.mp4 -t 10 -c copy clip.mp4

# 视频 GIF 化（fps 控制帧率、scale 控制宽度，两者共同压住体积）
ffmpeg -i input.mp4 -vf "fps=10,scale=480:-1" output.gif

# 只重编码音频、视频直拷贝（源视频兼容、音频不兼容 mp4 时的典型修法）
ffmpeg -i input.mkv -vcodec copy -acodec aac output.mp4
```

这些命令与原文命令共用同一套参数体系（`-i`、`-c/-vcodec/-acodec`、`-ss/-t`、`-vf/-lavfi`），掌握原文五个命令后再看这些，基本可以“照着猜”读懂。

## 五、扩展：这一类任务的最小知识框架

结合原文命令，可以归纳出 ffmpeg 转换任务的三步思考法（下一节再补两个重编码质量参数）：

1. **看源**：用 `ffprobe 文件名` 查看容器格式、每条流的编码（codec）、分辨率、码率、时长：

   ```bash
   ffprobe test.mkv
   # 输出 Input #0 段落里，Video: h264 ... / Audio: aac ... 就是各流的编码
   ```

2. **定策略**：目标容器是否兼容源编码？兼容 → `-c copy` 换封装（快、无损）；不兼容或要改尺寸/码率 → 重新编码；
3. **写命令**：`ffmpeg -i 输入 [参数...] 输出`，视频参数 `-vcodec/-b:v/-s`，音频参数 `-acodec/-b:a`，流选择用 `-map`，滤镜用 `-lavfi/-filter_complex`。

运行时的输出信息也值得读懂：命令一开始打印输入文件的流信息（Input #0 段落，可确认是否读对了文件）；转码过程中逐行输出进度（`frame= ... fps= ... speed= ...`，speed 大于 1x 表示快于实时）；结束时打印 video/audio 的目标码率与体积统计，可用于核对是否达到预期。

## 六、重编码的两个关键参数：码率、CRF 与 preset

原文第 1 条命令用 `-b:v` 控制质量，这是“指定平均码率”模式。重编码时还有一对业界通用的质量参数值得认识（以最常用的 libx264 编码器为例，其他编码器参数名可能不同，以所用版本为准）：

- **`-crf`（恒定质量因子）**：libx264 下取值 0~51，默认 23，数值越小质量越高、体积越大；常用 18~28 之间。与 `-b:v` 的区别在于：CRF 追求“恒定观感质量”，画面复杂的段落自动多给码率，简单的段落少给，整体体积由内容决定；
- **`-preset`（编码速度档位）**：从 `ultrafast` 到 `veryslow` 若干档，越慢压缩效率越高（同等质量体积越小），但编码耗时越长。默认 `medium` 是速度与压缩率的折中。

```bash
# 观感质量优先的通用转 mp4 写法（x264）：CRF 20 + medium 档
ffmpeg -i input.avi -c:v libx264 -crf 20 -preset medium -c:a aac output.mp4
```

与原文命令的取舍关系：录屏转格式追求“快、能播”，用 `-b:v` 或直接流拷贝即可；收藏级归档追求“小体积好画质”，用 CRF + 慢档位。两者没有谁更先进，只是目标不同。

## 七、原文五条命令的速记卡片

把原文五条命令压缩成一张速记卡，用时直接抄：

```text
1. 指定码率分辨率转码：  ffmpeg -i in.avi  -b:v 8000k -s 1920x1080 out.mp4
2. 全流直拷换容器：      ffmpeg -i in.avi  -c copy -map 0 out.mp4
3. mkv→mp4 覆盖输出：    ffmpeg -i in.mkv  -y -vcodec copy -acodec copy out.mp4
4. mkv→avi 直拷：        ffmpeg -i in.mkv  -vcodec copy -acodec copy out.avi
5. 三路画面水平拼接：    ffmpeg -i a.mp4 -i b.mp4 -i c.mp4 -lavfi hstack=inputs=3 out.mp4
```

记忆锚点：前三条是“容器搬家”（快、无损，成败看编码兼容性），第 1 条是“改内容重编码”（慢、可控），第 5 条是“滤镜叠画面”（先统一尺寸）。

## 八、常见问题与注意事项

1. **转完没声音/没画面**：多半是默认流选择没带上某条流，显式加 `-map 0` 全量拷贝；或某条流编码不被目标容器支持，需要单独重编码该流。
2. **“codec 不支持”类报错**：容器与编码不匹配（如把 H.265 塞进 avi），换容器或重编码。
3. **hstack 报错尺寸不一致**：所有输入先用 `scale` 统一分辨率再堆叠（见上文示例）。
4. **覆盖已有输出文件**：加 `-y`；反之 `-n` 表示存在即跳过。交互式确认在脚本里会卡住，批处理务必带 `-y` 或 `-n`。
5. **路径含空格**：整个路径用引号包起来，Windows 下同样适用；`E:\video\Captures\10.avi` 这类反斜杠路径在 cmd 中可直接用，在 bash/cygwin 环境下建议换成正斜杠。
6. **参数顺序**：`-i` 之前的参数作用于输入，之后的参数作用于输出，写错位置会导致参数不生效甚至报错。
7. **Windows 下注意事项**：从官网下载编译版后需把 bin 目录加入 PATH 才能在任意目录使用 ffmpeg 命令；PowerShell 与 cmd 对引号的解析略有差异，报“无法识别”时先检查引号写法。
8. **版本差异**：滤镜与编码器随版本演进（如各编码器默认值、滤镜参数），以上命令在较新的 4.x/5.x/6.x/7.x 上通用，个别参数细节以本机 `ffmpeg -version` 对应版本的帮助（`ffmpeg -h`、`ffmpeg -h filter=hstack`）为准。

## 八A、再补一组高频小命令：截取、提取与静音检测前的准备

除了第四节的同类补全，实际整理素材时还常与原文命令配合使用这几条（同属业界通用写法）：

```bash
# 按时间截取并重新编码（比 -c copy 截取更精确，切点可以对齐到任意帧）
ffmpeg -i input.mp4 -ss 00:02:00 -to 00:03:30 output_cut.mp4

# 把视频整段转成纯音频（常见于会议录像只留录音）
ffmpeg -i input.mp4 -vn -acodec aac -b:a 128k audio.m4a

# 从视频中抓一帧存成图片（-ss 定位到第 10 秒，vframes 1 表示只出一帧）
ffmpeg -ss 00:00:10 -i input.mp4 -vframes 1 snapshot.jpg

# 查看文件时长与码率概要（ffprobe 的机器友好输出，方便脚本解析）
ffprobe -v error -show_entries format=duration,bit_rate -of default=noprint_wrappers=1 input.mp4
```

这几条与原文五条命令覆盖的场景合在一起，恰好是“拿到一个视频文件后的完整生命周期”：先 ffprobe 看清它，需要段落就截取，需要声音就提取，需要换格式就换封装或转码，需要对比就把多路画面 hstack 拼起来。`-ss/-to/-t` 的时间写法支持 `HH:MM:SS` 或纯秒数两种形式，写脚本时用秒数更方便计算。

## 九、小结

原文五个命令覆盖了 ffmpeg 最高频的两类用法：**换封装**（`-c copy` 系列：avi→mp4、mkv→mp4、mkv→avi，快且无损）与**重编码/滤镜处理**（指定码率分辨率转 avi→mp4、`hstack=inputs=3` 多画面拼接）。记住“能 copy 就 copy，要改内容才重编码”，动手前先用 `ffprobe` 看清楚源文件的容器与编码，再按“看源 → 定策略 → 写命令”三步走，绝大多数格式转换需求都能从容应对；多画面拼接（hstack/vstack）与顺序连播（concat）是两回事，选对工具才不返工。

## 相关笔记

- [ffmpeg 命令](ffmpeg-commands.md)
