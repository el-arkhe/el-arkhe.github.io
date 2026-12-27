---
layout: default
title: Home
nav_order: 1
lang: en
permalink: /
---

<div class="arkhe-home arkhe-v2">
  <header class="arkhe-top">
    <a class="arkhe-wordmark" href="{{ '/' | relative_url }}" aria-label="Arkhe Multiomics home"><img src="{{ '/assets/images/arkhe-wordmark.png' | relative_url }}" alt="ARKHE" width="182" height="42"><span>MULTIOMICS</span></a>
    <nav aria-label="Homepage navigation">
      <a href="#consulting">Consulting</a><a href="#institutional">Academic Partnerships</a><a href="#expertise">Expertise</a><a href="#news-events">News & Events</a><a href="#about">About</a><a href="#contact">Contact</a>
    </nav>

    {% include arkhe-language-switcher.html %}

  </header>

  <!-- 01 · Hero -->
  <section class="arkhe-hero" id="home" aria-labelledby="arkhe-hero-title">
    <p class="arkhe-eyebrow">TRANSLATIONAL RESEARCH · INSTITUTIONAL EDUCATION</p>
    <h1 id="arkhe-hero-title">Computational Biology & Multiomics Consulting</h1>
    <p>
    Arkhe Multiomics provides scientist-led bioinformatics consulting for research institutions and biotechnology companies, specializing in single-cell analysis, transcriptomics, epigenomics, and multiomics integration.
    </p>
    <p>
    We help research teams transform complex biological data into meaningful scientific insights through reproducible analysis, expert interpretation, and specialized training.
    </p>
    <div class="arkhe-actions">
      <a class="arkhe-button" href="#consulting">
        Explore Research Services <span aria-hidden="true">↗</span>
      </a>
      <a class="arkhe-button arkhe-button-pink" href="#institutional">
        Academic Partnerships <span aria-hidden="true">↗</span>
      </a>
    </div>
    <p>
      Tell us about your research, bioinformatics, or academic training needs.<br> We'll explore how Arkhe can support your goals.
    </p>
    <button type="button"
            class="arkhe-button arkhe-booking-btn"
            data-cal-link="arkhe-multiomics/research-meeting"
            data-cal-namespace="research-meeting"
            data-cal-config='{"layout":"month_view","useSlotsViewOnSmallScreen":"true"}'>  
      <svg class="arkhe-booking-icon"
          xmlns="http://www.w3.org/2000/svg"
          viewBox="0 0 24 24"
          fill="none"
          stroke="currentColor"
          stroke-width="1.8"
          stroke-linecap="round"
          stroke-linejoin="round"
          aria-hidden="true">
        <rect x="3" y="5" width="18" height="16" rx="2"/>
        <path d="M16 3v4M8 3v4M3 10h18"/>
        <path d="M8 14h2M14 14h2M8 17h2M14 17h2"/>
      </svg>
      Schedule an introductory meeting →
    </button> 
    <p class="arkhe-booking-note">
      30 minutes · Online · No cost
    </p>
    <a class="arkhe-textlink" href="mailto:elarkhe@gmail.com?subject=Contact%20inquiry">
      If you prefer to email Arkhe →
    </a>
  </section>

  <!-- 02 · Translational Research: three services -->
  <section id="consulting" class="arkhe-section" aria-labelledby="arkhe-consulting-title">
    <p class="arkhe-eyebrow">TRANSLATIONAL RESEARCH</p>
    <h2 id="arkhe-consulting-title">Bioinformatics for research teams</h2>
    <p class="arkhe-section-intro">We help academic research teams and biotech companies solve computational challenges, build technical independence, and advance collaborative projects through rigorous, reproducible multiomics analysis.</p>
    <div class="arkhe-grid arkhe-grid-2">
      <article class="arkhe-card"><span class="arkhe-number">01 · SOLVE</span><h3>Bioinformatics Consulting</h3><p>Scoped analysis projects (scRNA-seq, snRNA-seq, snATAC-seq, multiome) delivered in stages with a defined budget, plus troubleshooting and biological interpretation for a specific research challenge.</p></article>
      <article class="arkhe-card"><span class="arkhe-number">02 · BUILD CAPACITY</span><h3>Research Team Training</h3><p>Practical, project-oriented training that helps your team execute, interpret, and reproduce bioinformatics analyses independently.</p></article>
      <article class="arkhe-card"><span class="arkhe-number">03 · COLLABORATE</span><h3>Research Partnerships</h3><p>Collaborative scientific projects combining computational expertise, biological interpretation, reproducible workflows, and knowledge transfer.</p></article>
    </div>
    <p class="arkhe-note"><strong>Our added value:</strong> Reproducible, rerunnable environments · Verifiable knowledge transfer · Biological interpretation · Every result traceable to its source · English &amp; Spanish</p>
    <p class="arkhe-note"><strong>Optional add-ons:</strong> Knowledge-transfer sessions · Nextflow setup for selected analysis steps · Focused Shiny app to explore project results. Scope agreed at the start of each project.</p>
    <div class="arkhe-actions">
      <a class="arkhe-button" href="mailto:elarkhe@gmail.com?subject=Project%20inquiry">Discuss your project <span aria-hidden="true">↗</span></a>
    </div>
  </section>

  <!-- 03 · Arkhe Institutional: two commercial products -->
  <section id="institutional" class="arkhe-section arkhe-soft" aria-labelledby="arkhe-institutional-title">
    <p class="arkhe-eyebrow">ARKHE INSTITUTIONAL</p>
    <h2 id="arkhe-institutional-title">Academic Education &amp; Partnerships</h2>
    <p class="arkhe-section-intro">Specialized multiomics education for academic program coordinators, graduate schools, and continuing education. Two ways to bring Arkhe courses to your institution.</p>
    <div class="arkhe-grid arkhe-grid-2">
      <article class="arkhe-card"><span class="arkhe-number">01 · FULLY MANAGED</span><h3><a href="{{ '/hands-on-workshops/' | relative_url }}">Immersive Courses →</a></h3><p>Asynchronous courses hosted on Arkhe's platform, with access licenses, technical and academic support, annual maintenance, and grade management.</p></article>
      <article class="arkhe-card"><span class="arkhe-number">02 · SELF-MANAGED</span><h3><a href="{{ '/specialized-learning-pathways/' | relative_url }}">Specialized Course Content →</a></h3><p>Specialized educational content for your institution's learning environment. Your team manages course delivery, learner support, assessments, and administration.</p></article>
    </div>
    <p class="arkhe-note"><strong>Course content available in Spanish.</strong></p>
    <p class="arkhe-note">Subject areas: scRNA-seq · scATAC-seq · Multiomics integration · Spatial transcriptomics</p>
  </section>

  <!-- 04 · Expertise -->
  <section id="expertise" class="arkhe-section" aria-labelledby="arkhe-expertise-title">
    <p class="arkhe-eyebrow">TECHNICAL EXPERTISE</p>
    <h2 id="arkhe-expertise-title">Omics technologies</h2>
    <div class="arkhe-expertise">
      <article class="arkhe-tech-card">
        <img src="{{ '/assets/images/omics/scrna-seq.webp' | relative_url }}"
            alt="Single-cell RNA-seq cell populations"
            loading="lazy">
        <div class="arkhe-tech-content">
          <h3>Single-cell RNA-seq</h3>
          <p>Cell populations, differential expression, annotation, and transcriptional heterogeneity.</p>
        </div>
      </article>

      <article class="arkhe-tech-card">
        <img src="{{ '/assets/images/omics/scatac-seq.webp' | relative_url }}"
            alt="Chromatin accessibility and regulatory elements"
            loading="lazy">
        <div class="arkhe-tech-content">
          <h3>Single-cell ATAC-seq</h3>
          <p>Chromatin accessibility, regulatory elements, and motif analysis.</p>
        </div>
      </article>

      <article class="arkhe-tech-card">
        <img src="{{ '/assets/images/omics/spatial-transcriptomics.webp' | relative_url }}"
            alt="Spatial transcriptomics tissue visualization"
            loading="lazy">
        <div class="arkhe-tech-content">
          <h3>Spatial transcriptomics</h3>
          <p>Spatial domains, tissue organization, and cell-type mapping.</p>
        </div>
      </article>

      <article class="arkhe-tech-card">
        <img src="{{ '/assets/images/omics/multiomics.webp' | relative_url }}"
            alt="Integrated transcriptomic and epigenomic data"
            loading="lazy">
        <div class="arkhe-tech-content">
          <h3>Multiomics integration</h3>
          <p>Integrated RNA, chromatin accessibility, and spatial analyses.</p>
        </div>
      </article>

      <article class="arkhe-tech-card">
        <img src="{{ '/assets/images/omics/bulk-rnaseq.webp' | relative_url }}"
            alt="Bulk RNA-seq gene expression analysis"
            loading="lazy">
        <div class="arkhe-tech-content">
          <h3>Bulk RNA-seq</h3>
          <p>Quantification, differential expression, and functional interpretation.</p>
        </div>
      </article>
    </div>
    <p class="arkhe-note">Project scope and deliverables are defined according to scientific questions, experimental design, and available data.</p>
  </section>

  <!-- 05 · News & Events -->
  <section id="news-events" class="arkhe-section arkhe-events" aria-labelledby="arkhe-events-title">
    <p class="arkhe-eyebrow">LATEST UPDATES</p>
    <h2 id="arkhe-events-title">News & Events</h2>
    <p>Explore upcoming courses, workshops, webinars, and scientific activities.</p>


