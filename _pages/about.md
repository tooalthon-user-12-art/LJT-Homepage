---
permalink: /
title: "Junteng Liu"
author_profile: true
redirect_from:
  - /about/
  - /about.html
---

First-year PhD candidate at HKUST NLP Group. Research focuses on natural language processing and machine learning.

## Education

- **Ph.D. in Computer Science (2024-Present)** — Hong Kong University of Science and Technology (HKUST)
- **B.Eng. (2020-2024)** — Shanghai Jiao Tong University (SJTU); graduated in June 2024

## Research Experience

- **Research Intern, MINIMAX** — February 2025-Present
- **Research Intern, Tencent WXG** — June 2024-September 2024; advised by Zifei Shan
- **Research Intern, Shanghai AI Lab** — June 2023-December 2023; advised by Prof. Yu Cheng

## Research Interests

- Natural language processing and machine learning
- LLM Reasoning and Reinforcement Learning
- Hallucination in Vision-Language Models (VLM)
- LLM truthfulness and Interpretability

## Skills

- Natural Language Processing
- Machine Learning

## Honors

- **Zhiyuan Honor Scholarship** — Shanghai Jiao Tong University

## Publications

{% for publication in site.data.publications %}
<div class="publication-entry">
<h3>{{ publication.title }}</h3>
<p>{{ publication.authors }}</p>
<p><em>{{ publication.venue }}</em>, {{ publication.year }}. {{ publication.role }}.</p>
{% if publication.code %}<p><strong>Code:</strong> {{ publication.code }}</p>{% endif %}
</div>

{% endfor %}

## Contact

- **Email:** [jliugi@connect.ust.hk](mailto:jliugi@connect.ust.hk)
- **GitHub:** [Vicent0205](https://github.com/Vicent0205)
- **Google Scholar:** [Profile](https://scholar.google.com/citations?hl=en&user=tbK9jl4AAAAJ&view_op=list_works&sortby=pubdate)
- **X (Twitter):** [@junteng88716710](https://x.com/junteng88716710)
