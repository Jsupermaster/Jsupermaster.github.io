---
layout: default
nav: tags
title: 标签结果
description: 按标签浏览文章。
permalink: /tags/result.html
---
<section class="archive-header">
  <div class="archive-header-row">
    <div class="archive-header-main">
      <p class="section-kicker">TAGS</p>
      <h1 id="tag-result-title">标签结果</h1>
      <p id="tag-result-copy" class="archive-copy">正在加载所选标签的文章...</p>
    </div>
    <div class="archive-header-stats">
      <span id="tag-result-count">准备中…</span>
      <a class="archive-header-back" href="{{ '/tags/index.html' | relative_url }}">← 返回全部标签</a>
    </div>
  </div>
</section>

<div id="tag-result-state"></div>
<div id="tag-result-list" class="archive-list"></div>

<script>
  (() => {
    const title = document.getElementById('tag-result-title');
    const copy = document.getElementById('tag-result-copy');
    const count = document.getElementById('tag-result-count');
    const state = document.getElementById('tag-result-state');
    const list = document.getElementById('tag-result-list');
    if (!title || !copy || !count || !state || !list) return;

    const params = new URLSearchParams(window.location.search);
    const selectedTag = params.get('tag');

    const escapeHtml = (str) => String(str || '')
      .replace(/&/g, '&amp;')
      .replace(/</g, '&lt;')
      .replace(/>/g, '&gt;')
      .replace(/"/g, '&quot;');

    const tagHref = (tag) => `{{ '/tags/index.html' | relative_url }}?tag=${encodeURIComponent(tag)}`;

    const renderEmpty = (message, summary) => {
      title.textContent = '标签结果';
      copy.textContent = summary;
      count.textContent = '0 篇文章';
      state.innerHTML = `<p class="editorial-empty">${escapeHtml(message)}</p>`;
      list.innerHTML = '';
    };

    const renderPosts = (tagInfo) => {
      document.title = `#${tagInfo.name} | {{ site.title }}`;
      title.textContent = `#${tagInfo.name}`;
      copy.textContent = `当前展示标签 #${tagInfo.name} 下的全部关联文章。`;
      count.innerHTML = `<strong>${tagInfo.count}</strong> 篇文章`;
      state.innerHTML = '';

      list.innerHTML = tagInfo.posts.map((post) => {
        const categories = Array.isArray(post.categories) && post.categories.length
          ? `<span>${escapeHtml(post.categories.join(' / '))}</span>`
          : '';
        const readTime = post.read_time
          ? `<span class="home-meta-readtime">${escapeHtml(post.read_time)}</span>`
          : '';
        const cover = post.cover_image
          ? `<a class="home-feed-cover" href="${post.url}" tabindex="-1" aria-hidden="true"><img src="${post.cover_image}" alt="" loading="lazy" width="480" height="270"></a>`
          : '';
        const tags = Array.isArray(post.tags)
          ? post.tags.slice(0, 4).map((tag) => `<a class="inline-tag-link" href="${tagHref(tag)}">#${escapeHtml(tag)}</a>`).join('')
          : '';

        return `
          <article class="home-feed-card archive-feed-card${post.cover_image ? '' : ' archive-feed-card-no-cover'}">
            <div class="home-feed-copy archive-feed-copy">
              <div class="feed-meta">
                <time>${escapeHtml(post.date)}</time>
                ${categories}
                ${readTime}
              </div>
              <h2><a href="${post.url}">${escapeHtml(post.title)}</a></h2>
              <p class="feed-excerpt">${escapeHtml(post.excerpt)}</p>
              <div class="home-feed-tags">
                ${tags}
                <a class="home-read-link" href="${post.url}">阅读全文 <span aria-hidden="true">→</span></a>
              </div>
            </div>
            ${cover}
          </article>
        `;
      }).join('');
    };

    if (!selectedTag) {
      renderEmpty('请选择一个标签后再查看文章列表。', '打开标签页并选择一个标签查看相关文章。');
      return;
    }

    fetch('{{ "/tag-index.json" | relative_url }}')
      .then((res) => res.json())
      .then((data) => {
        const match = data.find((item) => item.name === selectedTag);
        if (!match) {
          renderEmpty(`没有找到标签“${selectedTag}”对应的文章。`, `当前文章集中不存在标签“${selectedTag}”。`);
          return;
        }
        renderPosts(match);
      })
      .catch(() => {
        renderEmpty('标签数据加载失败，请稍后刷新重试。', '当前无法加载标签索引。');
      });
  })();
</script>
