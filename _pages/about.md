---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

Xiuqiang He (何秀强) is a Distinguished Professor at [the School of Artificial Intelligence](https://ai.sztu.edu.cn/), Vice Dean of the School of Artificial Intelligence, Dean of the Institute of Artificial Intelligence Technology, and Deputy Chair of the Fourth Professors Committee at [Shenzhen Technology University (SZTU)](https://www.sztu.edu.cn/). He is a member of the Professional Committee on Information Retrieval of the Chinese Information Processing Society of China (CIPS), and was included in Stanford University’s World’s Top 2% Scientists list (2025). His research interests include recommendation systems, information retrieval, online marketing and advertisement, AI for science, and the application of artificial intelligence in real-world scenarios. Prior to his appointment at SZTU, he served as a Senior Director at FiT, Tencent from 2022 to 2024. Before that, he was the Director of the Recommendation and Search Lab at Huawei Noah's Ark Laboratory. He earned his Ph.D. from [the Department of Computer science and Engineering](https://cse.hkust.edu.hk/) at [the Hong Kong University of Science and Technology (HKUST)](https://hkust.edu.hk/) in 2010. He obtained his Master's degree in 2006 and Bachelor's degree in 2003, both from [Xi’an JiaoTong University (XJTU)](https://www.xjtu.edu.cn/). He has published over 130 research papers in top-tier international conferences and journals, and his publications have amassed over 14,000 citations on Google Scholar. He is among the authors of DeepFM, which is one of the most widely used click-through rate prediction algorithms in industry. He was honored with the Best Paper Award at DLP-KDD 2021. Additionally, he holds over 60 families of domestic or international patents. 

<h1 id="-news"><i class="fas fa-bullhorn sec-icon"></i>News</h1>
- *2026.12:* I will serve on the program committee of ACM MM 2027 as an Area Chair.
- *2026.12:* Another paper has been accepted by ACM Transactions on Information Systems (TOIS).
- *2026.12:* One paper has been accepted by ACM Transactions on Information Systems (TOIS).
- *2026.12:* I will serve on the program committee of SIGIR 2027 as an Area Chair.
- *2026.12:* Two papers are accepted by AAAI 2027.
- *2026.11:* I will serve on the program committee of ICML 2027 as a PC Member.
- *2026.11:* One paper is accepted by KDD 2027 Datasets and Benchmarks Track.
- *2026.11:* Five papers are accepted by WSDM 2027.
- *2026.11:* I will serve on the program committee of IJCAI 2027 as SPC member.
- *2026.10:* I will serve on the program committee of WWW 2027 as an Area Chair.
- *2026.09:* I will serve on the program committee of ICLR 2027 as a PC Member.
- *2026.09:* I have been appointed as Vice Dean of the School of Artificial Intelligence, Shenzhen Technology University.
- *2026.08:* One paper is accepted by CIKM 2026.
- *2026.07:* One paper is accepted by MM 2026.
- *2026.07:* One paper is accepted by RecSys 2026.
- *2026.07:* I will serve on the program committee of SIGIR-AP 2026 as a senior PC member.
- *2026.06:* I have been appointed as Deputy Chair of the Fourth Professors Committee of Shenzhen Technology University.
- *2026.05:* Two papers are accepted by KDD Ads 2026.
- *2026.05:* One paper is accepted by ICML 2026.
- *2026.04:* One paper is accepted by ACL 2026.
- *2026.04:* Three papers are accepted by SIGIR 2026.
- *2026.02:* I will serve on the program committee of MM 2026 as an Area Chair.
- *2026.01:* One paper is accepted by ICLR 2026.
- *2026.01:* One paper is accepted by WWW 2026 industry track.
- *2025.12:* I have been appointed as Dean of the Institute of Artificial Intelligence Technology, Shenzhen Technology University.
- *2025.12:* I will serve on the program committee of SIGIR 2026 as an Area Chair.
- *2025.10:* One paper is accepted by WSDM 2026.
- *2025.10:* I will serve on the program committee of WWW2026 as PC Member.
- *2025.09:* World's Top 2 % Scientists by Stanford (2025).
- *2025.09:* Two papers are accepted by NeurIPS 2025.
- *2025.09:* 2025 AI 2000 Most Influential Scholar Award Honorable Mention in AAAI/IJCAI (91st worldwide).
- *2025.09:* I will serve on the program committee of ICLR 2026 as a Reviewer.
- *2025.08:* I will serve as a member of the CCIR Committee（中国中文信息学会信息检索专委会委员）.
- *2025.08:* I will serve on the program committee of industry track at WWW2026 as PC Member.
- *2025.05:* Two papers are accepted by KDD ADS 2025.
- *2025.04:* Three papers are accepted by ICML 2025.
- *2025.04:* I will serve on the program committee of NeurIPS 2025 as a PC Member.
- *2025.04:* Two papers are accepted by SIGIR 2025.
- *2025.03:* I will serve on the program committee of ACM MM 2025 as an Area Chair.
- *2025.01:* I will serve on the program committee of IJCAI 2025 as a SPC Member.
- *2025.01:* I will serve on the program committee of SIGIR 2025 as a PC Member.
- *2025.01:* I will serve on the program committee of KDD 2025 ADS track as a PC member.
- *2025.01:* I will serve on the program committee of ECMLPKDD 2025 as a PC member.

<button id="news-toggle" type="button">Show more ▾</button>

<style>
#-news + ul {
  list-style: none;
  padding-inline-start: 0;
}
#-news + ul li {
  display: flex;
  align-items: baseline;
}
#-news + ul li em {
  flex: 0 0 4.6em;
  margin-right: 0.6em;
  font-variant-numeric: tabular-nums;
}
#news-toggle {
  cursor: pointer;
  display: inline-block;
  margin-top: 0.6em;
  padding: 0.4em 1.2em;
  border: 1px solid #d8dcdf;
  border-radius: 4px;
  background: #fff;
  color: #7a8288;
  font-size: 0.85em;
  line-height: 1;
}
#news-toggle:hover {
  border-color: #7a8288;
  color: #1f2328;
  background: #f7f8f9;
}
</style>

<script>
(function () {
  var VISIBLE = 15;
  var heading = document.getElementById('-news');
  var toggle = document.getElementById('news-toggle');
  if (!heading || !toggle) { return; }
  var list = heading.nextElementSibling;
  if (!list || list.tagName !== 'UL') { return; }
  var items = list.children;

  function setCollapsed(collapsed) {
    for (var i = VISIBLE; i < items.length; i++) {
      items[i].style.display = collapsed ? 'none' : '';
    }
    toggle.textContent = collapsed ? 'Show more ▾' : 'Show less ▴';
    toggle.setAttribute('data-collapsed', collapsed ? 'true' : 'false');
  }

  if (items.length <= VISIBLE) {
    toggle.style.display = 'none';
    return;
  }

  setCollapsed(true);

  toggle.addEventListener('click', function () {
    setCollapsed(toggle.getAttribute('data-collapsed') !== 'true');
  });
})();
</script>

