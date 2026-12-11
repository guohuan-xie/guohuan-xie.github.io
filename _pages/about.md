---
permalink: /
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---
<html> 
<head>
    <style>
        body, .page__content {
            background-color: #FFFFFF;
            font-family: "Noto Serif", "Noto Serif SC", "Times New Roman", Times, Georgia, serif;
            font-size: 15px;
        }
        .main-heading {
            font-family: "Noto Serif", "Noto Serif SC", "Times New Roman", Times, Georgia, serif;
            font-weight: 700;
            text-align: center;
            color: #ca6f6f;
        }
        .page__content a, div.markdown-body a {
           text-decoration: none !important;
           color: #ca6f6f;
        }
        .edu-grid {
            display: grid;
            grid-template-columns: repeat(2, 1fr);
            gap: 16px;
            margin: 1em 0;
        }
        .edu-card {
            display: flex;
            align-items: flex-start;
            gap: 16px;
            padding: 18px 20px;
            background: #fff;
            border: 1px solid #e8e8e8;
            border-radius: 12px;
            box-shadow: 0 2px 8px rgba(0, 0, 0, 0.06);
        }
        .edu-card img {
            width: 56px;
            height: 56px;
            object-fit: contain;
            flex-shrink: 0;
        }
        .edu-card-title {
            font-weight: 700;
            font-size: 15px;
            color: #333;
            margin-bottom: 4px;
        }
        .edu-card-date {
            font-size: 13px;
            color: #888;
            margin-bottom: 6px;
        }
        .edu-card-desc {
            font-size: 14px;
            color: #555;
            line-height: 1.5;
        }
        @media (max-width: 768px) {
            .edu-grid {
                grid-template-columns: 1fr;
            }
        }
    </style>
</head>
<body>
<h1 class="main-heading">Welcome to my academic base!</h1>
</body>
</html>
I am a first-year graduate student (2026–2028) at [Tsinghua University](https://www.tsinghua.edu.cn/), pursuing my Master's degree in Software Engineering advised by Prof. [Yue Gao](https://www.thss.tsinghua.edu.cn/faculty/gaoyue.htm) at the [iMoon Lab](https://www.gaoyue.org/).


Research Interests 🔬
--------
* **Multimodal Large Models**: Exploring multimodal foundation models that integrate visual, textual, and other modalities, with a focus on cross-modal understanding, reasoning, and generation.

* **Visual Content Generation**: Developing generative models for image and video content creation, editing, and enhancement, with an emphasis on controllability, fidelity, and generalization.

* **Hypergraph Learning**: Investigating hypergraph-based models to capture high-order relationships, enhance representation learning, and improve structural modeling in complex data.


Education 🎓
--------
<div class="edu-grid">
    <div class="edu-card">
        <img src="images/tsinghua.png" alt="Tsinghua University logo" loading="lazy" decoding="async">
        <div>
            <div class="edu-card-title">Tsinghua University</div>
            <div class="edu-card-date">Sep 2026 –</div>
            <div class="edu-card-desc">
                M.S. in Software Engineering<br>
                Advised by Prof. <a href="https://www.thss.tsinghua.edu.cn/faculty/gaoyue.htm" target="_blank"><em>Yue Gao</em></a> at <a href="https://www.gaoyue.org/" target="_blank"><em>iMoon Lab</em></a>
            </div>
        </div>
    </div>
    <div class="edu-card">
        <img src="images/nku.png" alt="Nankai University logo" loading="lazy" decoding="async">
        <div>
            <div class="edu-card-title">Nankai University</div>
            <div class="edu-card-date">Sep 2022 – Jun 2026</div>
            <div class="edu-card-desc">
                B.E. in Software Engineering<br>
                Rank 1/130, Outstanding Graduate, National Scholarship
            </div>
        </div>
    </div>
</div>


News 📰
---------------
* 2026.12 *Our NeurIPS 2026 workshop paper **StyREx** was selected as [**the Best Paper**](images/best_paper.png)!*

* 2026.12 *One paper was accepted to AAAI 2027!*

* 2026.09 *One paper was accepted to a NeurIPS 2026 workshop as an **Oral** presentation!*

* 2026.09 *Two papers were accepted to NeurIPS 2026!*

* 2026.09 *One paper was accepted by ACM Computing Surveys (CSUR)!*

* 2026.08 *One paper was accepted to Findings of EMNLP 2026!*

* 2026.06 *I graduated from Nankai University. I was also featured in the university’s [admissions publicity](https://mp.weixin.qq.com/s/ZD2FKxRdWY3RG6JCJP9aEg), appearing in the same post as Zhang Yiming, founder of ByteDance. A memorable way to conclude my undergraduate journey! 🎓*

* 2025.05 *I have set up a [Blog Site](https://guohuan-xie.github.io), welcome everyone to visit!*


Internships 🧪
--------------
<div class="item-list">
<!-- <div class="item-card">
    <img class="item-card-logo" src="images/kling.png" alt="Kling logo" loading="lazy" decoding="async">
    <div class="item-card-body">
        <strong>Kling</strong><br>
        2025.05 – 2025.09<br>
        Research intern, advised by <a href="https://xinntao.github.io/" target="_blank"><em>Sainan Guo</em></a> and <a href="https://xinntao.github.io/" target="_blank"><em>Xintao Wang</em></a>
    </div>
</div> -->
<div class="item-card">
    <img class="item-card-logo" src="images/nku.png" alt="Nankai logo" loading="lazy" decoding="async">
    <div class="item-card-body">
        <strong>Media Computing Lab</strong><br>
        2024.08 – 2025.10<br>
        Research intern, advised by <a href="https://yun-liu.github.io/" target="_blank"><em>Yun Liu</em></a> and <a href="https://mmcheng.net/" target="_blank"><em>Ming-Ming Cheng</em></a>
    </div>
</div>
</div>

Publications 📚
--------------
{% include base_path %}
{% include publications-list.html %}

Projects 💻
--------
<div class="item-list">
<div class="item-card">
    <div class="item-card-thumb">
        <img src="images/Immortal_Verse.png" alt="Immortal Verse: The Journey of Li Bai" width="200" height="100" loading="lazy" decoding="async">
    </div>
    <div class="item-card-body">
        <strong>Immortal Verse: The Journey of Li Bai</strong><br>
        2025 Migu M-Zone Most Valuable Application Award (3/1143, Top 0.3%) – 50,000 CNY.<br>
      <a href="https://github.com/xiemol/-Poetry-fairy-chanting"><em>[Code]</em></a> 
      <a href="https://guohuan-xie.github.io/files/shixianyin.mp4"><em>[Demo]</em></a>
      <a href="https://epaper.tianjinwe.com/tjrb/html/2025-12/08/content_143080_2904075.htm"><em>[Report]</em></a>
    </div>
</div>
</div>

Academic Service ✍️
--------
- *reviewer:IJCAI2026,ICMR2026,ICLR2027*

Awards 🏆
---------------
- *2026: Outstanding Graduate of Nankai University*
- *2025: BYD Scholarship – 10,000 CNY*
- *2024,2025: National Scholarship(1/127, 1/130, Top 0.8%) – 10,000 CNY*
- *2024: Second Prize, National Level, China Mathematical Contest in Modeling（Top 2%）*
- *2023: Gong-Neng Scholarship of Nankai University(5%) - 5000CNY*
- *2023,2024,2025: Outstanding Student of Nankai University*
