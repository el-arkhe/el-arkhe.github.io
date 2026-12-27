---
layout: default
title: Inicio
lang: es
permalink: /es/
description: >-
  Consultoría bioinformática, colaboraciones científicas y formación
  especializada en single-cell, transcriptómica espacial e integración
  multiómica para equipos de investigación, instituciones académicas y
  empresas de biotecnología.
nav_exclude: true
---

<div class="arkhe-home arkhe-v2">
  <header class="arkhe-top">
    <a class="arkhe-wordmark"
       href="{{ '/es/' | relative_url }}"
       aria-label="Inicio de Arkhe Multiomics">
      <img src="{{ '/assets/images/arkhe-wordmark.png' | relative_url }}"
           alt="ARKHE" width="182" height="42">
      <span>MULTIOMICS</span>
    </a>

  <nav aria-label="Navegación principal">
    <a href="#consulting">Consultoría</a>
    <a href="#institutional">Alianzas académicas</a>
    <a href="#expertise">Especialidades</a>
    <a href="#news-events">Noticias y eventos</a>
    <a href="#about">Acerca de</a>
    <a href="#contact">Contacto</a>
  </nav>

  {% include arkhe-language-switcher.html %}

  </header>

<!-- 01 · Hero -->
  <section class="arkhe-hero" id="home" aria-labelledby="arkhe-hero-title">
    <p class="arkhe-eyebrow">
      INVESTIGACIÓN TRASLACIONAL · FORMACIÓN ACADÉMICA
    </p>
    <h1 id="arkhe-hero-title">
      Consultoría en Biología Computacional y Multiómica
    </h1>
    <p>
      Arkhe Multiomics ofrece consultoría bioinformática dirigida por
      científicos para instituciones de investigación y empresas de
      biotecnología, con especialidad en análisis single-cell,
      transcriptómica, epigenómica e integración multiómica.
    </p>
    <p>
      Ayudamos a equipos de investigación a transformar datos biológicos
      complejos en conocimiento científico relevante mediante análisis
      reproducibles, interpretación experta y formación especializada.
    </p>
    <div class="arkhe-actions">
      <a class="arkhe-button" href="#consulting">
        Explorar servicios de investigación
        <span aria-hidden="true">↗</span>
      </a>
      <a class="arkhe-button arkhe-button-pink"
         href="#institutional">
        Alianzas académicas
        <span aria-hidden="true">↗</span>
      </a>
    </div>
    <p>
      Cuéntanos sobre tu proyecto de investigación, tus necesidades
      de análisis bioinformático o formación académica.
      Exploraremos cómo Arkhe puede contribuir a tus objetivos.
    </p>
<button type="button"
        class="arkhe-button arkhe-booking-btn"
        data-cal-link="arkhe-multiomics/reunion-exploratoria"
        data-cal-namespace="reunion-exploratoria"
        data-cal-config='{"layout":"month_view","useSlotsViewOnSmallScreen":"false"}'>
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
      Agenda una reunión inicial →
    </button>
    <p class="arkhe-booking-note">
      30 minutos · En línea · Sin costo
    </p>
        <a class="arkhe-textlink" href="mailto:elarkhe@gmail.com?subject=Contact%20inquiry">
      Si prefieres escriíbenos →
    </a>
  </section>