<h1 id="-publications"><i class="fas fa-book sec-icon"></i>Publications</h1>
**Year 2027**
- ***A dual-role evolutionary multitasking algorithm for high-dimensional feature selection***, Yuze Zhang, Lingjie Li, Qiuzhen Lin, ***Xiuqiang He***, Zhong Ming, F. Richard Yu, Victor C. M. Leung, in **Expert Systems with Applications 2027**, <a href="https://doi.org/10.1016/j.eswa.2026.135010" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Looking Farther with Confidence: Uncertainty-Guided Future Learning for Sequential Recommendation***, Ziqiang Cui, Xing Tang, Peiyang Liu, Xiaokun Zhang, Shiwei Li, ***Xiuqiang He***, Chen Ma, ACM Transactions on Information Systems, **TOIS 2027** <a href="https://arxiv.org/abs/2605.28493" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Optimizing Feature Precision for Deep Recommendation Models***, ACM Transactions on Information Systems, **TOIS 2027**
- ***When Memory Takes Gradients: Collaborative Vector Memory for Agentic Recommender Systems***, Hanchong Chen, Xing Tang, Lingjie Li, Xiongfeng Shan, ***Xiuqiang He***, in Proceedings of the 41st AAAI Conference on Artificial Intelligence, **AAAI 2027**
- ***Beyond History: Preference-Centric Personalized Large Language Models via Stable Preference Distillation***, Yuhao Wu, Xing Tang, Dugang Liu, ***Xiuqiang He***, Zhong Ming, in Proceedings of the 41st AAAI Conference on Artificial Intelligence, **AAAI 2027**
- ***MMCTR-Bench: A Comprehensive and Diagnostic Benchmark for Multimodal Click-Through Rate Prediction***, Kailiang Hao, Chaohua Yang, Xiongda Chen, Jintao Huang, Yonglin Wei, Dugang Liu, Xing Tang, ***Xiuqiang He***, Zhong Ming, in Proceedings of the 33rd ACM SIGKDD Conference on Knowledge Discovery and Data Mining (Datasets and Benchmarks Track), **KDD 2027**
- ***One Value, Multiple Views: Composing Numerical Representations for Click-Through Rate Prediction***, Xing Tang, Fuyuan Lyu, Shaoxiang Qin, Chen Ma, ***Xiuqiang He***, in Proceedings of the 20th ACM International Conference on Web Search and Data Mining, **WSDM 2027**
- ***OptST: Optimizing Semantic Tokenization for LLM-Enhanced Recommendation***, Hanchong Chen, Jie Liu, Fuyuan Lyu, Dugang Liu, Lingjie Li, ***Xiuqiang He***, Xing Tang, in Proceedings of the 20th ACM International Conference on Web Search and Data Mining, **WSDM 2027** <a href="https://arxiv.org/abs/2611.07523" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***MLBCP: Multi-Layer Bias Cascade Purification for Popularity Bias Mitigation in Large-Scale Recommendations***, Yuhao Wu, Xing Tang, Dugang Liu, Xiangyu Zhao, ***Xiuqiang He***, Zhong Ming, in Proceedings of the 20th ACM International Conference on Web Search and Data Mining, **WSDM 2027**
- ***Hierarchical Differentiated Cross-scenario Sharing for Data-sparse Multi-scenario Recommendation***, Chaohua Yang, Kailiang Hao, Dugang Liu, Xing Tang, ***Xiuqiang He***, Zhong Ming, in Proceedings of the 20th ACM International Conference on Web Search and Data Mining, **WSDM 2027**
- ***CFIM: Conditional Feature Importance Modeling for Multi-Scenario Multi-Task Recommendation***, Chaohua Yang, Xiongda Chen, Kailiang Hao, Dugang Liu, Xing Tang, ***Xiuqiang He***, Zhong Ming, in Proceedings of the 20th ACM International Conference on Web Search and Data Mining, **WSDM 2027**

**Year 2026**
- ***Retrieve-then-Adapt: Test-Time Retrieval-Augmentation for Sequential Recommendation***, Xing Tang, Jingyang Bin, Ziqiang Cui, Xiaokun Zhang, Fuyuan Lyu, Jingyan Jiang, Dugang Liu, Chen Ma, Ruiming Tang and ***Xiuqiang He***, in Proceedings of the 35th ACM International Conference on Information and Knowledge Management, **CIKM 2026** <a href="https://arxiv.org/abs/2604.05379" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Controllable Autoregressive Retrieval with Long-term Action Perception for Recommendations***, Jinwei Luo, Dugang Liu, Xing Tang, ***Xiuqiang He***, Renjie Wei, Zhe Wu, Xin Huang, Siliang Huang and Hongcheng Fu, in Proceedings of the 35th ACM International Conference on Information and Knowledge Management, **CIKM 2026** <a href="https://doi.org/10.1145/3799682.3840168" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Decision-aware Data Recalibration for Multi-behavior Sequential Recommendation***, Yuhao Wu, Shenxian Xian, Dugang Liu, Xing Tang, ***Xiuqiang He***, Zhong Ming, in Proceedings of the 27th International Conference on Web Information Systems Engineering, **WISE 2026**
- ***ARTS: Autoregressive Tool Selection via Graph Neural Networks***, Zhuoqi Hu, Shiwei Li, Haozhao Wang, Xing Tang, Cheng Wang, Xiandi Luo, Yihao Ouyang, Yichen Li, ***Xiuqiang He***, Ruixuan Li, in Proceedings of the 34th ACM International Conference on Multimedia, **MM 2026** <a href="https://doi.org/10.1145/3767308.3836524" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Bridge the Unseen Gap: Enhancing Non-overlapping Cross-domain CTR Prediction via Profile Retrieval***, Jingyang Bin, Xing Tang, Wei Zeng, Jianan Su, Kaixin Shen, Jingtong Wu, Chaohua Yang, Kailiang Hao, Dugang Liu and ***Xiuqiang He***, in Proceedings of the 20th ACM Conference on Recommender Systems, **RecSys 2026** <a href="https://doi.org/10.1145/3773078.3831834" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Fighting Numerical Hallucinations via Data-centric Compilation for Online Financial QA***, Hao Chen, Xing Tang, Qirui Liu, Weijie Shi, Shiwei Li, Fuyuan Lyu, weihongluo, Xiku Du, ***Xiuqiang He***, in Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2026** <a href="https://arxiv.org/abs/2605.31064" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***AMS: Adaptive Modality Scheduling for Industrial Multi-Scenario CTR Prediction***, Kailiang Hao, Chaohua Yang, WeiZeng, Jianan Su, Kaixin Shen, jingtong wu, Dugang Liu, Xing Tang, Jingyang Bin, ***Xiuqiang He***, Zhong Ming, in Proceedings of the 32nd ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2026** <a href="https://doi.org/10.1145/3770855.3818319" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Learning from Cognition: Enhancing RL Efficiency for LLM Reasoning via Hierarchical Metacognitive Decomposition and Refinement***, Zexu Sun, Yongcheng Zeng, Erxue Min, Heyang Gao, Bokai Ji, Dugang Liu, Xing Tang, ***Xiuqiang He***, Xu Chen, in The 64th Annual Meeting of the Association for Computational Linguistics, **ACL 2026** <a href="https://doi.org/10.18653/v1/2026.acl-long.1022" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Exploring Test-time Scaling via Prediction Merging on Large-Scale Recommendation***,Fuyuan Lyu, Zhentai Chen, Jingyan Jiang, Lingjie Li, Xing Tang, ***Xiuqiang He***, Xue Liu, in Proceedings of the 49th International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2026** <a href="https://arxiv.org/abs/2512.07650" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***FedMM: Federated Collaborative Signal Quantization for Multi-Market CTR Prediction***, Jun Zhang, Dugang Liu, Xing Tang, ***Xiuqiang He***, Zhong Ming, in Proceedings of the 49th International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2026** <a href="https://arxiv.org/abs/2605.11433" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***DeepResearch-9K: A Challenging Benchmark Dataset of Deep-Research Agent***, Tongzhou Wu, Yuhao Wang, Xinyu Ma, ***Xiuqiang He***, Shuaiqiang Wang, Dawei Yin, Xiangyu Zhao, in Proceedings of the 49th International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2026** <a href="https://arxiv.org/abs/2603.01152" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Data-Driven Function Calling Improvements in Large Language Model for Online Financial QA***, Xing Tang, Hao Chen, Shiwei Li, Fuyuan Lyu, Weijie Shi, Lingjie Li, Dugang Liu, Weihong Luo, Xiku Du, ***Xiuqiang He***, In Proceedings of the ACM Web Conference 2026, **WebConf 2026** <a href="https://arxiv.org/abs/2604.05387" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***BoRA: Towards More Expressive Low-Rank Adaptation with Block Diversity***, Shiwei Li, Xiandi Luo, Haozhao Wang, Xing Tang, Ziqiang Cui, Dugang Liu, Yuhua Li, Yichen Li, ***Xiuqiang He***, and Ruixuan Li, In The Fourteenth International Conference on Learning Representations, **ICLR 2026** <a href="https://openreview.net/forum?id=eUMJXFgMjM" title="OpenReview" aria-label="OpenReview"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***An adaptive length-variation based evolutionary multitasking algorithm for feature selection of high-dimensional classification***, Lingjie Li, Yuze Zhang, Zhijiao Xiao, Qiuzhen Lin, Xin Wang, Xiuqiang He, Ming Zhong, In **Expert Systems With Applications 2026** <a href="https://openreview.net/forum?id=7PNwIOExQp" title="OpenReview" aria-label="OpenReview"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Automated information flow selection for multi-scenario multi-task recommendation***, Chaohua Yang, Dugang Liu, Shiwei Li, Yuwen Fu, Xing Tang, Weihong Luo, Xiangyu Zhao, ***Xiuqiang He***, Zhong Ming, in The 19th ACM International Conference on Web Search and Data Mining, **WSDM 2026** <a href="https://arxiv.org/abs/2512.13396" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

