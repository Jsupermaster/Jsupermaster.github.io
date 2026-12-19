---
layout: default
nav: categories
title: 合集
description: 浏览围绕同一主题持续整理的系列内容。
permalink: /categories/index.html
collections:
  - title: PIM论文阅读
    slug: pim-paper-reading
    description: 聚合 PIM/PNM 方向的论文精读、综述整理与趋势观察。
    accent_class: collection-pim
  - title: FPGA 8051软核处理器设计实战
    slug: fpga-8051-softcore-design
    description: 记录 8051 软核处理器从基础理解到 Verilog 设计与验证的完整过程。
    accent_class: collection-fpga
  - title: Gem5全系统仿真运行实录
    slug: gem5-full-system-notes
    description: 覆盖简易 SoC 搭建、Linux 启动与系统级调试的 Gem5 实践记录。
    accent_class: collection-gem5
  - title: Alveo开发
    slug: alveo-development
    description: 记录 Alveo 平台认知、环境搭建、软件栈梳理与后续开发实践。
    accent_class: collection-fpga
  - title: 内存与系统
    slug: memory-and-systems
    description: 聚焦 DRAM、系统集成与内存层次相关的学习整理。
    accent_class: collection-memory
  - title: 敏捷硬件开发语言Chisel与数字系统设计
    slug: chisel-and-scala-study
    description: 从零开始学习Chisel所需的Scala编程基础，覆盖函数式编程、面向对象、集合、模式匹配、泛型与隐式转换等核心主题。
    accent_class: collection-fpga
  - title: Efficient Processing of DNN读书笔记
    slug: efficient-processing-of-dnn
    description: 记录 DNN 基础、典型模型与工作负载，以及高效处理硬件和软硬件协同设计的章节笔记。
    accent_class: collection-pim
---
<section class="archive-header">
  <div class="archive-header-row">
    <div class="archive-header-main">
      <p class="section-kicker">COLLECTIONS</p>
      <h1>合集</h1>
      <p class="archive-copy">把围绕同一条主线持续更新的文章组织在一起，方便按章节成体系地连续阅读。</p>
    </div>
    <div class="archive-header-stats" aria-label="合集统计">
      <span><strong>{{ page.collections | size }}</strong> 个专题系列</span>
    </div>
  </div>
</section>

<section class="collection-shelf" aria-label="专题书架">
  {% for collection in page.collections %}
  {% assign collection_posts_newest = site.posts | where: "series", collection.slug %}
  {% assign collection_posts = collection_posts_newest | reverse %}
  {% assign cover_post = collection_posts_newest.first %}
  {% assign latest_post = collection_posts_newest.first %}
  {% assign series_num = forloop.index %}
  <article class="collection-shelf-card {{ collection.accent_class }}">
    <button
      class="collection-shelf-trigger"
      type="button"
      aria-expanded="false"
      data-collection-title="{{ collection.title | escape }}"
      data-collection-description="{{ collection.description | escape }}"
      data-collection-index="{% if series_num < 10 %}0{{ series_num }}{% else %}{{ series_num }}{% endif %}"
      data-collection-count="{{ collection_posts | size }}"
      data-collection-accent="{{ collection.accent_class }}"
    >
      <div class="collection-shelf-cover">
        {% if cover_post and cover_post.cover_image %}
        <img src="{{ cover_post.cover_image | relative_url }}" alt="" loading="lazy" width="640" height="360">
        {% endif %}
        <div class="collection-shelf-badges">
          <span class="collection-series-num">SERIES {% if series_num < 10 %}0{{ series_num }}{% else %}{{ series_num }}{% endif %}</span>
          <span class="collection-series-count">{{ collection_posts | size }} 篇</span>
        </div>
      </div>

      <div class="collection-shelf-body">
        <div class="collection-shelf-meta">
          {% if latest_post %}<span>更新于 {{ latest_post.date | date: "%Y-%m-%d" }}</span>{% endif %}
        </div>
        <h2>{{ collection.title }}</h2>
        <p class="collection-shelf-desc">{{ collection.description }}</p>

        {% if collection_posts.size > 0 %}
        <ol class="collection-preview-list" aria-hidden="true">
          {% for post in collection_posts limit: 3 %}
          <li>
            <span class="collection-preview-idx">{% if forloop.index < 10 %}0{{ forloop.index }}{% else %}{{ forloop.index }}{% endif %}</span>
            <span class="collection-preview-title">{{ post.title }}</span>
          </li>
          {% endfor %}
        </ol>
        {% endif %}

        <div class="collection-shelf-footer">
          <span class="collection-open-cue">展开完整章节目录 <span aria-hidden="true">→</span></span>
        </div>
      </div>
    </button>

    <template>
      {% if collection_posts.size > 0 %}
        {% for post in collection_posts %}
        <a class="drawer-chapter-link" href="{{ post.url | relative_url }}">
          <span class="drawer-chapter-num">{% if forloop.index < 10 %}0{{ forloop.index }}{% else %}{{ forloop.index }}{% endif %}</span>
          <span class="drawer-chapter-main">
            <strong>{{ post.title }}</strong>
            <span class="drawer-chapter-meta">
              <time datetime="{{ post.date | date_to_xmlschema }}">{{ post.date | date: "%Y-%m-%d" }}</time>
              {% if post.read_time %}<span>· {{ post.read_time }}</span>{% endif %}
            </span>
          </span>
          <span class="drawer-chapter-arrow" aria-hidden="true">→</span>
        </a>
        {% endfor %}
      {% else %}
        <div class="collection-empty">这个合集暂时还没有匹配到文章。</div>
      {% endif %}
    </template>
  </article>
  {% endfor %}