<!-- 02 · Investigación traslacional: tres servicios -->
  <section id="consulting" class="arkhe-section" aria-labelledby="arkhe-consulting-title">
    <p class="arkhe-eyebrow">INVESTIGACIÓN TRASLACIONAL</p>
    <h2 id="arkhe-consulting-title">
      Bioinformática para equipos de investigación
    </h2>
    <p class="arkhe-section-intro">
      Ayudamos a equipos de investigación académica y empresas de biotecnología a resolver desafíos computacionales,
      desarrollar autonomía técnica y avanzar en proyectos colaborativos
      mediante análisis multi-ómicos rigurosos y reproducibles.
    </p>
    <div class="arkhe-grid arkhe-grid-2">
      <article class="arkhe-card">
        <span class="arkhe-number">01 · RESOLVER</span>
        <h3>Consultoría bioinformática</h3>
        <p>
          Proyectos de análisis con alcance definido (scRNA-seq, snRNA-seq,
          snATAC-seq, multiome), entregados por etapas con presupuesto
          acordado, además de resolución de problemas e interpretación
          biológica para desafíos específicos de investigación.
        </p>
      </article>
      <article class="arkhe-card">
        <span class="arkhe-number">02 · DESARROLLAR CAPACIDADES</span>
        <h3>Capacitación para equipos de investigación</h3>
        <p>
          Formación práctica orientada a proyectos que permite a los equipos
          ejecutar, interpretar y reproducir análisis bioinformáticos
          de manera independiente.
        </p>
      </article>
      <article class="arkhe-card">
        <span class="arkhe-number">03 · COLABORAR</span>
        <h3>Colaboraciones científicas</h3>
        <p>
          Proyectos de investigación colaborativos que integran experiencia
          computacional, interpretación biológica, flujos de trabajo
          reproducibles y transferencia de conocimiento.
        </p>
      </article>
    </div>
    <p class="arkhe-note">
      <strong>Nuestro valor agregado:</strong>
      Entornos reproducibles y reejecutables · Transferencia de conocimiento verificable ·
      Interpretación biológica · Cada resultado trazable a su fuente ·
      Atención en español e inglés
    </p>
    <p class="arkhe-note">
      <strong>Servicios opcionales:</strong>
      Sesiones de transferencia de conocimiento · Configuración en Nextflow
      de pasos seleccionados del análisis · Shiny app acotada para explorar
      los resultados del proyecto. El alcance se acuerda al inicio de cada proyecto.
    </p>
    <div class="arkhe-actions">
      <a class="arkhe-button" href="mailto:elarkhe@gmail.com?subject=Consulta%20de%20proyecto">Conversemos sobre tu proyecto <span aria-hidden="true">↗</span></a>
    </div>
  </section>


<!-- 03 · Arkhe Institucional: dos modelos de formación -->
  <section id="institutional" class="arkhe-section arkhe-soft"
          aria-labelledby="arkhe-institutional-title">
    <p class="arkhe-eyebrow">ARKHE INSTITUCIONAL</p>
    <h2 id="arkhe-institutional-title">
      Formación académica y alianzas institucionales
    </h2>
    <p class="arkhe-section-intro">
      Formación especializada en multi-ómica para coordinadores de
      programas académicos, posgrados y educación continua.
      Ofrecemos dos modalidades para incorporar los cursos de Arkhe
      a tu institución.
    </p>
    <div class="arkhe-grid arkhe-grid-2">
      <article class="arkhe-card">
        <span class="arkhe-number">01 · GESTIÓN INTEGRAL</span>
        <h3>
          <a href="{{ '/hands-on-workshops/' | relative_url }}">
            Cursos inmersivos →
          </a>
        </h3>
        <p>
          Cursos asincrónicos alojados en la plataforma de Arkhe,
          que incluyen licencias de acceso, soporte técnico y académico,
          mantenimiento anual y gestión de calificaciones.
        </p>
      </article>
      <article class="arkhe-card">
        <span class="arkhe-number">02 · AUTOGESTIÓN INSTITUCIONAL</span>
        <h3>
          <a href="{{ '/specialized-learning-pathways/' | relative_url }}">
            Contenidos educativos especializados →
          </a>
        </h3>
        <p>
          Contenidos educativos especializados para integrar en el
          entorno de aprendizaje de tu institución. Tu equipo
          administra la impartición de los cursos, el acompañamiento
          a estudiantes, las evaluaciones y la gestión académica.
        </p>
      </article>
  </div>
    <p class="arkhe-note">
      <strong>Contenidos disponibles en español.</strong>
    </p>
    <p class="arkhe-note">
      Áreas temáticas: scRNA-seq · scATAC-seq · Integración multi-ómica ·
      Transcriptómica espacial
    </p>
  </section>