**Year 2025**
- ***Semantic Retrieval Augmented Contrastive Learning for Sequential Recommendation***, Ziqiang Cui, Yunpeng Weng, Xing Tang, Xiaokun Zhang, Shiwei Li, Peiyang Liu, Bowei He, Dugang Liu, Weihong Luo, **Xiuqiang He**, and Chen Ma, In 39th Annual Conference on Neural Information Processing Systems, **NeurIPS 2025** <a href="https://arxiv.org/abs/2503.04162" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Beyond Higher Rank: Token-wise Input-Output Projections for Efficient Low-Rank Adaptation***, Shiwei Li, Xiandi Luo, Haozhao Wang, Xing Tang, Ziqiang Cui, Dugang Liu, Yuhua Li, **Xiuqiang He**, and Ruixuan Li, In 39th Annual Conference on Neural Information Processing Systems, **NeurIPS 2025** <a href="https://arxiv.org/abs/2510.23123" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Retrieval Augmented Cross-Domain LifeLong Behavior Modeling for Enhancing Click-through Rate Prediction***, Xing Tang , Chaohua Yang, Yuwen Fu, Dongyang Ao, Shiwei Li, Fuyuan Lyu, Dugang Liu, and **Xiuqiang He**, Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2025** <a href="https://doi.org/10.1145/3711896.3737261" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

- ***Timing is important: Risk-aware Fund Allocation based on Time-Series Forecasting***, Fuyuan Lyu, Linfeng Du, Yunpeng Weng, Qiufang Ying, Zhiyan Xu, Wen Zou, Haolun Wu, **Xiuqiang He**, and Xing Tang, Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2025** <a href="https://arxiv.org/abs/2505.24835" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

- ***The Panaceas for Improving Low-Rank Decomposition in Communication-Efficient Federated Learning***,
Shiwei Li, Xiandi Luo, Haozhao Wang, Xing Tang , Shijie Xu, Weihong Luo, Yuhua Li, **Xiuqiang He**, and Ruixuan Li, 42nd International Conference on Machine Learning, **ICML 2025** <a href="https://arxiv.org/abs/2505.23176" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Invariant Deep Uplift Modeling for Incentives Assignment in Online Marketing via Probability of Necessity and Sufficiency***,
Zexu Sun, Qiyu Han, Hao Yang, Anpeng Wu, Minqin Zhu, Dugang Liu, Chen Ma, Yunpeng Weng, Xing Tang , and **Xiuqiang He**,
42nd International Conference on Machine Learning, **ICML 2025** <a href="https://icml.cc/virtual/2025/poster/44136" title="ICML" aria-label="ICML"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Beyond Zero Initialization: Investigating the Impact of Non-Zero Initialization on LoRA Fine-Tuning Dynamics***,
Shiwei Li, Xiandi Luo, Xing Tang , Haozhao Wang, Hao Chen, Weihong Luo, Yuhua Li, **Xiuqiang He**, and Ruixuan Li, 42nd International Conference on Machine Learning, **ICML 2025** <a href="https://arxiv.org/abs/2505.23194" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Timing is important: Risk-aware Fund Allocation based on Time-Series Forecasting***, Fuyuan Lyu, Linfeng Du, Yunpeng Weng, Qiufang Ying, Zhiyan Xu, Wen Zou, Haolun Wu, **Xiuqiang He**, and Xing Tang, The Thirteenth International Conference on Learning Representations Workshop Advances in Financial AI, **Financial AI@ICLR 2025** <a href="https://arxiv.org/abs/2505.24835" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Comprehending Knowledge Graphs with Large Language Models for Recommender Systems***, Ziqiang Cui, Yunpeng Weng, Xing Tang , Fuyuan Lyu, Dugang Liu, **Xiuqiang He**, and Chen Ma, Proceedings of the 48th International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2025** <a href="https://arxiv.org/abs/2410.12229" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Multi-scenario Instance Embedding Learning for Deep Recommender Systems***, Chaohua Yang, Dugang Liu, Xing Tang , Yuwen Fu, **Xiuqiang He**, Xiangyu Zhao, and Ming Zhong, Proceedings of the 48th International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2025** <a href="https://doi.org/10.1145/3726302.3730045" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Policy-aware Reward Modeling with Uncertainty-Gradient based Data Augmentation***, Zexu Sun, Yiju Guo, Yankai Lin, Xu Chen, Qi Qi, Xing Tang , **Xiuqiang He**, and Ji-Rong Wen, The Thirteenth International Conference on Learning Representations, **ICLR 2025**
- ***Scenario Shared Instance Modeling for Click-through Rate Prediction***, Dugang Liu, Chaohua Yang, Yuwen Fu, Xing Tang, Gongfu Li, Fuyuan Lyu, **Xiuqiang He**, and Zhong Ming, Proceedings of the 31st ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2025** <a href="https://doi.org/10.1145/3690624.3709390" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Fusion Matters: Learning Fusion in Deep Click-through Rate Prediction Models***, Kexin Zhang, Fuyuan Lyu, Xing Tang, Dugang Liu, Chen Ma, Kaize Ding, **Xiuqiang He**, and Xue Liu, Proceedings of the 18th ACM International Conference on Web Search and Data Mining, **WSDM 2025** <a href="https://arxiv.org/abs/2411.15731" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***A Predict-Then-Optimize Customer Allocation Framework for Online Fund Recommendation***, Xing Tang , Yunpeng Weng, Fuyuan Lyu, Dugang Liu, and **Xiuqiang He**, Database Systems for Advanced Applications - 30th International Conference, **DASFAA 2025** <a href="https://arxiv.org/abs/2503.03165" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
  
**Year 2024**

