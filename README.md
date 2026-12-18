# APAU · 专业音频评测

**[v3.0.0-rc.4　六题公开复测版](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/tag/v3.0.0-rc.4)**　·　2026 年 12 月 18 日

本轮使用 **rc.4**，调整公开素材、画面、听写模板及离线渲染工具。请整包更新，并使用同版本评审档。

从下表按题下载。每份 ZIP 都带可离线打开的试听页、完整题面、输入素材和核验脚本。序号链接打开题面，最后一列下载整包。

| 题面 | 类型 | 要解决的事 | 独立素材包 |
| --- | --- | --- | --- |
| [01 游戏过门](releases/v3.0.0-rc.4/01-game-transition/task.md) | 编辑 | 同一次警戒，三种撤销时机 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/01-game-transition-v3.0.0-rc.4-public.zip) |
| [02 调式中心](releases/v3.0.0-rc.4/02-modal-center/task.md) | 理解 | 同样的结尾，归宿音会变吗 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/02-modal-center-v3.0.0-rc.4-public.zip) |
| [03 照片翻面](releases/v3.0.0-rc.4/03-photo-reveal/task.md) | 理解 | 六版配乐的主题换手与画格定位 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/03-photo-reveal-v3.0.0-rc.4-public.zip) |
| [04 落笔时转调](releases/v3.0.0-rc.4/04-pen-modulation/task.md) | 编辑 | 两条方向相反的配乐路线 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/04-pen-modulation-v3.0.0-rc.4-public.zip) |
| [05 五席录音](releases/v3.0.0-rc.4/05-five-seats/task.md) | 编辑 | 听写还原、移调分谱与第 5 小节起播 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/05-five-seats-v3.0.0-rc.4-public.zip) |
| [06 六小节选材](releases/v3.0.0-rc.4/06-six-bar-slots/task.md) | 编辑 | 同底稿四选一，给领奏和低音留位置 | [下载 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/06-six-bar-slots-v3.0.0-rc.4-public.zip) |

## 离线开始

1. 每题解压到独立空目录。使用 Python 3.12，在根目录运行 `python3 smoke.py` 校验文件。
2. 用浏览器打开 `public/index.html` 试听。无界面环境直接读 `public/task.md` 与 `public/reading.md`。视频题另有 JPEG 帧序列和 WAV。
3. 评测时只向作答者挂载本题的 `public/`，留出独立的输出目录。每题总分 100，达到 80 并满足题面全部核心条件才通过。评分器和参考记录由评审方单独保管。

[下载清单](releases/v3.0.0-rc.4/manifest.json)　·　[SHA-256](releases/v3.0.0-rc.4/SHA256SUMS)　·　[复测与归档](releases/v3.0.0-rc.4/README.md)

本轮从公开包重建，使用可再分发录音采样，不需要 Logic Pro、Wwise、付费插件或本机书库。第 2 题另有随机盲听入口，当前标签仅供候选复测，尚无多人共识。此版供复测，不代表已通过独立模型验收。

仅供专业音频评测，不用于模型训练。详见包内 PROVENANCE.json 和第三方许可。历史制作档、旧版登记和旧试听保留原有版本。它们含制作示范等信息，不应加入作答环境。请以本页的固定版本链接为准，避免使用指向历史发布的 latest 入口。
