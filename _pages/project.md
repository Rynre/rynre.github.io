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

  <div class="project-card" tabindex="0">

    <div class="project-image">
      <img src="{{ '/images/Cedar.jpeg' | relative_url }}" alt="Cedarline Decks Logo">
    </div>

    <div class="project-overlay">

      <h3>Cedarline Decks</h3>

      <p>
        A web-based deck-building request and quotation system designed
        to help clients request estimates for their projects.
      </p>

      <p>
        Built using JavaScript and CSS, with PostgreSQL
        through Neon for database management.
      </p>

      <p>
        Designed to collect and store client information,
        manage quote requests, and track the total number
        of clients and quotations.
      </p>

      <div class="project-tags">
        <span>JavaScript</span>
        <span>CSS</span>
        <span>PostgreSQL</span>
        <span>Neon</span>
      </div>

    </div>

  </div>

</div>


<style>

/* Project Container */

.project-container {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  margin-top: 25px;
  margin-bottom: 40px;
}

/* Project Card */

.project-card {
  position: relative;
  width: 320px;
  height: 220px;
  border-radius: 12px;
  overflow: hidden;
  cursor: pointer;
  background: #211c18;
  border: 1px solid #444;
  transition: transform 0.3s ease, box-shadow 0.3s ease;
}

/* Hover Animation */

.project-card:hover,
.project-card:focus-visible {
  transform: translateY(-5px);
  box-shadow: 0 10px 25px rgba(0,0,0,0.25);
}

/* Project Image */

.project-image {
  width: 100%;
  height: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.project-image img {
  width: 100%;
  height: 100%;
  object-fit: contain;
}

/* Description Overlay */

.project-overlay {
  position: absolute;
  inset: 0;
  background: rgba(20, 20, 20, 0.96);
  color: white;

  display: flex;
  flex-direction: column;
  justify-content: center;

  padding: 18px;
  box-sizing: border-box;

  opacity: 0;
  visibility: hidden;
  transition: opacity 0.3s ease, visibility 0.3s ease;
  overflow-y: auto;
}

/* Show Description on Hover */

.project-card:hover .project-overlay,
.project-card:focus .project-overlay {
  opacity: 1;
  visibility: visible;
}

/* Project Title */

.project-overlay h3 {
  color: #e8ad41;
  font-size: 19px;
  margin: 0 0 10px 0;
}

/* Project Description */

.project-overlay p {
  font-size: 12px;
  line-height: 1.4;
  margin: 0 0 8px 0;
  color: #ddd;
}

/* Technology Tags */

.project-tags {
  display: flex;
  flex-wrap: wrap;
  gap: 5px;
  margin-top: 5px;
}

.project-tags span {
  background: #3a3020;
  color: #e8ad41;
  padding: 3px 7px;
  border-radius: 5px;
  font-size: 10px;
}

/* Mobile Compatibility */

@media (max-width: 600px) {
  .project-card {
    width: 100%;
    max-width: 320px;
  }
}

</style>


## Areas of Interest

- Software Development
- Data Analytics
- Artificial Intelligence and Machine Learning
- Computational Science
- Interdisciplinary Applications of Computing