<!-- 04 · Especialidades técnicas -->
  <section id="expertise" class="arkhe-section" aria-labelledby="arkhe-expertise-title">

  <p class="arkhe-eyebrow">ESPECIALIDADES TÉCNICAS</p>
  <h2 id="arkhe-expertise-title">Tecnologías ómicas</h2>

  <div class="arkhe-expertise">
    <article class="arkhe-tech-card">
      <img src="{{ '/assets/images/omics/scrna-seq.webp' | relative_url }}"
           alt="Poblaciones celulares identificadas mediante single-cell RNA-seq"
           loading="lazy">
      <div class="arkhe-tech-content">
        <h3>Single-cell RNA-seq</h3>
        <p>
          Identificación de poblaciones celulares, expresión diferencial,
          anotación celular y heterogeneidad transcripcional.
        </p>
      </div>
    </article>
    <article class="arkhe-tech-card">
      <img src="{{ '/assets/images/omics/scatac-seq.webp' | relative_url }}"
           alt="Accesibilidad de la cromatina y elementos reguladores"
           loading="lazy">
      <div class="arkhe-tech-content">
        <h3>Single-cell ATAC-seq</h3>
        <p>
          Accesibilidad de la cromatina, elementos reguladores
          y análisis de motivos de unión.
        </p>
      </div>
    </article>
    <article class="arkhe-tech-card">
      <img src="{{ '/assets/images/omics/spatial-transcriptomics.webp' | relative_url }}"
           alt="Visualización de la expresión génica en el contexto espacial de un tejido"
           loading="lazy">
      <div class="arkhe-tech-content">
        <h3>Transcriptómica espacial</h3>
        <p>
          Dominios espaciales, organización tisular y
          mapeo de tipos celulares.
        </p>
      </div>
    </article>
    <article class="arkhe-tech-card">
      <img src="{{ '/assets/images/omics/multiomics.webp' | relative_url }}"
           alt="Integración de datos transcriptómicos y epigenómicos"
           loading="lazy">
      <div class="arkhe-tech-content">
        <h3>Integración multi-ómica</h3>
        <p>
          Análisis integrados de expresión de RNA,
          accesibilidad de la cromatina y datos espaciales.
        </p>
      </div>
    </article>
    <article class="arkhe-tech-card">
      <img src="{{ '/assets/images/omics/bulk-rnaseq.webp' | relative_url }}"
           alt="Análisis de expresión génica mediante bulk RNA-seq"
           loading="lazy">
      <div class="arkhe-tech-content">
        <h3>Bulk RNA-seq</h3>
        <p>
          Cuantificación de la expresión génica,
          análisis de expresión diferencial e
          interpretación funcional.
        </p>
      </div>
    </article>

  </div>

  <p class="arkhe-note">
    El alcance y los entregables de cada proyecto se definen
    de acuerdo con las preguntas científicas, el diseño
    experimental y los datos disponibles.
  </p>
  </section>

