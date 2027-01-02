---
title: "LoomKV: Structured Low-Rank KV Caches for Video LLMs"
collection: publications
permalink: /publication/2027iclr_loomkv/
excerpt: 'A low-rank factorization shared across layers is among the most accurate ways to compress the KV cache of a video language model, but computing it offline requires holding the very cache it compresses. LoomKV builds the factorization while the video streams in: it keeps compact coefficients, a shared channel basis and the Gram matrix needed to refresh that basis, so the dense multi-layer cache is never materialized. Under a 24 GB memory cap it completes 224 frames where the offline factorization fails at 128, with a per-session state 5.7 to 7.7 times smaller, and it outperforms InfiniPot-V at a matched answer-time cache on MME-VideoOCR.'
date: 2027-04-01
venue: 'International Conference on Learning Representations (ICLR 2027), to appear'
citation: 'Hsu, H.-M. (2027). LoomKV: Structured Low-Rank KV Caches for Video LLMs. In International Conference on Learning Representations (ICLR 2027).'
layout: project
tldr: "The most accurate way to compress a video LLM's KV cache, a low-rank factorization shared across layers, needs the full cache in memory before it can compress it. LoomKV builds the same kind of factorization while the video streams in, so the dense cache never exists."
stats:
  - num: "224 frames"
    label: "read under a 24 GB memory cap; a dense cache runs out of memory at 160 frames and offline factorization at 128"
  - num: "9 vs 1"
    label: "prefilled sessions kept in memory under the same cap; per-session state is 5.7 to 7.7 times smaller"
  - num: "within 3.6 pts"
    label: "of the offline factorization ceiling, across three model families"
  - num: "+8.16 / +13.56"
    label: "points over InfiniPot-V on MME-VideoOCR at a matched answer-time cache (Qwen2-VL / Qwen2.5-VL)"
authors: "Hung-Min Hsu"
openreview: "jju1wtFjG9"
venue_short: "ICLR 2027"
selected: true
teaser: "/images/paper/2027iclr_loomkv.jpg"
has_abstract: true
---
## How it works

<figure>
  <img src="/images/paper/loomkv_overview.png" alt="Three ways to build the KV cache of a video LLM: offline factorization, chunked dense cache, and LoomKV.">
  <figcaption><strong>(a)</strong> Offline cross-layer factorization is the accuracy ceiling, but it must first hold the full prompt cache. <strong>(b)</strong> Prefilling in blocks is causal, but still stores a dense cache for every block. <strong>(c)</strong> LoomKV processes blocks as they arrive and keeps only compact token coefficients, a shared channel basis, and the Gram matrix needed to refresh that basis. A refresh is exact for the whole history the state represents.</figcaption>
</figure>

As visual blocks arrive, each block is projected onto a frozen channel basis and appended to the coefficients; the Gram matrix is updated alongside. Periodically the basis is refreshed from a small matrix whose size does not depend on the video length. The working set is one block plus one layer, and the persistent state grows at the chosen rank per token.

## Results
{: #results}

<iframe src="/assets/demos/loomkv_demo.html?theme=light" title="LoomKV: peak memory against video frames under a 24 GB cap, and sessions kept in memory" height="700" loading="lazy"></iframe>

Peak memory while reading the video, and how many prefilled sessions stay in memory afterwards, under a 24 GB in-process cap (Qwen2-VL-7B at native resolution). All values are from the paper's tables; the data table opens below the chart.

On long Video-MME, LoomKV is indistinguishable from the dense cache while keeping 11.9% of the visual cache. Controlled ablations attribute the gain to sharing across layers.

## BibTeX
{: #bibtex}

```
@inproceedings{hsu2027loomkv,
  title     = {LoomKV: Structured Low-Rank KV Caches for Video LLMs},
  author    = {Hsu, Hung-Min},
  booktitle = {International Conference on Learning Representations (ICLR)},
  year      = {2027}
}
```
