---
layout: default
title: "Members"
lang: en
permalink: /members/
header_style: white
description: "Meet the members of Tang Zhantong's lab family - researchers, engineers, and mascots."
---

<style>
/* === Members 页面专用样式 === */
.intro-text {
    text-align: center;
    margin-bottom: 50px;
    color: #666;
    font-style: italic;
    font-size: 16px;
    max-width: 800px;
    margin: 0 auto 50px auto;
}

.member-card { text-align: center; width: 240px; }

/* 图片容器：相对定位，用于承载 overlay */
.member-img-wrapper {
    position: relative;
    width: 200px;
    height: 260px;
    margin: 0 auto;
    border-radius: 0;
    overflow: hidden;
    box-shadow: 0 4px 10px rgba(0,0,0,0.1);
    cursor: pointer;
}

.member-img {
    width: 100%;
    height: 100%;
    object-fit: cover;
    display: block;
    transition: transform 0.5s ease;
}

.member-img-wrapper:hover .member-img {
    transform: scale(1.05);
}

/* 悬浮覆盖层 */
.member-overlay {
    position: absolute;
    top: 0;
    left: 0;
    width: 100%;
    height: 100%;
    background: rgba(41, 128, 185, 0.85);
    opacity: 0;
    transition: opacity 0.5s ease;
    display: flex;
    flex-direction: column;
    justify-content: center;
    align-items: center;
    padding: 16px;
    box-sizing: border-box;
    overflow: auto;
}

.member-img-wrapper:hover .member-overlay {
    opacity: 1;
}

.member-overlay .overlay-info {
    color: #fff;
    font-size: 13px;
    line-height: 1.8;
    text-align: left;
}

.member-overlay .overlay-info strong {
    color: rgba(255,255,255,0.9);
}

.member-name {
    margin-top: 16px;
    margin-bottom: 8px;
    font-size: 1.4rem;
    color: #333;
}

.social-links {
    margin-top: 12px;
    display: flex;
    justify-content: center;
    gap: 15px;
}

.social-icon {
    width: 18px;
    height: 18px;
    text-decoration: none;
    display: flex;
    align-items: center;
    justify-content: center;
}

.social-icon svg {
    width: 100%;
    height: 100%;
    fill: #888;
    transition: fill 0.3s ease;
}

.social-icon:hover svg.youtube { fill: #FF0000; }
.social-icon:hover svg.twitter { fill: #000000; }
.social-icon:hover svg.orcid { fill: #A6CE39; }

.section-title {
    text-align: center;
    font-size: 2rem;
    margin: 60px 0 30px;
    color: #444;
    font-weight: 300;
    letter-spacing: -0.02em;
}
</style>

<div class="hero-wrapper">
    <div class="hero-banner" style="background: #1a1a2e; overflow: hidden;">
        <video autoplay muted loop playsinline style="position:absolute;top:50%;left:50%;min-width:100%;min-height:100%;transform:translate(-50%,-50%);object-fit:cover;" poster="/assets/video/bg_poster.jpg" preload="none"><source src="/assets/video/bg.mp4" type="video/mp4"></video>
        <div class="hero-overlay"></div>
        <h1 class="hero-title">Members</h1>
    </div>
</div>

<div class="intro-text reveal">
    <p>🏳️‍🌈 This is a DEI-friendly space. Everyone is welcome — regardless of gender, sexual orientation, or background.</p>
</div>

<h2 class="section-title reveal">Family</h2>
<div class="member-container reveal">

  <div class="member-card">
    <div class="member-img-wrapper">
      <img src="/assets/images/tang_qingdao0126.jpg" alt="Tang Zhantong portrait at Qingdao" class="member-img" loading="lazy">
      <div class="member-overlay">
        <div class="overlay-info">
          <strong>Research:</strong> Biology, Biomedical Engineering<br>
          <strong>School:</strong> Sun Yat-sen University · Guangzhou Laboratory<br>
          <strong>Email:</strong> zhantongtang@gmail.com<br>
          <strong>Hobby:</strong> Cats, Cooking (Definitely NOT work!), NewJeans fan
        </div>
      </div>
    </div>
    <h3 class="member-name">Tang Zhantong</h3>
    <div class="social-links">
      <a href="https://x.com/Newkotang" target="_blank" class="social-icon" title="X (Twitter)">
        <svg class="twitter" viewBox="0 0 24 24"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
      </a>
      <a href="https://orcid.org/0009-0007-8038-7506" target="_blank" class="social-icon" title="ORCID">
        <svg class="orcid" viewBox="0 0 24 24"><path d="M12 0C5.372 0 0 5.372 0 12s5.372 12 12 12 12-5.372 12-12S16.628 0 12 0zm-4.615 17.423h-2.174V9h2.174v8.423zm-1.087-9.56c-.668 0-1.21-.542-1.21-1.21 0-.669.542-1.21 1.21-1.21.668 0 1.21.541 1.21 1.21 0 .668-.542 1.21-1.21 1.21zm10.74 5.337c0 2.658-2.035 3.328-3.793 3.328-1.458 0-2.502-.497-2.906-.856v.614h-2.012V9h2.012v1.076c.404-.497 1.428-1.125 2.886-1.125 2.227 0 3.813 1.636 3.813 4.249zm-2.003-.024c0-1.49-.932-2.399-2.05-2.399-1.018 0-1.76.694-1.76 2.378 0 1.554.743 2.399 1.801 2.399 1.2 0 2.009-.974 2.009-2.378z"/></svg>
      </a>
      <a href="https://www.youtube.com/@Newko-t2v" target="_blank" class="social-icon" title="YouTube">
        <svg class="youtube" viewBox="0 0 24 24"><path d="M23.498 6.186a3.016 3.016 0 0 0-2.122-2.136C19.505 3.545 12 3.545 12 3.545s-7.505 0-9.377.505A3.017 3.017 0 0 0 .502 6.186C0 8.07 0 12 0 12s0 3.93.502 5.814a3.016 3.016 0 0 0 2.122 2.136c1.871.505 9.376.505 9.376.505s7.505 0 9.377-.505a3.015 3.015 0 0 0 2.122-2.136C24 15.93 24 12 24 12s0-3.93-.502-5.814zM9.545 15.568V8.432L15.818 12l-6.273 3.568z"/></svg>
      </a>
    </div>
  </div>

</div>

<h2 class="section-title reveal">Mascots</h2>
<div class="member-container reveal">

  <div class="member-card">
    <div class="member-img-wrapper">
      <img src="/assets/images/memberdabao.jpg" alt="Dabao the cat mascot" class="member-img" loading="lazy">
      <div class="member-overlay">
        <div class="overlay-info">
          <strong>Position:</strong> Mascot<br>
          <strong>DOB:</strong> May 6, 2024<br>
          <strong>Personality:</strong> Clingy, Tummy No-Touch!
        </div>
      </div>
    </div>
    <h3 class="member-name">Dabao</h3>
  </div>

  <div class="member-card">
    <div class="member-img-wrapper">
      <img src="/assets/images/songrong_0126.jpg" alt="Songrong the cat mascot" class="member-img" loading="lazy">
      <div class="member-overlay">
        <div class="overlay-info">
          <strong>Position:</strong> Mascot<br>
          <strong>School:</strong> Ocean University of China<br>
          <strong>Personality:</strong> Clingy (Super!)
        </div>
      </div>
    </div>
    <h3 class="member-name">Songrong</h3>
  </div>

</div>