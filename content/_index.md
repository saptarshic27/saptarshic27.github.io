---
layout: landing_page
image: avatar.jpg
title: "Saptarshi Chakraborty"
description: "Saptarshi's homepage"
sitemap:
  priority: 0.9
---

<div id="sc-bio">

I am Saptarshi Chakraborty (সপ্তর্ষি চক্রবর্তী), an Assistant Professor of Statistics at the [University of Michigan](https://lsa.umich.edu/stats). I'm also affiliated with the [Michigan AI lab](https://ai.engin.umich.edu/), [Michigan Institute for Data Science (MIDAS)](https://midas.umich.edu/), and [Michigan Institute for Computational Discovery and Engineering (MICDE)](https://micde.umich.edu/). I completed my Ph.D. in Statistics from [UC Berkeley](https://statistics.berkeley.edu/) in 2025, where I had the privilege of being supervised by [Prof. Peter Bartlett](https://www.stat.berkeley.edu/~bartlett/). Before that, I received my M.Stat and B.Stat (Hons.) degrees in Statistics from the [Indian Statistical Institute (ISI), Kolkata](https://www.isical.ac.in/).

<!--, where I worked closely with [Prof. Swagatam Das](https://www.isical.ac.in/~swagatam.das/). My academic journey began at [Hindu School](https://en.wikipedia.org/wiki/Hindu_School,_Kolkata), Kolkata, where I spent eleven formative years of my early education.-->

</div>

<section id="sc-news" aria-labelledby="sc-news-title">
  <h2 id="sc-news-title">News</h2>

  <!-- Add new announcements below this line -->

  <p>
    <time datetime="2026-12-01">Dec 2026</time>
    <span>
      Wang Xiang and I study
      <a href="https://arxiv.org/abs/2612.02304">
      how gradient flow learns in two-layer convolutional networks</a>.  <span style="color: #701C2C; font-weight: bold">To appear in ICLR 2027.</span>
    </span>
  </p>

  <p>
    <time datetime="2026-10-06">Oct 2026</time>
    <span>
      Dongsun Yoon and I establish
      <a href="https://arxiv.org/abs/2610.07655">
      minimax optimality of uniform discrete diffusion</a>
      for distributions with small effective support.  <span style="color: #701C2C; font-weight: bold">To appear in ICLR 2027.</span>
    </span>
  </p>

  <p>
    <time datetime="2026-09-01">Sep 2026</time>
    <span>
      Dongsun Yoon wins the outstanding first year Ph.D. student award in Statistics. 
    </span>
  </p>
<!--  
<details>
    <summary>Earlier news</summary>

  <p>
    <time datetime="2026-10-02">Oct 2026</time>
    <span>
      Quentin Berthet, Peter Bartlett and I derive
      <a href="https://arxiv.org/abs/2610.02663">
      generalization bounds for flow matching</a>
      on intrinsically low-dimensional data.
    </span>
  </p>

    <p>
      <time datetime="2026-09-24">Sep 2026</time>
      <span>
        Jiaxun Li, Ambuj Tewari and I study
        <a href="https://arxiv.org/abs/2609.29935">
        robust detection of LLM-generated text under contamination</a>.
      </span>
    </p>
  </details>
  -->
</section>

<style>

  /* ========================================
     Homepage Layout
     ======================================== */

  main .landing-page-wrapper {
    display: grid;
    grid-template-columns: minmax(0, 1fr) 30%;
    grid-template-areas:
      "bio photo"
      "news news";
    align-items: center;
    gap: 1.5em 6%;
    margin: 1em 0;
  }

  main .landing-page-content,
  main .landing-page-content > div {
    display: contents;
  }

  /* ========================================
     Biography
     ======================================== */

  #sc-bio {
    grid-area: bio;
  }

  #sc-bio p {
    margin: 0;
    line-height: 1.6;
  }

  /* ========================================
     Photograph
     ======================================== */

  main .landing-page-image {
    grid-area: photo;
    width: 100%;
    max-width: none;
    margin: 0;
  }

  main .landing-page-image img {
    display: block;
    width: 100%;
    max-width: 221px;
    height: auto;
    margin: auto;
    border-radius: 8px;
  }

  /* ========================================
     News Section
     ======================================== */

  #sc-news {
    grid-area: news;
    min-width: 0;
    border: 1px solid #d5e0d9;
    border-radius: 12px;
    background: #fafcfb;
    overflow: hidden;
    text-align: left;
  }

  #sc-news h2 {
    margin: 0;
    padding: 0.5em 1em;
    font-size: 1.3em;
    color: #17442a;
    background: #edf3ef;
    border-bottom: 1px solid #d5e0d9;
  }

  #sc-news p {
    display: grid;
    grid-template-columns: 5em minmax(0, 1fr);
    gap: 0.25em 1em;
    margin: 0 1.3em;
    padding: 0.85em 0;
    font-size: 0.95em;
    line-height: 1.5;
    text-align: left;
  }

  #sc-news p + p,
  #sc-news details {
    border-top: 1px solid #e2e9e4;
  }

  #sc-news time,
  #sc-news summary {
    color: #17442a;
    font-weight: 600;
  }

  /* ========================================
     Earlier News
     ======================================== */

  #sc-news summary {
    padding: 0.75em 1.35em;
    background: #f2f6f3;
    cursor: pointer;
    font-size: 0.9em;
  }

  #sc-news summary:hover {
    text-decoration: underline;
  }

  /* ========================================
     Mobile Layout
     ======================================== */

  @media (max-width: 650px) {

    main .landing-page-wrapper {
      grid-template-columns: minmax(0, 1fr);
      grid-template-areas:
        "bio"
        "photo"
        "news";
      gap: 1em;
    }

    main .landing-page-image img {
      width: 55%;
    }

    #sc-news p {
      grid-template-columns: 1fr;
    }

  }

</style>