{% assign today = site.time | date: "%Y-%m-%d" %}
{% assign featured_events = site.events | where: "featured", true | sort: "date" %}
{% assign featured_count = 0 %}

<div class="arkhe-events-grid">
  {% for event in featured_events %}
    {% assign end_date = event.end_date | default: event.date | date: "%Y-%m-%d" %}

    {% if end_date >= today and featured_count < 3 %}
      {% assign featured_count = featured_count | plus: 1 %}

      <article class="arkhe-event-card">
        {% if event.image %}
          <img src="{{ event.image | relative_url }}"
               alt="{{ event.title | escape }}"
               loading="lazy">
        {% endif %}

        <div class="arkhe-event-content">
          <p class="arkhe-eyebrow">
            {{ event.category | escape }} · {{ event.date | date: "%b %d, %Y" }}
          </p>

          <h3>{{ event.title | escape }}</h3>

          {% if event.collaborator %}
            <p>In collaboration with {{ event.collaborator | escape }}</p>
          {% endif %}

          <p>{{ event.excerpt | strip_html | truncatewords: 25 }}</p>

          {% if event.registration_status == "open" %}
            <p><strong>Registration Open</strong></p>
          {% else %}
            <p><strong>Upcoming</strong></p>
          {% endif %}

          <a class="arkhe-textlink" href="{{ event.url | relative_url }}">
            Explore event →
          </a>

          {% if event.registration_status == "open" and event.registration_url != empty and event.registration_url != nil %}
            <a class="arkhe-textlink"
               href="{{ event.registration_url }}"
               target="_blank"
               rel="noopener noreferrer">
              Register now →
            </a>
          {% endif %}
        </div>
      </article>
    {% endif %}
  {% endfor %}