- ***OptDist: Learning Optimal Distribution for Customer Lifetime Value Prediction***, Yunpeng Weng, Xing Tang, Zhenhao Xu, Fuyuan Lyu, Dugang Liu, Zexu Sun, and **Xiuqiang He**, Proceedings of the 33rd ACM International Conference on Information and Knowledge Management, **CIKM 2024** <a href="https://arxiv.org/abs/2408.08585" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***End-to-End Cost-Effective Incentive Recommendation under Budget Constraint with Uplift Modeling***, Zexu Sun, Hao Yang, Dugang Liu, Yunpeng Weng, Xing Tang, and **Xiuqiang He**, Proceedings of the 18th ACM Conference on Recommender Systems, **RecSys 2024** <a href="https://arxiv.org/abs/2408.11623" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Touch the Core: Exploring Task Dependence Among Hybrid Targets for Recommendation***, Xing Tang, Yang Qiao, Fuyuan Lyu, Dugang Liu, and **Xiuqiang He**, Proceedings of the 18th ACM Conference on Recommender Systems, **RecSys 2024** <a href="https://arxiv.org/abs/2403.17442" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Masked Random Noise for Communication-Efficient Federated Learning***, Shiwei Li, Yingyi Cheng, Haozhao Wang, Xing Tang , Shijie Xu, Weihong Luo, Yuhua Li, Dugang Liu, **Xiuqiang He**, and Ruixuan Li
Proceedings of the 31st ACM International Conference on Multimedia, **MM 2024** <a href="https://arxiv.org/abs/2408.03220" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Rankability-enhanced Revenue Uplift Modeling Framework for Online Marketing***, Bowei He, Yunpeng Weng, Xing Tang , Ziqiang Cui, Zexu Sun, Liang Chen, **Xiuqiang He**, and Chen Ma, Proceedings of the 30th ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2024** <a href="https://arxiv.org/abs/2405.15301" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***FedBAT: Communication-efficient Federated Learning via Learnable Binarization***, Shiwei Li, Wenchao Xu, Haozhao Wang, Xing Tang, Yining Qi, Shijie Xu, Weihong Luo, Yuhua Li, **Xiuqiang He**, and Ruixuan Li, 41st International Conference on Machine Learning, **ICML 2024** <a href="https://arxiv.org/abs/2408.03215" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***AutoDCS: Automated Decision Chain Selection in Deep Recommender Systems***, Dugang Liu, Shenxian Xian, Yuhao Wu, Chaohua Yang, Xing Tang , **Xiuqiang He**, and Zhong Ming, Proceedings of the 47th International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2024** <a href="https://doi.org/10.1145/3626772.3657818" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Towards Effective and Efficient Multi-valued Treatment Uplift Modeling in Online Marketing***, Zexun Sun, Dugang Liu, Xing Tang , Yunpeng Weng, and **Xiuqiang He**, Database Systems for Advanced Applications - 29th International Conference, **DASFAA 2024** <a href="https://doi.org/10.1007/978-981-97-5575-2_8" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Treatment-Aware Hyperbolic Representation Learning for Causal Effect Estimation with Social Networks***, Ziqiang Cui, Xing Tang , Yang Qiao, Bowei He, Liang Chen, **Xiuqiang He**, and Chen Ma
Proceedings of the 2024 SIAM International Conference on Data Mining, **SDM 2024** <a href="https://arxiv.org/abs/2401.06557" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***MultiFS: Automated Multi-Scenario Feature Selection in Deep Recommender Systems***, Dugang Liu, Chaohua Yang, Xing Tang, Yejing Wang, Fuyuan Lyu, Weihong Luo, **Xiuqiang He**, Zhong Ming, and Xiangyu Zhao, Proceedings of the 17th ACM International Conference on Web Search and Data Mining, **WSDM 2024** <a href="https://doi.org/10.1145/3616855.3635859" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Exploring Large Language Model based Intelligent Agents: Definitions, Methods, and Prospects***, Yuheng Cheng, Ceyao Zhang, Zhengwen Zhang, Xiangrui Meng, Sirui Hong, Wenhao Li, Zihao Wang, Zekai Wang, Feng Yin, Junhua Zhao, **Xiuqiang He**, arXiv preprint arXiv:2401.03428 <a href="https://arxiv.org/abs/2401.03428" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

***Year 2023***

- ***Towards Hybrid-grained Feature Interaction Selection for Deep Sparse Network***, Fuyuan Lyu, Xing Tang, Dugang Liu, Chen Ma, Weihong Luo, Liang Chen, **Xiuqiang He**, and Xue Liu, 37th Annual Conference on Neural Information Processing Systems, **NeurIPS 2023** <a href="https://arxiv.org/abs/2310.15342" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Prior-guided Accuracy-bias Tradeoff Learning for CTR Prediction in Multimedia Recommendation***, Dugang Liu, Yang Qiao, Xing Tang , Liang Chen, **Xiuqiang He**, and Zhong Ming, Proceedings of The 30th ACM International Conference on Multimedia, **MM 2023** <a href="https://doi.org/10.1145/3581783.3613801" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***OptMSM: Optimizing Multi-Scenario Modeling for Click-Through Rate Prediction***, Xing Tang, Yang Qiao, Yuwen Fu, Fuyuan Lyu, Dugang Liu, and **Xiuqiang He**, European Conference on Machine Learning and Knowledge Discovery in Databases, **ECML-PKDD 2023** <a href="https://arxiv.org/abs/2306.13382" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Expected Transaction Value Optimization for Precise Marketing in FinTech Platforms***, Yunpeng Weng, Xing Tang , Liang Chen, Dugang Liu, and **Xiuqiang He**, International Workshop on Deep Learning Practice for High-Dimensional Sparse Data, **DLP@Recsys 2023** <a href="https://arxiv.org/abs/2401.01525" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Explicit Feature Interaction-aware Uplift Network for Online Marketing***, Dugang Liu, Xing Tang, Gao Han, Fuyuan Lyu, and **Xiuqiang He**, Proceedings of the 29th ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2023** <a href="https://arxiv.org/abs/2306.00315" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Curriculum Modeling the Dependence among Targets with Multi-task Learning for Financial Marketing***, Yunpeng Weng, Xing Tang, Liang Chen, and **Xiuqiang He**, Proceedings of the 46th International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2023** <a href="https://arxiv.org/abs/2305.01514" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***DIWIFT: Discovering Instance-wise Influential Features for Tabular Data***, Dugang Liu, Pengxiang Cheng, Hong Zhu, Xing Tang, Yanyu Chen, Xiaoting Wang, Weike Pan, Zhong Ming, and **Xiuqiang He**, Proceedings of the ACM Web Conference 2023, **WebConf 2023** <a href="https://arxiv.org/abs/2207.02773" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Optimizing Feature Set for Click-Through Rate Prediction***, Fuyuan Lyu, Xing Tang , Dugang Liu, Liang Chen, **Xiuqiang He**, and Xue Liu, Proceedings of the ACM Web Conference 2023, **WebConf 2023** <a href="https://arxiv.org/abs/2301.10909" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Self-Sampling Training and Evaluation for the Accuracy-Bias Tradeoff in Recommendation***, Dugang Liu, Qiao Yang, Xing Tang , Liang Chen, **Xiuqiang He**, Weike Pan, and Zhong Ming
Database Systems for Advanced Applications - 28th International Conference, **DASFAA 2023** <a href="https://arxiv.org/abs/2302.03419" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Debiased recommendation with user feature balancing***, Mengyue Yang, Guohao Cai, Furui Liu, Jiarui Jin, Zhenhua Dong, **Xiuqiang He**, Jianye Hao, Weiqi Shao, Jun Wang, Xu Chen, ACM Transactions on Information Systems, **TOIS 2023** <a href="https://arxiv.org/abs/2201.06056" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

