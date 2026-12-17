---
layout: archive
title: "Publications"
permalink: /publications/
author_profile: true
---

{% if author.googlescholar %}
  You can also find my articles on <u><a href="{{author.googlescholar}}">my Google Scholar profile</a>.</u>
{% endif %}

{% include base_path %}

## 2027 · Accepted

* **ICLR** · Understanding Prompt Learning as Low-Rank Cross-Modal Alignment
* **ICLR** · On Feature Learning in Flow Matching under Different Couplings
* **ICLR** · Domain Adapted Diffusion Models for Conditional Independence Testing
* **ICLR** · Complementary PAVE Specifications for Characterizing and Identifying LLM Capabilities

## 2026

* **NeurIPS** · [Flow Matching from Viewpoint of Proximal Operators](https://arxiv.org/abs/2602.12683)
* **NeurIPS** · [Mamba Can Learn Low-Dimensional Targets In-Context via Test-Time Feature Learning](https://arxiv.org/abs/2510.12026)
* **EMNLP Findings** · [Cluster-Level Attention-Guided Parallel Decoding for Masked Diffusion Language Models](https://arxiv.org/abs/2605.29607)
* **COLM** · [How transformers learn to plan via multi-token prediction](https://arxiv.org/pdf/2604.11912)
* **Frontiers of Physics** · [Deep Learning Theory through the Lens of Statistical Physics: A Topical Review](https://journal.hep.com.cn/fop/EN/10.15302/frontphys.2027.011302)
* **ICML** · [Provable Sample Efficiency of Curriculum Post-Training for Transformer Reasoning](https://openreview.net/forum?id=bgM2hmXExQ)
* **ICML** · [Spectral Gradient Descent Mitigates Anisotropy-Driven Misalignment: A Case Study in Phase Retrieval](https://arxiv.org/pdf/2601.22652)
* **ICML** · [Two Modalities Are Better Than One: Efficient Adversarial Purification via Multimodal Diffusion Models](https://openreview.net/pdf?id=qpno1WY4rt)
* **ICLR** · [Self-Harmony: Learning to Harmonize Self-Supervision and Self-Play in Test-Time Reinforcement Learning](https://openreview.net/forum?id=ZzG6oJ5ehI)
* **AAAI (Oral)** · [On the Learning Dynamics of Two-layer Linear Networks with Label Noise SGD](https://arxiv.org/abs/2603.10397)

## 2025

* **NeurIPS** · [Generalization Bound of Gradient Flow through Training Trajectory and Data-dependent Kernel](https://arxiv.org/abs/2506.11357)
* **NeurIPS** · [Scaling Diffusion Transformers Efficiently via muP](https://arxiv.org/abs/2505.15270)
* **NeurIPS** · [Trained Mamba Emulates Online Gradient Descent in In-Context Linear Regression](https://arxiv.org/abs/2509.23779)
* **NeurIPS** · [How Does Label Noise Gradient Descent Improve Generalization in the Low SNR Regime?](https://arxiv.org/abs/2510.17526)
* **ICML** · [Provable In-Context Vector Arithmetic via Retrieving Task Concepts](https://openreview.net/pdf?id=DbUmeNnNpt)
* **ICML** · [On the Role of Label Noise in the Feature Learning Process](https://arxiv.org/pdf/2505.18909)
* **ICML** · [Can Diffusion Models Learn Hidden Inter-Feature Rules Behind Images?](https://arxiv.org/pdf/2502.04725)
* **ICML** · [GRU: Mitigating the trade-off between unlearning and retention for large language models](https://arxiv.org/pdf/2503.09117)
* **ICML** · [Multinoulli Extension: A Lossless Yet Effective Probabilistic Framework for Subset Selection over Partition Constraints](https://openreview.net/pdf?id=6XQOarhYF8)
* **ICML** · [Understanding the Forgetting of (Replay-based) Continual Learning via Feature Learning: Angle Matters](https://openreview.net/pdf?id=6UIer20oYA)
* **ICML** · [Test-Time Graph Neural Dataset Search With Generative Projection](https://openreview.net/pdf?id=824TCt6CkE)
* **ICLR** · [On the Feature Learning in Diffusion Models](https://openreview.net/pdf?id=JjdU6ysnCr)
* **ICLR (Spotlight)** · [On the Optimization and Generalization of Two-layer Transformers with Sign Gradient Descent](https://openreview.net/pdf?id=97rOQDPmk2)
* **AISTATS** · [Quantifying the Optimization and Generalization Advantages of Graph Neural Networks Over Multilayer Perceptrons](https://arxiv.org/abs/2306.13926v3)

{% assign papers = site.publications | sort: "date" | reverse %}
{% for paper in papers %}
  {% assign year = paper.date | date: "%Y" %}
  {% if year != previous_year %}
{% unless forloop.first %}</ul>{% endunless %}
<h2 id="{{ year }}">{{ year }}</h2>
<ul>
    {% assign previous_year = year %}
  {% endif %}
  {% assign title = paper.title | strip %}
  {% assign last_char = title | slice: -1 %}
  {% if last_char == "." %}
    {% assign length = title.size | minus: 1 %}
    {% assign title = title | slice: 0, length %}
  {% endif %}
  <li><strong>{{ paper.venue | escape }}</strong> · <a href="{{ paper.paperurl | strip | escape }}">{{ title | escape }}</a></li>
  {% if forloop.last %}</ul>{% endif %}
{% endfor %}
