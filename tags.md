---
layout: default
nav: tags
title: 标签
description: 浏览博客中的全部标签。
permalink: /tags/index.html
tag_groups:
  - title: 研究方向与领域
    kicker: DOMAINS
    tags:
      - AI Accelerator
      - Computer Architecture
      - PIM/PNM
      - DNN
      - DRAM
      - 3D Memory
      - LLM
      - GPU
  - title: 硬件设计与平台
    kicker: HARDWARE & TOOLS
    tags:
      - FPGA
      - Chisel
      - Scala
      - Verilog
      - "8051"
      - Simulator
      - Xilinx
      - gem5
      - RISC-V
      - Alveo
      - Linux
  - title: 内容体裁与会议
    kicker: FORMAT & VENUES
    tags:
      - Study Notes
      - Book Notes
      - Paper Reading
      - ISCA
      - MICRO
---
{% assign sorted_tags = site.tags | sort %}
{% assign grouped_list = "" %}
{% for g in page.tag_groups %}
  {% for t in g.tags %}
    {% assign grouped_list = grouped_list | append: "||" | append: t | append: "||" %}
  {% endfor %}
{% endfor %}

<section class="archive-header">
  <div class="archive-header-row">
    <div class="archive-header-main">
      <p class="section-kicker">TAGS</p>
      <h1>标签</h1>
      <p class="archive-copy">按研究方向、硬件平台与内容体裁整理的核心标签，点击任意标签即可在当前页面即时筛选相关文章。</p>
    </div>
    <div class="archive-header-stats" aria-label="标签统计">
      <span><strong>{{ sorted_tags.size }}</strong> 个标签</span>
      <span><strong>{{ site.posts | size }}</strong> 篇文章</span>
    </div>
  </div>
</section>

<section class="tags-directory" aria-label="按维度分组的标签索引">
  {% for group in page.tag_groups %}
  <div class="tags-group-row">
    <div class="tags-group-heading">
      <span class="tags-group-kicker">{{ group.kicker }}</span>
      <h2>{{ group.title }}</h2>
    </div>
    <div class="tags-chip-cloud">
      {% for tname in group.tags %}
        {% assign tposts = site.tags[tname] %}
        {% if tposts and tposts.size > 0 %}
        {% assign tcount = tposts | size %}
        <button
          class="tag-chip-btn{% if tcount >= 8 %} is-major{% elsif tcount >= 4 %} is-medium{% endif %}"
          type="button"
          data-tag-filter="{{ tname | escape }}"
          aria-pressed="false"
        >
          <span class="tag-chip-name">#{{ tname }}</span>
          <span class="tag-chip-count">{{ tcount }}</span>
        </button>
        {% endif %}
      {% endfor %}
    </div>
  </div>
  {% endfor %}

  {% assign has_other = false %}
  {% for tag in sorted_tags %}
    {% assign check_key = "||" | append: tag[0] | append: "||" %}
    {% unless grouped_list contains check_key %}
      {% assign has_other = true %}
    {% endunless %}
  {% endfor %}

  {% if has_other %}
  <div class="tags-group-row">
    <div class="tags-group-heading">
      <span class="tags-group-kicker">OTHER</span>
      <h2>其他主题</h2>
    </div>
    <div class="tags-chip-cloud">
      {% for tag in sorted_tags %}
        {% assign tname = tag[0] %}
        {% assign check_key = "||" | append: tname | append: "||" %}
        {% unless grouped_list contains check_key %}
        {% assign tcount = tag[1] | size %}
        <button
          class="tag-chip-btn{% if tcount >= 8 %} is-major{% elsif tcount >= 4 %} is-medium{% endif %}"
          type="button"
          data-tag-filter="{{ tname | escape }}"
          aria-pressed="false"
        >
          <span class="tag-chip-name">#{{ tname }}</span>
          <span class="tag-chip-count">{{ tcount }}</span>
        </button>
        {% endunless %}
      {% endfor %}
    </div>
  </div>
  {% endif %}
</section>

<section id="tags-inline-results" class="tags-results-section" hidden aria-live="polite">
  <div class="tags-results-header">
    <div class="tags-results-title-wrap">
      <h2 id="tags-results-heading"></h2>
      <span id="tags-results-count" class="tags-results-count"></span>
    </div>
    <button id="tags-results-clear" class="tags-clear-btn" type="button">清除筛选</button>
  </div>
  <div id="tags-results-list" class="archive-list"></div>
</section>

