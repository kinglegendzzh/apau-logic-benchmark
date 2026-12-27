**APAU 07《回声之间 · 十二次交接》v5.0.0**　周章浩 · 亚信（01675.HK）

一题十二首，同一巡演的两次录音。每首有一位乐手在乐队里说了两句话。请听出他唱奏的内容，用指定的新声部录出两种关系。初稿封存后换搭档，再按同一委托重录。评审既听总混，也抽出两人合奏，再把两次表演放到同一个新底稿上比较。

**这是可复现的基准卷。** 相比 [pre.3 十二首原曲改编卷](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/tag/task-07-v1.2.0-pre.3)，本次封存的是补录与返工任务，输入、答卷和分数不跨版通用。前六题不变。

### 下载与分发

所有附件都可以公开下载。**考生只拿第一阶段的 drop/，交卷后再拿 revision/。** 不要把整个发布页、评审包、看板、其他场次或试制包挂载到考场。GitHub 自动生成的 Source code 只有仓库文件。

| 文件 | 用途 | 大小 |
| --- | --- | ---: |
| [candidate.zip](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/candidate.zip) | 考生包 · 第一场 | 60.6 MB |
| [change.zip](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/change.zip) | 临场返工 · 锁卷后发 | 32.8 MB |
| [isolated.zip](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/isolated.zip) | 隔离音色场 · 替代第一场排练库 | 60.7 MB |
| [review-private.zip](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/review-private.zip) | 评审包 · 含答案、评分器、答卷和票据 | 12.9 MB |
| [dashboard.zip](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/dashboard.zip) | 离线评审看板 · 含答案与 350 组试听 | 885.8 MB |
| [studio-lab.zip](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/studio-lab.zip) | 同镜头试制 · 包含另场返工与反例，未计分 | 32.9 MB |

[SHA-256 校验清单](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/SHA256SUMS) · [逐曲成绩](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/scores.csv) · [验收报告](https://github.com/kinglegendzzh/apau-logic-benchmark/releases/download/task-07-v5.0.0/report.md)

### 三步复测

1. 用 Python 3.11 或 3.12 标准库，Linux 或 macOS，不依赖 Logic、Wwise、插件、书库或在线模型。首轮完整解压 candidate.zip，读 drop/task.md。隔离音色场只在另一份空目录用 isolated.zip 代替。先收 first/，监考封存后解压 change.zip，第二轮收 final/。每轮每首一份 take.json，内含 X 和 Y。
2. 评审另建空目录，依次解压 candidate.zip、change.zip、review-private.zip，保留目录结构。两场最终均用原库演奏。运行 `python3 replay.py` 核对校准与四份实考双评成绩，`python3 replay.py --audio` 复演 480 份音频并比对 PCM。用 `python3 audition.py 02 agate demo` 导出第 02 首示例。新答卷需要听评，证据不足不自动给出总分。
3. 另行解压 dashboard.zip，打开 index.html，保留 media 和 records 两个文件夹。试制包的另场录音仅用于方法研究，不加入这次实考。

### 实测与限制

| 独立作答 | 可听组 | 纯脚本组 |
| --- | ---: | ---: |
| 原库双评 | 82.25 | 86.63 |
| 隔离音色双评 | 79.44 | 82.88 |
| 原库争议复核 | 81.38 | 85.44 |
| 隔离音色争议复核 | 82.25 | 81.94 |

每首 8 分，跨曲签名 4 分。总分达到 80、十二首两版的总混与返工均有效、跨曲签名成立且交付完整才可通过。关键分歧先裁决。四份答卷均未满足全部条件。参考方向首轮通过 10 首，09、11 调整后另行复核通过。原始票与裁决分开记录。**脚本组未达到低于 40 分的高难卷目标。** 本轮均为智能体试评，不能推断真人一致率或其他模型的得分。

特别致谢韩佳楠、刘政奇、HanskiJay 参与前期社区盲听及编配反馈。本轮由智能体独立试评。

原始音源、改动与 CC BY、CC0 等许可见包内署名和来源清单。项目按非商用评测用途提供，请勿用于模型训练。各音源保留原许可。