{% if featured_count == 0 %}
  <p>New courses, workshops, and webinars will be announced soon.</p>
{% endif %}


    </div>
    <p class="arkhe-events-more">
      <a class="arkhe-textlink" href="{{ '/news-events/' | relative_url }}">
        View all news & events →
      </a>
    </p>
  </section>

<!-- 06 · About -->
<section id="about"
         class="arkhe-section arkhe-about arkhe-soft"
         aria-labelledby="arkhe-about-title">
  <div>
    <p class="arkhe-eyebrow">ABOUT ARKHE</p>
    <h2 id="arkhe-about-title">
      Biological questions first.
      Computational rigor throughout.
    </h2>
  </div>
  <div>
  <h3>Scientific leadership</h3>
  <p>
    Founded by Cynthia Soto-Cardinault, PhD,
    Arkhe Multiomics is a scientist-led consultancy
    helping research teams and biotechnology companies
    address complex biological questions through
    computational biology and multiomics.
  </p>
    <p>
      We begin by understanding your scientific objectives,
      experimental context, and analytical challenges.
      This allows us to develop computational strategies
      tailored to your research needs.
    </p>
    <p>
      We prioritize methodological rigor, reproducibility,
      and biological interpretation to help you make
      informed research decisions and build upon your
      findings.
    </p>
    <p>
      We also offer specialized training to strengthen
      in-house bioinformatics expertise and support
      greater analytical independence.
    </p>
  <a class="arkhe-textlink"
    href="{{ '/about-founder/' | relative_url }}">
    Discover the scientific expertise behind Arkhe →
  </a>
  </div>

</section>

  <!-- 07 · Contact -->
  <section id="contact" class="arkhe-section arkhe-contact" aria-labelledby="arkhe-contact-title">
    <p class="arkhe-eyebrow">CONNECT WITH ARKHE</p>
    <h2 id="arkhe-contact-title">Let's advance your research or training goals.</h2>
    <p>Tell us about your scientific questions, datasets, training needs, or collaboration proposal. We can explore the next steps together.</p>
    <a class="arkhe-button" href="mailto:elarkhe@gmail.com?subject=Arkhe%20Multiomics%20inquiry">Contact Arkhe <span aria-hidden="true">↗</span></a>
    <p class="arkhe-note">Mexico · Remote collaboration</p>
  </section>

  <footer class="arkhe-footer"><span>© 2026 Arkhe Multiomics</span><span>Founded by Cynthia S. Cardinault, PhD</span></footer>
</div>

{% include cal-embed.html %}

