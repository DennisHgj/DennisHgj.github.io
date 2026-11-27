---
layout: about
title: about
permalink: /
subtitle: Ph.D. Candidate in Artificial Intelligence at <a href='https://www.hkust-gz.edu.cn/'>HKUST(GZ)</a>

profile:
  align: right
  image: prof_pic.jpg
  image_circular: true # crops the image to make it circular
  more_info: >
    <p>Guangzhou, China</p>
    <p><a href="mailto:ghuang565@connect.hkust-gz.edu.cn">ghuang565@connect.hkust-gz.edu.cn</a></p>

selected_papers: true # includes a list of papers marked as "selected={true}"
social: true # includes social icons at the bottom of the page

announcements:
  enabled: true # includes a list of news items
  scrollable: true # adds a vertical scroll bar if there are more than 3 news items
  limit: 5 # leave blank to include all the news in the `_news` folder

latest_posts:
  enabled: false
  scrollable: true # adds a vertical scroll bar if there are more than 3 new posts items
  limit: 3 # leave blank to include all the blog posts
---

<div class="opportunity-banner" role="note" aria-label="Employment availability">
  <i class="fa-solid fa-briefcase" aria-hidden="true"></i>
  <div>
    <strong>Open to full-time opportunities</strong>
    <span>Multimodal foundation models and applied research · Expected graduation: July 2027</span>
  </div>
</div>

I am a Ph.D. candidate in Artificial Intelligence at **The Hong Kong University of Science and Technology (Guangzhou)**, advised by **Prof. Li Liu** and **Prof. Danny H. K. Tsang**. I study how multimodal foundation models can integrate new input modalities while preserving their existing language capabilities, and how to measure when combining modalities actually improves performance.

My recent work spans physically grounded evaluation of audio-video generation, uncertainty estimation for large language models, and data-efficient multimodal learning. I also develop methods that combine complementary visual signals and language models for accessible communication.

Before my doctoral study, I worked on industrial computer vision, large-scale multimodal dataset construction, UAV tracking, and learning-assisted optimization. I received an M.A.I. from the Australian National University and a B.Eng. in Software Engineering from the University of Electronic Science and Technology of China.

**Research interests:** multimodal foundation models · capability retention and cross-modal fusion · physically grounded generation evaluation · LLM reliability · temporal multimodal understanding

I welcome conversations about research collaboration and multimodal AI opportunities.

{% assign scholar_stats = site.data.citations.metadata %}
<div class="homepage-stats" aria-label="Website and research metrics">
  <span class="homepage-stat-item">
    <i class="fa-regular fa-eye" aria-hidden="true"></i>
    <img
      class="homepage-stat-badge"
      src="https://visitor-badge.laobi.icu/badge?page_id=DennisHgj.DennisHgj.github.io.home&amp;left_text=Views&amp;left_color=%236c757d&amp;right_color=%23868e96&amp;format=true&amp;height=18"
      alt="Current homepage visit count"
      height="18"
    >
  </span>
  <a
    class="homepage-stat-item"
    href="https://scholar.google.com/citations?user=cH80kpEAAAAJ&amp;hl=en"
    target="_blank"
    rel="noopener noreferrer"
    aria-label="View Guanjie Huang's Google Scholar profile"
  >
    <i class="ai ai-google-scholar" aria-hidden="true"></i>
    <span>Google Scholar citations: <strong>{{ scholar_stats.total_citations | default: "—" }}</strong></span>
  </a>
</div>
