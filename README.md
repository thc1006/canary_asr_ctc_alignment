Canary-1B-V2 ASR + FastConformer CTC Forced Alignment

## Key Features

- **Two-step workflow**: Cell 1 installs dependencies and auto-restarts the runtime; Cell 2 runs the full pipeline end to end with a single click.
- **25-language support**: Powered by **Canary-1B-V2** for multilingual ASR and speech translation across 25 European languages.
- **GPU-aware optimization**: Automatically detects T4, L4, A100, H100, and G4-class GPUs, then tunes batch size, precision, and chunk settings accordingly.
- **Word-level timestamps**: Uses **CTC + Viterbi forced alignment** to generate fine-grained word timing for subtitles and transcripts.
- **Multiple output formats**: Automatically exports **SRT**, **VTT**, and **TXT** outputs.
- **Long-audio ready**: Supports multi-hour recordings with chunked inference and segmented alignment.
- **Background loading**: Downloads models and uploads files in parallel to reduce idle wait time.

---

## Language Configuration Guide

**Canary-1B-V2** supports 25 languages.  
Update `source_lang` and `target_lang` in the **Cell 5 manifest**:

```python
# Language codes
# bg, hr, cs, da, nl, en, et, fi, fr, de, el,
# hu, it, lv, lt, mt, pl, pt, ro, sk, sl, es, sv, ru, uk

# ASR (transcription): source_lang = target_lang
"source_lang": "fr", "target_lang": "fr"

# AST (speech translation): set taskname = "ast"
"taskname": "ast", "source_lang": "de", "target_lang": "en"
````

Make sure the **CTC alignment model** matches the selected language as well:

```python
config.ctc_model = "stt_de_fastconformer_hybrid_large_pc"  # German
config.ctc_model = "stt_fr_fastconformer_hybrid_large_pc"  # French
config.ctc_model = "stt_es_fastconformer_hybrid_large_pc"  # Spanish
```


## References

| Resource            | Link                                                                                                                 |
| ------------------- | -------------------------------------------------------------------------------------------------------------------- |
| Canary-1B-V2        | [Hugging Face](https://huggingface.co/nvidia/canary-1b-v2)                                                           |
| Canary-1B-Flash     | [Hugging Face](https://huggingface.co/nvidia/canary-1b-flash)                                                        |
| NeMo Forced Aligner | [Documentation](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/tools/nemo_forced_aligner.html) |
| NeMo GitHub         | [NVIDIA-NeMo/NeMo](https://github.com/NVIDIA-NeMo/NeMo)                                                              |

### Colab GPU Reference (March 2026)

> Availability may vary by Colab plan, region, and runtime pool.

| GPU               |  VRAM | Architecture | BF16 | Recommended Batch |
| ----------------- | ----: | ------------ | ---- | ----------------: |
| T4 (Free Tier)    | 16 GB | Turing       | ❌    |                 8 |
| L4                | 24 GB | Ada Lovelace | ✅    |                16 |
| A100-40           | 40 GB | Ampere       | ✅    |                32 |
| A100-80           | 80 GB | Ampere       | ✅    |                48 |
| H100              | 80 GB | Hopper       | ✅    |                48 |
| G4 (RTX PRO 6000) | 96 GB | Blackwell    | ✅    |                64 |

---

## 功能特色
- **兩步執行**：Cell 1 安裝 (自動重啟)，Cell 2 一鍵完成全部工作
- **25 語言支援**：Canary-1B-V2 支援英/法/德/西等 25 種歐洲語言
- **GPU 自適應**：自動識別 T4/L4/A100/H100/G4 並優化 batch/精度/分塊
- **Word 級時間戳**：CTC Viterbi 強制對齊，精度達 50-80ms
- **SRT/VTT/TXT 輸出**：自動產生字幕檔與純文字稿
- **超長音檔支援**：分塊推論 + 分段對齊，支援數小時音檔
- **背景載入**：模型下載與檔案上傳同時進行

---
## 語言切換指南

Canary-1B-V2 支援 25 種語言。修改 Cell 5 manifest 中的 `source_lang` / `target_lang`：

```python
# 語言代碼
# bg, hr, cs, da, nl, en, et, fi, fr, de, el,
# hu, it, lv, lt, mt, pl, pt, ro, sk, sl, es, sv, ru, uk

# ASR (轉錄)：source_lang = target_lang
"source_lang": "fr",  "target_lang": "fr"

# AST (翻譯)：taskname = "ast"
"taskname": "ast", "source_lang": "de", "target_lang": "en"
```

CTC 對齊模型也應對應切換語言：
```python
config.ctc_model = "stt_de_fastconformer_hybrid_large_pc"  # 德語
config.ctc_model = "stt_fr_fastconformer_hybrid_large_pc"  # 法語
config.ctc_model = "stt_es_fastconformer_hybrid_large_pc"  # 西語
```

---

## 參考資料

| 項目 | 連結 |
|------|------|
| Canary-1B-V2 | [HuggingFace](https://huggingface.co/nvidia/canary-1b-v2) |
| Canary-1B-Flash | [HuggingFace](https://huggingface.co/nvidia/canary-1b-flash) |
| NeMo Forced Aligner | [Docs](https://docs.nvidia.com/nemo-framework/user-guide/latest/nemotoolkit/tools/nemo_forced_aligner.html) |
| NeMo GitHub | [NVIDIA-NeMo/NeMo](https://github.com/NVIDIA-NeMo/NeMo) |

### Colab GPU 規格 (2026-03)

| GPU | VRAM | 架構 | BF16 | 建議 Batch |
|-----|------|------|------|------------|
| T4 (免費) | 15 GB | Turing | ❌ | 8 |
| L4 | 24 GB | Ada | ✅ | 16 |
| A100-40 | 40 GB | Ampere | ✅ | 32 |
| A100-80 | 80 GB | Ampere | ✅ | 48 |
| H100 | 80 GB | Hopper | ✅ | 48 |
| G4 (RTX PRO 6000) | ~96 GB | Blackwell | ✅ | 64 |
