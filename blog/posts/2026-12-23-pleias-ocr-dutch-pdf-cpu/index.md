---
title: "Can a 28M-parameter model replace Tesseract on Dutch PDFs?"
date: 2026-12-23
description: "Pleias-OCR beats Tesseract on clean page images at almost twice the speed, then loses two tables and changes its answer when the same page is rendered differently."
tags: ["ocr", "pdf", "markdown", "rag", "python", "pleias", "tesseract", "docling", "liteparse"]
---

# Can a 28M-parameter model replace Tesseract on Dutch PDFs?

[Pleias-OCR](https://huggingface.co/PleIAs/Pleias-OCR) is an open OCR model with 28.3 million parameters and an MIT license. It turns a page image into Markdown and runs on a CPU. That makes it interesting for the problem in my [earlier post on replacing Tesseract](../2026-12-11-replacing-tesseract-dutch-pdf-to-markdown-cpu/index.md): parsing Dutch PDFs on a customer's machine, without a GPU or a cloud API.

So I added it to the same benchmark. On clean page images it made fewer errors than Tesseract and took about half the time. I still wouldn't switch to it yet.

<!-- more -->

## The test

I used the same two Flemish government PDFs as before: a 2-page factsheet on soil compaction (B3W) and an 8-page report on a sports programme (SportKompas). Both have a text layer, which some tools can read directly. To compare real OCR, I ran every tool under two conditions:

- **Native:** the original PDFs, including their text layer.
- **Raster:** copies in which every page is only an image, rendered at 200 DPI. These are clean renders, not real scans.

Everything ran on the CPU of an Apple M4 Pro, with 4 threads where a tool lets you set that. Each pipeline had one warm-up run and three measured runs.

The scores below are text WER: the share of words that are wrong, missing or added, after removing Markdown and table syntax. Lower is better. Text in the wrong order also counts as an error.

I ran the experiment with Claude Code and wrote down the decision rules before looking at any Pleias score:

- Pleias replaces LiteParse for OCR if it has a lower text WER on both PDFs, finds at least 99% of the diacritics, and needs at most 0.5 seconds per page.
- Pleias challenges Docling if its text WER is within 0.02 on both PDFs and the SportKompas tables are correct.
- Otherwise, my earlier recommendation stands.

## The result: my recommendation stands

These are the results on the raster PDFs. Time includes loading the model and rendering the pages.

| Pipeline | Text WER, B3W | Text WER, SportKompas | Seconds per page, B3W | Seconds per page, SportKompas |
| :--- | ---: | ---: | ---: | ---: |
| **Pleias-OCR** | **0.135** | 0.281 | **0.39** | 0.31 |
| LiteParse | 0.309 | **0.095** | 0.54 | **0.18** |
| Docling | 0.319 | 0.134 | 3.38 | 1.24 |
| Tesseract | 0.316 | 0.331 | 0.77 | 0.56 |
| Kreuzberg | 0.531 | 0.353 | 0.74 | 0.25 |

I left LightOnOCR out of this table, because it needs a GPU to be usable.

On B3W, Pleias has less than half the errors of any other tool in the table. On SportKompas it falls well behind LiteParse and Docling. It passes the speed limit but fails the other requirements, so neither rule is met.

One of those failures needs context. Pleias found 80% of the diacritics on SportKompas, but the reference text only has five. It missed one, in a small label on a map. Docling and Tesseract missed the same one.

## Where it breaks: tables

SportKompas has three tables with numbers per province and year. This is the second one:

![Table 2 from the SportKompas report, with the number of participating municipalities per province from 2017 to 2024](sportkompas-table-2.png)

And this is how Pleias read its first rows:

```text
1EE11 |    | 5   |      |    | 6  |   |   |    |    | — |
      | 7  | 655 | 6545 | 55 | 69 | 5 | 9 |    | 42 |
      | 65 | 20  |      | 60 |
STr   |    | 25  |      | 5  | 6  | 8 | 12 | 22 | 27 | 0 |
```

The province names are gone, rows have merged, and `6545` appears nowhere in the original. The third table loses its province column, so you can no longer tell which row belongs to which province. The first table is almost right: 66 of its 71 filled cells match.

Over the three tables, Pleias got 94 of 245 filled cells right. Docling got 244.

A wrong number like that is hard to notice later. If this goes into a search index, a language model can quote `6545` as if it were in the report.

## Pleias against Tesseract

My rules didn't compare Pleias with Tesseract. I added this comparison after seeing the results, so treat it as an observation and not as a test I planned.

| Condition | PDF | Text WER, Pleias | Text WER, Tesseract | Seconds per page, Pleias | Seconds per page, Tesseract |
| :--- | :--- | ---: | ---: | ---: | ---: |
| Raster | B3W | **0.135** | 0.316 | **0.39** | 0.77 |
| Raster | SportKompas | **0.281** | 0.331 | **0.31** | 0.56 |
| Native | B3W | 0.446 | **0.316** | **0.40** | 0.73 |
| Native | SportKompas | 0.334 | **0.324** | **0.29** | 0.49 |

Pleias is 1.7 to 2 times as fast in every case. On the raster PDFs it also makes fewer errors on both documents.

The native rows are the surprise. Neither tool uses the text layer. Both get an image of the page, so the two conditions should score about the same. For Tesseract they do. For Pleias, the error on B3W more than triples, from 0.135 to 0.446.

## The same page, a different answer

The only difference is how the image was made. A native page is rendered once. A raster page is rendered at 200 DPI, stored as an image, and then rendered again at the size the OCR tools receive. To a reader the pages look the same.

For Pleias they are not. On the first page of B3W, it reads the numbered sections in the right order from the raster version. From the native version, it reads section 1, jumps to section 3 in the other column, and puts section 2 at the bottom of the page.

The errors in single words move around too. The native version gives `Terranimo-tool` correctly, while the raster version turns it into `Ierrm_l`.

This makes me careful with the good B3W score. A small change in the input was enough to lose the lead over Tesseract, and I can't predict which version of a page will go well.

## Running code from a model repository

The Pleias quickstart downloads Python code together with the model and imports it. That code can do anything your own user account can do, and it can change with every new commit.

I handled it like any other unknown dependency. The benchmark pins one full commit, and the code was read before it ran. The first run had network access and new processes blocked, and it worked without either. I'd do the same for any model that ships its own code, and I wrote more about this in [my post on Python supply chain risk](../2026-07-13-reducing-python-supply-chain-risk/index.md).

## What this doesn't tell you

- **It's a small test.** Ten pages from two PDFs can't show how these tools do in general.
- **There are no real scans.** The page images have no skew, noise or stains.
- **I corrected the reference text after the first run.** It had list numbers and dashes that aren't printed on the pages. I removed them and scored everything again. Every tool gave the same output as before, no text WER moved by more than 0.01, and the outcome of the rules didn't change.

## What I'd use

For Dutch PDFs with tables or columns on a CPU, I'd still start with Docling, or with LiteParse if its license fits. LiteParse also beats Tesseract on both PDFs in both conditions, although the difference on the raster version of B3W is tiny.

You don't have to send every page to the same tool. In the earlier post I used [pdf-inspector](https://github.com/firecrawl/pdf-inspector) to sort pages first. Adding Pleias to that setup, I'd route them like this:

| Page | Tool | Why |
| :--- | :--- | :--- |
| Simple, with a text layer | pdf-inspector | Reads the text directly, in about 0.02 seconds per page |
| Tables or columns, with a text layer | Docling | Got 244 of 245 table cells right on the raster PDFs, against 167 for LiteParse and 94 for Pleias |
| Scanned | Docling for now | Pleias could later take scanned text without tables |

It's tempting to put Pleias in the middle, between the simple and the complex pages. I wouldn't do that yet. Its score depends too much on how the page was rendered, and nothing in its output warns you when a table is wrong. To use it for scanned text, you'd first need a reliable way to spot the scans that contain tables. I only tested pdf-inspector's check for complex pages on PDFs with a text layer.

This routing is my reading of the separate results. I have since tested the first two rows, and pdf-inspector can miss columns in Dutch PDFs: [Can a fast PDF parser decide when to call Docling?](../2026-12-23-routing-dutch-pdfs-pdf-inspector-docling/index.md)

I'll keep an eye on Pleias. A model this small that reads running Dutch text this well is worth another look, and a test on real scans would tell me more than these ten pages can.

## Links

- [Pleias-OCR on Hugging Face](https://huggingface.co/PleIAs/Pleias-OCR)
- [Benchmark repository](https://github.com/cast42/dutch-pdf-ocr-poc)
- [Replacing Tesseract for Dutch PDF-to-Markdown on CPU](../2026-12-11-replacing-tesseract-dutch-pdf-to-markdown-cpu/index.md)