<!-- 05 · Noticias y eventos -->
  <section id="news-events" class="arkhe-section arkhe-events"
         aria-labelledby="arkhe-events-title">
    <p class="arkhe-eyebrow">ÚLTIMAS NOVEDADES</p>
    <h2 id="arkhe-events-title">Noticias y eventos</h2>
    <p>
      Descubre nuestros próximos cursos, talleres, seminarios web
      y actividades científicas.
    </p>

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
                {{ event.category | escape }} ·
                {{ event.date | date: "%d/%m/%Y" }}
              </p>

              <h3>{{ event.title_es | default: event.title | escape }}</h3>

              {% if event.collaborator %}
                <p>En colaboración con {{ event.collaborator | escape }}</p>
              {% endif %}

              <p>
                {% if event.excerpt_es %}
                  {{ event.excerpt_es | strip_html | truncatewords: 25 }}
                {% else %}
                  {{ event.excerpt | strip_html | truncatewords: 25 }}
                {% endif %}
              </p>

              {% if event.registration_status == "open" %}
                <p><strong>Inscripciones abiertas</strong></p>
              {% else %}
                <p><strong>Próximamente</strong></p>
              {% endif %}

              <a class="arkhe-textlink"
                 href="{{ event.url | relative_url }}">
                Ver evento →
              </a>

              {% if event.registration_status == "open" and event.registration_url != empty and event.registration_url != nil %}
                <a class="arkhe-textlink"
                   href="{{ event.registration_url }}"
                   target="_blank"
                   rel="noopener noreferrer">
                  Inscribirse →
                </a>
              {% endif %}
            </div>
          </article>
        {% endif %}
      {% endfor %}
    </div>

    {% if featured_count == 0 %}
      <p>
        Próximamente anunciaremos nuevos cursos, talleres
        y seminarios web.
      </p>
    {% endif %}
    
    <p class="arkhe-events-more">
      <a class="arkhe-textlink"
        href="{{ '/news-events/' | relative_url }}">
        Ver todas las noticias y eventos →
      </a>
    </p>
  </section>



<!-- 06 · Acerca de Arkhe -->
<section id="about"
         class="arkhe-section arkhe-about arkhe-soft"
         aria-labelledby="arkhe-about-title">
  <div>
    <p class="arkhe-eyebrow">ACERCA DE ARKHE</p>

    <h2 id="arkhe-about-title">
      Primero, la pregunta biológica.
      Rigor computacional en cada etapa.
    </h2>
  </div>
  <div>
    <h3>Liderazgo científico</h3>
    <p>
      Fundada por Cynthia Soto-Cardinault, PhD,
      Arkhe Multiomics es una consultoría de base
      científica que ayuda a equipos de investigación
      y empresas biotecnológicas a abordar preguntas
      biológicas complejas mediante la biología
      computacional y la multiómica.
    </p>
    <p>
      Partimos de la comprensión de tus objetivos
      científicos, el contexto experimental y los retos
      del análisis de datos para diseñar estrategias
      computacionales adaptadas a las necesidades
      de tu investigación.
    </p>
    <p>
      Priorizamos el rigor metodológico, la
      reproducibilidad y la interpretación biológica
      para facilitar la toma de decisiones científicas
      informadas y dar continuidad a tus hallazgos.
    </p>
    <p>
      También ofrecemos capacitación especializada
      para fortalecer las capacidades bioinformáticas
      de los equipos de investigación y fomentar
      su autonomía en el análisis de datos.
    </p>
    <a class="arkhe-textlink"
       href="{{ '/about-founder/' | relative_url }}">
      Conoce la experiencia científica detrás de Arkhe →
    </a>
  </div>

</section>

<!-- 07 · Contacto -->
  <section id="contact" class="arkhe-section arkhe-contact"
          aria-labelledby="arkhe-contact-title">

    <p class="arkhe-eyebrow">CONECTA CON ARKHE</p>

    <h2 id="arkhe-contact-title">
      Impulsemos tus objetivos de investigación o formación.
    </h2>

    <p>
      Cuéntanos sobre tus preguntas científicas, conjuntos de datos,
      necesidades de capacitación o propuestas de colaboración.
      Podemos explorar juntos los siguientes pasos.
    </p>

    <a class="arkhe-button"
      href="mailto:elarkhe@gmail.com?subject=Consulta%20Arkhe%20Multiomics">
      Contactar a Arkhe
      <span aria-hidden="true">↗</span>
    </a>

    <p class="arkhe-note">
      México · Colaboración remota
    </p>

  </section>

  <footer class="arkhe-footer">
    <span>© 2026 Arkhe Multiomics</span>
    <span>Fundado por Cynthia S. Cardinault, PhD</span>
  </footer>

</div>

{% include cal-embed-sp.html %}

