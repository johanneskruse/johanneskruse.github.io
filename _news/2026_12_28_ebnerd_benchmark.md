---
layout: post
title: 🚀 EB-NeRD Benchmark v2 brings faster scoring and smaller uploads
date: 2026-12-28 12:00:00-0000
inline: false
---

When we released [EB-NeRD](https://recsys.eb.dk/) for the RecSys Challenge 2024, I wanted researchers to be able to ask two questions. How well can a model predict what people will click? And what kind of news will they see if we put that model in charge of their feed?

I’ve updated the **EB-NeRD Benchmark** to make both questions easier to explore. With v2, you can upload your rankings directly to [Codabench](https://www.codabench.org/competitions/2469/) without setting up a worker.

- **Faster scoring.** Across seven local runs, the optimized scorer took a median of **0.5 seconds** to evaluate 13.3 million impressions and generate the report. Upload and queue time are separate.
- **Smaller uploads.** The new compact format cut our example ZIP by **58%** with identical scores.
- **A closer look at recommendations.** Compare the diversity, novelty and mix of stories in your top 5 and top 10 across 200,000 readers. Download all results as CSV and JSON.

I’m glad I can keep improving EB-NeRD and contributing to the news recommendation community beyond the challenge. If you’re using it in your research, I’d love to hear what you’re working on. [Get in touch](mailto:johannes-kruse@hotmail.com) with questions or ideas for what to improve next.

[Submit your model’s rankings](https://www.codabench.org/competitions/2469/) · [Submission guide](https://github.com/jppol-ai/ebnerd-benchmark#submit-to-the-eb-nerd-benchmark)
