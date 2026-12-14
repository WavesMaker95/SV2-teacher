# SV2 声乐教室 1.6.7

**为 Synthesizer V Studio 2 Pro 准备的中文声乐教学工具。** 在 SV2 工程旁校对歌词、选择多音字读音、录制示范并逐句或逐字练唱；也可分析人声、导入音符，或调整 WAV 伴奏速度与调性。

![SV2 声乐教室中文歌词与带唱界面](screenshot-lyrics.png)

## 功能一览

| 页面 | 可以做什么 |
|---|---|
| 歌词校核 | 编辑和分行歌词、搜索定位、显示音素、匹配多音词、锁定读音、导入 TXT、DOC、DOCX、LRC，按需导出 LRC。播放时高亮当前字并自动翻页。 |
| 整首带唱 | 录制整首参考，选择片段重唱，对照录音与 SV2 歌手的演唱。 |
| 逐句带唱 | 每句录制多个版本、试听、交给 SV2 歌手重新演唱，再选出定稿。 |
| 单字带唱 | 选择一个或多个字，按原词演唱或用“啦啦啦”哼唱，并试听整句衔接。 |
| 人声转 MIDI | 整合 Vocal2Midi。识别干声中的歌词与音符，测速并选择定速或跟随变速，量化后导出 MIDI 或导入 SV2。 |
| 伴奏变奏 | 调整 WAV 伴奏速度和调性，速度精确到小数点后两位，导出新的 WAV。 |

## 歌词校核与读音

![歌词格、拼音音素和字词排版示例](screenshot-phonemes.png)

歌词从当前 SV2 音轨读取，也可以先粘贴或导入定稿。搜索框会定位文字，重复命中可前后切换。播放或移动 SV2 标尺时，教室会高亮当前字并跟随翻页。

音素显示在汉字上方，奇数位汉字的音素排上行，偶数位排下行，行间有清晰分隔。中文格保持正方形田字格。歌词草稿可以暂时与工程音符数量不一致，校对过程不会因此丢失。删掉草稿中的字后，剩余文字继续映射到原有音符时间；删掉的字经过时不误亮其他字。歌词分行、页数和字号保存在 `.svp` 工程旁的 `工程名.声乐教室.json` 文件中。

“多音字词典”和“一键匹配词组”根据词语上下文建议读音。检查确认后可以锁定单字或整轨读音，避免后续自动匹配改动。定稿文件支持 TXT、DOC、DOCX、LRC，可先比较再替换。

## 带唱与录音

![逐句带唱界面](screenshot-lyrics.png)

![单字带唱界面](screenshot-single-character.jpg)

在“设置 → 麦克风”选择输入设备并试音。录音按钮显示输入波形。逐句带唱可以保留多个版本并逐句定稿；单字带唱支持拖选、多选和 Shift 连选。选择“啦啦啦”哼唱时，示范仍会对齐到目标字和延音，SV2 歌手演唱的仍是原词。播放示范时可通过耳机监听伴唱或重音参考。

录音和教唱历史保存在本机。整首带唱可以使用完整参考录音，也能框选片段重唱。悬浮录音按钮可在编辑 SV2 时快速开始或停止录音。

## 人声转 MIDI 与伴奏变奏

教室右侧“人声转 MIDI”页面保留 Vocal2Midi 功能。先选择伴奏或歌曲来分析速度，再选择干声进行人声识别。测速结果可以采用整曲平均 BPM，也可以保留分段速度。设置起始小节、量化和导入选项后，可导出 MIDI，或把音符和人声 WAV 导入 SV2 工程。也支持多选工程和音频批量导入。

“伴奏变奏”对 WAV 文件调整播放速度和移调半音数。导出文件保留输入音频的采样率和声道数，原伴奏不会被覆盖。

## 安装

1. 下载 [1.6.7 通用版](../SV2声乐教室-1.6.7-通用版.zip)，将压缩包中的 `SV2Teacher` 文件夹解压到 SV2 的脚本目录。可在 SV2 菜单中选择“脚本 → 打开脚本文件夹”找到目录。
2. 在 SV2 的脚本菜单重新扫描。打开 `SV2 Teacher → SV2声乐教室`，或运行 `ClassroomLauncher.exe`。
3. 启动封面默认勾选“同时启动 SV2”。选择本机的 SV2 版本并点击进入后，程序会尝试并排显示两个窗口并连接当前工程。也可以取消勾选，单独进入教室，之后从主界面打开 SV2。
4. 使用人声转 MIDI 时，可在其页面指定 Vocal2Midi 的 `.bat` 或 `.exe` 启动文件。

Windows x64。需要 Synthesizer V Studio 2 Pro 才能连接并修改 SV2 工程。脱离 SV2 也可以编辑歌词草稿、使用词典和处理伴奏 WAV。

## 从源码运行

```powershell
py -3.12 -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install -r requirements.txt
python classroom.pyw
```

依赖版本见 [`requirements.txt`](requirements.txt)。Windows 原生启动器源码在 `work/ClassroomLauncher.cs`，桥接源码在 `bridge/`。构建独立版运行环境需要 PyInstaller 以及项目的 `work/SV2Teacher.spec`。

运行测试：

```powershell
python -m pytest
```

## 工程与文件

- 歌词排版状态保存在 SVP 同目录的 `工程名.声乐教室.json`，可随工程一起备份。
- 录音文件保存在工程旁的 `工程名.声乐教室录音` 文件夹；未保存工程使用教室本地的 `data/recordings`。
- 人声识别生成的 MIDI 和速度信息默认保存在参考音频或 SVP 所在目录。
- 教室设置、词典和训练记录保存在安装目录的 `data` 下。分享源码时不应提交个人工程、录音和设置文件。

## 1.6.7 更新

- 修复删减歌词后剩余歌词播放高亮错位，并保留自动翻页、原音符时间和 BPM 变更后的跟随。
- 修复打开 SV2 后教室偶尔仍显示未连接的问题，显示连接进度并支持重试。
- 完整更新记录见 [`更新日志.txt`](更新日志.txt)。

## 致谢与许可

感谢 Dreamtonics 提供 Synthesizer V Studio 2 脚本接口和相关文档。感谢 Xiantaidu 与 Vocal2Midi 的贡献者开发并发布人声转 MIDI 工具。

本项目使用普通话音素映射与 SV2 词典资源，包含 `pypinyin`、`sounddevice`、Signalsmith Stretch、CREPE Tiny ONNX 等第三方库或模型。Vocal2Midi 集成内容还包含其上游项目和模型。各组件遵循各自的许可和署名要求。

发布和再分发时，请保留随包的 `licenses/`、`models/CREPE-LICENSE.txt`、`bridge/Vocal2Midi-LICENSE.txt`、`bridge/Vocal2Midi-NOTICE.txt` 和 `bridge/accompaniment/` 中的许可与说明。Vocal2Midi 上游依赖及其模型许可详见随包 NOTICE、LICENSE 和 ACKNOWLEDGEMENTS 文件。本项目不改变这些第三方许可。

AI 教室插画和软件图标为本项目视觉资源。界面截图位于本仓库，供功能说明使用。

## 项目结构

```text
assets/       启动画面、图标与模型资源
bridge/       SV2 Lua 桥接、MIDI 导入与伴奏处理
coach/        教室界面、歌词、录音和教学逻辑
licenses/     Python 依赖许可
models/       本地音高模型及许可
tests/        自动化测试
vendor/       打包所需的音频设备支持文件
```
