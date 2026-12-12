---
layout: archive
permalink: /
description: >-
  Marvin Fritz is a tenure-track Professor at the University of Vienna. His research
  concerns nonlinear and fractional partial differential equations,
  structure-preserving numerical methods, control, and mathematical models in the
  life sciences.
author_profile: true
classes: wide
---

<section id="about" class="site-intro" aria-labelledby="about-heading">
  <p class="eyebrow">Partial differential equations · Numerical analysis · Mathematical modeling</p>
  <h1 id="about-heading" class="visually-hidden">Marvin Fritz</h1>

  <nav class="section-nav" aria-label="On this page">
    <a href="#research">Research</a>
    <span aria-hidden="true">·</span>
    <a href="#meet">Upcoming talks</a>
    <span aria-hidden="true">·</span>
    <a href="#publications">Publications</a>
  </nav>
</section>

<section id="research" class="one-page-section" aria-labelledby="research-heading">
  <h2 id="research-heading">Selected research questions</h2>

  <article class="research-area">
    <div class="research-area__text">
      <h3>What makes a tissue model form fingers?</h3>
      <p>
        In a phase-field model of a digit-forming organoid, a nearly circular
        patch of cells can develop finger-like protrusions. In my simulations,
        increasing the strength of outward traction brings about this transition.
        I use a finite element method that conserves mass and satisfies a discrete
        energy inequality as the interface changes shape.
      </p>
      <p class="research-keywords">Phase-field models · Morphogenesis · Structure-preserving discretization</p>
      {% include research-references.html topic="digit-morphogenesis" %}
    </div>
    <figure class="research-figure">
      <a href="https://arxiv.org/html/2606.12574v1#S4.F1">
        <img src="{{ '/assets/images/traction-comparison.png' | relative_url }}"
             width="324" height="104"
             alt="At the same time step, a round patch develops short protrusions and then long radial arms as traction increases."
             loading="lazy" decoding="async">
      </a>
      <figcaption>Three simulations at time step 60. Traction strength η increases from left to right (0, 0.75, 1).</figcaption>
    </figure>
  </article>

  <article class="research-area">
    <div class="research-area__text">
      <h3>Can a gradient flow gain energy?</h3>
      <p>
        A classical gradient flow moves downhill in energy. What happens when its
        motion also depends on its past? I constructed a time-fractional gradient
        flow whose energy rises for part of its trajectory. In related work, we
        showed how to include memory in the energy itself and recover a
        dissipation law.
      </p>
      <p class="research-keywords">Fractional equations · Gradient flows · Memory effects</p>
      {% include research-references.html topic="gradient-flows" %}
    </div>
    <figure class="research-figure">
      <a href="#pub-a-semiconvex-counterexample-to-energy-monotonicity-for-time-fractional-gradient-flows">
        <img src="{{ '/assets/images/energy-derivative.png' | relative_url }}"
             width="1076" height="730"
             alt="The energy derivative starts below zero, rises above it near time 0.34 and falls below it again near 0.66."
             loading="lazy" decoding="async">
      </a>
      <figcaption>The energy increases while its derivative lies above zero.</figcaption>
    </figure>
  </article>

  <article class="research-area" id="feedback-stabilization">
    <div class="research-area__text">
      <h3>How much feedback does it take to stabilize a pattern?</h3>
      <p>
        Suppose a phase boundary drifts away from a prescribed trajectory. Can
        finitely many measurements and actuators bring it back? For the
        Cahn–Hilliard equation, we give a condition on the feedback that makes
        the tracking error decay exponentially. The same estimate carries over
        to the discretized equation.
      </p>
      <p class="research-keywords">Feedback control · Stabilization · Numerical analysis</p>
      {% include research-references.html topic="feedback-stabilization" %}
    </div>
    <figure class="research-figure">
      <div class="feedback-snapshots">
        <span>
          <img src="{{ '/assets/images/feedback-t0.png' | relative_url }}" width="132" height="132"
               alt="A sharp vertical interface separates the blue and red phases." loading="lazy" decoding="async">
          <i>t</i> = 0
        </span>
        <span>
          <img src="{{ '/assets/images/feedback-t005.png' | relative_url }}" width="132" height="132"
               alt="The left half is now turquoise and the right half orange. The contrast has weakened." loading="lazy" decoding="async">
          <i>t</i> = 0.05
        </span>
        <span>
          <img src="{{ '/assets/images/feedback-t1.png' | relative_url }}" width="132" height="132"
               alt="The field is uniformly green and the interface is no longer visible." loading="lazy" decoding="async">
          <i>t</i> = 1
        </span>
      </div>
      <figcaption>
        With 16 point actuators and feedback gain λ = 25, the phase field approaches
        the uniform target <i>y</i> = 0 (green).
        <a href="https://arxiv.org/html/2504.21150v1/x3.png">Full Figure 3</a>
      </figcaption>
    </figure>
  </article>

  <article class="research-area" id="tumor-vasculature">
    <div class="research-area__text">
      <h3>How do a tumor and its blood supply grow together?</h3>
      <p>
        When tumor cells run short of oxygen, they release signals that guide new
        blood vessels toward them. We model the tumor as a three-dimensional
        phase field and the vessels as a network of one-dimensional branches.
        In our simulations, new branches change where nutrients reach the tissue,
        and the tumor grows toward those sources.
      </p>
      <p class="research-keywords">Mathematical oncology · Angiogenesis · Mixed-dimensional models</p>
      {% include research-references.html topic="tumor-vasculature" %}
    </div>
    <figure class="research-figure">
      <a href="#pub-tumor-evolution">
        <img src="{{ '/assets/images/modeling2.png' | relative_url }}"
             width="1151" height="1113"
             alt="Branching blood vessels surround and cross a three-dimensional tumor mass."
             loading="lazy" decoding="async">
      </a>
      <figcaption>In the model, nutrients pass from the vessel network into the surrounding tissue.</figcaption>
    </figure>
  </article>

  <article class="research-area" id="structure-preserving-discretizations">
    <div class="research-area__text">
      <h3>Is a small numerical error enough?</h3>
      <p>
        The Cahn–Hilliard equation conserves mass and dissipates free energy.
        I study how to preserve both properties at every time step. In our work
        on high-order finite elements, we showed that a method can converge at
        the expected rate and conserve mass exactly, yet introduce a defect in
        the energy balance.
      </p>
      <p class="research-keywords">Structure-preserving discretizations · Mass conservation · Energy dissipation</p>
      {% include research-references.html topic="structure-preserving-discretizations" %}
    </div>
    <figure class="research-figure">
      <a href="https://arxiv.org/html/2602.08791v1#Ch0.F2">
        <img src="{{ '/assets/images/phase-separation-energy.png' | relative_url }}"
             width="600" height="450"
             alt="Energy falls fastest in the Cahn–Hilliard–Darcy model (orange). The blue and green curves nearly coincide."
             loading="lazy" decoding="async">
      </a>
      <figcaption>In these three simulations of phase separation, energy decreases at different rates while mass stays constant to machine precision.</figcaption>
    </figure>
  </article>
