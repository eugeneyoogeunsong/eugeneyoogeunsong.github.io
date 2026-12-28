---
layout: about
title: About
permalink: /
subtitle: >
  PhD Researcher in <a href='https://www.imperial.ac.uk/physics/'>Physics at Imperial College London</a> ·
  Neutrinos (<a href='https://www.dunescience.org/'>DUNE</a> · <a href='https://novaexperiment.fnal.gov/'>NOvA</a>) ·
  Machine Learning (ML) · Quantum Computing · Quantitative (Finance) Research · Computational Fluid Dynamics (CFD)

profile:
  align: right
  image: prof_pic.jpg
  image_circular: false
  more_info: >
    <p>Imperial College London,</p>
    <p>South Kensington, London SW7 2AZ, United Kingdom</p>

selected_papers: true
social: true

announcements:
  enabled: true
  scrollable: true
  limit: 6

latest_posts:
  enabled: false
  scrollable: true
  limit: 3
---

<style>
  .profile figure { position: relative; margin: 0; }

  /* Widen the profile column so the slideshow renders larger. The frame is
     width:100% of .profile, which the gem layout sizes to ~233px, leaving zero
     slack — so the only way to grow the picture is to grow its column. .profile
     is float-right, so the body text simply reflows around the wider box; no
     layout surgery needed.
     Desktop only: below 768px the layout stacks the profile above the text and
     a fixed width would fight that. max-width keeps it sane on odd viewports. */
  @media (min-width: 768px) {
    .profile {
      width: 300px;
      max-width: 38%;
    }
  }

  /* Affiliation marks, placed immediately after the opening paragraph. That
     paragraph names Imperial, the HEP group, DUNE, NOvA and Fermilab, so the
     logos land as confirmation of a claim just made rather than as a banner
     preceding it. The caption is dropped (passing `logos` explicitly suppresses
     it) because its three links all appear in the paragraph directly above.

     It sits in the ~580px of column left beside the float-right portrait. Four
     210px plates need 888px, so left alone they break 3 + 1 and orphan
     Singularity. Capping the row at two plates forces a 2x2 block whose height
     sits level with the portrait. Below 768px the portrait stops floating and
     the plates are 164px, so two per row still fits and the block stays square.

     ⚠️  This cap is 2 x .affil-item width + the 1rem row gap. It MUST be
     recalculated whenever the plate width changes in _includes/affiliations.liquid
     - at 200px plates this read 416px, and leaving it there after the plates grew
     to 210px silently collapsed the block to one plate per row. */
  .affil-lede .affil {
    margin: 1.25rem 0 1.6rem;
  }
  .affil-lede .affil-row {
    max-width: 438px; /* 2 x 210 + 1rem gap, + 2px so an exact fit cannot round the wrong way */
  }
  #headshot-slideshow {
    position: relative;
    width: 100%;
    aspect-ratio: 3 / 4;
    overflow: hidden;
    border-radius: 6px;
    box-shadow: 0 2px 5px rgba(0, 0, 0, 0.16), 0 2px 10px rgba(0, 0, 0, 0.12);
    background: var(--global-card-bg-color);
  }
  #headshot-slideshow img {
    position: absolute;
    inset: 0;
    width: 100%;
    height: 100%;
    object-fit: cover;
    object-position: 50% 22%;
    opacity: 0;
    transition: opacity 1.4s ease-in-out;
  }
  #headshot-slideshow img.is-active { opacity: 1; }
  a#headshot-slideshow { display: block; cursor: pointer; }
  a#headshot-slideshow::after {
    content: "See more →";
    position: absolute;
    left: 0; right: 0; bottom: 0;
    padding: 0.5rem 0.7rem;
    font-size: 0.75rem;
    color: #fff;
    background: linear-gradient(transparent, rgba(0, 0, 0, 0.65));
    opacity: 0;
    transition: opacity 0.2s ease;
    z-index: 2;
  }
  a#headshot-slideshow:hover::after { opacity: 1; }
  #headshot-dots {
    display: flex;
    justify-content: center;
    gap: 6px;
    margin-top: 10px;
  }
  #headshot-dots button {
    width: 7px; height: 7px;
    padding: 0; border: 0; border-radius: 50%;
    background: var(--global-divider-color);
    cursor: pointer;
    transition: background 0.3s ease;
  }
  #headshot-dots button.is-active { background: var(--global-theme-color); }
  /* Reduced motion: shorten the fade rather than remove it. The guidance targets
     movement that can cause vestibular discomfort (parallax, sliding, zooming);
     a plain opacity cross-fade moves nothing. Killing it outright meant anyone
     with the OS setting on saw hard cuts, which looks broken rather than calm. */
  @media (prefers-reduced-motion: reduce) {
    #headshot-slideshow img { transition: opacity 0.5s linear; }
  }
