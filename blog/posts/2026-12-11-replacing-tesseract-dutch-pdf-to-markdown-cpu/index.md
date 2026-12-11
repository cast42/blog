---
title: "Replacing Tesseract for Dutch PDF-to-Markdown on CPU in RAG Pipelines"
date: 2026-12-11
description: "Benchmarking five local CPU-only PDF-to-Markdown pipelines—Tesseract 5, Docling + RapidOCR, LightOnOCR-3-0.8B, LiteParse + OCRia-nano-1.5, and Kreuzberg—on real Flemish government PDFs for RAG ingestion."
tags: ["ocr", "pdf", "markdown", "rag", "python", "docling", "liteparse", "lightonocr", "kreuzberg", "tesseract"]
---

# Replacing Tesseract for Dutch PDF-to-Markdown on CPU in RAG Pipelines

When you deploy a RAG pipeline inside a customer environment, document ingestion fails long before retrieval or prompting. Customer PDFs rarely arrive as clean, single-column text. They arrive with multi-column layouts, sparse numeric tables, rotated margin headers, and visual flowcharts—and in regulated or on-prem deployments, you often have to parse them locally on plain CPUs with no GPU cluster and no cloud OCR API.

For years, **Tesseract** was the default CPU fallback. On December 10, 2026, LlamaIndex released [OCRia-nano-1.5](https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5)—a 32M-parameter local OCR and layout model inside LiteParse that claims structured tables and 26+ pages per second on CPU. That release was the right moment to benchmark five local CPU pipelines head-to-head and answer a practical engineering question: **which CPU-only parser should replace Tesseract when your downstream consumer is a RAG chunker and an LLM?**

<!-- more -->