<script>
  (() => {
    const buttons = Array.from(document.querySelectorAll('[data-tag-filter]'));
    const section = document.getElementById('tags-inline-results');
    const heading = document.getElementById('tags-results-heading');
    const countEl = document.getElementById('tags-results-count');
    const clearBtn = document.getElementById('tags-results-clear');
    const listEl = document.getElementById('tags-results-list');
    if (!buttons.length || !section || !heading || !countEl || !clearBtn || !listEl) return;

    let tagIndex = null;
    let loading = false;
    let activeTag = '';

    const escapeHtml = (str) => String(str || '')
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;');

    const syncButtons = (tagName) => {
      buttons.forEach((btn) => {
        const isActive = btn.dataset.tagFilter === tagName;
        btn.classList.toggle('is-active', isActive);
        btn.setAttribute('aria-pressed', isActive ? 'true' : 'false');
      });
    };

    const renderTagPosts = (tagName, shouldScroll = false) => {
      if (!tagName) {
        activeTag = '';
        syncButtons('');
        section.hidden = true;
        listEl.innerHTML = '';
        const url = new URL(window.location.href);
        url.searchParams.delete('tag');
        window.history.replaceState({}, '', url);
        return;
      }

      activeTag = tagName;
      syncButtons(tagName);
      section.hidden = false;
      heading.textContent = `#${tagName}`;

      const url = new URL(window.location.href);
      url.searchParams.set('tag', tagName);
      window.history.replaceState({}, '', url);

      if (!tagIndex) {
        countEl.textContent = '加载中…';
        listEl.innerHTML = '<p class="editorial-empty">正在加载文章列表…</p>';
        if (!loading) {
          loading = true;
          fetch('{{ "/tag-index.json" | relative_url }}')
            .then((res) => {
              if (!res.ok) throw new Error('Tag index failed');
              return res.json();
            })
            .then((data) => {
              tagIndex = Array.isArray(data) ? data : [];
              if (activeTag) renderTagPosts(activeTag, shouldScroll);
            })
            .catch(() => {
              countEl.textContent = '';
              listEl.innerHTML = '<p class="editorial-empty">标签索引加载失败，请刷新重试。</p>';
            })
            .finally(() => { loading = false; });
        }
        return;
      }

      const match = tagIndex.find((item) => item.name === tagName);
      if (!match || !Array.isArray(match.posts) || !match.posts.length) {
        countEl.textContent = '0 篇文章';
        listEl.innerHTML = '<p class="editorial-empty">该标签下暂无匹配文章。</p>';
        return;
      }

      countEl.textContent = `共 ${match.count} 篇文章`;
      listEl.innerHTML = match.posts.map((post) => {
        const cats = Array.isArray(post.categories) && post.categories.length
          ? `<span>${escapeHtml(post.categories.join(' / '))}</span>`
          : '';
        const readTime = post.read_time
          ? `<span class="home-meta-readtime">${escapeHtml(post.read_time)}</span>`
          : '';
        const tagsHtml = Array.isArray(post.tags)
          ? post.tags.slice(0, 4).map((t) => `<button type="button" class="inline-tag-btn${t === tagName ? ' is-current' : ''}" data-inline-tag="${escapeHtml(t)}">#${escapeHtml(t)}</button>`).join('')
          : '';
        const coverHtml = post.cover_image
          ? `<a class="home-feed-cover" href="${post.url}" tabindex="-1" aria-hidden="true"><img src="${post.cover_image}" alt="" loading="lazy" width="480" height="270"></a>`
          : '';

        return `
          <article class="home-feed-card archive-feed-card${post.cover_image ? '' : ' archive-feed-card-no-cover'}">
            <div class="home-feed-copy archive-feed-copy">
              <div class="feed-meta">
                <time>${escapeHtml(post.date)}</time>
                ${cats}
                ${readTime}
              </div>
              <h2><a href="${post.url}">${escapeHtml(post.title)}</a></h2>
              <p class="feed-excerpt">${escapeHtml(post.excerpt)}</p>
              <div class="home-feed-tags">
                ${tagsHtml}
                <a class="home-read-link" href="${post.url}">阅读全文 <span aria-hidden="true">→</span></a>
              </div>
            </div>
            ${coverHtml}
          </article>
        `;
      }).join('');

      if (shouldScroll) {
        section.scrollIntoView({ behavior: 'smooth', block: 'start' });
      }
    };

    buttons.forEach((btn) => {
      btn.addEventListener('click', () => {
        const chosen = btn.dataset.tagFilter || '';
        if (chosen === activeTag) {
          renderTagPosts('', false);
        } else {
          renderTagPosts(chosen, true);
        }
      });
    });

    listEl.addEventListener('click', (event) => {
      const inlineBtn = event.target.closest('[data-inline-tag]');
      if (!inlineBtn) return;
      renderTagPosts(inlineBtn.dataset.inlineTag || '', true);
    });

    clearBtn.addEventListener('click', () => renderTagPosts('', false));

    const initialTag = new URLSearchParams(window.location.search).get('tag');
    if (initialTag) {
      renderTagPosts(initialTag, false);
    }
  })();
</script>