</style>

<script>
  (function () {
    var mount = document.querySelector(".profile figure") || document.querySelector(".profile");
    if (!mount) return;

    // Display order, not file order: denim first, suit third. All five photos,
    // each once. The dots below are generated from this array.
    var sources = ["01", "04", "05", "02", "03"].map(function (n) {
      return "{{ '/assets/img/profile/' | relative_url }}" + n + ".jpg";
    });

    var stage = document.createElement("a");
    stage.id = "headshot-slideshow";
    stage.href = "{{ '/pictures/' | relative_url }}";
    stage.title = "See more photos";
    sources.forEach(function (src, i) {
      var img = document.createElement("img");
      img.src = src;
      img.alt = "Yoogeun Song";
      img.loading = i === 0 ? "eager" : "lazy";
      if (i === 0) img.className = "is-active";
      stage.appendChild(img);
    });

    var dots = document.createElement("div");
    dots.id = "headshot-dots";
    sources.forEach(function (_, i) {
      var b = document.createElement("button");
      b.type = "button";
      b.setAttribute("aria-label", "Show photo " + (i + 1));
      if (i === 0) b.className = "is-active";
      b.addEventListener("click", function () { show(i); });
      dots.appendChild(b);
    });

    mount.innerHTML = "";
    mount.appendChild(stage);
    mount.appendChild(dots);

    var slides = stage.querySelectorAll("img");
    var pips = dots.querySelectorAll("button");
    var current = 0;
    var timer = null;

    function show(i) {
      slides[current].classList.remove("is-active");
      pips[current].classList.remove("is-active");
      current = (i + slides.length) % slides.length;
      slides[current].classList.add("is-active");
      pips[current].classList.add("is-active");
      restart();
    }

    function restart() {
      if (timer) clearInterval(timer);
      // Dwell time per slide. This is the "advancing too fast" knob, distinct
      // from the CSS fade duration below: 6s holds each photo long enough to
      // actually look at it without the frame feeling stalled.
      timer = setInterval(function () { show(current + 1); }, 6000);
    }

    restart(); // the CSS already drops the fade under prefers-reduced-motion
  })();
</script>

