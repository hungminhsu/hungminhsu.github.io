---
permalink: /
title: "About Me"
excerpt: "About me"
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---


I am a Principal Scientist at AIWaysion Inc. in Seattle. Outside that role, my independent research is on video LLMs: **two single-author papers at ICLR 2027** on compressing their KV caches, alongside work on generative models at NeurIPS 2024 and NeurIPS 2026. Our team ELMO **ranks 1st on two leaderboards** of the 2026 AI City Challenge: multi-camera 3D perception (**90.20 3D HOTA**) and traffic anomaly reasoning with a vision-language model (**mean score 0.6815**) (as of December 2026, post-challenge submissions).

I have worked for more than ten years on multi-camera perception and smart-city video analytics, in both industry and academia: multi-target multi-camera tracking, re-identification, multi-view detection and gait recognition. At AIWaysion I lead a team that builds and deploys real-time perception on edge devices for traffic safety.

Previously I was a Research Scientist at Wyze Labs and a postdoctoral researcher in ECE at the University of Washington, working with [Prof. Jenq-Neng Hwang](https://people.ece.uw.edu/hwang/) in the [Information Processing Lab](https://ipl-uw.github.io/). I received my Ph.D. from National Taiwan University. I serve as an Associate Editor of IEEE Transactions on Circuits and Systems for Video Technology and was an NVIDIA Ambassador (2019 - 2020).

Current Work
======
{% include work-demos.html %}

News
======
* **Dec 2026**: Our team ELMO **ranks 1st on two leaderboards**, as of December 2026, of the [2026 AI City Challenge](https://eval.aicitychallenge.org/aicity2026/submission/leaderboard) (post-challenge submissions): Track 1, Multi-Camera 3D Perception (**90.20 3D HOTA**), and Track 3, Traffic Anomaly Reasoning (**mean score 0.6815**).
* **2026**: **Two single-author papers** on KV-cache compression for video LLMs to appear at ICLR 2027.
* **2026**: SSD, on molecular geometry generation, accepted to NeurIPS 2026.
* **2026**: Two oral papers at IEEE ITSC 2026 (Industry Track) on deployed near-miss detection and graffiti detection.
* **2025**: Our team with the University of Washington was named a Tier 2 winner of the [U.S. DOT Intersection Safety Challenge, Stage 1B](https://www.transportation.gov/briefing-room/us-dot-announces-winners-intersection-safety-challenge-stage-1b-system-assessment-and).
* **2025**: Co-Guest Editor of the Sensors Special Issue on Autonomous Driving.
* **2024**: Promoted to Principal Scientist at AIWaysion.
* **2024**: Meta-DiffuB, on sequence-to-sequence text diffusion, accepted to NeurIPS 2024.
* **2023**: Joined AIWaysion as Senior Research Scientist; appointed Associate Editor of IEEE Transactions on Circuits and Systems for Video Technology.

Service
======
* Associate Editor, IEEE Transactions on Circuits and Systems for Video Technology (2023 - present)
* Co-Guest Editor, Sensors, Special Issue on Autonomous Driving (2025 - 2026)
* NVIDIA Ambassador (2019 - 2020)
* Reviewer: CVPR, ICCV, ECCV, NeurIPS, ICML, ICLR, AAAI, WACV, ACM MM

Selected Publications
======
{% assign pubs = site.publications | sort: "date" | reverse %}
{% for post in pubs %}{% if post.selected %}{% include pub-card.html post=post %}{% endif %}{% endfor %}

See the [full list of publications](/publications/).
