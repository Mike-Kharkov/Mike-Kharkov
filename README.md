# Mykhailo Kryvosheiev

**Principal Systems Architect & Independent R&D Engineer (FastLab)** · Ticino, Switzerland  
`Rust (2024)` · `Python` · `CUDA / Taichi` · `Bevy / WGPU / egui` · `C++ / OpenCL` · `NSGA-II / ML / TCN` · `Tokio / OHTTP` · `Vue.js / TypeScript` · `ONNX / MCP`

15+ years in software engineering with prior hands-on **NYSE equities trading & desk administration** background. Inventor of a proprietary ultra-high-throughput backtesting algorithm and builder of deterministic, non-commercial R&D software systems across quantitative finance, evolutionary & ML/DL research, exact symbolic compilers, local GPU RAG, native Rust/C++ desktop & mobile media engines, and privacy-first automated discovery.

> *Note: This account holds **166 private repositories (2016–2026)**—spanning shipped commercial client projects (concluded Feb 2022, NDA-protected) and current private, non-commercial, pre-revenue R&D prototypes (see contribution graph below for live anonymized activity: 1,100+ contributions/year). Below is a high-level architectural overview of the current R&D systems.*

---

### Independent R&D Portfolio

| System | Stack | Engineering Highlights |
|---|---|---|
| **FastLab Genetic Backtesting Engine** | `Rust` `Python` `Taichi` `CUDA` `NSGA-II` `PyTorch` `TCN / CNN` `Transformers` `Random Forest` `memmap2` `zstd` `Rayon` | Proprietary ultra-fast evolutionary discovery algorithm (**1T+ trade simulations/min**, up to 2T peak scale on a single desktop CPU without GPU; orders of magnitude faster — up to 10⁶× on exhaustive grid sweeps — than default MetaTrader 5/TSLab/Backtrader/pandas), full `500×500` TP/SL exit grids across 8 timeframes (M5–Yearly), mixed-coded **NSGA-II** (Deb constraint handling) plus ML/DL comparative R&D (**CNN/TCN**, **Amazon Chronos-Bolt Transformers**, **Darts**, **Random Forest / GPU Taichi Tree Paths**), 30+ GB mmap pools, SIMD/Roofline performance discipline, WAL fault-injection, Win32 Named Pipes MQL5 oracle bridge, bit-exact determinism, stability-first selection, blind out-of-sample (`2003–2011`). |
| **FastLab Visual Backtester** | `Rust` `Bevy` `WGPU` `egui` *(1:1 port from Vue/Canvas)* | 8-crate native Rust desktop engine with release-mode overflow checks for synchronized 8-TF manual & algorithmic historical trading across 32 instruments, instant deterministic history rewind, 0–100% strategy playback, and frame-level visual debugging. |
| **Deterministic Time-Series Pattern Compiler** | `Rust` `Rayon` `FCA / LCM` `Subgroup Discovery` `Branch-and-Bound` `Bitmap Indexing` `Hash-Consing` | Exact symbolic pre-indexing and query compiler for multi-candle, multi-timeframe financial structures without heuristic approximations: Formal Concept Analysis & closed itemset mining (**LCM**), **Subgroup Discovery** with linearized exact optimistic pruning, **hash-consing / unique tables**, e-graph / congruence-closure concepts, bit-vector projection (`occurrence deliver`), and empirical roofline benchmarking across 1,000+ audited papers. |
| **TaichiSearch (GPU RAG & AI Memory Vault)** | `Python` `Taichi GPU` `HDF5` `PyTorch` `ONNX int8` `MCP` | 3-stage local hybrid search (lexical + int8-quantized semantic vectors + GPU reranking), incremental indexing, and native MCP server giving AI agent workflows persistent, auditable memory over 1,000+ scientific papers and regression logs. |
| **Scientific Language & Phrase Player** | `Rust 2024` `Bevy` `egui` `C++ / CMake` `libmpv` `OpenCL` `Flutter / Android NDK` `Deepgram` | Multithreaded native desktop & mobile language-acquisition video player: custom OpenCL/C++ motion interpolation, 3-tier synchronized subtitles, multi-pass phrase loops, native YUV/PTS FFI bridge, background Rust (`ttf-parser`) PDF parallel-book export, Deepgram alignment, and an audited 15,500+ Italian corpus. |
| **Marketing Science** | `Rust 2024` `Bevy / egui` `Tokio` `Hyper` `OHTTP` `rustls` `Win32 / WinRT OCR` `ETW` `Pdfium` `SearXNG` `Ollama` `MCP` | Cross-platform Windows/Linux non-commercial R&D platform for white-hat, zero-budget organic discovery across 368 verified search engines: OHTTP privacy transport & TLS (`rustls`), Windows ETW DNS/TCP-IP telemetry, native WinRT Media OCR & Pdfium multi-format document ingestion (PDF/Office/EPUB/CHM/RTF/Email), `robots.txt`/ClearURLs compliance gating, local Ollama/Qwen inference, and private MCP desktop plugins. |

---

### Engineering Principles
- **Stability over one-off peaks:** profit scales with position size; structural stability does not.
- **Bit-exact verification & negative-result discipline:** deterministic baselines, WAL fault-injection gates, measured dead-end logs, and explicit proof boundaries before claiming completion.
- **Disciplined AI orchestration:** multi-machine Windows/Linux R&D workflows backed by local persistent RAG/MCP memory.

**Contact:** [LinkedIn](https://www.linkedin.com/in/mikekharkov/) · Ticino, Switzerland