To test this without synthetic toy documents, I built a reproducible Python harness ([cast42/dutch-pdf-ocr-poc](https://github.com/cast42/dutch-pdf-ocr-poc)) and evaluated five local CPU approaches against manually verified ground-truth Markdown on two real Flemish government PDFs.

## The Architecture at a Glance

The benchmark compares five distinct parser families—classical LSTM OCR, pure-Rust stream extraction, ONNX layout-plus-table pipelines, and a sub-1B vision-language model (VLM). For forward deployed engineers, the useful takeaway is not just which single binary scores highest, but how these engines map onto a tiered CPU ingestion pipeline:

![Benchmark map and tiered CPU PDF-to-Markdown routing architecture for RAG](cpu-pdf-routing-diagram.svg)

Before looking at the benchmark numbers, it helps to see *why* real government and enterprise PDFs break naive ingestion pipelines.

## Why Real-World PDFs Break RAG Ingestion

A RAG pipeline depends on three properties that plain OCR ignores: **reading order** (so chunks do not splice unrelated sentences), **table structure** (so row-and-column alignment survives chunking), and **character fidelity** (in Dutch, losing diacritics such as `ë`, `ï`, `é`, and `ĳ` degrades both lexical search and entity matching).

I selected two public Flemish government PDFs that pack those failure modes into ten real pages:

1. **B3W Infofiche — *Bodemverdichting bij grasland* (2 pages):** A [two-column agricultural factsheet](https://www.b3w.vlaanderen.be/files/Kennispunt/Bodembewerking/Bodemverdichting/Infofiche-Bodemverdichting-op-grasland-2.pdf) with numbered sections (1–6), nested bullet lists connected by inline visual arrows (`→`), Dutch diacritics (`poriën`, `à`, `potentiële`, `risico's`), a compact citation footer, and a branching Yes/No decision flowchart on page 2.
2. **Sport Vlaanderen — *Factsheet SportKompas* (8 pages):** An [editorial report](https://publicaties.vlaanderen.be/view-file/73798) with two-column prose flowing across column breaks, rotated vertical sidebar headers (`KENNISPLATFORM SPORT VLAANDEREN`), three dense multi-year numeric tables (`Tabel 1–3`, 2017–2024) containing empty cells, `<5` privacy-suppressed values, thousands separators (`2.113`, `2.350`), and percentages, plus a raster map infographic (`Afbeelding 1`) and dark-blue callout boxes with white text.

![Four visual parsing traps extracted from the two benchmark PDFs: two-column prose with a rotated sidebar, a raster map with embedded province totals, a sparse multi-year numeric table, and a branching decision flowchart](pdf-parsing-traps.png)

Every panel above corresponds to a concrete RAG failure:

- **Panel 1 (Two-column flow + rotated sidebar):** A parser that scans left-to-right merges column 1 and column 2 into incoherent sentences and injects vertical margin gibberish into the chunk.
- **Panel 2 (Numbers inside a raster map):** Layout parsers that emit `<!-- image -->` drop the province totals (`9.859`, `6.606`, `12.922`) unless OCR runs on the graphic itself.
- **Panel 3 (Sparse numeric tables):** Missing cells cause column shifts, and single-token OCR errors (`481` → `zen`) let an LLM cite fabricated numbers with full confidence.
- **Panel 4 (Visual flowcharts):** Spatial arrows encode conditional rules (`>10 cm` → *Diepwoelen*, `0–10 cm` → *Oppervlakkige graslandbeluchting*). Flattening the boxes into raw text destroys the logic.

### Preserving Source Typos in Ground Truth

I transcribed and visually verified every page of both PDFs into reference Markdown (`data/ground_truth_md/`). That review turned up three typos printed inside the official published PDFs: `bodemconditites` (B3W page 1) and `bodemverichting` (B3W page 2 footer), plus `vierde leerlaar` (SportKompas page 1).

I kept those typos in the ground truth. An OCR engine should transcribe what appears on the page; silently correcting the ground truth would penalize faithful extractors. In production RAG, note that VLM parsers sometimes "auto-correct" source typos—helpful for general search, risky for legal or audit workflows that require verbatim fidelity.

## The Five Local CPU Pipelines

All five pipelines ran locally on the same Mac CPU with no external APIs or GPU offloading. For enterprise deployments, licensing matters as much as accuracy, so I included each stack's license alongside its architecture:

| Track | Engine / Model | Architecture | License |
| :--- | :--- | :--- | :--- |
| **Baseline** | **Tesseract 5** (`nld+eng`) | Classic LSTM OCR via `pytesseract` + `pypdfium2` | Apache 2.0 |
| **Track A** | **Docling + RapidOCR** (`onnxruntime`) | Layout detector + `TableFormer` (fast mode) + ONNX OCR | MIT |
| **Track B** | **`LightOnOCR-3-0.8B`** (`llama.cpp` GGUF) | End-to-end 0.8B VLM (`Q8_0` + `mmproj`) via `llama-mtmd-cli` | Apache 2.0 |
| **Track C** | **LlamaIndex `LiteParse` (`2.23.3`) + [`OCRia-nano-1.5`](https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5)** | Rust-backed local parser + 32M-parameter ONNX OCR & `LayoutNet` / `TableNet` | Apache 2.0 (`LiteParse`) + modified Open RAIL-M (weights; free under $2M rev/funding) |
| **Track D** | **Kreuzberg** (`4.10.4`) | Pure-Rust extraction engine with Markdown export + modular Tesseract / PaddleOCR backends | MIT |

## How the Evaluation Measures RAG Readiness

Each run logs accuracy, structure, latency, and memory:

- **CER & WER:** Character and Word Error Rate computed with `jiwer` after whitespace normalization (lower is better; `0.000` is an exact match). *Caveat:* string-edit metrics penalize valid structural differences. Emitting an HTML `<table><tr><td>` block instead of a Markdown `| ... |` pipe table inflates CER even when every cell value is exact.
- **Diacritics:** Recall on Dutch diacritic characters (`ë`, `ï`, `é`, `è`, `ê`, `ü`, `ö`, `ä`, `ĳ`).
- **Headings / Lists / Tables:** Counts of Markdown headings (`#`), list items, and Markdown or HTML tables—a quick check for whether the parser preserves hierarchy for structure-aware chunking.
- **Load (s), Med (s/p), P95 (s/p):** Cold-start initialization time plus median and 95th-percentile latency in seconds per page.
- **Peak RSS (MB):** Peak resident memory of the Python process via `psutil`. For `lightonocr`, `llama-mtmd-cli` runs as a child process, so its ~0.8–1.2 GB weight footprint sits outside the Python parent RSS.

## Benchmark Results

| Pipeline | Document | CER | WER | Diacritics | Headings | Lists | Tables | Load (s) | Med (s/p) | P95 (s/p) | Peak RSS (MB) |
| :--- | :--- | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: | ---: |
| **tesseract** | `b3w-infofiche` (2p) | 0.240 | 0.350 | 100.0% | 0 | 17 | 0 | 0.00 | 0.75 | 0.85 | 444.9 |
| **tesseract** | `sportkompas` (8p) | 0.350 | 0.485 | 80.0% | 0 | 8 | 0 | 0.00 | 0.50 | 0.70 | 455.1 |
| **docling** | `b3w-infofiche` (2p) | 0.297 | 0.382 | 100.0% | 14 | 39 | 0 | 0.06 | 8.53\* | 8.53\* | 1401.3 |
| **docling** | `sportkompas` (8p) | **0.220** | **0.192** | 80.0% | 12 | 6 | **3** | 0.09 | **0.70** | **0.70** | 2445.8 |
| **lightonocr** | `b3w-infofiche` (2p) | **0.196** | **0.158** | 100.0% | 2 | 37 | 0 | 0.00 | 9.88 | 13.90 | 364.1\*\* |
| **lightonocr** | `sportkompas` (8p) | 0.667\*\*\* | 0.603\*\*\* | 80.0% | 10 | 6 | **3** | 0.00 | 3.91 | 12.21 | 267.3\*\* |
| **liteparse** (`1.5.0`) | `b3w-infofiche` (2p) | 0.295 | 0.367 | 100.0% | 6 | 8 | 0 | 0.01 | 0.63 | 0.63 | 625.0 |
| **liteparse** (`1.5.0`) | `sportkompas` (8p) | 0.360 | 0.355 | **100.0%** | 13 | 0 | 4\*\*\*\* | 0.00 | 0.17 | 0.17 | 1779.6 |
| **kreuzberg** (`4.10.4`) | `b3w-infofiche` (2p) | 0.413 | 0.538 | 100.0% | 5 | 1 | 0 | 0.00 | **0.17** | **0.17** | **387.1** |
| **kreuzberg** (`4.10.4`) | `sportkompas` (8p) | 0.468 | 0.611 | 80.0% | 58 | 35 | 0 | 0.00 | **0.01** | **0.01** | **399.4** |

*\*Docling's `8.53 s/p` on the 2-page PDF includes one-time layout and `TableFormer` warm-up; once warmed up on the 8-page report, latency drops to `0.70 s/p`.*  
*\*\*Python parent RSS only; the `llama-mtmd-cli` subprocess uses ~0.8–1.2 GB separately.*  
*\*\*\*Inflated by HTML `<table><tr><td>` tags vs. Markdown pipe tables in ground truth (plus `<think>` and image placeholders); the extracted table numbers themselves are exact.*  
*\*\*\*\*3 real tables plus 1 extra table extracted from the province callouts inside the page-2 map graphic.*

## What Actually Breaks Inside the Markdown

Aggregate error rates hide the exact defects that poison retrieval. Inspecting the generated Markdown shows how each engine behaves when its output enters a chunker:

### 1. Tesseract 5: Fast Plain Text, Broken RAG Input

Tesseract runs at `0.50–0.75 s/page` inside ~450 MB of RAM and preserves Dutch diacritics well on clean prose. On structured documents, it fails every requirement for RAG:

- **Zero document hierarchy:** `0` headings and `0` tables across both PDFs, leaving a chunker with no structural split boundaries.
- **Scrambled two-column reading order:** Tesseract reads across both columns line by line:
  > *"Tussen 2017 en 2024 namen meer dan 48.000 schoolkinderen. Bij de drie andere provincies kinderen deel aan een SportKompas-sessie. ligt het participatietotaal..."*
- **Corrupted table values:** Province names vanish and numbers turn into noise (`481` → `zen`, `2.113` → `2183`, `48182` → `aa1s2`).
- **Margin and symbol artifacts:** The rotated sidebar turns into `NIUAONYYIA LYOdS WUOALVTIJSINNDI`, and `I DO` / `I LIKE` become `| DO` / `| LIKE`.

Indexing that output guarantees silent numerical hallucinations downstream.

### 2. Docling + RapidOCR (ONNX): Best All-Around CPU Default

On the 8-page `sportkompas` report, Docling achieved the **lowest WER (`0.192`)** at **`0.70 s/page`**—nearly matching Tesseract's throughput while emitting clean Markdown headings, hyperlinks, and **all three multi-year tables with exact cell alignment and numbers**.

Two operational trade-offs remain:

- **Memory footprint:** Peak RSS reached `1.4–2.4 GB`, so size CPU worker containers accordingly (and keep a warm worker pool to amortize the one-time `TableFormer` startup).
- **Rule-based edge cases:** Docling interleaved one two-column paragraph on page 3 and skipped the white text inside the dark-blue sport callouts on page 4 (`<!-- image -->`).

### 3. LightOnOCR-3-0.8B (GGUF): Cleanest Visual Reading Order

Even under 1B parameters, `LightOnOCR-3-0.8B` handled visual layout better than every rule-based pipeline:

- **Lowest error on the 2-page infographic:** `CER 0.196`, `WER 0.158`, `100%` diacritics, and clean bullet lists.
- **Intact reading order and exact table numbers:** On `sportkompas`, two-column prose stayed in order and every single number in `Tabel 1` matched ground truth.

The trade-offs are engineering-solvable but real:

- **CPU latency:** `3.9–9.9 s/page` (P95 `13.9 s/page`)—too slow for synchronous uploads, fine for async ingestion queues or targeted page escalation.
- **Lightweight post-processing required:** You must strip `<think>` tags and convert HTML `<table>` blocks into Markdown pipe tables before feeding a Markdown-only chunker.

### 4. LiteParse + `OCRia-nano-1.5`: Fastest Structured CPU Parser

LlamaIndex's Rust + ONNX stack (`liteparse 2.23.3` with `ocria-nano@1.5.0`) processed the 8-page report in **`1.36s` total (`0.17 s/page`)**—roughly 4× faster than Docling and 3× faster than Tesseract. It was also the only pipeline to reach **100% diacritics on both PDFs** and the only one to extract the province callouts from the page-2 map (`Afbeelding 1`) into a Markdown table.

Upgrading from `1.0.1` to `1.5.0` fixed several earlier issues: `Tabel 1` became a clean, exact Markdown pipe table, map OCR improved (`Oost-Vlaanderen` and `Limburg` read cleanly and Cyrillic artifacts disappeared), WER dropped by 7+ points, and peak RSS fell by ~540 MB.

Three rough edges remain for FDEs evaluating it for production:

- **Small-model OCR slips:** On the map graphic, `Vlaams-Brabant` became `Maams-Brabant`.
- **Inconsistent table formatting:** `Tabel 2` fell back to HTML `<table>` with a merged `<th colspan="2">` header, and one short two-column intro sentence on page 3 was interleaved.
- **License gate:** `LiteParse` itself is Apache 2.0, but the `OCRia-nano-1.5` weights use a **modified Open RAIL-M license**—free for personal, research, and commercial use under $2M annual revenue or funding, with a commercial agreement required above that threshold or for competing parsing services. Clear this with customer legal before deploying at enterprise scale.

### 5. Kreuzberg (Rust): Fastest Plain-Text Extractor, Weak Layout Reconstruction

Written in Rust with native Python bindings under an MIT license, **Kreuzberg** finished the 8-page report in **`0.06s` (`0.01 s/page`)** at **`~399 MB` peak RSS**—17× faster than LiteParse and 70× faster than Docling. It even surfaced the PDF's embedded accessibility alt-text.

Without a neural layout or table model on born-digital pages, however, its Markdown output broke down for RAG:

- **Raw PDF content-stream order:** On page 1, the footer link appeared before `1. Situering`, and the `Factsheet` title landed at the bottom.
- **No table reconstruction:** `0` tables detected across `sportkompas`.
- **Noisy Markdown tokens:** Hyphenated phrases like `I LIKE- en het I DO-rapport` turned into stray list items (`- \-`), and wrapped lines became `###` headings (`58` headings total, pushing WER to `0.611`).

Use Kreuzberg when you need ultra-fast, low-memory text extraction for keyword indexing or pre-filtering—not when your RAG pipeline needs structured Markdown tables and clean section hierarchy.

## Deployment Playbook for Forward Deployed Engineers

**Stop shipping Tesseract for PDF-to-Markdown in RAG pipelines.** Keep Tesseract only when you need plain single-column text for legacy keyword search. For structured Markdown on CPU-only infrastructure, choose by your customer's constraints:

1. **Default enterprise choice (permissive license): Docling + RapidOCR (ONNX).** At `~0.70 s/page` under an MIT license, with the best multi-page WER (`0.192`) and exact Markdown pipe tables, Docling covers most customer documents without a GPU. Keep workers warm to avoid paying the initial `TableFormer` startup per job, and budget ~2.5 GB RAM per worker.
2. **High-volume local ingestion (check license first): LiteParse + `OCRia-nano-1.5`.** At `~0.17 s/page` with 100% Dutch diacritic recall and raster map extraction, it is hard to beat on throughput—provided the Open RAIL-M revenue/funding threshold fits the deployment and your pipeline tolerates occasional HTML table fallbacks.
3. **Hard visual layouts: `LightOnOCR-3-0.8B` (GGUF).** Reserve a sub-1B VLM for pages heavy on flowcharts, dark callout boxes, complex multi-column layouts, or degraded scans. Run it on CPU in an async queue (or move it to Apple Silicon Metal / a small GPU if you need `< 1 s/page`), and add a deterministic post-processor to strip `<think>` tags and normalize HTML tables to Markdown.

**The production pattern to ship:** combine a cheap page inspector with tiered routing. Inspect every page with `pypdfium2` first, route standard born-digital and clean scanned pages through **Docling + RapidOCR** (or **LiteParse**) on CPU, and escalate only the visually dense or low-confidence pages to **LightOnOCR-3-0.8B**. You get sub-second average throughput on commodity CPUs without letting broken tables or scrambled columns into your vector store.

## Links

- [Benchmark repository, ground truth, and evaluation scripts](https://github.com/cast42/dutch-pdf-ocr-poc)
- [LlamaIndex OCRia-nano-1.5 announcement](https://www.llamaindex.ai/blog/introducing-ocria-nano-1-5)
- [B3W Infofiche — Bodemverdichting bij grasland (PDF)](https://www.b3w.vlaanderen.be/files/Kennispunt/Bodembewerking/Bodemverdichting/Infofiche-Bodemverdichting-op-grasland-2.pdf)
- [Sport Vlaanderen — Factsheet SportKompas (PDF)](https://publicaties.vlaanderen.be/view-file/73798)
