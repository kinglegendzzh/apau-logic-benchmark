# 五席录音

明天进棚的是小提琴、中提琴、大提琴、长笛和一位兼吹 E♭ 中音／B♭ 次中音萨克斯的乐手。96 BPM、4/4，在这段 8 小节的样机里，独立席位就这五个。前半保留中音萨克斯的开句，后半第 5 小节第 1 拍由次中音以实音 D3 进来。乐手已报本次换管至少需要 6.00 秒。长笛手约好第 4 小节第 4 拍休息整整一拍，休息中 F♯4–E4 的回答要听得清。小提琴第 5 小节的 A4 是持续一小节的无定量震弓，中提琴第 3 小节的八个轻短音要能逐个听见，大提琴第 3 小节由拨奏换回弓奏。

先在工作站阅读《现代音乐人编曲手册》印刷 118、133、161、169 页，或读随包原创卡 O，再写一句你会用乐手、乐谱或录音验证的预判。修正返修样机，交能够排练的五人总谱与移调分谱、实音 MIDI、同一起点的音频总混与关键干分轨。请在任选软音源上走通两种等价技法映射，交简单映射表和两次局部录音。一遍从头播，一遍从第 5 小节重新进；各自留一份第 5 小节试听。说明实际音色怎样接住了长笛的一口气。乐手可以换弓、分气、把某音稍微放后，只要约定的席位、落点和交接关系保得住。

## 文件与交付

本版公开输入：keyboard_mockup.csv、keyboard_mockup.flac、keyboard_mockup.mid、patch_maps_DEMO.csv、session_calls.csv、task.md、阅读卡_O.md。

交 submission/。实音 sounding.mid 为 SMF，96 BPM，以 Violin、Viola、Cello、Flute、Alto、Tenor 命名实音轨；后两轨同一席。交 mapA.mid、mapB.mid，采用 patch_maps_DEMO.csv 的两套指定映射以便跨工程重放，并附 mapping.csv。总谱 score.musicxml 和 Pvn、Pva、Pvc、Pfl、P1 各自同名 .musicxml 分谱，P1 是兼奏者。交 mix.wav 及 Violin、Viola、Cello、Flute、Reed 各自同名 .wav 全长干轨（均 20 秒），再交从头播放截取和独立从 m5 进入的 A_full.wav、B_restart.wav（各 2.5 秒）。所有音频为 PCM16/48 kHz/立体声。answer.json 含 decision、listening 两段文字，给出卡号、换管时间、交接与局部复听。兼奏席至少有 6 秒空档，次中音在第5小节首拍以实音 D3 进入；实音 MIDI 和 Reed 干轨在起音后 0.15 秒应能核到该实音，任一失败全题零分。交付缺损或格式错误全题零分。

评审先查交付文件和公开门禁，再核实音乐事实，最后由评审听原始总混并判读带定位的文字。总分达到80且完成听审为通过。

## 离线素材

tools/render.py 与 tools/vendor/ 是可选的离线 SMF 合成器及其依赖，可从给定的小节起播或渲染一个命名声部。运行 python tools/render.py 查看参数。

keyboard_mockup.wav 是 keyboard_mockup.flac 的零对齐 PCM16 副本，用于无 FLAC 解码器的离线环境。
