<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>KMC Neutrino Physics Group | Kirori Mal College, University of Delhi</title>
<link href="https://fonts.googleapis.com/css2?family=Space+Grotesk:wght@300;400;500;700&family=JetBrains+Mono:wght@300;400;500&family=Fraunces:ital,wght@0,300;0,400;1,300;1,400&display=swap" rel="stylesheet">
<style>
:root{
  --bg:#070b14; --bg2:#0c1220; --card:#101a2e; --line:#1e2d4a;
  --ink:#e6edf7; --soft:#a3b3cc; --mute:#6b7f9e;
  --cyan:#3de0ff; --violet:#9b7bff; --amber:#ffb454;
  --mono:'JetBrains Mono',monospace; --sans:'Space Grotesk',sans-serif; --serif:'Fraunces',serif;
}
*,*::before,*::after{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{
  background:var(--bg); color:var(--ink); font-family:var(--sans); line-height:1.7; font-size:16px;
  background-image:
    radial-gradient(circle at 15% 0%,rgba(61,224,255,.12),transparent 40%),
    radial-gradient(circle at 90% 20%,rgba(155,123,255,.12),transparent 40%),
    linear-gradient(var(--line) 1px,transparent 1px),
    linear-gradient(90deg,var(--line) 1px,transparent 1px);
  background-size:auto,auto,48px 48px,48px 48px;
  background-attachment:fixed;
}
a{color:inherit}
.page{max-width:980px;margin:0 auto;padding:0 1.5rem 5rem}

/* top bar */
.topbar{display:flex;align-items:center;justify-content:space-between;padding:1.5rem 0;flex-wrap:wrap;gap:1rem}
.logos{display:flex;align-items:center;gap:1rem}
.logos img{height:58px;width:auto;filter:drop-shadow(0 0 10px rgba(61,224,255,.25))}
.logos .sep{width:1px;height:40px;background:var(--line)}
nav{display:flex;flex-wrap:wrap;gap:.3rem 1.2rem}
nav a{font-family:var(--mono);font-size:.7rem;letter-spacing:.12em;text-transform:uppercase;color:var(--soft);text-decoration:none;transition:.2s}
nav a:hover{color:var(--cyan)}

/* hero */
.hero{padding:4rem 0 3rem;border-bottom:1px solid var(--line)}
.tag{font-family:var(--mono);font-size:.72rem;letter-spacing:.2em;color:var(--cyan);text-transform:uppercase}
.tag::before{content:'> ';color:var(--amber)}
.hero h1{font-size:clamp(2.4rem,6vw,4.2rem);font-weight:700;line-height:1.05;margin:1rem 0;letter-spacing:-.02em}
.hero h1 span{background:linear-gradient(90deg,var(--cyan),var(--violet));-webkit-background-clip:text;background-clip:text;color:transparent}
.hero p{max-width:640px;color:var(--soft);font-family:var(--serif);font-size:1.15rem;font-weight:300}
.equation{margin-top:1.8rem;display:inline-block;font-family:var(--mono);font-size:.85rem;color:var(--amber);border:1px dashed var(--line);padding:.6rem 1rem;border-radius:6px;background:rgba(255,180,84,.04)}
.stats{display:flex;gap:2rem;flex-wrap:wrap;margin-top:2rem}
.stat b{display:block;font-size:1.8rem;color:var(--cyan);font-weight:500}
.stat small{font-family:var(--mono);font-size:.65rem;letter-spacing:.12em;text-transform:uppercase;color:var(--mute)}

/* sections */
section{margin-top:3.5rem}
.label{font-family:var(--mono);font-size:.68rem;letter-spacing:.2em;text-transform:uppercase;color:var(--mute)}
.label::before{content:'// ';color:var(--violet)}
h2{font-size:1.9rem;font-weight:500;margin:.3rem 0 1.4rem;letter-spacing:-.01em}
p.lead{color:var(--soft);max-width:720px}

/* banner */
.join{margin-top:2rem;padding:1.2rem 1.5rem;border:1px solid var(--line);border-left:3px solid var(--cyan);background:var(--card);border-radius:0 8px 8px 0;color:var(--soft);font-size:.95rem}
.join strong{color:var(--cyan)}
.join a{display:inline-block;margin-top:.5rem;font-family:var(--mono);font-size:.78rem;color:var(--amber);text-decoration:none}
.join a:hover{text-decoration:underline}

/* story */
.story{display:grid;grid-template-columns:1fr;gap:1rem}
.story-item{display:grid;grid-template-columns:110px 1fr;gap:1rem;padding:1rem 0;border-bottom:1px dashed var(--line)}
.story-item:last-child{border:none}
.story-item .when{font-family:var(--mono);font-size:.72rem;color:var(--violet);padding-top:.2rem}
.story-item p{color:var(--soft);font-size:.95rem}
.story-item p b{color:var(--ink);font-weight:500}

/* interests */
.grid{display:grid;grid-template-columns:repeat(auto-fill,minmax(270px,1fr));gap:1rem}
.card{background:var(--card);border:1px solid var(--line);border-radius:10px;padding:1.2rem 1.3rem;transition:.25s;position:relative;overflow:hidden}
.card::before{content:'';position:absolute;inset:0 0 auto 0;height:2px;background:linear-gradient(90deg,var(--cyan),var(--violet));opacity:0;transition:.25s}
.card:hover{border-color:var(--cyan);transform:translateY(-3px)}
.card:hover::before{opacity:1}
.card .ico{font-family:var(--mono);color:var(--amber);font-size:1.1rem;margin-bottom:.4rem}
.card h3{font-size:1.02rem;font-weight:500;margin-bottom:.3rem}
.card p{font-size:.88rem;color:var(--soft);line-height:1.55}

/* publications */
.pubs{list-style:none;display:flex;flex-direction:column;gap:.7rem}
.pubs li{display:grid;grid-template-columns:90px 1fr;gap:1rem;padding:.9rem 1.1rem;background:var(--card);border:1px solid var(--line);border-radius:8px;transition:.2s}
.pubs li:hover{border-color:var(--violet)}
.pubs .d{font-family:var(--mono);font-size:.68rem;color:var(--mute);padding-top:.25rem}
.pubs a.t{color:var(--ink);text-decoration:none;font-weight:500;font-size:.96rem}
.pubs a.t:hover{color:var(--cyan)}
.pubs .m{display:block;margin-top:.25rem;font-size:.8rem;color:var(--soft)}
.pubs .m a{font-family:var(--mono);font-size:.7rem;color:var(--amber);text-decoration:none;margin-left:.4rem}
.pubs .m a:hover{text-decoration:underline}
.profiles{display:flex;flex-wrap:wrap;gap:.6rem;margin-top:1.4rem}
.profiles a{font-family:var(--mono);font-size:.7rem;letter-spacing:.08em;text-transform:uppercase;text-decoration:none;color:var(--soft);border:1px solid var(--line);padding:.45rem .9rem;border-radius:4px;transition:.2s}
.profiles a:hover{background:var(--cyan);color:var(--bg);border-color:var(--cyan)}

/* people */
.lead-card{display:grid;grid-template-columns:auto 1fr;gap:1.4rem;align-items:center;background:var(--card);border:1px solid var(--line);border-radius:12px;padding:1.4rem}
.lead-card img{width:120px;height:120px;object-fit:cover;border-radius:10px;border:1px solid var(--line)}
.lead-card h3{font-size:1.3rem;font-weight:500}
.lead-card .role{font-family:var(--mono);font-size:.7rem;color:var(--cyan);letter-spacing:.1em;text-transform:uppercase}
.lead-card p{color:var(--soft);font-size:.9rem;margin-top:.4rem}
h3.sub{font-family:var(--mono);font-size:.75rem;letter-spacing:.15em;text-transform:uppercase;color:var(--amber);margin:2.2rem 0 1rem}
.student{background:var(--card);border:1px solid var(--line);border-left:3px solid var(--violet);border-radius:6px;padding:1.1rem 1.3rem;margin-bottom:.9rem}
.student.founder{border-left-color:var(--amber);background:linear-gradient(135deg,rgba(255,180,84,.07),var(--card))}
.student .hd{display:flex;justify-content:space-between;flex-wrap:wrap;gap:.4rem .8rem;align-items:baseline;margin-bottom:.6rem}
.student .nm{font-size:1.1rem;font-weight:500}
.badge{font-family:var(--mono);font-size:.6rem;letter-spacing:.08em;text-transform:uppercase;color:var(--cyan);background:rgba(61,224,255,.08);border:1px solid rgba(61,224,255,.25);padding:.2rem .55rem;border-radius:3px}
.badge.gold{color:var(--amber);background:rgba(255,180,84,.08);border-color:rgba(255,180,84,.35)}
.student ul{list-style:none;display:flex;flex-direction:column;gap:.35rem}
.student li{font-size:.86rem;color:var(--soft);padding-left:1.1rem;position:relative;line-height:1.5}
.student li::before{content:'↳';position:absolute;left:0;color:var(--violet)}
.student li a{text-decoration:underline;text-decoration-color:var(--line);text-underline-offset:3px}
.student li a:hover{color:var(--cyan)}
.wt{font-family:var(--mono);font-size:.58rem;letter-spacing:.08em;text-transform:uppercase;color:var(--mute);border:1px solid var(--line);padding:.05rem .35rem;border-radius:2px;margin-left:.4rem}

footer{margin-top:5rem;padding-top:2rem;border-top:1px solid var(--line);text-align:center;font-family:var(--mono);font-size:.65rem;letter-spacing:.12em;text-transform:uppercase;color:var(--mute);line-height:2}

@media(max-width:640px){
  .story-item,.pubs li{grid-template-columns:1fr;gap:.2rem}
  .lead-card{grid-template-columns:1fr}
  .logos img{height:46px}
}
</style>
</head>
<body>
<div class="page">

  <div class="topbar">
    <div class="logos">
      <img src="assets/img/du.png" alt="University of Delhi">
      <div class="sep"></div>
      <img src="assets/img/kmc.png" alt="Kirori Mal College">
    </div>
    <nav>
      <a href="#about">About</a>
      <a href="#story">Our Story</a>
      <a href="#research">Research</a>
      <a href="#publications">Publications</a>
      <a href="#people">People</a>
      <a href="mailto:bskoranga@kmc.du.ac.in">Contact</a>
    </nav>
  </div>

  <div class="hero" id="about">
    <div class="tag">Kirori Mal College · University of Delhi</div>
    <h1>KMC <span>Neutrino Physics</span> Group</h1>
    <p>An undergraduate-driven research group studying how neutrinos oscillate, entangle and travel through the Earth, and what they can tell us about physics beyond the Standard Model.</p>
    <div class="equation">P(ν<sub>α</sub>→ν<sub>β</sub>) = |Σ<sub>i</sub> U<sub>αi</sub>* e<sup>−iE<sub>i</sub>t</sup> U<sub>βi</sub>|²</div>
    <div class="stats">
      <div class="stat"><b>2024</b><small>Founded</small></div>
      <div class="stat"><b>9+</b><small>Recent preprints</small></div>
      <div class="stat"><b>UG-led</b><small>Student-first research</small></div>
    </div>
  </div>

  <div class="join">
    <p>We welcome motivated students interested in <strong>High Energy Physics</strong> and <strong>Neutrino Physics</strong>. Curiosity and commitment to theoretical or phenomenological work matter most.</p>
    <a href="mailto:bskoranga@kmc.du.ac.in">→ bskoranga@kmc.du.ac.in</a>
  </div>

  <section id="story">
    <div class="label">Origins</div>
    <h2>How It Started</h2>
    <p class="lead">The group began with one undergraduate and a simple question: can a college student do real neutrino research? Under the supervision of Prof. Bipin Singh Koranga, the answer became a research culture.</p>
    <div class="story" style="margin-top:1.2rem">
      <div class="story-item"><div class="when">Founding</div><p><b>Baktiar Wasir Farooq</b> joined Prof. Koranga's lab as an undergraduate research assistant and became the founding member of the KMC Neutrino Physics Group.</p></div>
      <div class="story-item"><div class="when">First papers</div><p>Early work on <b>entanglement in neutrino oscillations</b> led to the group's first peer-reviewed publications in <i>International Journal of Quantum Information</i> and <i>Nuclear Physics B</i>.</p></div>
      <div class="story-item"><div class="when">Growth</div><p>Seeing students publish drew in more: dissertation students, interns and collaborators. Topics widened to <b>wave-packet oscillations, quantum Fisher information, sterile neutrinos and Earth-matter effects</b>.</p></div>
      <div class="story-item"><div class="when">Today</div><p>The group now produces regular preprints on CPT violation, quantum information and neutrino tomography, with students taking on authorship and collaboration with groups abroad.</p></div>
    </div>
  </section>

  <section id="research">
    <div class="label">Focus Areas</div>
    <h2>Research Interests</h2>
    <div class="grid">
      <div class="card"><div class="ico">ν↔ν</div><h3>Neutrino Oscillations</h3><p>Three-flavor and sterile (3+1) frameworks, CP phase dependence, wave-packet treatments and long-baseline predictions for DUNE.</p></div>
      <div class="card"><div class="ico">|ψ⟩</div><h3>Quantum Information</h3><p>Flavor entanglement, tripartite correlations and quantum Fisher information as probes of new physics.</p></div>
      <div class="card"><div class="ico">CPT</div><h3>CPT & Lorentz Violation</h3><p>Entanglement witnesses and channel-resolved signatures of CPT violation from MeV to PeV energies.</p></div>
      <div class="card"><div class="ico">ℓ<sub>P</sub></div><h3>Planck-Scale Physics</h3><p>Quantum-gravity-inspired decoherence and modified oscillation patterns in vacuum and matter.</p></div>
      <div class="card"><div class="ico">⊕</div><h3>Earth Matter & Tomography</h3><p>Earth-density effects, inner-core matter potentials and neutrino tomography for geophysics.</p></div>
      <div class="card"><div class="ico">DM</div><h3>Dark Matter & Cosmology</h3><p>Sterile neutrinos as cosmological fluids, dark matter probes and astroparticle connections.</p></div>
      <div class="card"><div class="ico">⇝</div><h3>Neutrino Communication</h3><p>Flavor-modulated signalling, channel models and link budgets for through-Earth links.</p></div>
      <div class="card"><div class="ico">UᵀU</div><h3>Unitarity & Mixing</h3><p>Testing three-flavor unitarity at extreme energy scales and mixing from perturbative approaches.</p></div>
    </div>
  </section>

  <section id="publications">
    <div class="label">Latest Output</div>
    <h2>Recent Publications</h2>
    <ul class="pubs">
      <li><span class="d">Nov 2026</span><div><a class="t" href="https://inspirehep.net/literature/3235625" target="_blank">Probing CPT Violation with High-Energy Neutrinos: Channel-Resolved Oscillations in Earth Matter from TeV to PeV</a><span class="m">A. Sharma, B. S. Koranga, V. K. Nautiyal<a href="https://arxiv.org/abs/2611.39418" target="_blank">arXiv:2611.39418</a></span></div></li>
      <li><span class="d">Nov 2026</span><div><a class="t" href="https://inspirehep.net/literature/3231807" target="_blank">Flavor-Modulated Neutrino Communication: Channel Model, Modulation Schemes, and Link Budget for Through-Earth Links</a><span class="m">B. S. Koranga, B. Boro, I. Khan, V. K. Nautiyal<a href="https://arxiv.org/abs/2611.27456" target="_blank">arXiv:2611.27456</a></span></div></li>
      <li><span class="d">Nov 2026</span><div><a class="t" href="https://inspirehep.net/literature/3230298" target="_blank">Flavor Entanglement as a CPT Violation Witness in Neutrino Oscillations</a><span class="m">B. S. Koranga, B. Boro, V. K. Nautiyal<a href="https://arxiv.org/abs/2611.22237" target="_blank">arXiv:2611.22237</a></span></div></li>
      <li><span class="d">Nov 2026</span><div><a class="t" href="https://doi.org/10.1007/s10773-026-06525-9" target="_blank">Quantum Fisher Information as a Probe of Planck-Scale Coherence in Two-Flavor Neutrino Oscillations</a><span class="m">B. S. Koranga · Int. J. Theor. Phys. 65 (2026) 324</span></div></li>
      <li><span class="d">Nov 2026</span><div><a class="t" href="https://inspirehep.net/literature/3223116" target="_blank">Earthquake Forecast via Neutrino Tomography at the DUNE Baseline</a><span class="m">B. S. Koranga, S. Vashisht, V. K. Nautiyal<a href="https://arxiv.org/abs/2611.06755" target="_blank">arXiv:2611.06755</a></span></div></li>
      <li><span class="d">Oct 2026</span><div><a class="t" href="https://inspirehep.net/literature/3233786" target="_blank">Testing the Unitarity of Three-Flavor Neutrino Mixing above the GUT Scale</a><span class="m">B. S. Koranga, S. Vashisht<a href="https://arxiv.org/abs/2611.33180" target="_blank">arXiv:2611.33180</a></span></div></li>
      <li><span class="d">Sep 2026</span><div><a class="t" href="https://inspirehep.net/literature/3206780" target="_blank">Earth-density effects in long-baseline neutrino experiments in a four-flavor (3+1) sterile-neutrino framework</a><span class="m">B. S. Koranga, A. Pant, P. Kumar, V. K. Nautiyal<a href="https://arxiv.org/abs/2609.27540" target="_blank">arXiv:2609.27540</a></span></div></li>
      <li><span class="d">Sep 2026</span><div><a class="t" href="https://inspirehep.net/literature/3205182" target="_blank">Anomalous Matter Potentials in Earth's Inner Core: A Phenomenological Probe of Dark Matter and Light Sterile Neutrinos</a><span class="m">B. S. Koranga, V. K. Nautiyal<a href="https://arxiv.org/abs/2609.21408" target="_blank">arXiv:2609.21408</a></span></div></li>
      <li><span class="d">Sep 2026</span><div><a class="t" href="https://inspirehep.net/literature/3200940" target="_blank">Planck-Scale Signatures in Vacuum Neutrino Oscillations</a><span class="m">B. S. Koranga, I. Khan<a href="https://arxiv.org/abs/2609.06203" target="_blank">arXiv:2609.06203</a></span></div></li>
      <li><span class="d">2026</span><div><a class="t" href="https://doi.org/10.1016/j.nuclphysb.2026.117373" target="_blank">Modified entanglement patterns in two-flavor neutrinos from quantum-gravity interactions</a><span class="m">Nuclear Physics B</span></div></li>
      <li><span class="d">2025</span><div><a class="t" href="https://doi.org/10.1142/S021974992540009X" target="_blank">Two Flavour Neutrino Oscillation in Matter and Quantum Entanglement</a><span class="m">Int. J. Quantum Information</span></div></li>
      <li><span class="d">2025</span><div><a class="t" href="https://journals.aps.org/prd/accepted/10.1103/8r1c-knd2" target="_blank">Earth-density effects in long baseline neutrino experiments</a><span class="m">Physical Review D</span></div></li>
    </ul>
    <div class="profiles">
      <a href="https://inspirehep.net/authors/1039975?ui-citation-summary=true" target="_blank">Inspire-HEP</a>
      <a href="https://scholar.google.co.in/citations?user=Zw-OC8kAAAAJ" target="_blank">Google Scholar</a>
      <a href="https://www.researchgate.net/profile/Bipin-Singh-Koranga" target="_blank">ResearchGate</a>
      <a href="https://www.linkedin.com/in/prof-dr-bipin-singh-koranga-22496157/" target="_blank">LinkedIn</a>
    </div>
  </section>

  <section id="people">
    <div class="label">Team</div>
    <h2>Group Lead</h2>
    <div class="lead-card">
      <img src="assets/img/Bipin_pfp.jpeg" alt="Prof. Bipin Singh Koranga">
      <div>
        <div class="role">Group Lead · Professor of Physics</div>
        <h3>Prof. Bipin Singh Koranga</h3>
        <p>Ph.D., IIT Bombay (2007). Professor at Kirori Mal College since 2022, with 60+ papers on neutrino masses, mixing, CP violation and quantum-gravity effects.</p>
      </div>
    </div>

    <h3 class="sub">Current Members</h3>

    <div class="student founder">
      <div class="hd"><div class="nm">Baktiar Wasir Farooq</div><div><span class="badge gold">Founding Member</span> <span class="badge">4th Year · UG Research Assistant</span></div></div>
      <ul>
        <li>UNISA Scholarship Recipient (sole international selection), accepted for M.Sc. Physics at Università degli Studi di Salerno</li>
        <li><a href="https://arxiv.org/abs/2609.02975" target="_blank">Probing Quantum Foundations in Long-Baseline Neutrino Oscillations: Wave Packet Approach from MINOS Data to DUNE Predictions</a></li>
        <li><a href="https://inspirehep.net/literature/3115044" target="_blank">NeutrinoOsc3Flavor: CP Phase Dependence in Three-Flavor Neutrino Oscillations</a></li>
        <li><a href="https://www.sciencedirect.com/science/article/pii/S0550321326000817" target="_blank">Modified Entanglement Patterns in Two-Flavor Neutrinos from Quantum Gravity Interactions</a> <span class="wt">Nucl. Phys. B</span></li>
        <li><a href="https://doi.org/10.1142/S021974992540009X" target="_blank">Two-Flavor Neutrino Oscillations in Matter and Quantum Entanglement</a> <span class="wt">Int. J. Quantum Inf.</span></li>
        <li><a href="https://arxiv.org/abs/2604.01256" target="_blank">Quantum Fisher Information as a Probe of Sterile Neutrino New Physics: Geometric Advantage of KM3NeT over IceCube</a></li>
      </ul>
    </div>

    <div class="student">
      <div class="hd"><div class="nm">Ajay Rawat</div><span class="badge">4th Year · Dissertation</span></div>
      <ul><li>Day Night Asymmetry in Neutrino Oscillations</li></ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Anurag Sharma</div><span class="badge">4th Year · Dissertation</span></div>
      <ul>
        <li>Two vs Three Flavor Neutrino Oscillation analysis via Quantum Correlations</li>
        <li><a href="https://arxiv.org/abs/2611.39418" target="_blank">Probing CPT Violation with High-Energy Neutrinos: Channel-Resolved Oscillations in Earth Matter from TeV to PeV</a></li>
      </ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Aditya Pant</div><span class="badge">2nd Year · Internship</span></div>
      <ul>
        <li>Day Night Asymmetry in Neutrino Oscillations</li>
        <li>Matter-Induced CPT Violation and Earth-Density Stratification Effects in Long-Baseline Neutrino Oscillation Experiments</li>
        <li><a href="https://arxiv.org/abs/2609.27540" target="_blank">Earth-density effects in long-baseline experiments in a four-flavor (3+1) sterile-neutrino framework</a></li>
      </ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Ansh Prasad</div><span class="badge">3rd Year · Internship</span></div>
      <ul><li>Neutrino Physics and Gravitational Red-shift</li></ul>
    </div>

    <h3 class="sub">Alumni</h3>

    <div class="student">
      <div class="hd"><div class="nm">Tia Pandit</div><span class="badge">Graduated · Incoming Master's, LMU Munich</span></div>
      <ul>
        <li>Neutrino Oscillation Experiments: A Comprehensive Review of Theory, Observations and Future Directions <span class="wt">Dissertation</span></li>
        <li><a href="https://journals.aps.org/prd/abstract/10.1103/8r1c-knd2" target="_blank">Earth-density effects in long baseline neutrino experiments</a> <span class="wt">Phys. Rev. D</span></li>
      </ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Ansh Kumariya</div><span class="badge">Graduated · Master's, IIT Jodhpur</span></div>
      <ul><li>Day-Night Effects in Solar Neutrino Oscillations: A Comprehensive Review <span class="wt">Dissertation</span></li></ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Asta Yadav</div><span class="badge">Graduated</span></div>
      <ul><li>Introduction to Quantum Cryptography and its Practical Applications <span class="wt">Dissertation</span></li></ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Hrydia Harish Nambiar</div><span class="badge">Graduated</span></div>
      <ul>
        <li>Entanglement Aspects of Neutrino Oscillations: A Review <span class="wt">Dissertation</span></li>
        <li><a href="https://arxiv.org/abs/2605.10972" target="_blank">Tripartite Entanglement as a Probe of Neutrino Mass Hierarchy, CP Violation, and Non-Standard Interactions</a></li>
      </ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Aritro Chatterjee</div><span class="badge">Graduated · Incoming M.Sc., KU Leuven</span></div>
      <ul><li><a href="https://arxiv.org/abs/2604.01256" target="_blank">Quantum Fisher Information as a Probe of Sterile Neutrino New Physics</a></li></ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Poulastya Kar</div><span class="badge">Graduated</span></div>
      <ul><li><a href="https://arxiv.org/abs/2604.00062" target="_blank">Sterile Neutrinos as a Dynamical Cosmological Fluid</a></li></ul>
    </div>
    <div class="student">
      <div class="hd"><div class="nm">Abhishek Sharma</div><span class="badge">M.Sc. · IIT Bhubaneswar</span></div>
      <ul><li>Three-Flavor Neutrino Mixing by Perturbation Approach <span class="wt">Course Internship</span></li></ul>
    </div>
  </section>

  <footer>
    KMC Neutrino Physics Group · Department of Physics<br>
    Kirori Mal College, University of Delhi · bskoranga@kmc.du.ac.in
  </footer>

</div>
</body>
</html>
