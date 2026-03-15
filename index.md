---
layout: default
title: About
---

<div class="profile">
  <img src="/assets/img/profile.jpg" alt="Nanum Jeon" class="profile-photo">
  <div class="profile-info">
    <h1>Nanum Jeon</h1>
    <p class="subtitle">Ph.D. Candidate in Sociology, UCLA</p>
    <p class="subtitle">M.S. in Statistics and Data Science</p>
    <div class="social-links">
      <a href="mailto:njeon@g.ucla.edu">Email</a>
      <a href="https://scholar.google.com/citations?user=orZkbI8AAAAJ&hl=en&oi=ao" target="_blank">Google Scholar</a>
      <a href="https://www.linkedin.com/in/nanum-jeon/" target="_blank">LinkedIn</a>
      <a href="https://github.com/nanum-jeon" target="_blank">GitHub</a>
    </div>
  </div>
</div>

<section id="welcome" class="nj-hero">
<div class="nj-container">
  <h1>Welcome!</h1>

  <p class="nj-intro">
I am a Ph.D. candidate in Sociology at UCLA, with concurrent M.S. training in Statistics and Data Science.
My research examines <strong>life-course inequality</strong> in work and family using <strong>causal inference and machine learning</strong> methods.
 My work has been recognized with competitive fellowships and awards, including the Kwanjeong Overseas Scholarship (2019–2024), multiple UCLA fellowships, and an Honorable Mention for the American Sociological Association (ASA) Student Paper Award (2025).
  </p>

<div style="margin: 3rem 0;"></div>


    <!-- Updates + Archive Accordion -->
    <div id="updates-widget" class="updates">
      <details class="updates-section" open>
        <summary>
          <h3 style="margin:0; color:#2774AE;">📢 <strong>Recent updates</strong></h3>
        </summary>
        <ul id="updates-list">
        <li data-date="2026-02-19">
            <strong>February 19, 2026 –</strong> Published a new paper titled <a href="https://doi.org/10.1007/s11577-026-01053-0">Causal Machine Learning: A Deductive–Inductive Framework for Sociological Research</a> in the <em>Cologne Journal of Sociology and Social Psychology</em>.
            </li>
         <li data-date="2025-11-12">
            <strong>November 11–12, 2025 –</strong> Participated in the <a href="https://datascience.stanford.edu/programs/rising-stars-data-science"> Rising Stars in Data Science Workshop,
  </a>Stanford University. </li>

           <li data-date="2025-09-18">
            <strong>September 18, 2025 –</strong> Invited to give a talk titled "Trajectory-Based Causal Inference: Integrating Sequence Analysis, Clustering, and G-Computation" at the Webinar Series of the Sequence Analysis Association.
          </li>


        </ul>
      </details>

<div style="margin: 2rem 0;"></div>
      <details class="updates-section">
        <summary>
          <h3 style="margin:0; color:#2774AE;">🗂️ <strong>Archive</strong> <span style="font-size: 0.7em; color: #666; font-weight: normal;">(click to view)</span></h3>
        </summary>
        <ul id="archive-list">
                <li data-date="2025-08-12">
            <strong>August 8–12, 2025 –</strong> Organized two sessions on work and family, and gave an oral presentation on trajectory stratification at the Annual Meeting of the American Sociological Association (ASA), Chicago.
          </li>
            <li data-date="2025-08-07">
            <strong>August 4–7, 2025 –</strong> Helped organize the RC28 Conference at UCLA.
          </li>
          <li data-date="2025-07-04">
            <strong>July 3–4, 2025 –</strong> Gave an invited lecture, <em>Machine Learning for Causal Inference: A Two-Part Introduction to G-Computation</em>, for Yonsei University's Department of Sociology.
          </li>
          <li data-date="2025-06-01">
            <strong>June–August 2025 –</strong> Visiting the Max Planck Institute for Demographic Research to work on machine learning approaches to life course analysis.
          </li>
          <li data-date="2025-05-17">
            <strong>May 17, 2025 –</strong> Presented ongoing work on deep learning and g-computation at the ASA Mid-Year Methodology Conference (University of Pennsylvania).
          </li>
          <li data-date="2025-05-06">
            <strong>May 6, 2025 –</strong> Received an Honorable Mention for the 2025 ASA Religion Section Student Paper Award.
          </li>
        </ul>
      </details>
    </div>
  </div>
</section>

<style>
  /* ---- Spacing scale ---- */
  :root {
    --space-0: 0;
    --space-1: .5rem;
    --space-2: 1rem;
    --space-3: 1.5rem;
    --space-4: 2rem;
    --space-5: 3rem;
    --border: #e6e6e6;
    --ucla-blue: #2774AE;
  }

  /* Base layout */
  .nj-hero       { padding: var(--space-4) var(--space-2); }
  .nj-container  { max-width: 1200px; margin: 0 auto; }
  .nj-intro      { line-height: 1.7; margin: 0 0 var(--space-3); }

  /* Consistent vertical rhythm */
  h1,h2,h3,h4,h5,h6 { color: var(--ucla-blue); font-weight: 700; line-height: 1.25; }
  h1 { margin: 0 0 var(--space-3); }
  h2 { margin: var(--space-3) 0 var(--space-2); }
  h3 { margin: var(--space-3) 0 var(--space-2); }

  p { margin: 0 0 var(--space-2); }
/* restore browser-like indentation */
ul {
  margin: 0 0 var(--space-2) 0;  /* bottom margin only */
  padding-left: 1.2rem;          /* indent bullets */
}

li {
  margin: 0 0 .4rem;             /* space between items */
}


  /* Card grid */
  .nj-pillars {
    display: grid; gap: var(--space-2);
    grid-template-columns: repeat(auto-fit, minmax(160px, 1fr));
    margin-top: var(--space-4);
  }
  .nj-card {
  padding: var(--space-2);
  border: 1px solid var(--border);
  border-radius: 5px;
  background: #fff;
  text-align: center;
}

  .nj-card p:last-child { margin-bottom: 0; }
  /* Kill extra bottom margin on the last paragraph in Publications */
  .nj-pubs p:last-child { margin-bottom: 0; }


  /* Section spacing */
  .nj-projects, .nj-pubs, .nj-market, .updates { margin-top: var(--space-4); }
  .nj-projects ul, .updates ul { margin: var(--space-1) 0 0 1.5rem; }

  /* Updates / details */
  .updates-section summary { cursor: pointer; list-style: none; }
  .updates-section summary::-webkit-details-marker { display: none; }
  .updates-section h3 { margin: 0; } /* keep summary headings tight */

 /* UCLA-blue hyperlinks */
a {
  color: var(--ucla-blue);
  text-decoration: underline;
  text-underline-offset: 2px;
}
a:visited {
  color: var(--ucla-blue); /* same color visited */
}
a:hover {
  text-decoration-thickness: 2px;
  text-underline-offset: 3px;
}
a:focus-visible {
  outline: 2px solid var(--ucla-blue);
  outline-offset: 2px;
}

  /* Remove former per-section link overrides so all links look consistent */
  .nj-market a { text-decoration: underline; } /* keep underline but no color override */

  /* Small helper */
  .archive-note { font-size: .85em; color: #666; font-weight: 400; }
</style>
