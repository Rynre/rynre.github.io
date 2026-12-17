---
title: "Projects"
layout: page
permalink: /projects/
---

# Projects

Welcome to my projects page!

Here, I document my academic, personal, and technical projects as I continue exploring Computer Science and Data Analytics.

My goal is to apply what I learn to practical problems, strengthen my programming skills, and explore how technology can improve efficiency across different fields.

## Current Projects

<div class="project-container">

<div class="project-card" tabindex="0" aria-label="Cedarline Decks project. Hover or focus to expand details.">

<div class="project-image">
<img src="{{ '/images/cedar.png' | relative_url }}" alt="Cedarline Decks Logo">
</div>

<div class="project-overlay">

<h3>Cedarline Decks</h3>

<div class="project-divider"></div>

<p class="project-subtitle">
Deck-Building Quotation Website
</p>

<p>
A web-based quotation platform developed using JavaScript
and CSS, designed to simplify the process of requesting
deck-building estimates.
</p>

<p>
The system is designed to collect client information,
manage quotation requests, and track customer records
and the total number of submitted quotes.
</p>

<p>
Future development includes PostgreSQL database
integration through Neon for data storage and management.
</p>

<div class="project-tags">
<span>JavaScript</span>
<span>CSS</span>
<span>PostgreSQL (Planned)</span>
<span>Neon (Planned)</span>
</div>

</div>

</div>

</div>


<style>

/* ================================= */
/* PROJECT CONTAINER */
/* ================================= */

.project-container {
  display: flex;
  flex-wrap: wrap;
  align-items: flex-start;
  gap: 25px;
  margin-top: 30px;
  margin-bottom: 50px;
  width: 100%;
}


/* ================================= */
/* PROJECT CARD */
/* ================================= */

.project-card {
  position: relative;

  width: 320px;
  max-width: 100%;
  height: 220px;

  border-radius: 16px;
  overflow: hidden;

  cursor: pointer;

  background: #211c18;

  border: 1px solid #444;

  box-sizing: border-box;

  transition:
    width 0.45s ease,
    height 0.45s ease,
    box-shadow 0.45s ease,
    border-color 0.45s ease;

  z-index: 1;
}


/* ================================= */
/* EXPAND CARD ON HOVER */
/* ================================= */

.project-card:hover,
.project-card:focus {
  width: min(540px, 100%);
  height: 390px;

  border-color: #e8ad41;

  box-shadow:
    0 15px 40px rgba(0,0,0,0.45),
    0 0 18px rgba(232,173,65,0.18);

  z-index: 10;
}

.project-card:focus-visible {
  outline: 2px solid #e8ad41;
  outline-offset: 3px;
}


/* ================================= */
/* PROJECT IMAGE */
/* ================================= */

.project-image {
  position: absolute;
  inset: 0;

  display: flex;
  align-items: center;
  justify-content: center;

  background: #211c18;

  transition:
    opacity 0.35s ease,
    transform 0.45s ease;
}

.project-image img {
  width: 100%;
  height: 100%;

  object-fit: contain;

  transition: transform 0.45s ease;
}


/* IMAGE ANIMATION */

.project-card:hover .project-image,
.project-card:focus .project-image {
  opacity: 0;
  transform: scale(1.08);
}


/* ================================= */
/* PROJECT DESCRIPTION OVERLAY */
/* ================================= */

.project-overlay {
  position: absolute;
  inset: 0;

  background:
    linear-gradient(
      145deg,
      #211c18 0%,
      #181512 100%
    );

  color: white;

  display: flex;
  flex-direction: column;
  justify-content: center;

  padding: 30px;

  box-sizing: border-box;

  opacity: 0;
  visibility: hidden;

  overflow-y: auto;

  transition:
    opacity 0.35s ease,
    visibility 0.35s ease;
}


/* SHOW OVERLAY ON HOVER */

.project-card:hover .project-overlay,
.project-card:focus .project-overlay {
  opacity: 1;
  visibility: visible;
}


/* ================================= */
/* PROJECT TITLE */
/* ================================= */

.project-overlay h3 {
  color: #e8ad41;

  font-size: 25px;
  font-weight: 700;

  margin: 0 0 8px 0;

  line-height: 1.3;
}


/* ================================= */
/* GOLD DIVIDER */
/* ================================= */

.project-divider {
  width: 55px;
  height: 3px;

  background: #e8ad41;

  border-radius: 3px;

  margin-bottom: 15px;

  flex-shrink: 0;
}


/* ================================= */
/* PROJECT SUBTITLE */
/* ================================= */

.project-overlay .project-subtitle {
  color: #e8ad41;

  font-size: 14px;
  font-weight: 600;

  margin-bottom: 14px;
}


/* ================================= */
/* PROJECT DESCRIPTION */
/* ================================= */

.project-overlay p {
  font-size: 14px;

  line-height: 1.6;

  color: #ddd;

  margin: 0 0 14px 0;
}


/* ================================= */
/* TECHNOLOGY TAGS */
/* ================================= */

.project-tags {
  display: flex;
  flex-wrap: wrap;

  gap: 8px;

  margin-top: 8px;
}

.project-tags span {
  background: rgba(232,173,65,0.12);

  color: #e8ad41;

  border: 1px solid rgba(232,173,65,0.35);

  padding: 6px 10px;

  border-radius: 6px;

  font-size: 12px;
  font-weight: 500;

  transition:
    background 0.25s ease,
    transform 0.25s ease;
}


/* TECHNOLOGY TAG HOVER */

.project-tags span:hover {
  background: rgba(232,173,65,0.25);

  transform: translateY(-2px);
}


/* ================================= */
/* MOBILE COMPATIBILITY */
/* ================================= */

@media (max-width: 600px) {

  .project-container {
    justify-content: center;
  }

  .project-card {
    width: 100%;
    max-width: 320px;
    height: 220px;
  }

  .project-card:hover,
  .project-card:focus {
    width: 100%;
    max-width: 540px;
    height: 460px;
  }

  .project-overlay {
    padding: 20px;
  }

  .project-overlay h3 {
    font-size: 22px;
  }

  .project-overlay p {
    font-size: 13px;
    line-height: 1.6;
  }

  .project-tags span {
    font-size: 11px;
  }

}


/* ================================= */
/* REDUCED MOTION ACCESSIBILITY */
/* ================================= */

@media (prefers-reduced-motion: reduce) {

  .project-card,
  .project-image,
  .project-image img,
  .project-overlay,
  .project-tags span {
    transition: none;
  }

}

</style>


## Areas of Interest

- Software Development
- Data Analytics
- Artificial Intelligence and Machine Learning
- Computational Science
- Interdisciplinary Applications of Computing
