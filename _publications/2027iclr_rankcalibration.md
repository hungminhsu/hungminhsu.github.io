---
title: "What Rank Calibration Actually Measures: The Sparse, Repeatable, Query-Specific Response of Video LLMs to KV-Cache Compression"
collection: publications
permalink: /publication/2027iclr_rankcalibration/
excerpt: 'Low-rank compression of a video language model&#39;s KV cache is usually tuned by reading a rank budget off the cache spectrum and reporting the change in average accuracy. This paper treats compression as a controlled intervention and asks which inputs change their answer when only the rank moves. That set is sparse (5 to 14% of a task&#39;s inputs carry its accuracy-versus-rank knee), it repeats across option order, frame sampling, compressors and architectures, and it belongs to the video-question pair rather than to the task, the spectrum or the video. The finding leads to a measure-then-reuse calibration that labels only the inputs on which two ranks disagree.'
date: 2027-04-02
venue: 'International Conference on Learning Representations (ICLR 2027), to appear'
citation: 'Hsu, H.-M. (2027). What Rank Calibration Actually Measures: The Sparse, Repeatable, Query-Specific Response of Video LLMs to KV-Cache Compression. In International Conference on Learning Representations (ICLR 2027).'
layout: project
tldr: "Low-rank compression of a video LLM's KV cache is usually tuned on average accuracy. This paper holds the input and the question fixed, moves only the rank, and asks which inputs change their answer. They are few, they are largely the same ones every time, and they belong to the video-question pair."
stats:
  - num: "5-14%"
    label: "of a task's inputs carry its accuracy-versus-rank knee; at every rank step most answers do not move"
  - num: "56% vs 12%"
    label: "an input that changed its answer once changes again 56% of the time, against a 12% base rate (n = 2,392, kappa = 0.50)"
  - num: "AUC 0.755 / 0.47"
    label: "whether a cheap rank breaks an input is predictable; whether more rank fixes it is at chance"
  - num: "+2.4 pp"
    label: "from measure-then-reuse at a matched cache budget, labeling only the 25 to 49% of inputs where two ranks disagree"
authors: "Hung-Min Hsu"
openreview: "P0gQg03evi"
venue_short: "ICLR 2027"
selected: true
teaser: "/images/paper/2027iclr_rankcalibration.jpg"
has_abstract: true
---
## What the paper finds

<figure>
  <img src="/images/paper/rankcal_findings.png" alt="Four findings: the response is sparse, its useful part is unreadable, it repeats, and it does not transfer across questions.">
  <figcaption>The four findings. The set of inputs whose answer changes under compression is sparse; which of them more rank would fix cannot be read from the signals tested; the set repeats across runs; and it does not transfer from one question about a video to another.</figcaption>
</figure>

<figure>
  <img src="/images/paper/rankcal_curves.png" alt="Accuracy against rank for three MVBench tasks, with the share of inputs fixed or broken at each rank step.">
  <figcaption>A task's accuracy-versus-rank curve (line) is the sum of a sparse per-step response (bars: share of inputs whose answer is fixed or broken by each rank step). The steps that set the three curves move 8 of 150, 19 of 200 and 21 of 150 inputs.</figcaption>
</figure>

## Results
{: #results}

<iframe src="/assets/demos/rankcal_demo.html?theme=light" title="Which inputs change their answer under KV-cache compression, and how often they change again" height="620" loading="lazy"></iframe>

Measured on MVBench with Qwen2-VL-7B. The repeat rate holds across option order, frame sampling, a second rank pair, real video, a second compressor and a second architecture. All values are from the paper; the data table opens below the chart.

Together these say what a rank calibration has to measure: the video-question pair, not the task, the cache spectrum or the video.

## BibTeX
{: #bibtex}

```
@inproceedings{hsu2027rank,
  title     = {What Rank Calibration Actually Measures: The Sparse, Repeatable, Query-Specific Response of Video LLMs to KV-Cache Compression},
  author    = {Hsu, Hung-Min},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```
