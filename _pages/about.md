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

Hi! I’m Congying (Alex) XU, a **Researcher at Tencent Hunyuan (Hy)**, focusing on **Agentic coding**.

I earned my PhD at HKUST, where I worked with [Prof. Shuai Wang](https://www.cse.ust.hk/~shuaiw/) and [Prof. Shing-Chi Cheung](https://cse.hkust.edu.hk/~scc/) (IEEE Fellow, Chair Professor). As a visiting scholar at Carnegie Mellon University, I collaborated with [Prof. Christian Kästner](https://www.cs.cmu.edu/~ckaestne/index.html).

My work has appeared in ICSE, FSE, ASE, TOSEM, TSE, and EMSE. I serve on the ICSE 2027 program committee and have contributed to FSE, ASE, ISSTA, ISSRE, TOSEM, and ASEJ as a reviewer, shadow reviewer, or artifact evaluator. I received the IEEE TCSE Distinguished Paper Award and second prize in the CCF ChinaSoft Prototype Competition in 2020. [CV](../docs/CV_CongyingXU_PhD_HKUST.pdf)
<!-- Some of my research outcomes have demonstrated practical impact in industry, including supporting deployments or applications in HUA and other organizations. -->


<!-- I am exploring research topics about **LLM-empowered metamorphic testing** ([ASE'24](https://arxiv.org/pdf/2408.15815), [TOSEM'24](https://dl.acm.org/doi/abs/10.1145/3656340)) and  **AI system engineering**. -->

<!-- Prior to this, I completed my Master's degree at Fudan University, supervised by [Prof. Bihuan CHEN](https://chenbihuan.github.io/) and [Prof. Xin PENG](https://cspengxin.github.io/) (College Deputy Dean). I completed my Bachelor's degree at Yangzhou University, where I was supervised by [Prof. Xiaobing SUN](https://risame.github.io/sun/index.html) (College Dean). During that time, I explored topics about **software supply-chain** ([FSE'22](https://dl.acm.org/doi/abs/10.1145/3540250.3549125), [EMSE'22](https://link.springer.com/article/10.1007/s10664-022-10131-8), [FSE'20](https://dl.acm.org/doi/abs/10.1145/3368089.3409689), [ICSME'20 🏆](https://ieeexplore.ieee.org/abstract/document/9240619)), and **software analytics** ([ICSE'19-tool](https://www.sciencedirect.com/science/article/abs/pii/S0164121218300840), [JSS'18](https://www.sciencedirect.com/science/article/abs/pii/S0164121218300840) ). -->




# 🔥 News
- 2026.12: 🎉 Our paper “Coding Agents Are Guessing: Measuring Action-Boundary Violations in Underspecified DevOps Instructions” was accepted to **ICSE 2027** (Research Track). [Prof. Shuai Wang](https://www.cse.ust.hk/~shuaiw/) and I are co-corresponding authors.

- 2026.08: I joined **Tencent Hunyuan** as a Researcher.

- 2026.03: 🎉 One paper "MR-Coupler: Automated Metamorphic Test Generation via Functional Coupling Analysis" has been accepted by FSE 2026!

- 2026.02: 🎉 I successfully defended my PhD thesis.

- 2026.02: I’m honored to serve as a Program Committee member for ICSE 2027. Looking forward to great submissions. Please consider submitting your work!

- 2026.01: 🎉 Two papers "Can Emulating Semantic Translation Help LLMs with CodeTranslation? A Study Based on Pseudocode" [[Paper](https://arxiv.org/pdf/2510.00920)], and "Less Is More: Failing Test Generation with Large Language Models" have been accepted by TOSEM 2026!

- 2025.12: 🎉 One paper "Towards Verifiably Safe Tool Use for LLM Agents" has been accepted by ICSE-NIER 2026!

# 💼 Work Experience
{: #experience}

- *2026.08 – Present*, Researcher, **Tencent Hunyuan**.
- *2026.03 – 2026.07*, Research Assistant & Postdoctoral Researcher,<br>
  **The Hong Kong University of Science and Technology**, with [Prof. Shuai Wang](https://www.cse.ust.hk/~shuaiw/).
- *2025.01 – 2025.06*, Visiting Scholar, **Carnegie Mellon University**.

# 🎓 Education
{: #education}

- *2022.09 – 2026.05*, PhD, **The Hong Kong University of Science and Technology**.
  <!-- * Thesis: [Automated and Effective Metamorphic Testing: Relation Discovery, Deduction, and Generation](../docs/Thesis.pdf) -->
- *2019.09 – 2022.06*, Master’s degree, **Fudan University**.
- *2015.09 – 2019.06*, Bachelor’s degree, **Yangzhou University**.


# 📝 Projects and Publications 

### LLM Agent Safety and Reliability

- ``ICSE 2027`` *Coding Agents Are Guessing: Measuring Action-Boundary Violations in Underspecified DevOps Instructions* [[Preprint]](https://arxiv.org/pdf/2607.02294)<br>
Zimo Ji<sup>∗</sup>, Zekai Zhang<sup>∗</sup>, **Congying Xu**<sup>†</sup>, Yujia Tian, Zongjie Li, Yudong Gao, Shuai Wang<sup>†</sup>, Shing-Chi Cheung<br>
<small>∗ Equal contribution · † Co-corresponding authors</small>

<!-- - ``To Appear`` *Discovering Silent Failures in LLM Agents via Metamorphic Testing* -->
- ``ICSE-NIER 2026`` *Towards Verifiably Safe Tool Use for LLM Agents* [[Paper]](https://dl.acm.org/doi/10.1145/3786582.3786839) <br>
Aarya Doshi, Yining Hong, **Congying Xu**, Eunsuk Kang, Alexandros Kapravelos, Christian
Kästner



### LLM-Empowered Software Testing

- ``FSE 2026`` *MR-Coupler: Automated Metamorphic Test Generation via Functional Coupling Analysis* [[Paper]](https://dl.acm.org/doi/10.1145/3808213)<br>
**Congying Xu**, Songqiang Chen, Hengcheng Zhu, Jiarong Wu, Valerio Terragni, Shing-Chi Cheung 

- ``ASE 2024`` *MR-Adopt: Automatic Deduction of Input Transformation Function for Metamorphic Testing* [[Paper](https://dl.acm.org/doi/abs/10.1145/3691620.3696020)] <br>
**Congying Xu**, Songqiang Chen, Jiarong Wu, Shing-Chi Cheung, Valerio Terragni, Hengcheng Zhu, Jialun Cao 

- ``TOSEM 2024`` *MR-Scout: Automated Synthesis of Metamorphic Relations from Existing Test Cases* [[Paper](https://dl.acm.org/doi/abs/10.1145/3656340)] <br>
**Congying Xu**, Valerio Terragni, Hengcheng Zhu, Jiarong Wu, Shing-Chi Cheung

- ``TOSEM 2026`` *Less Is More: Failing Test Generation with Large Language Models* [[Paper]](https://dl.acm.org/doi/10.1145/3793675) <br>
Tsz-On Li, Xiaochuan Yan, Wenxi Zong, Yibo Wang, Haoye Tian, **Congying Xu**, Ying Wang, Shing-Chi Cheung, and Jeff Kramer

### LLM-Empowered Code Translation and Generation

- ``TOSEM 2026`` *On Effective Semantic Translation for Code: A Study Based on Pseudocode* [[Paper](https://arxiv.org/pdf/2510.00920)] <br>
Songqiang Chen, **Congying Xu**, Jingyi Chen, Jialun Cao, Jiarong Wu, Shing-Chi Cheung

- ``TSE 2025`` *Question Selection for Multi-Modal Code Search Synthesis using Probabilistic Version Spaces* [[Paper](https://ieeexplore.ieee.org/abstract/document/10979773)] <br>
Jiarong Wu, Yanyan Jiang, Lili Wei, **Congying Xu**, Shing-Chi Cheung, Chang Xu


### Software Supply Chain Security

- ``FSE 2022`` *Tracking Patches for Open Source Software Vulnerabilities* [[Paper](https://dl.acm.org/doi/abs/10.1145/3540250.3549125)] <br>
**Congying Xu**, Bihuan Chen, Chenhao Lu, Kaifeng Huang, Xin Peng, Yang Liu

- ``EMSE 2022`` *Characterizing usages, updates and risks of third-party libraries in Java projects* [[Paper](https://link.springer.com/article/10.1007/s10664-022-10131-8)] <br>
Kaifeng Huang, Bihuan Chen, **Congying Xu**, Ying Wang, Bowen Shi, Xin Peng, Yijian Wu, Yang Liu

- 🏆 ``ICSME 2020`` *An Empirical Study of Usages, Updates and Risks of Third-Party Libraries in Java Projects.* [[Paper](https://ieeexplore.ieee.org/abstract/document/9240619)] <br>
Ying Wang, Bihuan Chen, Kaifeng Huang, Bowen Shi, **Congying Xu**, Xin Peng, Yijian Wu, Yang Liu

- ``FSE 2020`` *Interactive, Effort-aware Library Version Harmonization* [[Paper](https://dl.acm.org/doi/abs/10.1145/3368089.3409689)] <br>
Kaifeng Huang, Bihuan Chen, Bowen Shi, Ying Wang, **Congying Xu**, Xin Peng

### Recommendation System

- ``ICSE 2019`` *MULAPI: A Tool for API Method and Usage Location Recommendation* [[Paper](https://ieeexplore.ieee.org/abstract/document/8802650)] <br>
**Congying Xu**, Bosen Min, Xiaobing Sun, Jiajun Hu, Bin Li, Yucong Duan

- ``JSS 2018`` *MULAPI: Improving API method recommendation with API usage location* [[Paper](https://www.sciencedirect.com/science/article/pii/S0164121218300840)] <br>
**Congying Xu**, Xiaobing Sun, Bin Li, Xintong Lu, Hongjing Guo, 


# 💬 Invited Talks
- *2025.12*, **Foundations of Software Testing** at APSEC 2025, Macao SAR. 
- *2024.07*, **Advancements in Metamorphic Testing: Automated Deduction and Synthesis of Metamorphic Relations** at Fudan University (Shanghai) and Yangzhou University (Yangzhou). 
<!-- - *2024.07*, **Advancements in Metamorphic Testing: Automated Deduction and Synthesis of Metamorphic Relations** at Yangzhou University, Yangzhou.  -->

# 🤝 Service
### Peer Review (Journals)
- Reviewer: ACM Transactions on Software Engineering and Methodology (TOSEM), since 2025 
- Reviewer: Automated Software Engineering (ASEJ), since 2025 
<!-- - Reviewer: IEEE Transactions on Software Engineering (TSE), since 2024 -->
<!-- ICSE 2027, AE@ICSE 2026, TOSEM 2025, ASEJ 2025, AE@ISSRE 2024, AE@ISSRE 2023 -->

### Peer Review (Conferences)
- PC memeber: ICSE 2027
- Shadow PC: FSE 2025, ASE 2025, ISSTA 2025

###  Artifact Evaluation
- Reviewer: ICSE 2026, ISSRE 2024, ISSRE 2023

### Conference Organization
- Volunteer: FSE 2025, ASE 2021

# 🎖 Honors and Awards
- *2025*, Overseas Research Award, HKUST. 
- *2022.09 - 2026.03*, Postgraduate Studentship (PGS), HKUST. 
- *2019*, National Scholarship, Ministry of Education of China. 
- *2019*, Outstanding Graduates of Yangzhou University. 
- *2018*, First Prize·Blue Bridge Cup National Programming Competition, Jiangsu (Java).
- *2014*, First Prize·Chemistry Olympiad Contest, Jiangsu Province. 


# 📖 Teaching Experience
- COMP4633 Competitive Programming in Cybersecurity (Fall 2025–26)
- COMP3021 Java Programming (Fall 2024–25)
- COMP1021 Introduction to Computer Science (Python Programming) (Fall 2023-24)


# Schedule a Meeting
I’d be happy to connect! Please book a time via my [calendar](https://calendar.notion.so/meet/congying_xu/971cm3rqc) 👈. 

<!-- # 💬 Invited Talks
- *2021.06*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet. 
- *2021.03*, Lorem ipsum dolor sit amet, consectetur adipiscing elit. Vivamus ornare aliquet ipsum, ac tempus justo dapibus sit amet.  \| [\[video\]](https://github.com/)


# 💻 Internships
- *2019.05 - 2020.02*, [Lorem](https://github.com/), China. -->

