# 水无月 空 语音模型（RVC 翻唱 + GPT-SoVITS 朗读）

《BALDR SKY》系列角色 **水无月 空（水無月 空）** 的语音合成 / 翻唱模型。

- **RVC 模型**：用于歌声转换（翻唱）
- **GPT-SoVITS 模型**：用于文字朗读（TTS）

两个模型都在社区成熟开源项目的基础上，用角色的游戏内语音训练而成。

> 非官方、非商业、爱好者项目。角色与语音版权归原作者 / 厂商所有，详见文末《声明》。

---

## 模型下载

| 模型 | 文件 | 大小 | 说明 |
|---|---|---|---|
| RVC | `sora.pth` | 54 MB | 32kHz / v2 / 收敛稳定版（推荐使用这一个） |
| RVC 索引 | `sora_added_IVF1177_Flat_nprobe_1_sora_v2.index` | 139 MB | 可选，提高音色相似度 |
| GPT-SoVITS GPT | `sora_v2-e15.ckpt` | 149 MB | v2Pro，15 epoch |
| GPT-SoVITS SoVITS | `sora_e8_s608.pth` | 129 MB | v2Pro，8 epoch |

下载方式：

- **GitHub Release**：<https://github.com/musumppp/sora-rvc-gpt-sovits-musumppp/releases/tag/v1.0.0>（单文件 < 200MB，无需 LFS）
- 国内直连 GitHub 慢时，可把 Release 链接交给任意 GitHub 加速镜像下载

目录结构：

```
weights/
├── rvc/
│   ├── sora.pth
│   └── sora_added_IVF1177_Flat_nprobe_1_sora_v2.index
└── gpt-sovits/
    ├── sora_v2-e15.ckpt
    └── sora_e8_s608.pth
```

---

## 一、RVC 翻唱：使用方法

上游：[Retrieval-based-Voice-Conversion-WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)

1. 把 `sora.pth` 放进 `assets/weights/`（或 WebUI 的权重目录）
2. 把 `.index` 放进 `assets/indices/`
3. 启动 WebUI，模型选 **`sora`**
4. 主要参数（实测可用）：

| 参数 | 推荐值 | 说明 |
|---|---|---|
| 推理音调 | `0` | 原调。音域合适时不要移调 |
| 检索特征占比 | `0.75` | 越高越贴音色；太高容易出沙音 |
| 保护清辅音 | `0.33` | 默认 |
| 音高提取 | `rmvpe` | GPU 上效果最好 |
| 目标采样率 | 与输出对齐（44.1k/48k） | 否则会变调 |

### 命令行示例

```bash
python infer/cli.py \
  --model sora.pth \
  --input vocal.wav \
  --output out.wav \
  --pitch 0 \
  --index-rate 0.75 \
  --protect 0.33 \
  --format wav
```

> 没有索引文件时 `--index-rate` 必须为 `0`，否则会报 "No usable added index"。

### 已知限制（真实使用总结）

1. **高音区**：原唱持续高于约 **500–525Hz（C5）** 时，模型可能发虚、出沙音。这是训练语料（日常台词）里几乎没有高音长音造成的。
2. **同时有两个声部**（主唱 + 响度接近的低音和声 / 多人合唱）时，RVC 会把两个音高混着唱，结果会很崩。喂进去之前应尽量把主唱单独分出来。
3. **输入必须是有明确音高的嗓音**。气声 / 耳语类的段转换效果很差。
4. 推荐输入：**分离干净的单人干声**，中位音高 250–420Hz 最稳；片段 15–30 秒；长文件建议分段转换（长文件直接推理可能爆显存）。

---

## 二、GPT-SoVITS 朗读：使用方法

上游：[GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)（使用 **v2Pro**）

1. 把 `sora_v2-e15.ckpt` 放进 `GPT_weights_v2Pro/`
2. 把 `sora_e8_s608.pth` 放进 `SoVITS_weights_v2Pro/`
3. 启动 WebUI（整合包 `go-webui.bat`），版本选 v2Pro，依次加载 GPT 和 SoVITS 权重
4. 参考音频：任意一段该角色的干净语音（2–10 秒），语言选 **日文**
5. 文本也必须是日文；输出为 32kHz 单声道

> 只对日文有效：训练标注全部是日语（`.list` 里 `JA`），未做中文 / 英文迁移。

---

## 三、训练信息

| 项目 | 值 |
|---|---|
| 数据来源 | 游戏《BALDR SKY DIVE》解包语音，筛选后的单人干声 |
| 数据量 | 约 430 条 / 41 分钟，2.5–10.5 秒/条 |
| 清洗 | 剔除机械音、空白、过短、过噪片段；人工低质样本复核 |
| RVC 训练 | 32kHz / v2 / f0；batch 4，约 16–18 分钟（RTX 4060 Laptop 8G） |
| GPT-SoVITS | v2Pro；SoVITS 8 epoch（batch 4）+ GPT 15 epoch（batch 4），约 25 分钟 |

未包含原始游戏语音文件（版权原因），只发布训练得到的权重。

---

## 四、常见问题

**Q: 模型是哪个角色的语音？**
A: 陆战装甲游戏《BALDR SKY》（戯画 / GIGA，现已由原班底续作）女主角之一 **水无月 空**。具体以游戏内实际语音为准。

**Q: 用 RVC 时角色声音偏闷 / 偏亮怎么办？**
A: 调索引率（0.5–0.85），或换参考人声（越干净、越接近原游戏音色的越好）。不建议用 `protect` 超过 0.5。

**Q: 输出有“像羊叫 / 沙沙声”？**
A: 先检查输入：是不是高音长音、是不是有第二个声部、有没有伴奏残留。这三类原因占绝大多数。

**Q: 可以商用吗？**
A: 不可以。见下方声明。

---

## 五、致谢

- [RVC-Project / Retrieval-based-Voice-Conversion-WebUI](https://github.com/RVC-Project/Retrieval-based-Voice-Conversion-WebUI)
- [RVC-Boss / GPT-SoVITS](https://github.com/RVC-Boss/GPT-SoVITS)
- 语音分离：[Mel-Band RoFormer karaoke (aufr33/viperx)](https://github.com/ZFTurbo/Music-Source-Separation-Training)
- 以及所有开源社区的前人工作

---

## 六、声明

- 模型由爱好者基于**公开发行的游戏语音**训练，**仅供学习、研究与个人非商业使用**。
- 《BALDR SKY》角色、剧本与原始语音的著作权归原发行公司 **GIGA（戯画）** 及相关权利方所有。
- 本仓库与 GIGA、有关公司及角色声优无任何关联、未获其授权或认可。
- 不得将模型用于商业用途、公开招聘 / 冒充真人声优、制作违法或人身攻击内容。
- 如权利方要求，将立即删除相关内容（请通过 Issues 联系）。

模型权重单独适用上述声明；仓库内的说明文字与脚本若需许可，以 MIT 许可提供（见 `LICENSE`）。

---

## 关联

- 作者 GitHub：[@musumppp](https://github.com/musumppp)
