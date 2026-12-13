<p align="center">
  <strong>中文</strong> | <a href="./README_EN.md">English</a>
</p>

<p align="center">
  <img src="./assets/arcana-models-banner.png" width="720" alt="Arcana-Models v1.0.0 Banner" />
</p>

<p align="center">
  <a href="https://github.com/haolangQAQ/ArcanaTag">📱 返回主应用 ArcanaTag</a> |
  <a href="https://github.com/haolangQAQ/ArcanaTag/releases/tag/v1.0.0">📦 下载全部权重 (v1.0.0)</a> |
  <a href="#-逐模型基底与教师详解">🔬 基底与教师详解</a> |
  <a href="#-蒸馏踩坑经验包">📚 蒸馏踩坑经验包</a> |
  <a href="./THIRD_PARTY_LICENSES.md">⚖️ 零 GPL 许可</a>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/Release-v1.0.0%20(2026--12--14)-2563EB?style=flat-square" alt="Release v1.0.0" />
  <img src="https://img.shields.io/badge/License-Apache--2.0-blue?style=flat-square" alt="Apache-2.0" />
  <img src="https://img.shields.io/badge/Compliance-Zero%20GPL%20%2F%20AGPL-10B981?style=flat-square" alt="Zero GPL" />
</p>

> [!IMPORTANT]
> 本仓库是 **[haolangQAQ/ArcanaTag](https://github.com/haolangQAQ/ArcanaTag)** 的配套模型与蒸馏工程仓（发布日期：**2026-12-14**）。这里完整记录了 Arcana 系列每个模型的**学生基底、教师模型组合、端侧 INT8/Q4 量化规范**，以及从零开始做多教师蒸馏时踩过的所有坑与**完整经验包**。

> [!TIP]
> **训练数据说明**：全部蒸馏模型均仅基于公开合规数据集与开源教师模型离线蒸馏产出，**绝不使用任何 ArcanaTag 用户的本地图库素材训练模型**。

---

## 🔬 逐模型基底与教师详解

| 模型 | 学生基底 (Student) | 教师模型组合 (Teachers) | 端侧文件与体积 | 核心指标 |
| :--- | :--- | :--- | :--- | :--- |
| **[Arcana-Matto](./模型详解/Arcana-Matto.md)**<br><sub>愚者 · 0</sub> | `SmilingWolf/wd-convnext-tagger-v3` (ConvNeXt-B, 448×448, Apache-2.0) | `cl_tagger_1_02` (Danbooru 22k) + `JTP-3` (e621/Furry/Kemono 8.8k) + `waifu-scorer-v4-beta` + `fg-clip2-base` + `dinov2` | `Arcana-Matto-v1-448-Q8.onnx`<br><sub>131.83 MB (INT8)</sub> | F1 `0.6339` |
| **[Arcana-Matto Lite](./模型详解/Arcana-Matto-Lite.md)**<br><sub>愚者 · 轻量版</sub> | `HGNetv2-B4 @ 384` (Apache-2.0) | 同上多教师联合蒸馏（6 头联合输出） | `Arcana-Matto-Lite-v2.1-384-Q8.onnx`<br><sub>30.70 MB (INT8) / 27.98 MB (QDQ)</sub> | F1 `0.3036` |
| **[Arcana-Fortuna](./模型详解/Arcana-Fortuna.md)**<br><sub>命运之轮 · X</sub> | 自研 Ladder Side-Adapter (外挂于 Matto 448) | 复用 Matto 主干 `s2/s3/s4/pooled` 中间特征蒸馏 | `Arcana-Fortuna-v1-Adapter-Q8.onnx`<br><sub>13.34 MB (INT8)</sub> | `3×128-d` 角色/画风/构图 |
| **[Arcana-Mago](./模型详解/Arcana-Mago.md)**<br><sub>魔术师 · I</sub> | `intfloat/multilingual-e5-small` (MIT) + `Linear(384→768)` | `qihoo360/fg-clip2-base` 文本编码器 (Apache-2.0) | `Arcana-Mago-v1-Q8.onnx`<br><sub>36.23 MB (INT8)</sub> | FP32/INT8 余弦 `0.99202` |
| **[Arcana-Mondo](./模型详解/Arcana-Mondo.md)**<br><sub>世界 · XXI</sub> | `ConvNeXt-Large @ 512` (215.6M, Apache-2.0, PC 端) | 同上多教师联合蒸馏 | `arcana_mondo_v2_q8.onnx`<br><sub>209.72 MB (INT8)</sub> | F1 `0.5204` |
| **[Qwen3 Manga Translate](./模型详解/Arcana-Manga-Qwen3.md)**<br><sub>离线漫画翻译</sub> | `Qwen3-0.6B` / `Qwen3-1.7B` (Apache-2.0) | 漫画对白微调 (`chat-v1`, 上下文 `takeLast(2)`) | `arcana_manga_qwen3_0.6b_q4_k_m.gguf`<br><sub>378 MB / 1.03 GB (`Q4_K_M`)</sub> | `llama.cpp` MIT |
| **[开源辅助组件](./模型详解/Auxiliary-Models.md)** | RT-DETR-v2 / Baberu OCR / ViT-base / Depth Anything V2 | 保留原始开源归属，零 GPL/AGPL | 见各卡片 | 零 GPL |

### 为什么严格排除这些模型？
- `Ultralytics YOLO11`（AGPL-3.0）：随 APK 分发会触发 AGPL 传染，已在早期彻底移除。
- `Camie Tagger v2`（GPL-3.0）：同上，已彻底移除。
- `cl_tagger_v2`：自定义限制性许可，蒸馏阶段严格排除，改用 Apache-2.0 的 `cl_tagger_1_02`。

---

## 📚 蒸馏踩坑经验包

所有真实训练与端侧量化过程中的失败复盘、避坑清单与脚本均整理在 [`经验包/`](./经验包/)：

- **[00_全过程复盘与蒸馏经验.md](./经验包/00_全过程复盘与蒸馏经验.md)**：从 0 到 1 完整复盘。
- **[03_错误与修复手册.md](./经验包/03_错误与修复手册.md)**：高频报错、代理断连、内存溢出与修复方案。
- **[08_Wave2蒸馏与量化踩坑实录.md](./经验包/08_Wave2蒸馏与量化踩坑实录.md)**：ARM64 ORT `ConvInteger` 崩溃、`FP16 Cast` 剔除、分词器裁剪与冻结头 F1 上限实录。
- **[22万张_v2训练失败复盘与根治方案.md](./经验包/22万张_v2训练失败复盘与根治方案.md)** & **[为什么前两轮会失手_纯BCE与PC基线对比.md](./经验包/为什么前两轮会失手_纯BCE与PC基线对比.md)**。
- **训练脚本与契约**：见 [`训练脚本与契约/`](./训练脚本与契约/)。

---

## 📦 权重下载

全部量化好的 `.onnx` / `.gguf` 权重与 `SHA256SUMS.txt` 均托管在主仓库 **[ArcanaTag Releases v1.0.0](https://github.com/haolangQAQ/ArcanaTag/releases/tag/v1.0.0)**。
