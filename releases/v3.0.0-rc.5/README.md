# APAU 专业音频评测 · rc.5

**02、03、04、06 使用 rc.5，01、05 沿用 rc.4。** 已有 rc.4 的评审只需更新四题的公开输入和同版评分档。

本次调整四题的录音。02 加强和声收束，03 改善弦乐起音并保留原定剪画面，04 调整应答与主奏的平衡，06 改善合奏中拨奏声部的辨识度。题面、作答格式、参考标注与评分条件保持不变。

## 六题下载

| 题目 | 版本 | 任务 | 完整录音与工具 |
| --- | --- | --- | --- |
| 01 游戏过门 | rc.4 | 根据警戒和撤销时机编辑三条路线 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/01-game-transition-v3.0.0-rc.4-public.zip) · 29.7 MB |
| 02 调式中心 | rc.5 | 判断相同尾句在不同前文中的归宿音 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.5/02-modal-center-v3.0.0-rc.5-public.zip) · 48.8 MB |
| 03 照片翻面 | rc.5 | 定位六版配乐中的人物主题和乐器交接 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.5/03-photo-reveal-v3.0.0-rc.5-public.zip) · 44.6 MB |
| 04 落笔时转调 | rc.5 | 保留场景声部，完成两条转调路线 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.5/04-pen-modulation-v3.0.0-rc.5-public.zip) · 10.7 MB |
| 05 五席录音 | rc.4 | 听写五个席位并核对换管与起播 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/05-five-seats-v3.0.0-rc.4-public.zip) · 7.1 MB |
| 06 六小节选材 | rc.5 | 从同底稿候选中选出符合编配要求的声部 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.5/06-six-bar-slots-v3.0.0-rc.5-public.zip) · 17.9 MB |

下方 Assets 中的四个 ZIP 是本次更新。01、05 的链接指向 [rc.4](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/tag/v3.0.0-rc.4)。GitHub 自动生成的源代码压缩包只用于查阅说明和题面。请从表格下载完整素材。

## 离线复测

1. 将每份公开 ZIP 解压到独立空目录，用 Python 3.12 在包根目录执行 `python3 smoke.py` 检查输入完整性。
2. 用浏览器打开 `public/index.html` 试听。也可以直接读 `public/task.md` 和 `public/reading.md`。视频题同时提供 JPEG 帧序列和 WAV。
3. 只向作答环境提供本题的 `public/`，输出另存。评审在独立环境加载同版评审档，先核对公开包的 SHA-256，再执行离线评分。每题满分 100 分，达到 80 分并满足全部核心条件才通过。

四道更新题在 macOS 和断网 Linux ARM64 上复测，86 个校准样例的分数、核心条件和通过状态一致。可选的多人听辨用于记录不同听法，不参与自动评分。校准结果不代表独立听审结论或模型成绩。

[四题 SHA-256](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.5/SHA256SUMS) · [下载清单](https://github.com/kinglegendzzh/apau-logic-benchmark/blob/v3.0.0-rc.5/releases/v3.0.0-rc.5/manifest.json)

项目仅供专业音频评测，不用于模型训练。采样与工具遵循各自许可，详见包内 `PROVENANCE.json`。同题不同版本及同源素材应分组隔离，请勿把历史工程、评审材料或其他版本的文件混入作答目录。
