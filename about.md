---
layout: default
nav: about
title: 关于
description: 关于本站作者。
permalink: /about/index.html
---
{% assign categories_page = site.pages | where: "permalink", "/categories/index.html" | first %}
{% assign collection_count = categories_page.collections | size %}

<section class="archive-header">
  <div class="archive-header-row">
    <div class="archive-header-main">
      <p class="section-kicker">ABOUT</p>
      <h1>关于我</h1>
      <p class="archive-copy">个人背景、研究兴趣与当前关注方向。</p>
    </div>
  </div>
</section>

<div class="about-layout">
  <aside class="about-profile-card" aria-label="作者名片">
    <div class="about-avatar-wrap">
      <img class="about-avatar" src="{{ '/assets/images/site/site-logo.jpg' | relative_url }}" alt="Jsupermaster" width="72" height="72">
      <div class="about-name-block">
        <h2>贾宇童</h2>
        <p class="about-name-en">Jia Yutong · Jsupermaster</p>
      </div>
    </div>
    <p class="about-role">中国科学院计算技术研究所 · 博士在读</p>
    <div class="about-profile-stats" role="group" aria-label="站点概览">
      <div><strong>{{ site.posts | size }}</strong><span>文章</span></div>
      <div><strong>{{ collection_count }}</strong><span>合集</span></div>
      <div><strong>{{ site.tags | size }}</strong><span>标签</span></div>
    </div>
    <div class="about-profile-links">
      <a class="about-link-btn" href="https://github.com/Jsupermaster" target="_blank" rel="noopener noreferrer">
        <span>GitHub</span>
        <span aria-hidden="true">↗</span>
      </a>
      <a class="about-link-btn is-secondary" href="{{ '/blog/index.html' | relative_url }}">
        <span>浏览全部文章</span>
        <span aria-hidden="true">→</span>
      </a>
    </div>
  </aside>

  <div class="about-main">
    <section class="about-section" aria-labelledby="about-bio-heading">
      <div class="about-section-label">
        <span class="about-kicker">BIO</span>
        <h2 id="about-bio-heading">个人简介</h2>
      </div>
      <div class="about-section-body">
        <p>这是贾宇童的个人博客。本科毕业于吉林大学电子工程专业，目前在中国科学院计算技术研究所攻读博士。持续记录体系结构与芯片设计领域的论文阅读、硬件工程实践与学习笔记。</p>
        <p class="about-bio-en">Jia Yutong's personal blog. Graduated from JLU EE and currently a PhD student at ICT, CAS. Focusing on PIM/PNM Architecture, Computer Architecture, and AI Processor Architecture.</p>
      </div>
    </section>

    <section class="about-section" aria-labelledby="about-research-heading">
      <div class="about-section-label">
        <span class="about-kicker">RESEARCH</span>
        <h2 id="about-research-heading">研究兴趣</h2>
      </div>
      <div class="about-section-body">
        <div class="about-interest-list">
          <a class="about-interest-item" href="{{ '/tags/index.html?tag=PIM%2FPNM' | relative_url }}">
            <strong>PIM / PNM 存算一体架构</strong>
            <span>面向内存墙瓶颈的近内存与存内计算体系结构与论文研究</span>
            <span class="about-interest-arrow" aria-hidden="true">↗</span>
          </a>
          <a class="about-interest-item" href="{{ '/tags/index.html?tag=Computer%20Architecture' | relative_url }}">
            <strong>计算机体系结构</strong>
            <span>处理器微架构、内存系统层次与全系统仿真建模</span>
            <span class="about-interest-arrow" aria-hidden="true">↗</span>
          </a>
          <a class="about-interest-item" href="{{ '/tags/index.html?tag=AI%20Accelerator' | relative_url }}">
            <strong>AI 处理器与硬件加速</strong>
            <span>面向 DNN 与大语言模型推理的高效加速器架构及 FPGA 工程实践</span>
            <span class="about-interest-arrow" aria-hidden="true">↗</span>
          </a>
        </div>
      </div>
    </section>

    <section class="about-section" aria-labelledby="about-edu-heading">
      <div class="about-section-label">
        <span class="about-kicker">EDUCATION</span>
        <h2 id="about-edu-heading">教育背景</h2>
      </div>
      <div class="about-section-body">
        <ol class="about-timeline">
          <li>
            <span class="about-timeline-dot" aria-hidden="true"></span>
            <div class="about-timeline-content">
              <strong>中国科学院计算技术研究所（ICT, CAS）</strong>
              <span>博士在读 · 计算机体系结构 / AI 处理器与存算一体架构</span>
            </div>
          </li>
          <li>
            <span class="about-timeline-dot" aria-hidden="true"></span>
            <div class="about-timeline-content">
              <strong>吉林大学（JLU）</strong>
              <span>本科 · 电子工程（Electronic Engineering）</span>
            </div>
          </li>
        </ol>
      </div>
    </section>

    {% if categories_page and categories_page.collections.size > 0 %}
    <section class="about-section" aria-labelledby="about-series-heading">
      <div class="about-section-label">
        <span class="about-kicker">SERIES</span>
        <h2 id="about-series-heading">专题专栏</h2>
      </div>
      <div class="about-section-body">
        <div class="about-series-grid">
          {% for col in categories_page.collections limit: 4 %}
          {% assign col_posts = site.posts | where: "series", col.slug %}
          <a class="about-series-card" href="{{ '/categories/index.html' | relative_url }}">
            <strong>{{ col.title }}</strong>
            <span>{{ col_posts | size }} 篇文章</span>
          </a>
          {% endfor %}
        </div>
      </div>
    </section>
    {% endif %}
  </div>
</div>