</section>

<div id="collection-overlay" class="collection-drawer-overlay" hidden>
  <button class="collection-drawer-backdrop" type="button" aria-label="关闭合集目录"></button>
  <aside id="collection-panel" class="collection-drawer" role="dialog" aria-modal="true" aria-labelledby="collection-panel-title" aria-hidden="true">
    <div class="collection-drawer-inner">
      <header class="collection-drawer-header">
        <div class="collection-drawer-heading">
          <p id="collection-panel-kicker" class="collection-drawer-kicker">SERIES</p>
          <h2 id="collection-panel-title"></h2>
          <p id="collection-panel-description" class="collection-drawer-copy"></p>
        </div>
        <button id="collection-panel-close" class="collection-drawer-close" type="button" aria-label="关闭合集目录">
          <svg viewBox="0 0 20 20" fill="none" stroke="currentColor" stroke-width="1.8" stroke-linecap="round">
            <path d="M5.5 5.5l9 9M14.5 5.5l-9 9"></path>
          </svg>
        </button>
      </header>
      <div id="collection-panel-list" class="collection-drawer-list"></div>
    </div>
  </aside>
</div>

<script>
  (() => {
    const toggles = Array.from(document.querySelectorAll('.collection-shelf-trigger'));
    const overlay = document.getElementById('collection-overlay');
    const panel = document.getElementById('collection-panel');
    const kicker = document.getElementById('collection-panel-kicker');
    const title = document.getElementById('collection-panel-title');
    const description = document.getElementById('collection-panel-description');
    const list = document.getElementById('collection-panel-list');
    const closeButton = document.getElementById('collection-panel-close');
    const backdrop = document.querySelector('.collection-drawer-backdrop');
    if (!toggles.length || !overlay || !panel || !kicker || !title || !description || !list || !closeButton || !backdrop) return;

    let activeToggle = null;
    let closeTimer = null;

    const closePanel = (restoreFocus = false) => {
      overlay.classList.remove('is-open');
      panel.classList.remove('is-open');
      panel.setAttribute('aria-hidden', 'true');
      toggles.forEach((toggle) => toggle.setAttribute('aria-expanded', 'false'));
      document.body.classList.remove('collection-open');

      const prevToggle = activeToggle;
      activeToggle = null;

      closeTimer = window.setTimeout(() => {
        if (!overlay.classList.contains('is-open')) {
          overlay.hidden = true;
          list.innerHTML = '';
        }
        closeTimer = null;
      }, 280);

      if (restoreFocus && prevToggle) {
        try { prevToggle.focus({ preventScroll: true }); } catch { prevToggle.focus(); }
      }
    };

    const openPanel = (toggle) => {
      const template = toggle.parentElement.querySelector('template');
      if (!template) return;

      if (closeTimer) {
        window.clearTimeout(closeTimer);
        closeTimer = null;
      }

      activeToggle = toggle;
      toggles.forEach((item) => item.setAttribute('aria-expanded', item === toggle ? 'true' : 'false'));

      const idx = toggle.dataset.collectionIndex || '';
      const count = toggle.dataset.collectionCount || '0';
      kicker.textContent = `SERIES ${idx} · 共 ${count} 篇`;
      title.textContent = toggle.dataset.collectionTitle || '';
      description.textContent = toggle.dataset.collectionDescription || '';
      list.innerHTML = template.innerHTML;

      overlay.hidden = false;
      requestAnimationFrame(() => {
        document.body.classList.add('collection-open');
        overlay.classList.add('is-open');
        panel.classList.add('is-open');
        panel.setAttribute('aria-hidden', 'false');
        try { closeButton.focus({ preventScroll: true }); } catch { closeButton.focus(); }
      });
    };

    toggles.forEach((toggle) => {
      toggle.addEventListener('click', () => {
        if (activeToggle === toggle && overlay.classList.contains('is-open')) {
          closePanel(true);
          return;
        }
        openPanel(toggle);
      });
    });

    closeButton.addEventListener('click', () => closePanel(true));
    backdrop.addEventListener('click', () => closePanel(false));

    document.addEventListener('keydown', (event) => {
      if (event.key === 'Escape' && overlay.classList.contains('is-open')) {
        closePanel(true);
      }
    });
  })();
</script>