</section>

<section id="meet" class="one-page-section" aria-labelledby="meet-heading">
  <h2 id="meet-heading">Upcoming talks</h2>

  <div class="upcoming-events">    
    <article class="upcoming-event">
      <time datetime="2027-03-08">8–12 March 2027</time>
      <div>
        <h3>
          <a href="https://jahrestagung.gamm.org/joint-annual-meeting-2027/joint-annual-meeting/">
             Joint Annual Meeting of GAMM and DMV
          </a>
        </h3>
        <p>Ulm, Germany</p>
      </div>
    </article>

    <article class="upcoming-event">
      <time datetime="2027-07-05">5–9 July 2027</time>
      <div>
        <h3>
          <a href="https://icosahom2027.org/">
            (Maybe) 16th International Conference on Spectral and High Order Methods
          </a>
        </h3>
        <p>Milan, Italy</p>
      </div>
    </article>
  </div>
</section>

<section id="publications" class="one-page-section" aria-labelledby="preprints-heading">
  <h2 id="preprints-heading">Preprints</h2>
  <div class="publication-list" role="list" aria-label="Preprints by Marvin Fritz">
  {% include publication-list.html category="preprint" %}
  </div>
</section>

<section id="refereed-articles" class="one-page-section publication-section--continuation" aria-labelledby="articles-heading">
  <h2 id="articles-heading">Refereed articles</h2>
  <div class="publication-list" role="list" aria-label="Refereed articles by Marvin Fritz">
  {% include publication-list.html category="article" %}
  </div>
</section>

<p class="back-to-top"><a href="#about">Back to top ↑</a></p>