**Year 2022**

- ***A Cooperative Neural Information Retrieval Pipeline with Knowledge Enhanced Automatic Query Reformulation***, Xiangsheng Li, Jiaxin Mao, Weizhi Ma, Zhijing Wu, Yiqun Liu, Min Zhang, Shaoping Ma, Zhaowei Wang, **Xiuqiang He**, in Proceedings of the ACM International Conference on Web Search and Data Mining, **WSDM 2022** <a href="https://doi.org/10.1145/3488560.3498516" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Beyond Relevance Ranking: A General Graph Matching Framework for Utility-Oriented Learning to Rank***, Xinyi Dai, Yunjia Xi, Weinan Zhang, Qing Liu, Ruiming Tang, **Xiuqiang He**, Jiawei Hou, Jun Wang, Yong Yu, **ACM Transactions on Information Systems 2022** <a href="https://doi.org/10.1145/3464303" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Click-through rate prediction using transfer learning with fine-tuned parameters***, Xiangli Yang, Qing Liu, Rong Su, Ruiming Tang, Zhirong Liu, **Xiuqiang He**, Jianxi Yang, **Information Sciences 2022** <a href="https://doi.org/10.1016/j.ins.2022.08.009" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Contrastive Learning with Positive-Negative Frame Mask for Music Representation***, Dong Yao, Zhou Zhao, Shengyu Zhang, Jieming Zhu, Yudong Zhu, Rui Zhang, **Xiuqiang He**, in Proceedings of the ACM Web Conference, **WWW 2022** <a href="https://arxiv.org/abs/2203.09129" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Hierarchical Imitation Learning via Subgoal Representation Learning for Dynamic Treatment Recommendation***, Lu Wang, Ruiming Tang, Xiaofeng He, **Xiuqiang He**, in Proceedings of the ACM International Conference on Web Search and Data Mining, **WSDM 2022** <a href="https://doi.org/10.1145/3488560.3498535" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***IPGAN: Generating Informative Item Pairs by Adversarial Sampling***, Guibing Guo, Huan Zhou, Bowei Chen, Zhirong Liu, Xiao Xu, Xu Chen, Zhenhua Dong, **Xiuqiang He**, **IEEE Transactions on Neural Networks and Learning Systems 2022** <a href="https://doi.org/10.1109/tnnls.2020.3028572" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Improving Knowledge Tracing with Collaborative Information***, Ting Long, Jiarui Qin, Jian Shen, Weinan Zhang, Wei Xia, Ruiming Tang, **Xiuqiang He**, Yong Yu, in Proceedings of the ACM International Conference on Web Search and Data Mining, **WSDM 2022** <a href="https://doi.org/10.1145/3488560.3498374" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***MISS: Multi-Interest Self-Supervised Learning Framework for Click-Through Rate Prediction***, Wei Guo, Can Zhang, Zhicheng He, Jiarui Qin, Huifeng Guo, Bo Chen, Ruiming Tang, **Xiuqiang He**, Rui Zhang, in Proceedings of the IEEE International Conference on Data Engineering, **ICDE 2022** <a href="https://arxiv.org/abs/2111.15068" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Memorize, Factorize, or be Naive: Learning Optimal Feature Interaction Methods for CTR Prediction***, Fuyuan Lyu, Xing Tang, Huifeng Guo, Ruiming Tang, **Xiuqiang He**, Rui Zhang, Xue Liu, in Proceedings of the IEEE International Conference on Data Engineering, **ICDE 2022** <a href="https://arxiv.org/abs/2108.01265" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***PEAR: Personalized Re-ranking with Contextualized Transformer for Recommendation***, Yi Li, Jieming Zhu, Weiwen Liu, Liangcai Su, Guohao Cai, Qi Zhang, Ruiming Tang, Xi Xiao, **Xiuqiang He**, in Companion Proceedings of the ACM Web Conference, **WWW (Companion Volume) 2022** <a href="https://arxiv.org/abs/2203.12267" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***ReLoop: A Self-Correction Continual Learning Loop for Recommender Systems***, Guohao Cai, Jieming Zhu, Quanyu Dai, Zhenhua Dong, **Xiuqiang He**, Ruiming Tang, Rui Zhang, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2022** <a href="https://arxiv.org/abs/2204.11165" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Regularization Penalty Optimization for Addressing Data Quality Variance in OoD Algorithms***, Runpeng Yu, Hong Zhu, Kaican Li, Lanqing Hong, Rui Zhang, Nanyang Ye, Shao-Lun Huang, **Xiuqiang He**, in Proceedings of the AAAI Conference on Artificial Intelligence, **AAAI 2022** <a href="https://arxiv.org/abs/2206.05749" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Wnet: Audio-Guided Video Object Segmentation via Wavelet-Based Cross-Modal Denoising Networks***, Wenwen Pan, Haonan Shi, Zhou Zhao, Jieming Zhu, **Xiuqiang He**, Zhigeng Pan, Lianli Gao, Jun Yu, Fei Wu, Qi Tian, in Proceedings of the IEEE/CVF Conference on Computer Vision and Pattern Recognition, **CVPR 2022** <a href="https://doi.org/10.1109/cvpr52688.2022.00138" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

**Year 2021**

