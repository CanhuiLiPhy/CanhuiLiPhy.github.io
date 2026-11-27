---
layout: default
title: Home
---

<div class="home-page">
  <section class="hero-panel">
    <div class="hero-copy">
      <p class="eyebrow">AI · CONDENSED MATTER PHYSICS</p>
      <h1>Canhui Li</h1>
      <p class="hero-intro">This site gathers my notes, course writing, and projects.</p>
      <div class="hero-actions">
        <a class="primary-link" href="#projects">Selected Work</a>
        <a class="secondary-link" href="https://github.com/CanhuiLiPhy">GitHub</a>
      </div>
    </div>
    <div class="hero-meta">
      <div class="stat-card">
        <span class="stat-label">Current Program</span>
        <strong>Bachelor of Physics</strong>
        <p>Yuanpei College, Peking University</p>
      </div>
      <div class="stat-card">
        <span class="stat-label">Research Focus</span>
        <strong>Artificial Intelligence & Condensed Matter Physics</strong>
      </div>
      <div class="stat-card">
        <span class="stat-label">Academic Base</span>
        <strong>Beijing, China</strong>
        <!-- <p>Building a personal archive of research interests, coursework, and experiments.</p> -->
      </div>
    </div>
  </section>

  <section id="research" class="section-surface">
    <div class="section-heading">
      <p class="section-kicker">Research Interests</p>
      <h2>Artificial Intelligence & Matter Physics</h2>
    </div>
    <div class="card-grid three-up">
      <article class="info-card">
        <span class="card-index">01</span>
        <h3>Large Language Models</h3>
      </article>
      <article class="info-card">
        <span class="card-index">02</span>
        <h3>Deep Learning for Scientific Research</h3>
      </article>
      <article class="info-card">
        <span class="card-index">03</span>
        <h3>Quantum Measurement and Surface Physics</h3>
      </article>
    </div>
  </section>

  <section class="section-surface">
    <div class="split-grid">
      <article class="panel-card">
        <p class="section-kicker">Education</p>
        <h2>Academic Timeline</h2>
        <div class="timeline-list">
          <div class="timeline-item">
            <span class="timeline-date">2026.09 (Expected) -</span>
            <h3>School of Intelligence Science and Technology, Peking University</h3>
            <p>PhD Student in Machine Learning, Beijing, China.</p>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">2025.07 - 2025.12</span>
            <h3>Physics Department, UC Berkeley</h3>
            <p>Visiting Student, Berkeley, California, US.</p>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">2022.08 - Present</span>
            <h3>Yuanpei College, Peking University</h3>
            <p>Undergraduate in Physics, Beijing, China.</p>
          </div>
          <div class="timeline-item">
            <span class="timeline-date">2019.08 - 2022.06</span>
            <h3>The High School Affiliated to Yunnan Normal University</h3>
            <p>High School Student, Kunming, China.</p>
          </div>
        </div>
      </article>

      <article class="panel-card">
        <p class="section-kicker">Recognition</p>
        <h2>Awards</h2>
        <ul class="achievement-list">
          <li><strong>CMS Scholarship</strong><span>2025</span></li>
          <li><strong>Cushman & Wakefield Scholarship</strong><span>2024</span></li>
          <li><strong>Suzhou Industrial Park Scholarship</strong><span>2023</span></li>
          <li><strong>Peking University Freshman Scholarship</strong><span>2022</span></li>
          <li><strong>First Prize in CPhO</strong><span>2021</span></li>
          <li><strong>Second Prize in CMO</strong><span>2021</span></li>
        </ul>
      </article>
    </div>
  </section>

  <section id="projects" class="section-surface">
    <div class="section-heading">
      <p class="section-kicker">Selected Work</p>
      <h2>Projects, notes, and technical archives</h2>
      <p>
        A small set of repositories and reports that reflect how I document experiments, systems,
        and coursework.
      </p>
    </div>
    <div class="project-grid">
      <a class="project-card" href="https://github.com/XueFengBoyanLiu/pkudsa.eraser.git">
        <p class="project-label">Project</p>
        <h3>PKUDSA Django Arena</h3>
        <p>
          Repository covering server management and maintenance work for the 2023 PKUDSA course
          arena.
        </p>
        <span class="project-link">Open repository</span>
      </a>
      <a class="project-card" href="https://github.com/CanhuiLiPhy/Kagome_Hubbard_Model_NNVMC">
        <p class="project-label">Research Code</p>
        <h3>Kagome Hubbard Model NNVMC</h3>
        <p>Code repository related to numerical work on the Kagome Hubbard model.</p>
        <span class="project-link">View on GitHub</span>
      </a>
      <a class="project-card" href="https://github.com/CanhuiLiPhy/Lab_of_General_Physics_PKU.git">
        <p class="project-label">Notes & Reports</p>
        <h3>General Physics Lab Reports at PKU</h3>
        <p>
          Experiment reports and records from the 2023-2024 general physics laboratory sequence.
        </p>
        <span class="project-link">View on GitHub</span>
      </a>
      <a class="project-card" href="https://github.com/CanhuiLiPhy/Modern_Physics_Lab_Report">
        <p class="project-label">Project</p>
        <h3>Modern Physics Lab Report</h3>
        <p>Repository for modern physics laboratory reports and related course materials.</p>
        <span class="project-link">View on GitHub</span>
      </a>
      <a class="project-card" href="https://github.com/CanhuiLiPhy/Reader-Mingshi">
        <p class="project-label">Project</p>
        <h3>Mingshi-Reader</h3>
        <p>借助大语言模型构建的张廷玉《明史》阅读器。</p>
        <span class="project-link">View on GitHub</span>
      </a>
      <a class="project-card" href="https://github.com/CanhuiLiPhy/Torch_LapNet">
        <p class="project-label">Research Code</p>
        <h3>Torch LapNet</h3>
        <p>PyTorch-based project work connected to machine learning and scientific computing.</p>
        <span class="project-link">View on GitHub</span>
      </a>
    </div>
  </section>

  {% if site.show_course_writing %}
  <section id="coursework" class="section-surface section-surface-accent">
    <div class="section-heading">
      <p class="section-kicker">Course Writing</p>
      <h2>Selected essays and field reports</h2>
      <p>
        Coursework outside the core physics track, including social science, history, and field
        practice writing.
      </p>
    </div>
    <div class="project-grid">
      <a class="project-card compact" href="https://github.com/CanhuiLiPhy/CanhuiLiPhy.github.io/blob/master/OtherFiles/冷湖实习报告.pdf">
        <p class="project-label">Field Report</p>
        <h3>冷湖实习考察报告</h3>
        <p>A field practice report collected in the archive of this site.</p>
        <span class="project-link">Read PDF</span>
      </a>
      <a class="project-card compact" href="https://github.com/CanhuiLiPhy/CanhuiLiPhy.github.io/blob/master/OtherFiles/时代，门第与人物.pdf">
        <p class="project-label">Reading Report</p>
        <h3>东晋门阀政治读书报告</h3>
        <p>A reading report on history and political structure in the Eastern Jin period.</p>
        <span class="project-link">Read PDF</span>
      </a>
      <a class="project-card compact" href="https://github.com/CanhuiLiPhy/CanhuiLiPhy.github.io/blob/master/OtherFiles/浅析疫情对中国流动人口的影响.pdf">
        <p class="project-label">Course Paper</p>
        <h3>中国社会转型与人口变迁课程论文</h3>
        <p>A course paper on the impact of the pandemic on China's floating population.</p>
        <span class="project-link">Read PDF</span>
      </a>
    </div>
  </section>
  {% endif %}

  <section class="section-surface">
    <div class="section-heading">
      <p class="section-kicker">Beyond Research</p>
      <h2>Personal interests</h2>
    </div>
    <div class="tag-cloud">
      <span>History</span>
      <span>Social Science</span>
      <span>Traditional Literature</span>
      <span>Calligraphy</span>
      <span>Analytics</span>
      <span>Ping-pong</span>
    </div>
  </section>
</div>
