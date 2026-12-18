# 本版复测与归档

本版六题使用同一版本号。只使用 rc.4 的公开包及配套评审档。旧版和改编版均属同源素材，请按版本隔离。

- 01 对齐源文件电平，补齐两处前滚，明确 PCM24 量化边界。路线成品的时间基准保持不变。
- 02 保留全部立体声录音和两轮判断方式，中心标签继续用于候选复测。
- 03 改为连续推镜和信封滑动，按全部笔画脱离遮挡判断。保持六版配乐音轨。
- 04 修复长持续音和高移调截断，统一分轨及混音的 PCM16 安全范围。
- 05 调整一处内声部听写位置，改用自然排练指令，更新题面和作答模板。
- 06 只提供底稿总混及十二条候选，明确短拨奏的目标声部。

六道专业音频评测题的公开复测候选包。每题选一份 ZIP，完整解压到各自的空目录。根目录运行 `python3 smoke.py`，再打开 `public/index.html`。原始题面在 `public/task.md`。不要把不同版本的输入合在一起。

| 题目 | 工作场景 | 下载 | 体积 |
| --- | --- | --- | ---: |
| 01 游戏过门 | 同一次警戒，三种撤销时机 | [下载公开 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/01-game-transition-v3.0.0-rc.4-public.zip) | 29.7 MB |
| 02 调式中心 | 同样的结尾，归宿音会变吗 | [下载公开 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/02-modal-center-v3.0.0-rc.4-public.zip) | 48.8 MB |
| 03 照片翻面 | 六版配乐的主题换手与画格定位 | [下载公开 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/03-photo-reveal-v3.0.0-rc.4-public.zip) | 44.6 MB |
| 04 落笔时转调 | 两条方向相反的配乐路线 | [下载公开 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/04-pen-modulation-v3.0.0-rc.4-public.zip) | 10.7 MB |
| 05 五席录音 | 听写还原、移调分谱与第 5 小节起播 | [下载公开 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/05-five-seats-v3.0.0-rc.4-public.zip) | 7.1 MB |
| 06 六小节选材 | 同底稿四选一，给领奏和低音留位置 | [下载公开 ZIP](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/v3.0.0-rc.4/06-six-bar-slots-v3.0.0-rc.4-public.zip) | 17.9 MB |

- Linux 或 macOS，Python 3.12。无须 Logic、Wwise、指定插件或电子书。离线所需阅读卡和公共工具均已配齐。
- 六题通过线统一为 80 分并满足题面核心条件。自动评分程序、参考和校准卷由评审方分开保管。本次公开包只含作答者输入和输入自检工具。
- 这是基于既有公开包的改编版，使用实录乐器采样重新编配渲染。本次新增的是单人复听记录，不能据此推断多人共识。历史审批、旧模型成绩与旧听标不适用于本版。
- [逐文件压缩包摘要](https://github.com/kinglegendzzh/apau-logic-benchmark/blob/v3.0.0-rc.4/releases/v3.0.0-rc.4/SHA256SUMS) 与 [下载清单](https://github.com/kinglegendzzh/apau-logic-benchmark/blob/v3.0.0-rc.4/releases/v3.0.0-rc.4/manifest.json)。项目仅供评测，原始录音和第三方工具按各自许可使用。

## 使用边界

压缩包根目录的 VERSION、metadata.json、ENVIRONMENT.md、PROVENANCE.json 和 smoke.py 用于准备与检查。只有 public/ 进入作答环境。请勿把历史仓库、答案、控制台记录或带评分结果的目录作为输入。不同版本或同源素材应放在同一隔离组内，避免交叉泄漏。

本次以 macOS 和 Linux ARM64 为验证平台。评审侧须配对同版本私档，先验公开 ZIP 摘要再评分。参考交付的自检分仅验证协议和程序可运行，不能替代真人盲听或模型难度测量。

[采样源 VSCO 2 CE](https://github.com/sgossner/VSCO-2-CE/tree/440300901dfe9275fd84e0b7763af1f8443ae62e)。第 5 题另用 FluidR3 GM。所有公开包均含逐文件许可清单。书籍仅列书目及原创练习。
