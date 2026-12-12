# BeBox 音色 / BeBox voices

公开的 RVC 音色，转成手机上实时变声用的流式文件（ONNX，8 位量化，每个约 38 MB）。`models.json` 是清单，App 里「添加仓库」填它的地址即可：

```
https://raw.githubusercontent.com/1000xlottey/bebox-voices/main/models.json
```

Public RVC voices converted to a streaming file a phone can run (ONNX, 8-bit, about 38 MB each). `models.json` is the list an app reads.

## 音色、出处和授权 / Voices, where they come from, their terms

每个音色都是别人训练并公开的，这里只做了格式转换；授权以原作者写的为准（下表照抄）。Every voice was trained and published by someone else; only the format was changed here. The terms are the author's own, copied below.

| 名字 | id | 出处 | 作者 | 作者写的授权 |
|---|---|---|---|---|
| 大肥鱼 | `dafeiyu` | [YukiKaze1337/DaFeiYu_rvc_v2_40k](https://huggingface.co/YukiKaze1337/DaFeiYu_rvc_v2_40k) | YukiKaze1337（Hugging Face） | MIT（作者注明：训练素材是机械合成音，不是真人录音） |
| 猫白灵 | `maobailing` | [maotianchen/maobailing_rvc](https://huggingface.co/maotianchen/maobailing_rvc) | maotianchen（Hugging Face） | Apache-2.0（作者注明：训练数据全部是语音合成的产物，没有用真人语音） |
| 高松灯 | `tomori` | [TogetsuDo/tomori-rvc](https://huggingface.co/TogetsuDo/tomori-rvc) | TogetsuDo（Hugging Face） | 其他（作者注明：非官方的社区训练产物，没有得到角色、演出者、作品或相关团体的认可或授权；请合法使用，不要把生成的声音当作官方演出或录音） |
| 千早爱音 | `anon` | [TogetsuDo/anon-rvc](https://huggingface.co/TogetsuDo/anon-rvc) | TogetsuDo（Hugging Face） | 其他（作者注明：非官方的社区训练产物，没有得到角色、演出者、作品或相关团体的认可或授权；请合法使用，不要把生成的声音当作官方演出或录音） |
| 若叶睦 | `mutsumi` | [TogetsuDo/mutsumi-rvc](https://huggingface.co/TogetsuDo/mutsumi-rvc) | TogetsuDo（Hugging Face） | 其他（作者注明：非官方的社区训练产物，没有得到角色、演出者、作品或相关团体的认可或授权；请合法使用，不要把生成的声音当作官方演出或录音） |
| 丰川祥子 | `sakiko` | [TogetsuDo/sakiko-rvc](https://huggingface.co/TogetsuDo/sakiko-rvc) | TogetsuDo（Hugging Face） | 其他（作者注明：非官方的社区训练产物，没有得到角色、演出者、作品或相关团体的认可或授权；请合法使用，不要把生成的声音当作官方演出或录音） |
| 三角初华 | `uika` | [TogetsuDo/uika-rvc](https://huggingface.co/TogetsuDo/uika-rvc) | TogetsuDo（Hugging Face） | 其他（作者注明：非官方的社区训练产物，没有得到角色、演出者、作品或相关团体的认可或授权；请合法使用，不要把生成的声音当作官方演出或录音） |
| 阿米娅 | `amiya` | [TogetsuDo/amiya-rvc](https://huggingface.co/TogetsuDo/amiya-rvc) | TogetsuDo（Hugging Face） | 其他（作者注明：非官方的社区训练产物，没有得到角色、演出者、作品或相关团体的认可或授权；请合法使用，不要把生成的声音当作官方演出或录音） |
| 东海帝王 | `teio` | [TogetsuDo/teio-rvc](https://huggingface.co/TogetsuDo/teio-rvc) | TogetsuDo（Hugging Face） | 其他（作者注明：非官方的社区训练产物，没有得到角色、演出者、作品或相关团体的认可或授权；请合法使用，不要把生成的声音当作官方演出或录音） |
| 芙莉莲 | `frieren` | [ichayc/RVC_Frieren](https://huggingface.co/ichayc/RVC_Frieren) | ichayc（Hugging Face） | OpenRAIL（作者注明：仅供学习交流，严禁商业用途；声音版权归声优种崎敦美和《葬送的芙莉莲》制作委员会；禁止用于政治、色情或侮辱性内容） |

- 两个共用模型（内容 HuBERT、音高 RMVPE）是 [MicMask 仓库](https://www.modelscope.ai/models/Taocrypt/MicMask) 转换好的文件，原样放在本仓库的发行版 `base-v1` 里（超过 100 MB，进不了仓库本身）。
- 样例里的两位说话人录音（`previews/source/`）来自 MicMask 仓库，CC0-1.0。
- 你是某个音色的作者或权利人、希望它下架：请开一个 issue，会删掉。If you are the author or rights holder of a voice and want it removed, open an issue and it will be taken down.
