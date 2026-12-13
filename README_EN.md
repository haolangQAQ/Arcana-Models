<p align="center">
  <a href="./README.md">中文</a> | <strong>English</strong>
</p>

<p align="center">
  <img src="./assets/arcana-models-banner.png" width="720" alt="Arcana-Models v1.0.0 Banner" />
</p>

<p align="center">
  <a href="https://github.com/haolangQAQ/ArcanaTag">📱 Main App: ArcanaTag</a> |
  <a href="https://github.com/haolangQAQ/ArcanaTag/releases/tag/v1.0.0">📦 Download Weights (v1.0.0)</a> |
  <a href="./THIRD_PARTY_LICENSES.md">⚖️ Zero-GPL Licenses</a>
</p>

> [!IMPORTANT]
> Companion model & distillation engineering repository for **[haolangQAQ/ArcanaTag](https://github.com/haolangQAQ/ArcanaTag)** (Released **2026-12-14**). Documents every model's student backbone, teacher ensemble, INT8/Q4 quantization rules, and our complete distillation postmortem pack.

> [!TIP]
> **Zero User Data Training**: All models are distilled strictly from publicly licensed datasets and open-source teachers — **never** from any user's local gallery.

---

## 🔬 Model Family (Student Bases & Teachers)

| Model | Student Base | Teacher Ensemble | Size (INT8/Q4) | Metric |
| :--- | :--- | :--- | ---: | :--- |
| **[Arcana-Matto](./模型详解/Arcana-Matto.md)** | `wd-convnext-tagger-v3` (448×448) | `cl_tagger_1_02` + `JTP-3` (e621/Furry) + `waifu-scorer-v4` + `fg-clip2` + `dinov2` | 131.83 MB | F1 `0.6339` |
| **[Arcana-Matto Lite](./模型详解/Arcana-Matto-Lite.md)** | `HGNetv2-B4 @ 384` | Same multi-teacher ensemble | 30.70 MB | F1 `0.3036` |
| **[Arcana-Fortuna](./模型详解/Arcana-Fortuna.md)** | Ladder Side-Adapter | Taps `s2/s3/s4/pooled` from Matto | 13.34 MB | `3×128-d` |
| **[Arcana-Mago](./模型详解/Arcana-Mago.md)** | `multilingual-e5-small` + Linear(384→768) | `qihoo360/fg-clip2-base` text encoder | 36.23 MB | Cos `0.99202` |
| **[Arcana-Mondo](./模型详解/Arcana-Mondo.md)** | `ConvNeXt-Large @ 512` (PC) | Same multi-teacher ensemble | 209.72 MB | F1 `0.5204` |
| **[Qwen3 Manga Translate](./模型详解/Arcana-Manga-Qwen3.md)** | `Qwen3-0.6B` / `1.7B` | Manga dialogue fine-tune (`Q4_K_M`) | 378 MB / 1.03 GB | `llama.cpp` MIT |
