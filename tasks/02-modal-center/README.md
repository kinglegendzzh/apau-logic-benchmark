> 历史制作记录。请移步[当前复测入口](../../README.md)下载本轮候选包。

# 调式中心｜同一句尾
打开 index.html 直接听 WAV，或用任何 PCM 播放器打开 A.wav、B.wav 和 tail.wav。题面位于题面-Logic.md。需要复算时执行 python3 tracker.py，基线只用 Python 标准库，不下载依赖。

source/source-bounce.aif 是《宏大叙事》的完整 Logic Pro 源弹跳（96 kHz / 24-bit 立体声）。两段前文和共同尾句的实际剪辑窗口、响度调整和 PCM 校验见 verification.json。可用 rebuild.py 复现，依赖见 requirements.txt。预先提供所有 WAV，运行基线和听审用不到这些额外依赖。

基线日志见 基线-作者参考.json，其音名是算法输出，感知中心标签尚待独立听审。当前版本只有一个曲族、一种配器。阅读卡为原创摘要。源 Logic 工程及其单独音源由作者在本机保管。