- ***A Graph-Enhanced Click Model for Web Search***, Jianghao Lin, Weiwen Liu, Xinyi Dai, Weinan Zhang, Shuai Li, Ruiming Tang, **Xiuqiang He**, Jianye Hao, Yong Yu, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2021** <a href="https://arxiv.org/abs/2206.08621" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***AMM: Attentive Multi-field Matching for News Recommendation***, Qi Zhang, Qinglin Jia, Chuyuan Wang, Jingjie Li, Zhaowei Wang, **Xiuqiang He**, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2021** <a href="https://doi.org/10.1145/3404835.3463232" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Adaptive Spatio-Temporal Graph Enhanced Vision-Language Representation for Video QA***, Weike Jin, Zhou Zhao, Xiaochun Cao, Jieming Zhu, **Xiuqiang He**, Yueting Zhuang, **IEEE Transactions on Image Processing 2021** <a href="https://doi.org/10.1109/tip.2021.3076556" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***An Adversarial Imitation Click Model for Information Retrieval***, Xinyi Dai, Jianghao Lin, Weinan Zhang, Shuai Li, Weiwen Liu, Ruiming Tang, **Xiuqiang He**, Jianye Hao, Jun Wang, Yong Yu, in Proceedings of the ACM Web Conference, **WWW 2021** <a href="https://arxiv.org/abs/2104.06077" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***An Embedding Learning Framework for Numerical Features in CTR Prediction***, Huifeng Guo, Bo Chen, Ruiming Tang, Weinan Zhang, Zhenguo Li, **Xiuqiang He**, in Proceedings of the ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2021** <a href="https://arxiv.org/abs/2012.08986" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***BiPS: Hotness-aware Bi-tier Parameter Synchronization for Recommendation Models***, Qiming Zheng, Quan Chen, Kaihao Bai, Huifeng Guo, Yong Gao, **Xiuqiang He**, Minyi Guo, in Proceedings of the IEEE International Parallel and Distributed Processing Symposium, **IPDPS 2021** <a href="https://doi.org/10.1109/ipdps49936.2021.00069" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Cross-Batch Negative Sampling for Training Two-Tower Recommenders***, Jinpeng Wang, Jieming Zhu, **Xiuqiang He**, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2021** <a href="https://arxiv.org/abs/2110.15154" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Deep Learning for Click-Through Rate Estimation***, Weinan Zhang, Jiarui Qin, Wei Guo, Ruiming Tang, **Xiuqiang He**, in Proceedings of the International Joint Conference on Artificial Intelligence, **IJCAI 2021** <a href="https://arxiv.org/abs/2104.10584" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Dual Graph enhanced Embedding Neural Network for CTR Prediction***, Wei Guo, Rong Su, Renhao Tan, Huifeng Guo, Yingxue Zhang, Zhirong Liu, Ruiming Tang, **Xiuqiang He**, in Proceedings of the ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2021** <a href="https://arxiv.org/abs/2106.00314" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Dual Sequence Transformer for Query-based Interactive Recommendation***, Guohao Cai, Xiaoguang Li, Quanyu Dai, Gang Wang, Zhenhua Dong, Chaoliang Zhang, **Xiuqiang He**, Lifeng Shang, in Proceedings of the IEEE International Conference on Mobile Data Management, **MDM 2021** <a href="https://doi.org/10.1109/mdm52706.2021.00030" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Enhancing Explicit and Implicit Feature Interactions via Information Sharing for Parallel Deep CTR Models***, Bo Chen, Yichao Wang, Zhirong Liu, Ruiming Tang, Wei Guo, Hongkun Zheng, Weiwei Yao, Muyu Zhang, **Xiuqiang He**, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2021** <a href="https://doi.org/10.1145/3459637.3481915" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Graph Heterogeneous Multi-Relational Recommendation***, Chong Chen, Weizhi Ma, Min Zhang, Zhaowei Wang, **Xiuqiang He**, Chenyang Wang, Yiqun Liu, Shaoping Ma, in Proceedings of the AAAI Conference on Artificial Intelligence, **AAAI 2021** <a href="https://doi.org/10.1609/aaai.v35i5.16515" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Hierarchical Cross-Modal Graph Consistency Learning for Video-Text Retrieval***, Weike Jin, Zhou Zhao, Pengcheng Zhang, Jieming Zhu, **Xiuqiang He**, Yueting Zhuang, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2021** <a href="https://doi.org/10.1145/3404835.3462974" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Mitigating Confounding Bias in Recommendation via Information Bottleneck***, Dugang Liu, Pengxiang Cheng, Hong Zhu, Zhenhua Dong, **Xiuqiang He**, Weike Pan, Zhong Ming, in Proceedings of the ACM Conference on Recommender Systems, **RecSys 2021** <a href="https://doi.org/10.1145/3460231.3474263" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Mobile App Cross-Domain Recommendation with Multi-Graph Neural Network***, Yi Ouyang, Bin Guo, Xing Tang, **Xiuqiang He**, Jian Xiong, Zhiwen Yu, **ACM Transactions on Knowledge Discovery from Data 2021** <a href="https://doi.org/10.1145/3442201" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Modeling High-order Interactions across Multi-interests for Micro-video Recommendation (Student Abstract)***, Dong Yao, Shengyu Zhang, Zhou Zhao, Wenyan Fan, Jieming Zhu, **Xiuqiang He**, Fei Wu, in Proceedings of the AAAI Conference on Artificial Intelligence, **AAAI 2021** <a href="https://arxiv.org/abs/2104.00305" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Open Benchmarking for Click-Through Rate Prediction***, Jieming Zhu, Jinyang Liu, Shuai Yang, Qi Zhang, **Xiuqiang He**, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2021** <a href="https://arxiv.org/abs/2009.05794" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***QA4PRF: A Question Answering Based Framework for Pseudo Relevance Feedback***, Handong Ma, Jiawei Hou, Chenxu Zhu, Weinan Zhang, Ruiming Tang, Jincai Lai, Jieming Zhu, **Xiuqiang He**, Yong Yu, **IEEE Access 2021** <a href="https://arxiv.org/abs/2111.08229" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***RMBERT: News Recommendation via Recurrent Reasoning Memory Network over BERT***, Qinglin Jia, Jingjie Li, Qi Zhang, **Xiuqiang He**, Jieming Zhu, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2021** <a href="https://doi.org/10.1145/3404835.3463234" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Retrieval & Interaction Machine for Tabular Data Prediction***, Jiarui Qin, Weinan Zhang, Rong Su, Zhirong Liu, Weiwen Liu, Ruiming Tang, **Xiuqiang He**, Yong Yu, in Proceedings of the ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2021** <a href="https://arxiv.org/abs/2108.05252" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***ScaleFreeCTR: MixCache-based Distributed Training System for CTR Models with Huge Embedding Table***, Huifeng Guo, Wei Guo, Yong Gao, Ruiming Tang, **Xiuqiang He**, Wenzhi Liu, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2021** <a href="https://arxiv.org/abs/2104.08542" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***SimpleX: A Simple and Strong Baseline for Collaborative Filtering***, Kelong Mao, Jieming Zhu, Jinpeng Wang, Quanyu Dai, Zhenhua Dong, Xi Xiao, **Xiuqiang He**, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2021** <a href="https://arxiv.org/abs/2109.12613" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Top-N Recommendation with Counterfactual User Preference Simulation***, Mengyue Yang, Quanyu Dai, Zhenhua Dong, Xu Chen, **Xiuqiang He**, Jun Wang, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2021** <a href="https://arxiv.org/abs/2109.02444" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Topic-enhanced knowledge-aware retrieval model for diverse relevance estimation***, Xiangsheng Li, Jiaxin Mao, Weizhi Ma, Yiqun Liu, Min Zhang, Shaoping Ma, Zhaowei Wang, **Xiuqiang He**, in Proceedings of the ACM Web Conference, **WWW 2021** <a href="https://doi.org/10.1145/3442381.3449943" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***UNBERT: User-News Matching BERT for News Recommendation***, Qi Zhang, Jingjie Li, Qinglin Jia, Chuyuan Wang, Jieming Zhu, Zhaowei Wang, **Xiuqiang He**, in Proceedings of the International Joint Conference on Artificial Intelligence, **IJCAI 2021** <a href="https://doi.org/10.24963/ijcai.2021/462" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***UltraGCN: Ultra Simplification of Graph Convolutional Networks for Recommendation***, Kelong Mao, Jieming Zhu, Xi Xiao, Biao Lu, Zhaowei Wang, **Xiuqiang He**, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2021** <a href="https://arxiv.org/abs/2110.15114" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Why Do We Click: Visual Impression-aware News Recommendation***, Jiahao Xun, Shengyu Zhang, Zhou Zhao, Jieming Zhu, Qi Zhang, Jingjie Li, **Xiuqiang He**, Xiaofei He, Tat-Seng Chua, Fei Wu, in Proceedings of the ACM International Conference on Multimedia, **MM 2021** <a href="https://arxiv.org/abs/2109.12651" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

**Year 2020**

