---
permalink: /
title: ""
excerpt: ""
author_profile: true
redirect_from: 
  - /about/
  - /about.html
---

{% assign name = site.data.xmh %}
{% assign contact = name.contact %}

{% if site.google_scholar_stats_use_cdn %}
{% assign gsDataBaseUrl = "https://cdn.jsdelivr.net/gh/" | append: site.repository | append: "@" %}
{% else %}
{% assign gsDataBaseUrl = "https://raw.githubusercontent.com/" | append: site.repository | append: "/" %}
{% endif %}
{% assign url = gsDataBaseUrl | append: "google-scholar-stats/gs_data_shieldsio.json" %}

<span class='anchor' id='about-me'></span>

 I am Minhui Xie, currently an Assistant Professor and Ph.D. Supervisor (助理教授/特聘研究员/博士生导师) in the [School of Computer Science](https://cs.nju.edu.cn/) at [Nanjing University](https://www.nju.edu.cn/) <a href="https://www.nju.edu.cn/"><img class="svg" src="/images/nju.svg.png" width="20pt"></a>, working with Prof. [Chen Tian](https://cs.nju.edu.cn/tianchen/) and [Guihai Chen](https://cs.nju.edu.cn/gchen/). Before that, I was a Lecturer in the Department of Computer Science and Technology at [Renmin University of China](https://en.ruc.edu.cn/) <a href="https://www.ruc.edu.cn/"><img class="svg" src="/images/ruc.svg" width="22pt"></a>, tightly working with Prof. [Yunpeng Chai](http://info.ruc.edu.cn/jsky/szdw/ajxjgcx/jsjkxyjsx1/js2/06f9baa19a6b43a9897c773886be5702.htm) and [Jing Wang](http://info.ruc.edu.cn/jsky/szdw/ajxjgcx/jsjkxyjsx1/js2/cdfcfa3437e84ebb857f865974cb31ca.htm). I obtained my Ph.D. degree in the Department of Computer Science and Technology, Tsinghua University, supervised by Prof. [Youyou Lu](http://storage.cs.tsinghua.edu.cn/~lu) and [Jiwu Shu](http://storage.cs.tsinghua.edu.cn/~jiwu-shu/) in the [Storage Group](http://storage.cs.tsinghua.edu.cn/).
 
<span style="color: #A90000;">
 My research focus includes:
</span>
- <span style="color: #A90000; font-weight: bold;">Systems Designed for At-Scale Machine Learning (AI Infra) </span>
- <span style="color: #A90000;"> Machine Learning Aided Storage System Design (AI4Storage) </span>
 
I am so excited about the interact field between ML and System.

 <!-- <a href='https://scholar.google.com/citations?user=90KLMlMAAAAJ&hl=en'><img src="https://img.shields.io/endpoint?url={{ url | url_encode }}&logo=Google%20Scholar&labelColor=f6f6f6&color=9cf&style=flat&label=引用"></a> -->


<div class="home-news">
  <h2 class="home-news__title">🗞️ News</h2>
  <ul class="home-news__list">
        <li class="no-p-margin">
            December 10, 2026, Our papers GCORO (the missing coroutine abstraction for efficient GPU-initiated I/O) and GArena (constructing best-performing graph ANNS index) have been accepted to FAST'27.
        </li>
        <li class="no-p-margin">
            October 2026, Our paper Colossus (an in-memory storage system tailored for lifelong user behavior sequences) has been accepted to VLDB'27.
        </li>
        <li class="no-p-margin">
            September 2026, Our paper Quiver (taming throughput-latency tradeoff in GPU-SSD ANNS) has been accepted to ATC'26.
        </li> 
        <li class="no-p-margin">
            July 2026, Our paper Efficient GPU Multitasking with Morphable Kernels has been accepted to SOSP'26.
        </li> 
        <li class="no-p-margin">
            January 2026, Congrats to Yaxin&Enrui&Wenbo, on winning the second prize nationwide in the College Students' Computer System Capability Competition (PolarDB Database Track).
        </li> 
        <li class="no-p-margin">
            September 2025, Our paper PIMANN was elected as best storage related papers of ATC 2025 and invited to the fast-tracked publication of ACM TOS.
        </li> 
        <li class="no-p-margin">
            August 2025, Our paper GuestANN (approximate nearest neighbor search on GPU-direct SSD) has been accepted to SIGMOD'26.
        </li> 
        <li class="no-p-margin">
            April, 2025, Our paper PIMANN (approximate nearest neighbor search on PIM) has been accepted to USENIX ATC'25.
        </li> 
        <li class="no-p-margin">
            April, 2025, Our paper GPreempt (scheduling colocated BE/RT jobs on GPUs) has been accepted to USENIX ATC'25.
        </li> 
        <li class="no-p-margin">
            April, 2025, Our paper (understanding the robustness of learned indexes) has been accepted to SIGMOD'26.
        </li> 
        <li class="no-p-margin">
            Oct, 2024, Our paper Frugal (embedding model training on commodity GPUs) has been accepted to ASPLOS'25.
        </li> 
    </ul>
</div>


# 🎓欢迎有意攻读硕士/博士的同学和我联系，课题组经费充足、氛围轻松
本实验室常年招收博士/硕士/本科实习生（尤其是有出国意向的本科生），欢迎邮件联系，由于联系的人较多，联系之前麻烦请一定先阅读<a href="/recruit/" class="home-recruit__link">招生说明</a>。

为什么推荐研究系统方向？
- 有价值：成果可落地于大规模集群，毕业年薪遥遥领先（周围系统方向博士均入选顶薪人才计划）。
- 可解释：没有薛定谔的性能，只有确定的、可复现的实验结果；可以通过实验明确知道哪一步耗时多/哪一步是瓶颈，不用调参“求神拜佛”；measure then build！
- 有挑战：系统研究是计算机科学的“深水区”，没有经过训练的人搞不了。
- “铁”饭碗：应用层（LLM、Agent、向量）和硬件层（GPU新特性、奇怪的新硬件）双向驱动系统软件的创新，永远有事情做。

<div class="home-recruit-plan">
  <ul class="home-recruit-plan__list">
    <li><span class="home-recruit-accent">2027年入学的名额：普博1-2名（没招满，速来）</span>；<s>招收2027年入学的保研/考研学生：学术硕士4名(已招满)，直博1-2名（已招满）</s></li>
    <li><span class="home-recruit-accent">同时欢迎2028年入学的保研/考研学生联系，欢迎大二-大四本科生加入课题组开展科研工作。</span></li>
    <li><s>也在南京大学招收2026年已入学硕士若干(已招满)；</s></li>
  </ul>
</div>

<p class="recruit-note">课题组经费充足、氛围轻松，欢迎联系组内同学（学生列表），了解研究方向与组内科研生活。</p>

<div class="lab-photos" id="lab-photos" tabindex="0" aria-roledescription="carousel" aria-label="课题组照片轮播">
  <div class="lab-photos__frame">
    <div class="lab-photos__slides">
      <div class="lab-photos__slide is-active">
        <img class="lab-photos__bg" alt="" aria-hidden="true" src="/out/24-VLDB.jpg">
        <img class="lab-photos__img" alt="课题组照片 1" src="/out/24-VLDB.jpg">
      </div>
    </div>
    <span class="lab-photos__counter" aria-live="off">1 / 11</span>
    <button type="button" class="lab-photos__btn lab-photos__btn--prev" aria-label="上一张">‹</button>
    <button type="button" class="lab-photos__btn lab-photos__btn--next" aria-label="下一张">›</button>
  </div>
  <div class="lab-photos__dots" role="tablist" aria-label="选择照片"></div>
</div>

<span class='anchor' id='-xl'></span>



# 🎓 Work & Education Experience
- [*2026.08 - now*]     Assistant Professor, Ph.D. Supervisor, <a href="https://www.nju.edu.cn/"><img class="svg" src="/images/nju.svg.png" width="20pt"></a> School of Computer Science, Nanjing University, Nanjing, China
- [*2024.09 - 2026.07*]  Lecturer, <a href="https://www.ruc.edu.cn/"><img class="svg" src="/images/ruc.svg" width="24pt"></a> Department of Computer Science, Renmin University of China, Beijing, China
- [*2019.09 - 2024.06*]  Ph.D., <a href="https://www.tsinghua.edu.cn/"><img class="svg" src="/images/thu.svg" width="24pt"></a> Department of Computer Science, Tsinghua University, Beijing, China
- [*2015.09 - 2019.06*]  B.S., <a href="https://www.nju.edu.cn/"><img class="svg" src="/images/nju.svg.png" width="20pt"></a> 
Department of Computer Science, Nanjing University, Jiangsu, China
 
<span class='anchor' id='-pub'></span>

# 📝 Publication



{% assign pubs = site.data.pub %}
{% assign print = 0 %}
<ul style="overflow: hidden">
  {% for pub in pubs %}
    {% for author in pub.authors %}
      {% if author.author == contact.name or author.author == contact.name-cn %}
        {% assign print = 1 %}
      {% endif %}
    {% endfor %}
    {% if print == 1 %}
    <li>{{ pub.title }}. <br />
    <div> {{ cnt }}
    {% for author in pub.authors %}
      {% if author.author == contact.name or author.author == contact.name-cn %}
        <font color="#000000">{{ author.author }},</font> 
      {% else %}
        <font color="#888888">{{ author.author }},</font> 
      {% endif %}
    {% endfor %} <br />
    </div>
    {{ pub.pubname }} 
      {% if pub.pubnamebrief %}
        <strong>({{ pub.pubnamebrief }})</strong>
      {% endif %}
      {% if pub.ccf%}
        <font color="#A90000">({{ pub.ccf }})</font>
      {% endif %},{{ pub.year }}
      {% if pub.note%}
        <br />
        <font color="#A90000">{{ pub.note }}</font>
      {% endif %}
    <br />
    
  <a class="github-button" href="{{ pub.link }}" data-color-scheme="light" data-icon="octicon-repo-template" aria-label="Use this template ntkme/github-buttons on GitHub">Paper</a>

    {% if pub.slide %}
  <a class="github-button" href="{{ pub.slide }}" data-color-scheme="light"  data-icon="octicon-package" aria-label="Install this package ntkme/github-buttons on GitHub">Slides</a>
    {% endif %} 
    
    {% if pub.code %}
<a class="github-button" href="{{ pub.code }}" data-show-count="true" aria-label="Star ntkme/github-buttons on GitHub">Star</a>
    {% endif %} 


    </li>
    {% endif %}
    {% assign print = 0 %}
  {% endfor %}
</ul>

***

---

<span class='anchor' id='-services'></span>

# 👨🏾‍💻 Services
- ATC, 2027, PC
- EuroSys, 2026, PC
- EuroSys, 2024,2023,2022, AEC, Reviewer
- FAST, 2024, AEC, Reviewer
- SOSP, 2023, AEC, Reviewer
- OSDI, 2023, 2022, AEC, Reviewer
- USENIX ATC, 2023, 2022, AEC, Reviewer
- SIGCOMM, 2022, AEC, Reviewer
- IEEE Transactions on Parallel and Distributed Systems (TPDS), 2022, Reviewer
- 中国系统学术协会（ChinaSys）长期志愿者
- IEEE Transactions on Computers (TC), 2025, Reviewer 
- ACM Transactions on Architecture and Code Optimization (TACO), 2025, Reviewer
- IEEE Transactions on Computer (TC), 2024, Reviewer

***

<span class='anchor' id='-teaching'></span>

# 👨🏼‍🏫 Teaching

* ICS-2, *Renmin University*, Spring 2026
* ICS-1, *Renmin University*, Fall 2025
* Academic research methodology, *Renmin University*, Spring 2025
* Main Computer Literature Course (Computer System Orientation), *Renmin University*, Spring 2025
* TA, Computer Organization and Architecture, *Tsinghua University*, Spring 2023
* TA, Computer Organization and Architecture, *Tsinghua University*, Spring 2022
* TA, Computer Organization and Architecture, *Tsinghua University*, Spring 2021
* TA, Computer Organization and Architecture, *Tsinghua University*, Spring 2020
* TA, Introduction to Computer System, *Nanjing University*, Fall 2017

# 🎖 Honors and Awards
* Ranked 2nd nationwide in the College Students' Computer System Capability Competition (PolarDB Database Track), Advisor, 2026
  全国大学生计算机系统能力大赛数据库赛道（暨 PolarDB 数据库创新设计赛）全国第二名（指导老师），2026年
* ACM China Doctoral Dissertation Award, 2 PhDs nationwide were selected, 2025  
  ACM中国优秀博士论文奖（计算机全学科仅2人），2025年
* ACM SIGOPS China (ChinaSys) Doctoral Dissertation Award, 3 system PhDs nationwide were selected, ranked #1, 2025  
  ACM SIGOPS China 优博论文奖（系统方向仅3人），2025年
* CCF Outstanding Doctoral Nominee in Computer Architecture, 2025  
  CCF体系结构专委优博提名，2025年
* Beijing Youth Talent Support Program, 2025  
  “高创计划”北京市科协青年人才托举计划，北京市科协，2025年
* Microsoft StarTrack Scholar, Microsoft, 2025  
  微软铸星学者计划，微软公司，2025年
* Yulan Scholar, Renmin University of China, 2025  
  玉兰青年学者，中国人民大学，2025年
* Wu Yuzhang Talent, Renmin University of China, 2024  
  吴玉章青年英才，中国人民大学，2024年
* Outstanding Graduate, Department of Computer Science, Tsinghua University, 2024  
  优秀毕业生，清华大学计算机系，2024年
* Huawei Top Minds (Offer), 2023  
  华为公司天才少年（offer），2023年
* Huawei PhD Scholarship, Tsinghua University (Sponsored by Huawei), 2023  
  华为博士奖学金，清华大学 (华为公司资助)，2023年
* Alibaba Cloud-CCF Storage Excellent Paper Award, 2023  
  阿里云-CCF存储专委优秀论文奖，2023年
* Longfor Scholarship, Tsinghua University (Sponsored by Longfor Group), 2023  
  龙湖奖学金，清华大学 (龙湖集团资助)，2023年
* Longfor Scholarship, Tsinghua University (Sponsored by Longfor Group), 2022  
  龙湖奖学金，清华大学 (龙湖集团资助)，2022年
* Ganzhou Talent Scholarship, Tsinghua University (Sponsored by Ganzhou Municipal Government), 2022  
  赣州英才奖学金，清华大学（赣州市政府资助），2022年
* Comprehensive First-Class Scholarship, Tsinghua University, 2021  
  综合一等奖学金，清华大学，2021年
* Outstanding Graduate, Nanjing University, 2019  
  优秀毕业生，南京大学，2019年
* National Scholarship, Nanjing University, 2017  
  国家奖学金，南京大学，2017年

# 🎖 指导学生获奖
- 全国大学生计算机系统能力大赛数据库赛道（暨 PolarDB 数据库创新设计赛）全国第二名（指导老师），2026年
- <span style="color: #A90000;">截止目前，指导的所有本科毕设均获优秀毕设</span>
  - 中国人民大学优秀本科生毕业论文（彭文博），2026年
  - 山东大学本科生优秀毕设（单红旗），2026年
  - 中国人民大学优秀本科生毕业论文（尹佳），2025年


<style>
  /* Homepage News box */
  .home-news {
    height: 210px;
    background-color: #fffbe6;
    border: 1px solid #efe3bf;
    border-left: 4px solid #A90000;
    border-radius: 10px;
    overflow: auto;
    padding: 10px 16px;
    margin: 0.8em 0 1em;
  }
  .home-news__title {
    margin: 0 0 6px !important;
    font-size: 1.15em;
    color: #2f2a24;
  }
  .home-news__list {
    margin: 0;
    padding-left: 1.25em;
  }
  .home-news__list li {
    margin: 0.25em 0;
    line-height: 1.5;
  }

  /* Homepage Recruitment section */
  .home-recruit__link {
    color: #A90000 !important;
    font-weight: 600;
  }
  .home-recruit-plan {
    background: #fffbe6;
    border: 1px solid #efe3bf;
    border-left: 4px solid #A90000;
    border-radius: 8px;
    padding: 8px 14px;
    margin: 0.55em 0 0.5em;
    line-height: 1.5;
  }
  .home-recruit-plan__list {
    margin: 0;
    padding-left: 1.25em;
  }
  .home-recruit-plan__list li {
    margin: 0.18em 0;
  }
  .home-recruit-accent {
    color: #A90000;
    font-weight: 600;
  }
  .recruit-note {
    color: #5c636a;
    margin: 0.35em 0 0.55em !important;
    line-height: 1.5;
  }

  /* Lab photo carousel */
  .lab-photos {
    width: 100%;
    margin: 0.45em 0 1em;
    outline: none;
  }
  .lab-photos__frame {
    position: relative;
    width: 100%;
    height: 360px;
    background: #f5f1e8;
    border: 1px solid #e4dccd;
    border-radius: 10px;
    overflow: hidden;
    box-shadow: 0 6px 20px rgba(34, 28, 20, 0.08);
  }
  .lab-photos__slides {
    position: relative;
    width: 100%;
    height: 100%;
  }
  .lab-photos__slide {
    position: absolute;
    inset: 0;
    opacity: 0;
    pointer-events: none;
    transition: opacity 0.25s ease;
  }
  .lab-photos__slide.is-active {
    opacity: 1;
    pointer-events: auto;
    z-index: 1;
  }
  .lab-photos__bg {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    max-width: none;
    object-fit: cover;
    filter: blur(22px) saturate(1.05);
    transform: scale(1.12);
    opacity: 0.3;
  }
  .lab-photos__img {
    position: relative;
    z-index: 1;
    display: block;
    width: 100%;
    height: 100%;
    max-width: none;
    object-fit: contain;
  }
  .lab-photos__counter {
    position: absolute;
    top: 10px;
    right: 10px;
    z-index: 3;
    padding: 3px 10px;
    border-radius: 999px;
    background: rgba(24, 22, 20, 0.56);
    color: #fff;
    font-size: 12px;
    letter-spacing: 0.04em;
    backdrop-filter: blur(4px);
  }
  .lab-photos__btn {
    position: absolute;
    top: 50%;
    transform: translateY(-50%);
    z-index: 3;
    width: 36px;
    height: 36px;
    padding: 0;
    border: 1px solid rgba(255, 255, 255, 0.7);
    border-radius: 50%;
    background: rgba(255, 255, 255, 0.9);
    color: #A90000;
    font-size: 22px;
    line-height: 32px;
    text-align: center;
    cursor: pointer;
    box-shadow: 0 2px 10px rgba(0, 0, 0, 0.14);
    transition: background 0.18s ease, color 0.18s ease, transform 0.18s ease;
  }
  .lab-photos__btn:hover {
    background: #A90000;
    color: #fff;
    border-color: #A90000;
    transform: translateY(-50%) scale(1.06);
  }
  .lab-photos__btn--prev { left: 12px; }
  .lab-photos__btn--next { right: 12px; }
  .lab-photos__dots {
    display: flex;
    justify-content: center;
    align-items: center;
    flex-wrap: wrap;
    gap: 7px;
    margin-top: 8px;
  }
  .lab-photos__dot {
    width: 8px;
    height: 8px;
    padding: 0;
    border: 0;
    border-radius: 999px;
    background: #d5cec0;
    cursor: pointer;
    transition: width 0.2s ease, background 0.2s ease;
  }
  .lab-photos__dot:hover {
    background: #b99999;
  }
  .lab-photos__dot.is-active {
    width: 22px;
    background: #A90000;
  }

  @media (max-width: 900px) {
    .lab-photos__frame {
      height: 310px;
    }
  }
  @media (max-width: 680px) {
    .lab-photos__frame {
      height: 240px;
    }
    .lab-photos__btn {
      width: 32px;
      height: 32px;
      font-size: 20px;
      line-height: 28px;
    }
  }
</style>

<script>
(function () {
  var root = document.getElementById("lab-photos");
  if (!root) return;
  var photos = [
    "/out/24-VLDB.jpg",
    "/out/24-%E5%AD%98%E5%82%A8%E5%A4%A7%E4%BC%9A.jpg",
    "/out/25.jpg",
    "/out/bd4df285ee0fe56447cc8baf88ad069e.jpg",
    "/out/25-hefei.jpg",
    "/out/26-ATC-1.jpg",
    "/out/26-ATC-2.jpg",
    "/out/26-ATC-3.jpg",
    "/out/26-ATC-4.jpg",
    "/out/26-ATC-5.jpg",
    "/out/26-ATC-6.jpg",
    "/out/dee1e606e0c6a61346fec1c35f32240a.jpg"
  ];
  var slidesWrap = root.querySelector(".lab-photos__slides");
  var dots = root.querySelector(".lab-photos__dots");
  var counter = root.querySelector(".lab-photos__counter");
  var index = 0;
  var timer = null;
  var slides = [slidesWrap.querySelector(".lab-photos__slide")];

  for (var i = 1; i < photos.length; i++) {
    var slide = document.createElement("div");
    slide.className = "lab-photos__slide";

    var bg = document.createElement("img");
    bg.className = "lab-photos__bg";
    bg.alt = "";
    bg.setAttribute("aria-hidden", "true");
    bg.decoding = "async";
    bg.src = photos[i];

    var fg = document.createElement("img");
    fg.className = "lab-photos__img";
    fg.alt = "课题组照片 " + (i + 1);
    fg.decoding = "async";
    fg.src = photos[i];

    slide.appendChild(bg);
    slide.appendChild(fg);
    slidesWrap.appendChild(slide);
    slides.push(slide);
  }

  function show(next) {
    index = (next + photos.length) % photos.length;
    for (var s = 0; s < slides.length; s++) {
      slides[s].classList.toggle("is-active", s === index);
    }
    if (counter) {
      counter.textContent = (index + 1) + " / " + photos.length;
    }
    var buttons = dots.querySelectorAll(".lab-photos__dot");
    for (var j = 0; j < buttons.length; j++) {
      buttons[j].classList.toggle("is-active", j === index);
      buttons[j].setAttribute("aria-selected", j === index ? "true" : "false");
    }
  }

  function play() {
    if (window.matchMedia("(prefers-reduced-motion: reduce)").matches) return;
    stop();
    timer = window.setInterval(function () { show(index + 1); }, 1000);
  }

  function stop() {
    if (timer) window.clearInterval(timer);
    timer = null;
  }

  photos.forEach(function (_, idx) {
    var dot = document.createElement("button");
    dot.type = "button";
    dot.className = "lab-photos__dot" + (idx === 0 ? " is-active" : "");
    dot.setAttribute("role", "tab");
    dot.setAttribute("aria-selected", idx === 0 ? "true" : "false");
    dot.setAttribute("aria-label", "第 " + (idx + 1) + " 张");
    dot.addEventListener("click", function () { show(idx); play(); });
    dots.appendChild(dot);
  });

  root.querySelector(".lab-photos__btn--prev").addEventListener("click", function () { show(index - 1); play(); });
  root.querySelector(".lab-photos__btn--next").addEventListener("click", function () { show(index + 1); play(); });
  root.addEventListener("mouseenter", stop);
  root.addEventListener("mouseleave", play);
  root.addEventListener("keydown", function (e) {
    if (e.key === "ArrowLeft") { show(index - 1); play(); }
    else if (e.key === "ArrowRight") { show(index + 1); play(); }
  });
  document.addEventListener("visibilitychange", function () {
    if (document.hidden) stop();
    else play();
  });

  show(0);
  play();
})();
</script>

<script src="{{ site.url }}{{ site.baseurl }}/assets/js/button.js"></script>

<script type='text/javascript' id='clustrmaps' src='//cdn.clustrmaps.com/map_v2.js?cl=ffffff&w=150&t=n&d=kaqXhvnq5lJ6cAwuJXSnBwT8UHeefoKezrOX14H4Z5U'></script>
