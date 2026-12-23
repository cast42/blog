---
title: "Can a fast PDF parser decide when to call Docling?"
date: 2026-12-23
description: "Routing simple pages to pdf-inspector and the rest to Docling took 63% less time on ordinary Dutch PDFs, but it missed 5 of 14 complex pages in Dutch factsheets."
tags: ["ocr", "pdf", "markdown", "rag", "python", "docling", "pdf-inspector"]
---

# Can a fast PDF parser decide when to call Docling?

In my posts on [replacing Tesseract](../2026-12-11-replacing-tesseract-dutch-pdf-to-markdown-cpu/index.md) and on [Pleias-OCR](../2026-12-23-pleias-ocr-dutch-pdf-cpu/index.md) I gave the same advice: start every PDF with [pdf-inspector](https://github.com/firecrawl/pdf-inspector), keep its text for simple pages, and send the pages with tables or columns to [Docling](https://github.com/docling-project/docling). I had measured both tools separately, but never the combination.

Now I have, in three tests. On ordinary Dutch documents routing took 63% less time than Docling alone. On Dutch factsheets with columns, it wrongly kept 5 of the 14 pages that needed Docling. So my advice now depends on the documents you have.

<!-- more -->

## The router

pdf-inspector reads the text layer of a PDF in about 0.02 seconds per page. It also reports which pages have tables, which have columns, and which need OCR. The router uses only those reports:

| What pdf-inspector reports | What the router does |
| :--- | :--- |
| The page needs OCR, or has no text | Docling, with OCR on the full page |
| The page has a table or columns | Docling, with default settings |
| None of these | Keep the text from pdf-inspector |

I ran the tests with Claude Code. The routing rule was fixed before the first test and stayed the same in all three. Everything ran on the CPU of an Apple M4 Pro with 4 threads, and the times include loading the models.

The risk is in the last row. If pdf-inspector doesn't notice the columns on a page, the router keeps its text, and nothing warns you.

## Test 1: a better score with worse text

The first test used the two Flemish government PDFs from my earlier posts: a 2-page factsheet on soil compaction (B3W) and an 8-page report on a sports programme (SportKompas). For these I have a reference text, so I can calculate the text WER: the share of words that are wrong, missing or added. Lower is better.

| | Docling alone | Routed |
| :--- | ---: | ---: |
| Text WER, B3W | 0.357 | **0.291** |
| Text WER, SportKompas | 0.134 | **0.127** |
| Correct table cells, SportKompas | 244 of 245 | 244 of 245 |
| Time for both PDFs | 9.05 s | **8.12 s** |

That looks like a small win on every count. It met all three rules I had set in advance.

Then I looked at the pages. The router had kept three of the ten pages from pdf-inspector, and two of those have two columns. On both, text from the two columns is mixed up. This is a piece of the B3W page:

> Weinig invloed op ondergrondverdichting (dieper hogere grasopbrengst dan 20 cm)

The right column says that something has little effect on soil compaction "deeper than 20 cm". The words "hogere grasopbrengst", a higher grass yield, come from the left column.

The lower error rate comes from exactly these two pages. Docling keeps the sentences on the B3W page intact, but it reads the columns in a different order than my reference text and leaves out the flowchart. Text WER punishes that harder than scrambled sentences. For a RAG pipeline I'd choose Docling's version.

## Test 2: ordinary documents

Two PDFs full of columns and tables say little about ordinary documents. For the second test I took 20 public PDFs from the [Flemish Parliament](https://www.vlaamsparlement.be/) with questions to the minister of mobility: 15 written questions and 5 reports of spoken questions, 320 pages in total. They were drawn at random within each type.

Here the router does what I hoped for:

- **Time:** about 25 seconds for all 20 PDFs, against 67 seconds for Docling alone. That is 63% less.
- **Pages kept from pdf-inspector:** 265 of the 320.
- **Tables:** all eight pages with a table went to Docling.

The biggest gain is on documents in which every page is simple, because the router then never loads Docling. Eight of the 15 written questions were like that. Each took less than 0.01 seconds, against about a second with Docling.

It isn't perfect. The router sent 35 simple pages to Docling without need, which only costs time. In a small trial before this test, it missed one of the two pages with a table.

And none of the 320 pages has two columns of text. The weakness from the first test was still untested.

## Test 3: pages with columns

For the last test I collected 15 public PDFs that are difficult on purpose, such as factsheets, briefings, a research paper and a folded brochure. Six are Dutch and nine are English. Claude labelled all 58 pages before I looked at what pdf-inspector made of them.

| | Dutch | English |
| :--- | ---: | ---: |
| Pages with columns or a table | 14 | 25 |
| Wrongly kept as simple | **5** | **1** |
| Time, Docling alone | 27.6 s | 29.4 s |
| Time, routed | 18.9 s | 25.2 s |

On four of the six missed pages, text from different columns is mixed up. On one, a heading is separated from its text. The last one reads in the right order.

Don't read too much into the Dutch time. Part of that gain comes from pages that should have gone to Docling.

I don't think this shows that pdf-inspector has a problem with the Dutch language. Four of the five Dutch misses are in two factsheets from the same publisher, ILVO, so the layout is a more likely cause. I haven't tested that.

## What this doesn't tell you

- **The samples are small or picked by hand.** The 15 PDFs with columns were chosen because they are difficult. The 5 in 14 is not an estimate for your documents.
- **Nobody has checked the page labels.** Claude made them from images of the pages. Claude also judged the text of the missed pages.
- **Only the first test has a reference text.** For the other two I can say where a page went and how long it took, but not how many words are wrong.
- **There are no real scans.** The PDFs in tests 2 and 3 all have a text layer. In the first test I also tried copies with only page images. The router sent every page to Docling and saved no time.

## What I'd use

| Your documents | What I'd do |
| :--- | :--- |
| Plain text, such as letters, questions and simple reports | Route with pdf-inspector, and send flagged pages to Docling |
| Dutch documents that may have columns | Docling alone |
| Scans | Docling alone, because routing saves nothing |

If you don't know what you'll get, I'd take Docling alone. A slow page costs you a second or so. A scrambled page ends up in your search index, and you won't notice until someone gets a strange answer.

Try the router on your own documents before you trust it. Take the pages it calls simple and look at them next to the original. In my first test, three pages were enough to find the problem that the error rate had hidden.

An extra check for columns could make routing safe for more documents. It should be built and tested on other pages than the ones I used here, or it will only prove that it works on these.

## Links

- [Benchmark repository](https://github.com/cast42/dutch-pdf-ocr-poc), with the full reports on [test 1](https://github.com/cast42/dutch-pdf-ocr-poc/blob/main/docs/routed-pipeline-experiment.md), [test 2](https://github.com/cast42/dutch-pdf-ocr-poc/blob/main/docs/parliament-router-test.md) and [test 3](https://github.com/cast42/dutch-pdf-ocr-poc/blob/main/docs/column-router-test.md)
- [Replacing Tesseract for Dutch PDF-to-Markdown on CPU](../2026-12-11-replacing-tesseract-dutch-pdf-to-markdown-cpu/index.md)
- [Can a 28M-parameter model replace Tesseract on Dutch PDFs?](../2026-12-23-pleias-ocr-dutch-pdf-cpu/index.md)