I am a high-energy physicist at [**Imperial College London**](https://www.imperial.ac.uk/high-energy-physics/people/), working on neutrino physics with the [**Imperial Physics of Particles community**](https://www.imperial.ac.uk/physics/research/communities/physics-of-particles/) (formerly known as the [Imperial High Energy Physics group](https://www.imperial.ac.uk/high-energy-physics/), IC HEP) on the [DUNE](https://www.dunescience.org/) (Deep Underground Neutrino Experiment) and [NOvA](https://novaexperiment.fnal.gov/) (NuMI Off-axis $$\nu_e$$ Appearance) collaborations, under [Dr Linda Cremonesi](https://profiles.imperial.ac.uk/l.cremonesi). Both are [Fermilab](https://www.fnal.gov/)'s flagship American neutrino experiments; Fermilab is the United States' national laboratory for particle physics, supported principally by the [Department of Energy](https://www.energy.gov/science/office-science). On NOvA my role is a variety of physics analysis. My work sits at the point where physical modelling, machine learning and statistical inference stop being separate disciplines and start being one problem: **inference under uncertainty**.

<div class="affil-lede">{% include affiliations.liquid logos="imperial,dune,nova,singularity" %}</div>

That framing is also my history: I [enrolled at university to study physics](/cv/) at **age 7**, finished the [Bachelor's degree](https://yoogeunsong.com/cv/#awards) at **age 11**, and published my first first-author paper in [_MNRAS Letters_](https://academic.oup.com/mnrasl) at **age 19**. Since then I have worked across general relativity and early-universe cosmology, <a href="/projects/9_gamma/" class="plain-link">black hole magnetospheres</a> and <a href="/projects/7_kerr/" class="plain-link">Blandford–Znajek energy extraction</a>, <a href="/projects/6_sgra/" class="plain-link">general-relativistic magnetohydrodynamic (GRMHD) modelling of Sgr A\*</a>, <a href="/projects/3_atripinn/" class="plain-link">physics-informed neural networks for clinical electrophysiology</a>, and, at present, <a href="/projects/1_dune/" class="plain-link">neutrinos</a> and <a href="/projects/8_higgs/" class="plain-link">beyond-Standard-Model physics (or "new" physics)</a>. The range looks scattered from the outside. From the inside it is one method applied to different data.

From early 2023 to mid 2024, I was a visiting researcher at [UCL's Mullard Space Science Laboratory](https://www.ucl.ac.uk/mssl/), working on <a href="/projects/6_sgra/" class="plain-link">general-relativistic magnetohydrodynamic (GRMHD) modelling of Sgr A\*</a>.

From 2024 to 2025, at [Imperial](https://www.imperial.ac.uk/), I did projects on the <a href="/projects/8_higgs/" class="plain-link">Higgs boson as a portal to dark matter</a> and [AtriPINN](/projects/3_atripinn/). Alongside both I have been a member of Imperial's [Algorithmic Trading](https://algosoc.com/) and [Investment](https://investmentsoc.com/) societies, which is where the <a href="/projects/4_quant/" class="plain-link">independent quant practice</a> came from. [Imperial College London](https://www.imperial.ac.uk/) is ranked [**#2 globally**](https://www.imperial.ac.uk/about/introducing-imperial/league-tables/) in the [QS World University Rankings](https://www.topuniversities.com/universities/imperial-college-london) for three years in a row, from 2024-25 to 2026-27.

In 2026, four things occupy me. **First**, the <a href="/projects/" class="plain-link">neutrino physics</a>: a variety of physics analyses on [NOvA](https://yoogeunsong.com/projects/2_nova/), and systematics-aware machine learning (ML) reconstruction for the [DUNE](https://yoogeunsong.com/projects/1_dune/) <a href="https://atwork.dunescience.org/near-detector/" class="plain-link">Near Detector</a> (ND): the ND is not merely a control detector; it is the constraint engine that makes precision oscillation measurements possible. **Second**, [AtriPINN](/projects/3_atripinn/): physics-informed neural networks that map atrial fibrillation from grid electrograms in real time, at ~78 ms end-to-end latency and ~1.6 mm RMS localisation error. **Third**, a part-time <a href="/projects/5_singularity/" class="plain-link">quantum computing collaboration</a> with <a href="https://singularityquantum.com/" class="plain-link">Singularity Quantum</a>: quantum-accelerated computational fluid dynamics (CFD) for non-invasive cardiovascular diagnostics, where I work with their CFD engineers on augmenting and enhancing the CFD model, and on the hybrid layer around it: the physics-informed machinery that infers the boundary conditions and prepares what gets handed to the quantum kernel. In the second and third of these, my part is the technical and methodological one, and deliberately so: the governing equations, the numerics, the machine learning and the software engineering that turn a model into a working pipeline. The medicine belongs to my collaborators, and it is not what draws me; what draws me is that both are inverse problems with a physical law in the loop, which is the same thing that draws me to neutrinos. **Fourth**, [quantitative research](/projects/4_quant/). From October 2025 to August 2026 I ran an independent practice on alpha under non-stationary market dynamics, treated as a physics problem in signal and noise rather than a curve-fitting exercise. That work is now folded back into the same question the rest of my research asks.

Among those four, the first two sit on the Imperial side; the third and fourth sit outside it. The first three run in parallel, day to day. The fourth takes very little of my time now, though it is still running at the back of my mind. As of autumn 2026, my name is officially on the [Imperial HEP people page](https://www.imperial.ac.uk/high-energy-physics/people/), listed with the rest of the 2026 PhD cohort. [See more](https://www.linkedin.com/feed/update/urn:li:activity:7513273784129347584/)

I have been based in the **London** area in the UK since **2023**, and before that I spent time in Spain and the Netherlands for various collaborations. For now I want to continue living in Europe and to make it home here.
I care about building things that are reproducible, scalable, and principled, and I would rather re-examine a premise than optimise inside someone else's.
I always _trust the process_, and that habit carries directly into my research and all the other aspects of my life. If you are working on hard problems in neutrinos, in machine learning for physics, in quantum computing, or in markets, I would like to hear from you. Feel free to [reach out](/contact/)!

**Where to find me.** For the most up-to-date: **[LinkedIn](https://www.linkedin.com/in/yoogeunsong)** is where I am most active (**{{ site.linkedin_followers }} followers**), with **[Bluesky](https://bsky.app/profile/eugeneyoogeunsong.bsky.social)** next; most of my followers on both are based in Europe or the USA. Location-wise, I am physically in **London, UK (most of the year)**, or occasionally in the USA: **LA, California** or **Chicago, Illinois**; [get in touch](/contact/) when you are in town!

**A note on language.** This website is in English throughout: I am based in Europe and work across the UK and the USA, and English is the one language that reaches people from all continents.

---

## More about me

My name in Korean is **송유근**, and my pronouns are **he/him/his** (cisgender male; straight). I was born in **Seoul, Korea**, on **27 November 1997**. I hold citizenship of the <a href="https://www.henleyglobal.com/passport-index?countrycode=KR" class="plain-link">**Republic of Korea**</a>, and only that one, at least for now (this may change in the future).

From being celebrated in Korea as a prodigy for my [academic achievements](/media/) in my teens, to conducting cutting-edge research in Physics at [Imperial College London](https://www.imperial.ac.uk/), my journey presents a relentless drive to push the boundaries of science and technology, and to make an impact.

Early recognition positioned me to inspire others, and to highlight the importance of science education, or rather the absence of a complete system able to support the _hyper-gifted_ children it identifies. Today, as a Physics graduate researcher at [Imperial](https://www.imperial.ac.uk/), I am leveraging my multidisciplinary expertise in <a href="/projects/#Particle%20Physics/" class="plain-link">particle physics</a> and <a href="/projects/#Machine%20Learning/" class="plain-link">machine learning</a> to drive impactful global scientific advancements. In 2026 I work at the <a href="/projects/3_atripinn/" class="plain-link">intersection of physics, ML and bioengineering</a>. Also, for my PhD at Imperial, I started working on <a href="/research/#neutrinos-and-beyond-standard-model-bsm-physics/" class="plain-link">neutrino oscillations and interactions</a> this year (technically my second-ever PhD).

Outside physics I have built end-to-end <a href="/projects/4_quant/" class="plain-link">quantitative research</a> capability across futures, derivatives and equities: stochastic calculus and stochastic differential equation (SDE) modelling, alpha generation under non-stationary regimes, regime-shift detection that does not simply overfit the last regime, physics-inspired signal-and-noise separation, Bayesian inference and Monte Carlo for path-dependent problems, and the market-microstructure constraints (impact, inventory, liquidity, latency) that decide whether a signal survives contact with a book.

As you can see, I build long-horizon, robust, durable systems: reproducible, scalable, and principled. My strength is **first-principles fluency** across the _**physics**_ (elementary particle physics, quantum field theory, general relativity, astrophysics, fluid dynamics, quantum information), the _**mathematics**_ underneath it (differential geometry, topology, stochastic calculus), and the _**computational & applied**_ side (deep learning, statistical modelling, alpha research, algorithmic trading).

I have been based in Europe (now in London, UK) since 2023, and I plan to continue living here for a while and make it home here. As of 2026, my current focus is on the <a href="/research/#neutrinos-and-beyond-standard-model-bsm-physics/" class="plain-link">academic research</a> side, but I am also considering, and very open to the possibility of leading global STEM innovation in industry, where science evolves into real-world applications.

In 2026 I am working part-time with [Singularity Quantum](https://singularityquantum.com/) on CFD applications, and over the last few years I have met and talked with a great many founders and CEOs across robotics, machine learning, quantum computing, advanced biotechnology & neurotech, AI applications and quantitative finance: in London, in Paris, and in Seoul at [ICML 2026](https://icml.cc/). I also spend a good deal of time talking to, and have befriended, people from [Imperial Business School](https://www.imperial.ac.uk/business-school/) and the [Dyson School of Design Engineering](https://www.imperial.ac.uk/design-engineering/). For instance, in the summer of 2025, I participated in a discussion with [Lucy Jung](https://www.linkedin.com/in/lucyjung/) (Imperial alum, founder at LYEONS) as part of the Imperial [Neurotech](https://iclneurotech.co.uk/) society event; we also talked about possible future collaborations.

In fact most of my friends and connections in the UK are from Imperial society activities, business-related people, sports buddies, and language exchange buddies. My [connections](https://www.linkedin.com/in/yoogeunsong) come from every sort of background, nationality, ethnicity and culture, which is a large part of why I love London so much, and all of them are welcome. I'm always open to collaborations with brilliant, like-minded people!

<p style="margin-top: 3.25rem;"><strong>What follows is how I got here, chapter by chapter.</strong></p>

**The early record: 2004–2009.** In October 2005, at the age of 7, I set a [national record](/media/) in South Korea by enrolling in the [Physics BSc programme](/cv/) at [Inha University](https://eng.inha.ac.kr/eng/index.do), with coursework commencing in February 2006. Soon after, I transitioned to a Computer Science programme at the National Institute for Lifelong Education ([NILE](https://www.nile.or.kr/index.do?lang=en)). In 2009, at the age of 11, I earned my <a href="/cv/" class="plain-link">Bachelor's</a> through NILE's [Academic Credit Bank System](https://www.nile.or.kr/usr/wap/detail.do?app=13309&seq=623&lang=en), a record that remains unmatched. For the full record, see my [CV](/cv/#education).

**Graduate work in Korea: 2009–2018.** In 2009, I joined the [integrative (Master's + PhD) programme](/cv/) at the Korea University of Science and Technology ([UST](https://ust.ac.kr/eng/)) and the Korea Astronomy and Space Science Institute ([KASI](https://www.kasi.re.kr/eng/index)). Whilst there I authored four papers in cosmology and <a href="/projects/9_gamma/" class="plain-link">high-energy astrophysics</a>, two of them published in [_Monthly Notices of the Royal Astronomical Society_](https://academic.oup.com/mnras) and [_The Astrophysical Journal_](https://iopscience.iop.org/journal/0004-637X). I <a href="/cv/#education" class="plain-link"><strong>completed the PhD coursework</strong></a> there, finished with All-But-Dissertation status, and left UST in August 2018.
During 2017–2018 I was invited by [Dr Kouichi Hirotani](https://www.asiaa.sinica.edu.tw/people/cv.php?i=hirotani) as a visiting PhD student at the [Academia Sinica Institute of Astronomy and Astrophysics](https://www.asiaa.sinica.edu.tw/) in Taiwan, where I published two papers with him and [Dr Satoki Matsushita](https://www.asiaa.sinica.edu.tw/people/cv.php?i=satoki): <a href="/projects/9_gamma/" class="plain-link">Song et al. (2017)</a> and <a href="/projects/9_gamma/" class="plain-link">Hirotani et al. (2018)</a>.
In 2018, for 4 months, I was invited by [Dr Isao Okamoto](https://www.researchgate.net/profile/Isao-Okamoto) as a visiting researcher at the [National Astronomical Observatory of Japan](https://www.nao.ac.jp/en/) to work on the <a href="/projects/7_kerr/" class="plain-link">modified Blandford–Znajek mechanism</a> ([arXiv:1904.11978](https://arxiv.org/abs/1904.11978)), and I carried on collaborating with him until the end of 2022, before I moved to Europe. From that period there is also an [SBS Special](/media/) documentary about my journey.

**National service: 2018–2020.** From December 2018 to August 2020 I completed my mandatory [national service](/cv/#experience) in the Republic of Korea Army, as a driver and driving instructor with the 7th Engineer Brigade, VII Corps. I finished as a Sergeant. Although it took me away from research and the academic side, it mattered more than the dates suggest. Being responsible for other people's safety in an environment where everything is checked, and checked time and time again, is where I learned _responsibility_ and _reliability_ as habits rather than intentions, and ultimately it is where the _discipline_ behind everything since came from. Whilst there, I was good in every key area: that's why I was awarded the _“Special Grade Warrior”_ (특급전사) distinction by the brigade in 2020 for my outstanding performance across all key military competencies, including marksmanship, regular brigade training, tactical expertise, and weapon proficiency. My specialty in the army was driving various vehicles, maintaining and repairing them, and teaching driving to juniors. I was honoured with the brigade’s _"Exemplary Army Driver"_ (모범 운전병) distinction in 2020 in recognition of my outstanding performance in driving and teaching, and commitment to safety. I also represented my company in the brigade-level bodyweight fitness competition in 2020 (this is another thing that started here): I became obsessed with physical fitness training, i.e., mid-distance running, calisthenics, weight-lifting and so on, which later became a strong [passion](https://yoogeunsong.com/interests/) of mine. My honourable discharge was in August 2020, six years ago now (time really flies)! I was a civilian again then.

**Independent research, and building a global network: 2020–2022.** The worldwide pandemic happened earlier that year. After my honourable discharge in August 2020, through the pandemic, as a civilian I kept my research going remotely, working with Dr Isao Okamoto, in collaboration with the National Astronomical Observatory of Japan on <a href="/projects/7_kerr/" class="plain-link">modified Blandford–Znajek energy extraction</a> from Kerr black holes. I also spent this pandemic period reaching out to researchers across the US, the UK and Europe (at [Montana State](https://www.montana.edu/), [Purdue](https://www.purdue.edu/), [Columbia](https://www.columbia.edu/), the [Observatoire de Paris](https://www.obspm.fr/), [UCL](https://www.ucl.ac.uk/) and elsewhere), which is how much of my later [network](https://www.linkedin.com/in/yoogeunsong) began. Two other things started in this period and changed my direction: being an avid language learner I went deep into European languages, adding Spanish and Italian to French and German, and decided that Europe was where I wanted to be; and I also began seriously exploring quantitative finance. For a few years back then I had been contemplating moving to the _USA_ or _Europe_, initially for my career in academia or possibly industry. Voilà, Europe it is. And I have never looked back since.

**Moving to Europe, and working at UCL: 2022–2024.** In 2022, I visited Europe (Spain, the Netherlands, and eventually the UK), collaborating with European researchers and attending in-person European conferences including the European Astronomical Society (EAS) and the Heidelberg International Symposium. I had discussions with various researchers during this period in Europe, including [Ciska Kemper](https://www.icrea.cat/community/icreas/16694/francisca-kemper/), [Frank M. Rieger](https://www.mpi-hd.mpg.de/~frieger), [Oliver Porth](https://www.uva.nl/en/profile/p/o/o.j.g.porth/o.j.g.porth.html), [Benoît Cerutti](https://www.cnrs.fr/fr/personne/benoit-cerutti), [Ziri Younsi](https://profiles.ucl.ac.uk/26858-ziri-younsi), and others. In 2023 I moved to the UK, and I was a visiting researcher at [UCL's Mullard Space Science Laboratory](https://www.ucl.ac.uk/mssl/), working with [Dr Ziri Younsi](https://profiles.ucl.ac.uk/26858-ziri-younsi) and [Prof Kinwah Wu](https://profiles.ucl.ac.uk/10719-kinwah-wu) on the <a href="/projects/6_sgra/" class="plain-link"><em>multi-wavelength variability of Sagittarius A\*</em></a>, coupling GRMHD simulations to general-relativistic radiative transfer. That is where large-scale computational physics stopped being something I read about and became a part of my arsenal. It is also where I started weighing up whether to stay in astrophysics at all, or move across to particle physics. The biggest topics going then were _gravitational-wave physics_ (e.g., <a href="https://www.ligo.caltech.edu/" class="plain-link">LIGO</a> and <a href="https://www.esa.int/Science_Exploration/Space_Science/LISA" class="plain-link">LISA</a>), _ultra-high-energy astrophysics_, _quantum computing_, and _neutrino physics_. I already had some experience of the first two; it was the latter two I wanted to work on, and that is the direction I took. Part of the reason was where astrophysics itself seemed to be heading: further towards observation and, to my eye, towards cataloguing, increasingly resembling "stamp collecting" in Ernest Rutherford's phrase, with machine learning applied to ever larger surveys, and further from the theory and phenomenology I actually wanted to spend my time on. Voilà, particle physics it is: I decided to move across from astrophysics to neutrino physics for good. And I have never been happier for a decision.

**Imperial, and three things at once: 2024–present.** In 2024, I moved to [Imperial College London](https://www.imperial.ac.uk/physics/) for a Masters in Physics. The taught side ran through Advanced Quantum Field Theory ([AQFT](https://github.com/eugeneyoogeunsong/imperial-physics-notes/tree/main/advanced-quantum-field-theory)), Advanced Particle Physics ([APP](https://github.com/eugeneyoogeunsong/imperial-physics-notes/tree/main/advanced-particle-physics)), Quantum Field Theory, General Relativity, Advanced Classical Physics, Mathematical Methods for Physicists, and Research Computing Skills for Physicists (Mathematica and MATLAB). Alongside those I completed a self-study project on <a href="/projects/8_higgs/" class="plain-link">the Higgs boson as a portal to dark matter</a> with [Prof. Alexander Tapper](https://profiles.imperial.ac.uk/a.tapper) of the Imperial HEP group, graded A. I also built an interactive Mathematica simulator, <a href="https://github.com/eugeneyoogeunsong/imperial-physics-notes/tree/main/comp-phys-mini-project" class="plain-link"><em>Quantum Waves in Motion: numerical modelling of the time-dependent Schrödinger equation</em></a>, with wave-packet visualisations and tunnelling, also graded A, assessed by [Dr Jaroslaw Pasternak](https://profiles.imperial.ac.uk/j.pasternak). My thesis, <a href="/projects/3_atripinn/" class="plain-link"><em>Physics-Informed Machine Learning for Real-Time Afib Mapping on Grid Electrograms</em></a>, was supervised by [Prof David Colling](https://profiles.imperial.ac.uk/d.colling) of the HEP group and [Dr Nick Linton](https://profiles.imperial.ac.uk/nick.linton) of Bioengineering, and was awarded the highest grade; I stayed on as a research assistant on that project for a further year. Since then the work has widened: [AtriPINN](/projects/3_atripinn/) with Hammersmith Hospital, and an independent quantitative research practice through 2025–26. In 2026, I also started my PhD (technically my second one) in neutrino physics with [DUNE](https://yoogeunsong.com/projects/1_dune) and [NOvA](https://yoogeunsong.com/projects/2_nova) under [Dr Linda Cremonesi](https://profiles.imperial.ac.uk/l.cremonesi). I have also recently started working part-time with [Singularity Quantum](https://www.linkedin.com/company/singularity-quantum) on [quantum-enhanced CFD](/projects/5_singularity/) projects. Imperial has held [**#2 globally**](https://www.imperial.ac.uk/about/introducing-imperial/league-tables/) in the QS rankings for three years running, from 2024-25 to 2026-27.

**The rest of this website.** Research is most of it, but not all of it. The [Teaching](/teaching/) page holds the handwritten lecture summaries I have made public from the [Imperial](https://www.imperial.ac.uk/physics/) lectures (quantum field theory, particle physics, general relativity, classical physics and mathematical methods, among others), together with how I teach and how to reach me about tutoring. As of 2026 I am all in on research at [Imperial](https://www.imperial.ac.uk/physics/), full-time, with only a few courses to audit alongside it; my one teaching duty so far is demonstrating in the Year 2 undergraduate physics labs (the thermal and electrical waves experiment), which started in October 2026, and anything further will be listed there as it comes. The [Blog](/blog/) is where I write from inside whichever room (metaphorically speaking) I am in at the time. The [Interests](/interests/) page is the rest of me: languages, sports, travel and networking across Europe, reading, music and film, chess and poker, and psychology and neuroscience. [Media & Outreach](/media/) collects two decades of press, documentaries and interviews, from Korea and Japan for the most part; from 2026 onwards I am focusing entirely on English-language outlets with a global audience, and I would especially like to work with the [Natural History Museum](https://www.nhm.ac.uk/), the [Science Museum](https://www.sciencemuseum.org.uk/), the [Institute of Physics](https://www.iop.org/) and the [Royal Astronomical Society](https://ras.ac.uk/) here in London for outreach purposes. Which brings me to the one common thing all of those pages share: this website is entirely written in **English**, deliberately, because the audience I am writing for is **global**, principally in Europe and the USA, and English is the one language that reaches all of it. That will never change!

For the full record, see my [CV](/cv/).

Follow me on [LinkedIn](https://www.linkedin.com/in/yoogeunsong) for the most recent updates on my journey!
Multiple years in, my network looks like London itself: every background, nationality, ethnicity and culture in it. That is much of what I love about Europe. <a href="https://www.linkedin.com/in/yoogeunsong" class="plain-link">Come and join it!</a>

{% include author_self_link.liquid %}

{% include banner.liquid src="/assets/img/imperial/queens-tower-day.jpg" alt="Queen's Tower at Imperial College London on a clear day, the South Kensington rooftops and the London skyline stretching behind it" w="1600" h="1067" caption="Imperial College London: Queen's Tower, and the campus around it. Where I work, most days." %}

{% include goatcounter.liquid %}

{% include linkedin_card.liquid before_heading="selected publications" %}

<div id="affil-foot">{% include affiliations.liquid %}</div>
<script>
  /* The about layout renders "news" and "selected publications" after this
     page's content, so a block placed here would land above both. Move the
     closing affiliations row to sit directly above the "selected publications"
     heading, below the LinkedIn card (which the linkedin_card include moves to
     the same spot, and registers its listener first). Same approach as that
     include; see its comments. */
  (function () {
    function move() {
      var wrap = document.getElementById("affil-foot");
      if (!wrap) return;
      var hs = document.querySelectorAll(".post h2, h2");
      for (var i = 0; i < hs.length; i++) {
        if (hs[i].textContent.trim().toLowerCase() === "selected publications") {
          hs[i].parentNode.insertBefore(wrap, hs[i]);
          return;
        }
      }
    }
    if (document.readyState === "loading") {
      document.addEventListener("DOMContentLoaded", move);
    } else {
      move();
    }
  })();
</script>