- ***A Framework for Recommending Accurate and Diverse Items Using Bayesian Graph Convolutional Neural Networks***, Jianing Sun, Wei Guo, Dengcheng Zhang, Yingxue Zhang, Florence Regol, Yaochen Hu, Huifeng Guo, Ruiming Tang, Han Yuan, **Xiuqiang He**, Mark Coates, in Proceedings of the ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2020** <a href="https://doi.org/10.1145/3394486.3403254" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***A General Knowledge Distillation Framework for Counterfactual Recommendation via Uniform Data***, Dugang Liu, Pengxiang Cheng, Zhenhua Dong, **Xiuqiang He**, Weike Pan, Zhong Ming, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2020** <a href="https://doi.org/10.1145/3397271.3401083" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***AutoConjunction: Adaptive Model-based Feature Conjunction for CTR Prediction***, Chih-Yao Chang, Xing Tang, Bo-Wen Yuan, Jui-Yang Hsia, Zhirong Liu, Zhenhua Dong, **Xiuqiang He**, Chih-Jen Lin, in Proceedings of the IEEE International Conference on Mobile Data Management, **MDM 2020** <a href="https://doi.org/10.1109/mdm48529.2020.00043" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***AutoFIS: Automatic Feature Interaction Selection in Factorization Models for Click-Through Rate Prediction***, Bin Liu, Chenxu Zhu, Guilin Li, Weinan Zhang, Jincai Lai, Ruiming Tang, **Xiuqiang He**, Zhenguo Li, Yong Yu, in Proceedings of the ACM SIGKDD Conference on Knowledge Discovery and Data Mining, **KDD 2020** <a href="https://arxiv.org/abs/2003.11235" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***AutoFeature: Searching for Feature Interactions and Their Architectures for Click-through Rate Prediction***, Farhan Khawar, Xu Hang, Ruiming Tang, Bin Liu, Zhenguo Li, **Xiuqiang He**, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2020** <a href="https://doi.org/10.1145/3340531.3411912" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***AutoGroup: Automatic Feature Grouping for Modelling Explicit High-Order Feature Interactions in CTR Prediction***, Bin Liu, Niannan Xue, Huifeng Guo, Ruiming Tang, Stefanos Zafeiriou, **Xiuqiang He**, Zhenguo Li, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2020** <a href="https://doi.org/10.1145/3397271.3401082" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***BiGAN: Collaborative Filtering with Bidirectional Generative Adversarial Networks***, Rui Ding, Guibing Guo, Xiaochun Yang, Bowei Chen, Zhirong Liu, **Xiuqiang He**, in Proceedings of the SIAM International Conference on Data Mining, **SDM 2020** <a href="https://doi.org/10.1137/1.9781611976236.10" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Counterfactual Contrastive Learning for Weakly-Supervised Vision-Language Grounding***, Zhu Zhang, Zhou Zhao, Zhijie Lin, Jieming Zhu, **Xiuqiang He**, in Annual Conference on Neural Information Processing Systems, **NeurIPS 2020**
- ***Counterfactual learning for recommender system***, Zhenhua Dong, Hong Zhu, Pengxiang Cheng, Xinhua Feng, Guohao Cai, **Xiuqiang He**, Jun Xu, Jirong Wen, in Proceedings of the ACM Conference on Recommender Systems, **RecSys 2020** <a href="https://doi.org/10.1145/3383313.3411552" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Dual-attentional Factorization-Machines based Neural Network for User Response Prediction***, Feng Liu, Wei Guo, Huifeng Guo, Ruiming Tang, Yunming Ye, **Xiuqiang He**, in Companion Proceedings of the ACM Web Conference, **WWW (Companion Volume) 2020** <a href="https://doi.org/10.1145/3366424.3382680" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***End-to-End Deep Reinforcement Learning based Recommendation with Supervised Embedding***, Feng Liu, Huifeng Guo, Xutao Li, Ruiming Tang, Yunming Ye, **Xiuqiang He**, in Proceedings of the ACM International Conference on Web Search and Data Mining, **WSDM 2020** <a href="https://doi.org/10.1145/3336191.3371858" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Ensembled CTR Prediction via Knowledge Distillation***, Jieming Zhu, Jinyang Liu, Weiqi Li, Jincai Lai, **Xiuqiang He**, Liang Chen, Zibin Zheng, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2020** <a href="https://doi.org/10.1145/3340531.3412704" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Influence Function for Unbiased Recommendation***, Jiangxing Yu, Hong Zhu, Chih-Yao Chang, Xinhua Feng, Bo-Wen Yuan, **Xiuqiang He**, Zhenhua Dong, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2020** <a href="https://doi.org/10.1145/3397271.3401321" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Interactive Recommender System via Knowledge Graph-enhanced Reinforcement Learning***, Sijin Zhou, Xinyi Dai, Haokun Chen, Weinan Zhang, Kan Ren, Ruiming Tang, **Xiuqiang He**, Yong Yu, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2020** <a href="https://arxiv.org/abs/2006.10389" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Item Tagging for Information Retrieval: A Tripartite Graph Neural Network based Approach***, Kelong Mao, Xi Xiao, Jieming Zhu, Biao Lu, Ruiming Tang, **Xiuqiang He**, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2020** <a href="https://arxiv.org/abs/2008.11567" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***JIT2R: A Joint Framework for Item Tagging and Tag-based Recommendation***, Xu Chen, Changying Du, **Xiuqiang He**, Jun Wang, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2020** <a href="https://doi.org/10.1145/3397271.3401202" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Less Is Better: Unweighted Data Subsampling via Influence Function***, Zifeng Wang, Hong Zhu, Zhenhua Dong, **Xiuqiang He**, Shao-Lun Huang, in Proceedings of the AAAI Conference on Artificial Intelligence, **AAAI 2020** <a href="https://arxiv.org/abs/1912.01321" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Leveraging Title-Abstract Attentive Semantics for Paper Recommendation***, Guibing Guo, Bowei Chen, Xiaoyan Zhang, Zhirong Liu, Zhenhua Dong, **Xiuqiang He**, in Proceedings of the AAAI Conference on Artificial Intelligence, **AAAI 2020** <a href="https://doi.org/10.1609/aaai.v34i01.5335" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***MetaSelector: Meta-Learning for Recommendation with User-Level Adaptive Model Selection***, Mi Luo, Fei Chen, Pengxiang Cheng, Zhenhua Dong, **Xiuqiang He**, Jiashi Feng, Zhenguo Li, in Proceedings of the ACM Web Conference, **WWW 2020** <a href="https://arxiv.org/abs/2001.10378" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Multi-Branch Convolutional Network for Context-Aware Recommendation***, Wei Guo, Can Zhang, Huifeng Guo, Ruiming Tang, **Xiuqiang He**, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2020** <a href="https://doi.org/10.1145/3397271.3401218" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Neighbor Interaction Aware Graph Convolution Networks for Recommendation***, Jianing Sun, Yingxue Zhang, Wei Guo, Huifeng Guo, Ruiming Tang, **Xiuqiang He**, Chen Ma, Mark Coates, in Proceedings of the International ACM SIGIR Conference on Research and Development in Information Retrieval, **SIGIR 2020** <a href="https://doi.org/10.1145/3397271.3401123" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Personalized Re-ranking with Item Relationships for E-commerce***, Weiwen Liu, Qing Liu, Ruiming Tang, Junyang Chen, **Xiuqiang He**, Pheng-Ann Heng, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2020** <a href="https://doi.org/10.1145/3340531.3412332" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Regularized Two-Branch Proposal Networks for Weakly-Supervised Moment Retrieval in Videos***, Zhu Zhang, Zhijie Lin, Zhou Zhao, Jieming Zhu, **Xiuqiang He**, in Proceedings of the ACM International Conference on Multimedia, **MM 2020** <a href="https://arxiv.org/abs/2008.08257" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***State representation modeling for deep reinforcement learning based recommendation***, Feng Liu, Ruiming Tang, Xutao Li, Weinan Zhang, Yunming Ye, Haokun Chen, Huifeng Guo, Yuzhou Zhang, **Xiuqiang He**, **Knowledge-Based Systems 2020** <a href="https://doi.org/10.1016/j.knosys.2020.106170" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***TGCN: Tag Graph Convolutional Network for Tag-Aware Recommendation***, Bo Chen, Wei Guo, Ruiming Tang, Xin Xin, Yue Ding, **Xiuqiang He**, Dong Wang, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2020** <a href="https://doi.org/10.1145/3340531.3411927" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Top-aware reinforcement learning based recommendation***, Feng Liu, Ruiming Tang, Huifeng Guo, Xutao Li, Yunming Ye, **Xiuqiang He**, **Neurocomputing 2020** <a href="https://doi.org/10.1016/j.neucom.2020.07.057" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***U-rank: Utility-oriented Learning to Rank with Implicit Feedback***, Xinyi Dai, Jiawei Hou, Qing Liu, Yunjia Xi, Ruiming Tang, Weinan Zhang, **Xiuqiang He**, Jun Wang, Yong Yu, in Proceedings of the ACM International Conference on Information and Knowledge Management, **CIKM 2020** <a href="https://arxiv.org/abs/2011.00550" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

**Year 2019**

- ***Model-free inference of diffusion networks using RKHS embeddings***, Shoubo Hu, Bogdan Cautis, Zhitang Chen, Laiwan Chan, Yanhui Geng, **Xiuqiang He**, **Data Mining and Knowledge Discovery 2019** <a href="https://doi.org/10.1007/s10618-018-00611-1" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Multi-graph Convolution Collaborative Filtering***, Jianing Sun, Yingxue Zhang, Chen Ma, Mark Coates, Huifeng Guo, Ruiming Tang, **Xiuqiang He**, in Proceedings of the IEEE International Conference on Data Mining, **ICDM 2019** <a href="https://arxiv.org/abs/2001.00267" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Product-Based Neural Networks for User Response Prediction over Multi-Field Categorical Data***, Yanru Qu, Bohui Fang, Weinan Zhang, Ruiming Tang, Minzhe Niu, Huifeng Guo, Yong Yu, **Xiuqiang He**, **ACM Transactions on Information Systems 2019** <a href="https://arxiv.org/abs/1807.00311" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

**Year 2018**

- ***Field-aware probabilistic embedding neural network for CTR prediction***, Weiwen Liu, Ruiming Tang, Jiajin Li, Jinkai Yu, Huifeng Guo, **Xiuqiang He**, Shengyu Zhang, in Proceedings of the ACM Conference on Recommender Systems, **RecSys 2018** <a href="https://doi.org/10.1145/3240323.3240396" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Novel Approaches to Accelerating the Convergence Rate of Markov Decision Process for Search Result Diversification***, Feng Liu, Ruiming Tang, Xutao Li, Yunming Ye, Huifeng Guo, **Xiuqiang He**, in International Conference on Database Systems for Advanced Applications, **DASFAA 2018** <a href="https://arxiv.org/abs/1802.08401" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

**Year 2017**

- ***A Graph-Based Push Service Platform***, Huifeng Guo, Ruiming Tang, Yunming Ye, Zhenguo Li, **Xiuqiang He**, in International Conference on Database Systems for Advanced Applications, **DASFAA 2017** <a href="https://arxiv.org/abs/1611.09496" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***DeepFM: A Factorization-Machine based Neural Network for CTR Prediction***, Huifeng Guo, Ruiming Tang, Yunming Ye, Zhenguo Li, **Xiuqiang He**, in Proceedings of the International Joint Conference on Artificial Intelligence, **IJCAI 2017** <a href="https://arxiv.org/abs/1703.04247" title="arXiv" aria-label="arXiv"><i class="fas fa-link" style="font-size: 0.75em"></i></a>
- ***Holistic Neural Network for CTR Prediction***, Huifeng Guo, Ruiming Tang, Yunming Ye, **Xiuqiang He**, in Companion Proceedings of the ACM Web Conference, **WWW (Companion Volume) 2017** <a href="https://doi.org/10.1145/3041021.3054208" title="DOI" aria-label="DOI"><i class="fas fa-link" style="font-size: 0.75em"></i></a>

Full paper list available at [My Google Scholar](https://scholar.google.com/citations?user=3lprwmsAAAAJ)

<h1 id="-group"><i class="fas fa-users sec-icon"></i>Group</h1>
-  ***[Prof. Xing Tang](https://xingt-tang.github.io/)***
-  ***[Prof. Lingjie Li](https://scholar.google.com/citations?user=0SatikoAAAAJ&hl=zh-TW)***
-  ***Students:*** Jingyang Bin, Jiawei Lin, Hanchong Chen, Jie Liu, Yongwei Li, Jun Zhang, ChengLin Luo, Yaoshuo Wu, XiongFeng Shan, Lietai Hong, Zhiyu Zhang
-  ***Visiting Students:*** Tongzhou Wu (City University of Hong Kong)

***Off-Campus Collaborator:***
-  ***[Prof. Dugang Liu](https://dgliu.github.io/)*** (Shenzhen University)
-  ***[Dr. Fuyuan Lyu](https://fuyuanlyu.github.io/)*** (McGill University)
-  ***[Dr. Shiwei Li](https://leopold1423.github.io/)*** (Huazhong University of Science and Technology)

<h1 id="-services"><i class="fas fa-clipboard-check sec-icon"></i>Services</h1>
- PC member of ICML 2027, ICLR 2027, SIGIR-AP 2026 (senior PC), WWW 2026, WWW 2026 Industry Track, ICLR 2026 (reviewer), NeurIPS 2025, SIGIR 2025, KDD 2025 ADS Track, ECMLPKDD 2025
- SPC/AC of SIGIR 2027, ACM MM 2027, IJCAI 2027, WWW 2027, MM 2026, SIGIR 2026, IJCAI 2025, MM 2025
- Co-Program Chair of [ICMLCA 2025](https://www.icmlca.org/)
- Member of the CCIR Committee (中国中文信息学会信息检索专委会委员), since 2025.08

<h1 id="-awards"><i class="fas fa-award sec-icon"></i>Awards</h1>
- 2025 AI 2000 Most Influential Scholar Award Honorable Mention in AAAI/IJCAI
- 2025 AI 2000 Most Influential Scholar Award Honorable Mention in SIGIR/RecSys/WWW
- 2024 AI 2000 Most Influential Scholar Award Honorable Mention in AAAI/IJCAI
- 2023 AI 2000 Most Influential Scholar Award Honorable Mention in AAAI/IJCAI
- Best Paper Award at DLP-KDD 2021
- Huawei Gold Individual Award, 2015
- Huawei Gold Individual Award, 2012
- Huawei Gold Team Award, 2011

<h1 id="-teaching"><i class="fas fa-chalkboard-teacher sec-icon"></i>Teaching</h1>
- Fall 2026,  ***Fundamentals of Computer and Artificial Intelligence B （计算与人工智能基础B）***
- Fall 2025,  ***Intelligent Recommender Systems: Application and Practice（智能推荐系统应用与实践）***
  
<h1 id="-educations"><i class="fas fa-graduation-cap sec-icon"></i>Educations</h1>
- *2006.07 - 2010.07*, Ph.D, Computer Science and Engineering, Hong Kong University of Science and Technology (HKUST)
- *2003.09 - 2006.07*, Master, Computer Science and Technology, Xi'an Jiaotong University
- *1999.09 - 2003.07*, Bachelor, Computer Science and Technology, Xi'an Jiaotong University

<h1 id="-industry-experiences"><i class="fas fa-briefcase sec-icon"></i>Industry Experiences</h1>
- *2022.01 - 2025.01*, Senior Director, Principle Expert Researcher, Intelligent Application Center, FiT, Tencent
- *2019.07 - 2021.12*, Director, Senior Researcher, Recommendation and search Lab, Noah's Ark Lab, Huawei
- *2018.05 - 2019.07*, Expert, PCG, Tencent
- *2010.07 - 2018.05*, Founding Director, Recommendation and search Lab, Noah's Ark Lab, Huawei
