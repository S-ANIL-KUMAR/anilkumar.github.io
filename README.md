<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8"/>
<meta name="viewport" content="width=device-width, initial-scale=1.0"/>
<title>S Anil Kumar — Data Analyst</title>
<link href="https://fonts.googleapis.com/css2?family=Syne:wght@400;600;700;800&family=DM+Mono:wght@300;400;500&display=swap" rel="stylesheet"/>
<style>
:root {
  --bg: #08090d;
  --surface: #0f1117;
  --surface2: #161820;
  --accent: #00e5ff;
  --accent2: #7b5ea7;
  --accent3: #f7c948;
  --text: #e8eaf0;
  --muted: #6b7280;
  --border: rgba(255,255,255,0.07);
  --font-display: 'Syne', sans-serif;
  --font-mono: 'DM Mono', monospace;
}
*, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
html { scroll-behavior: smooth; }
body {
  background: var(--bg);
  color: var(--text);
  font-family: var(--font-mono);
  font-size: 15px;
  line-height: 1.7;
  overflow-x: hidden;
  cursor: none;
}
/* Custom cursor */
.cursor {
  width: 12px; height: 12px;
  background: var(--accent);
  border-radius: 50%;
  position: fixed; top: 0; left: 0;
  pointer-events: none; z-index: 9999;
  transform: translate(-50%, -50%);
  transition: transform 0.08s, background 0.2s;
  mix-blend-mode: difference;
}
.cursor-ring {
  width: 36px; height: 36px;
  border: 1px solid var(--accent);
  border-radius: 50%;
  position: fixed; top: 0; left: 0;
  pointer-events: none; z-index: 9998;
  transform: translate(-50%, -50%);
  transition: transform 0.18s cubic-bezier(0.25,0.46,0.45,0.94), opacity 0.2s;
  opacity: 0.5;
}

/* Grid background */
body::before {
  content: '';
  position: fixed; inset: 0; z-index: 0;
  background-image:
    linear-gradient(rgba(0,229,255,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(0,229,255,0.03) 1px, transparent 1px);
  background-size: 48px 48px;
  pointer-events: none;
}

/* Glow orbs */
.orb {
  position: fixed; border-radius: 50%; filter: blur(80px);
  pointer-events: none; z-index: 0; opacity: 0.18;
}
.orb1 { width: 500px; height: 500px; background: var(--accent); top: -150px; right: -100px; }
.orb2 { width: 400px; height: 400px; background: var(--accent2); bottom: 10%; left: -120px; }
.orb3 { width: 300px; height: 300px; background: var(--accent3); top: 40%; right: 10%; }

/* Nav */
nav {
  position: fixed; top: 0; left: 0; right: 0; z-index: 100;
  display: flex; justify-content: space-between; align-items: center;
  padding: 1.2rem 4rem;
  background: rgba(8,9,13,0.8);
  backdrop-filter: blur(16px);
  border-bottom: 1px solid var(--border);
}
.nav-logo {
  font-family: var(--font-display);
  font-size: 1.1rem; font-weight: 800;
  color: var(--accent); letter-spacing: -0.02em;
}
.nav-logo span { color: var(--text); }
.nav-links { display: flex; gap: 2.5rem; list-style: none; }
.nav-links a {
  color: var(--muted); text-decoration: none;
  font-size: 0.8rem; letter-spacing: 0.08em; text-transform: uppercase;
  transition: color 0.2s;
  position: relative;
}
.nav-links a::after {
  content: ''; position: absolute; bottom: -4px; left: 0;
  width: 0; height: 1px; background: var(--accent);
  transition: width 0.3s;
}
.nav-links a:hover { color: var(--accent); }
.nav-links a:hover::after { width: 100%; }

/* Sections */
section { position: relative; z-index: 1; }

/* Hero */
#hero {
  min-height: 100vh;
  display: flex; flex-direction: column; justify-content: center;
  padding: 0 4rem;
  padding-top: 100px;
}
.hero-label {
  font-size: 0.72rem; letter-spacing: 0.2em; text-transform: uppercase;
  color: var(--accent); margin-bottom: 1.2rem;
  display: flex; align-items: center; gap: 10px;
}
.hero-label::before {
  content: ''; display: block; width: 32px; height: 1px; background: var(--accent);
}
.hero-name {
  font-family: var(--font-display);
  font-size: clamp(3.5rem, 8vw, 7rem);
  font-weight: 800; line-height: 0.95;
  letter-spacing: -0.03em;
  color: var(--text);
}
.hero-name .highlight { color: var(--accent); }
.hero-role {
  font-family: var(--font-display);
  font-size: clamp(1.2rem, 3vw, 2rem);
  font-weight: 400; color: var(--muted);
  margin-top: 0.8rem; margin-bottom: 1.8rem;
}
.hero-desc {
  max-width: 540px; color: #9ca3af; line-height: 1.8;
  font-size: 0.9rem; margin-bottom: 2.5rem;
}
.hero-ctas { display: flex; gap: 1rem; flex-wrap: wrap; }
.btn {
  padding: 0.75rem 2rem; border-radius: 3px;
  font-family: var(--font-mono); font-size: 0.8rem;
  letter-spacing: 0.1em; text-transform: uppercase;
  text-decoration: none; cursor: none;
  transition: all 0.25s;
  display: inline-flex; align-items: center; gap: 8px;
}
.btn-primary {
  background: var(--accent); color: #000;
  border: 1px solid var(--accent);
  font-weight: 500;
}
.btn-primary:hover { background: transparent; color: var(--accent); }
.btn-secondary {
  background: transparent; color: var(--text);
  border: 1px solid var(--border);
}
.btn-secondary:hover { border-color: var(--accent); color: var(--accent); }

/* Scrolling ticker */
.ticker-wrap {
  overflow: hidden; border-top: 1px solid var(--border);
  border-bottom: 1px solid var(--border);
  padding: 0.9rem 0; margin-top: 4rem;
  background: var(--surface);
}
.ticker {
  display: flex; gap: 3rem; white-space: nowrap;
  animation: ticker 20s linear infinite;
}
.ticker-item {
  font-size: 0.75rem; letter-spacing: 0.12em; text-transform: uppercase;
  color: var(--muted); display: flex; align-items: center; gap: 1rem;
}
.ticker-item .dot { width: 4px; height: 4px; border-radius: 50%; background: var(--accent); }
@keyframes ticker {
  from { transform: translateX(0); }
  to { transform: translateX(-50%); }
}

/* About */
#about { padding: 8rem 4rem; }
.section-header {
  display: flex; align-items: center; gap: 1.5rem;
  margin-bottom: 4rem;
}
.section-num {
  font-size: 0.7rem; letter-spacing: 0.15em;
  color: var(--accent); text-transform: uppercase;
  font-weight: 500;
}
.section-title {
  font-family: var(--font-display);
  font-size: clamp(2rem, 4vw, 3rem);
  font-weight: 800; letter-spacing: -0.02em;
  color: var(--text);
}
.section-line {
  flex: 1; height: 1px; background: var(--border); max-width: 200px;
}
.about-grid {
  display: grid; grid-template-columns: 1fr 1fr; gap: 5rem; align-items: start;
}
.about-text p { color: #9ca3af; line-height: 1.9; margin-bottom: 1.2rem; font-size: 0.9rem; }
.about-stats {
  display: grid; grid-template-columns: 1fr 1fr; gap: 1px;
  background: var(--border); border: 1px solid var(--border);
  border-radius: 4px; overflow: hidden;
}
.stat-box {
  background: var(--surface); padding: 2rem 1.5rem;
  transition: background 0.2s;
}
.stat-box:hover { background: var(--surface2); }
.stat-val {
  font-family: var(--font-display); font-size: 2.5rem;
  font-weight: 800; color: var(--accent); line-height: 1;
  margin-bottom: 0.4rem;
}
.stat-lbl { font-size: 0.72rem; color: var(--muted); letter-spacing: 0.1em; text-transform: uppercase; }

/* Skills */
#skills { padding: 6rem 4rem; background: var(--surface); }
.skills-grid {
  display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 1px;
  background: var(--border); border: 1px solid var(--border);
  border-radius: 4px; overflow: hidden;
}
.skill-group { background: var(--bg); padding: 2rem; }
.skill-group:hover { background: var(--surface2); }
.skill-group-title {
  font-size: 0.65rem; letter-spacing: 0.18em; text-transform: uppercase;
  color: var(--accent); margin-bottom: 1.2rem; font-weight: 500;
}
.skill-tags { display: flex; flex-wrap: wrap; gap: 8px; }
.skill-tag {
  background: rgba(0,229,255,0.06); border: 1px solid rgba(0,229,255,0.15);
  color: #9ca3af; font-size: 0.75rem; padding: 4px 12px;
  border-radius: 2px; letter-spacing: 0.05em;
  transition: all 0.2s;
}
.skill-tag:hover { background: rgba(0,229,255,0.12); color: var(--accent); border-color: var(--accent); }

/* Projects */
#projects { padding: 8rem 4rem; }
.projects-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(340px, 1fr)); gap: 1.5rem; }
.project-card {
  background: var(--surface); border: 1px solid var(--border);
  border-radius: 4px; padding: 2rem;
  transition: border-color 0.3s, transform 0.3s;
  position: relative; overflow: hidden;
}
.project-card::before {
  content: ''; position: absolute; inset: 0;
  background: linear-gradient(135deg, rgba(0,229,255,0.04) 0%, transparent 60%);
  opacity: 0; transition: opacity 0.3s;
}
.project-card:hover { border-color: rgba(0,229,255,0.4); transform: translateY(-4px); }
.project-card:hover::before { opacity: 1; }
.project-icon {
  font-size: 2rem; margin-bottom: 1.2rem; display: block;
}
.project-name {
  font-family: var(--font-display); font-size: 1.1rem;
  font-weight: 700; color: var(--text); margin-bottom: 0.6rem;
  letter-spacing: -0.01em;
}
.project-desc { color: #6b7280; font-size: 0.83rem; line-height: 1.7; margin-bottom: 1.4rem; }
.project-tags { display: flex; flex-wrap: wrap; gap: 6px; }
.project-tag {
  font-size: 0.68rem; padding: 3px 10px; border-radius: 2px;
  letter-spacing: 0.08em; text-transform: uppercase;
}
.tag-cyan { background: rgba(0,229,255,0.1); color: var(--accent); }
.tag-purple { background: rgba(123,94,167,0.15); color: #a78bfa; }
.tag-amber { background: rgba(247,201,72,0.1); color: var(--accent3); }
.tag-green { background: rgba(52,211,153,0.1); color: #34d399; }

/* Experience */
#experience { padding: 8rem 4rem; background: var(--surface); }
.timeline { position: relative; padding-left: 2rem; }
.timeline::before {
  content: ''; position: absolute; left: 0; top: 0; bottom: 0;
  width: 1px; background: var(--border);
}
.timeline-item { position: relative; padding-bottom: 3.5rem; }
.timeline-item::before {
  content: ''; position: absolute; left: -2rem; top: 6px;
  width: 8px; height: 8px; border-radius: 50%;
  background: var(--accent); border: 2px solid var(--bg);
  margin-left: -3px;
}
.timeline-period {
  font-size: 0.7rem; letter-spacing: 0.12em; text-transform: uppercase;
  color: var(--accent); margin-bottom: 0.5rem;
}
.timeline-role {
  font-family: var(--font-display); font-size: 1.2rem; font-weight: 700;
  color: var(--text); margin-bottom: 0.2rem;
}
.timeline-company { color: var(--muted); font-size: 0.85rem; margin-bottom: 1rem; }
.timeline-bullets { list-style: none; }
.timeline-bullets li {
  color: #9ca3af; font-size: 0.85rem; padding: 0.3rem 0;
  padding-left: 1.2rem; position: relative;
}
.timeline-bullets li::before {
  content: '→'; position: absolute; left: 0; color: var(--accent); font-size: 0.75rem;
}

/* Certifications */
#certs { padding: 6rem 4rem; }
.certs-grid { display: grid; grid-template-columns: repeat(auto-fill, minmax(260px, 1fr)); gap: 1rem; }
.cert-card {
  border: 1px solid var(--border); border-radius: 4px;
  padding: 1.4rem 1.6rem;
  background: var(--surface);
  display: flex; align-items: flex-start; gap: 1rem;
  transition: border-color 0.2s;
}
.cert-card:hover { border-color: rgba(0,229,255,0.3); }
.cert-icon { font-size: 1.5rem; flex-shrink: 0; margin-top: 2px; }
.cert-name { font-size: 0.85rem; color: var(--text); font-weight: 500; line-height: 1.4; }
.cert-issuer { font-size: 0.72rem; color: var(--muted); margin-top: 4px; letter-spacing: 0.05em; }

/* Contact */
#contact {
  padding: 8rem 4rem; text-align: center;
  background: var(--surface);
}
.contact-heading {
  font-family: var(--font-display);
  font-size: clamp(2.5rem, 6vw, 5rem);
  font-weight: 800; letter-spacing: -0.03em;
  line-height: 1; margin-bottom: 1.5rem;
}
.contact-heading .line2 { color: var(--accent); display: block; }
.contact-sub { color: var(--muted); font-size: 0.9rem; max-width: 440px; margin: 0 auto 3rem; line-height: 1.8; }
.contact-email {
  display: inline-block; font-size: 1rem;
  color: var(--accent); text-decoration: none; letter-spacing: 0.05em;
  border-bottom: 1px solid rgba(0,229,255,0.3);
  padding-bottom: 4px; margin-bottom: 3rem;
  transition: border-color 0.2s;
}
.contact-email:hover { border-color: var(--accent); }
.social-row { display: flex; justify-content: center; gap: 1.5rem; flex-wrap: wrap; }
.social-link {
  display: flex; align-items: center; gap: 8px;
  color: var(--muted); text-decoration: none; font-size: 0.78rem;
  letter-spacing: 0.1em; text-transform: uppercase;
  padding: 0.6rem 1.2rem; border: 1px solid var(--border);
  border-radius: 2px; transition: all 0.2s;
}
.social-link:hover { color: var(--accent); border-color: var(--accent); }

/* Footer */
footer {
  padding: 1.5rem 4rem; border-top: 1px solid var(--border);
  display: flex; justify-content: space-between; align-items: center;
  color: var(--muted); font-size: 0.72rem; letter-spacing: 0.08em;
}

/* Animations */
.fade-up {
  opacity: 0; transform: translateY(28px);
  transition: opacity 0.7s cubic-bezier(0.16,1,0.3,1), transform 0.7s cubic-bezier(0.16,1,0.3,1);
}
.fade-up.visible { opacity: 1; transform: translateY(0); }
.fade-up:nth-child(2) { transition-delay: 0.1s; }
.fade-up:nth-child(3) { transition-delay: 0.2s; }
.fade-up:nth-child(4) { transition-delay: 0.3s; }

@media (max-width: 768px) {
  nav { padding: 1rem 1.5rem; }
  .nav-links { display: none; }
  #hero, #about, #skills, #projects, #experience, #certs, #contact { padding-left: 1.5rem; padding-right: 1.5rem; }
  .about-grid { grid-template-columns: 1fr; gap: 3rem; }
  .about-stats { grid-template-columns: 1fr 1fr; }
  footer { flex-direction: column; gap: 0.5rem; text-align: center; padding: 1.5rem; }
}
</style>
</head>
<body>

<div class="cursor" id="cursor"></div>
<div class="cursor-ring" id="cursorRing"></div>

<div class="orb orb1"></div>
<div class="orb orb2"></div>
<div class="orb orb3"></div>

<!-- NAV -->
<nav>
  <div class="nav-logo">Anil<span>Kumar</span></div>
  <ul class="nav-links">
    <li><a href="#about">About</a></li>
    <li><a href="#skills">Skills</a></li>
    <li><a href="#projects">Projects</a></li>
    <li><a href="#experience">Experience</a></li>
    <li><a href="#contact">Contact</a></li>
  </ul>
</nav>

<!-- HERO -->
<section id="hero">
  <div class="hero-label">Available for opportunities</div>
  <h1 class="hero-name fade-up">S <span class="highlight">Anil</span><br/>Kumar</h1>
  <p class="hero-role fade-up">Data Analyst &amp; ML Enthusiast</p>
  <p class="hero-desc fade-up">Transforming raw data into actionable insights. Skilled in Python, SQL, Power BI, and machine learning — building dashboards and models that drive real decisions.</p>
  <div class="hero-ctas fade-up">
    <a href="#projects" class="btn btn-primary">View Projects</a>
    <a href="mailto:s80916004@gmail.com" class="btn btn-secondary">Get in Touch</a>
  </div>

  <div class="ticker-wrap">
    <div class="ticker" id="ticker">
      <span class="ticker-item"><span class="dot"></span>Python</span>
      <span class="ticker-item"><span class="dot"></span>SQL &amp; MySQL</span>
      <span class="ticker-item"><span class="dot"></span>Power BI</span>
      <span class="ticker-item"><span class="dot"></span>Machine Learning</span>
      <span class="ticker-item"><span class="dot"></span>Pandas &amp; NumPy</span>
      <span class="ticker-item"><span class="dot"></span>Data Visualization</span>
      <span class="ticker-item"><span class="dot"></span>EDA</span>
      <span class="ticker-item"><span class="dot"></span>CNN Models</span>
      <span class="ticker-item"><span class="dot"></span>Excel &amp; Pivot Tables</span>
      <span class="ticker-item"><span class="dot"></span>Statistical Analysis</span>
      <span class="ticker-item"><span class="dot"></span>Business Reporting</span>
      <span class="ticker-item"><span class="dot"></span>Python</span>
      <span class="ticker-item"><span class="dot"></span>SQL &amp; MySQL</span>
      <span class="ticker-item"><span class="dot"></span>Power BI</span>
      <span class="ticker-item"><span class="dot"></span>Machine Learning</span>
      <span class="ticker-item"><span class="dot"></span>Pandas &amp; NumPy</span>
      <span class="ticker-item"><span class="dot"></span>Data Visualization</span>
      <span class="ticker-item"><span class="dot"></span>EDA</span>
      <span class="ticker-item"><span class="dot"></span>CNN Models</span>
      <span class="ticker-item"><span class="dot"></span>Excel &amp; Pivot Tables</span>
      <span class="ticker-item"><span class="dot"></span>Statistical Analysis</span>
      <span class="ticker-item"><span class="dot"></span>Business Reporting</span>
    </div>
  </div>
</section>

<!-- ABOUT -->
<section id="about">
  <div class="section-header">
    <span class="section-num">01 /</span>
    <h2 class="section-title">About Me</h2>
    <div class="section-line"></div>
  </div>
  <div class="about-grid">
    <div class="about-text">
      <p>I'm a Computer Science graduate from Siddartha Institute of Science and Technology (CGPA: 8.7), currently interning as a Data Analyst at Besant Technologies under an AICTE &amp; ICAC approved program.</p>
      <p>My focus is the full analytics pipeline — from messy raw datasets to polished, decision-ready dashboards. I enjoy finding the story buried in numbers and communicating it clearly to stakeholders.</p>
      <p>I've built machine learning models for image classification, SQL engines for business insight extraction, and Power BI dashboards that surface KPIs across cities, branches, and product lines.</p>
      <p>Based in Chittoor, Andhra Pradesh — open to remote and in-person opportunities across India.</p>
    </div>
    <div class="about-stats">
      <div class="stat-box">
        <div class="stat-val">8.7</div>
        <div class="stat-lbl">CGPA — B.Tech CSE</div>
      </div>
      <div class="stat-box">
        <div class="stat-val">4+</div>
        <div class="stat-lbl">Projects Completed</div>
      </div>
      <div class="stat-box">
        <div class="stat-val">2</div>
        <div class="stat-lbl">Internships</div>
      </div>
      <div class="stat-box">
        <div class="stat-val">4+</div>
        <div class="stat-lbl">Certifications</div>
      </div>
    </div>
  </div>
</section>

<!-- SKILLS -->
<section id="skills">
  <div class="section-header">
    <span class="section-num">02 /</span>
    <h2 class="section-title">Tech Stack</h2>
    <div class="section-line"></div>
  </div>
  <div class="skills-grid">
    <div class="skill-group">
      <div class="skill-group-title">Programming</div>
      <div class="skill-tags">
        <span class="skill-tag">Python</span>
        <span class="skill-tag">SQL</span>
        <span class="skill-tag">MySQL</span>
      </div>
    </div>
    <div class="skill-group">
      <div class="skill-group-title">Data & ML Libraries</div>
      <div class="skill-tags">
        <span class="skill-tag">Pandas</span>
        <span class="skill-tag">NumPy</span>
        <span class="skill-tag">Matplotlib</span>
        <span class="skill-tag">Seaborn</span>
        <span class="skill-tag">CNN / Deep Learning</span>
      </div>
    </div>
    <div class="skill-group">
      <div class="skill-group-title">Visualization & BI</div>
      <div class="skill-tags">
        <span class="skill-tag">Power BI</span>
        <span class="skill-tag">MS Excel</span>
        <span class="skill-tag">Pivot Tables</span>
        <span class="skill-tag">VLOOKUP / XLOOKUP</span>
      </div>
    </div>
    <div class="skill-group">
      <div class="skill-group-title">Analysis</div>
      <div class="skill-tags">
        <span class="skill-tag">EDA</span>
        <span class="skill-tag">Data Cleaning</span>
        <span class="skill-tag">Statistical Analysis</span>
        <span class="skill-tag">Data Modeling</span>
      </div>
    </div>
    <div class="skill-group">
      <div class="skill-group-title">Tools</div>
      <div class="skill-tags">
        <span class="skill-tag">Jupyter Notebook</span>
        <span class="skill-tag">Git</span>
        <span class="skill-tag">DBMS</span>
      </div>
    </div>
    <div class="skill-group">
      <div class="skill-group-title">Soft Skills</div>
      <div class="skill-tags">
        <span class="skill-tag">Problem Solving</span>
        <span class="skill-tag">Communication</span>
        <span class="skill-tag">Business Reporting</span>
        <span class="skill-tag">Team Collaboration</span>
      </div>
    </div>
  </div>
</section>

<!-- PROJECTS -->
<section id="projects">
  <div class="section-header">
    <span class="section-num">03 /</span>
    <h2 class="section-title">Projects</h2>
    <div class="section-line"></div>
  </div>
  <div class="projects-grid">
    <div class="project-card">
      <span class="project-icon">📊</span>
      <div class="project-name">Real Mart Analysis Dashboard</div>
      <p class="project-desc">Interactive Power BI dashboard analyzing sales performance and business KPIs with city-wise, branch-wise, and product-wise breakdowns. Identified key sales trends and improved reporting efficiency.</p>
      <div class="project-tags">
        <span class="project-tag tag-cyan">Power BI</span>
        <span class="project-tag tag-amber">KPI Design</span>
        <span class="project-tag tag-amber">Business Intelligence</span>
      </div>
    </div>
    <div class="project-card">
      <span class="project-icon">🌾</span>
      <div class="project-name">Grain Classification (CNN)</div>
      <p class="project-desc">Built a Convolutional Neural Network model to classify grain types from image datasets. Performed full pipeline: preprocessing, model training, validation, and performance evaluation.</p>
      <div class="project-tags">
        <span class="project-tag tag-cyan">Python</span>
        <span class="project-tag tag-purple">CNN</span>
        <span class="project-tag tag-purple">Deep Learning</span>
        <span class="project-tag tag-green">Image Classification</span>
      </div>
    </div>
    <div class="project-card">
      <span class="project-icon">🔍</span>
      <div class="project-name">SQL Business Insights Engine</div>
      <p class="project-desc">Designed and optimized SQL queries using JOINs, GROUP BY, and subqueries to analyze customer and sales data. Structured query design improved reporting efficiency significantly.</p>
      <div class="project-tags">
        <span class="project-tag tag-cyan">MySQL</span>
        <span class="project-tag tag-amber">Query Optimization</span>
        <span class="project-tag tag-green">Business Analytics</span>
      </div>
    </div>
    <div class="project-card">
      <span class="project-icon">📈</span>
      <div class="project-name">Exploratory Data Analysis</div>
      <p class="project-desc">End-to-end EDA using Pandas, NumPy, and Matplotlib. Identified trends, handled missing values, and extracted actionable business insights. Visual reports delivered to support data-driven decisions.</p>
      <div class="project-tags">
        <span class="project-tag tag-cyan">Python</span>
        <span class="project-tag tag-purple">Pandas</span>
        <span class="project-tag tag-purple">NumPy</span>
        <span class="project-tag tag-amber">Matplotlib</span>
      </div>
    </div>
  </div>
</section>

<!-- EXPERIENCE -->
<section id="experience">
  <div class="section-header">
    <span class="section-num">04 /</span>
    <h2 class="section-title">Experience</h2>
    <div class="section-line"></div>
  </div>
  <div class="timeline">
    <div class="timeline-item">
      <div class="timeline-period">Feb 2026 — Jun 2026</div>
      <div class="timeline-role">Data Analyst Intern</div>
      <div class="timeline-company">Besant Technologies · AICTE &amp; ICAC Approved</div>
      <ul class="timeline-bullets">
        <li>Data cleaning, dashboard creation, and business reporting using Excel, SQL, and Power BI</li>
        <li>Completed AICTE &amp; ICAC approved internship program in Data Analytics</li>
        <li>Worked on data preprocessing, analytics workflows, and business reporting tasks</li>
      </ul>
    </div>
    <div class="timeline-item">
      <div class="timeline-period">May 2025 — Jul 2025</div>
      <div class="timeline-role">AI &amp; ML Intern</div>
      <div class="timeline-company">SmartBridge</div>
      <ul class="timeline-bullets">
        <li>Conducted exploratory data analysis and preprocessing on structured datasets</li>
        <li>Built and evaluated machine learning models for classification problems</li>
      </ul>
    </div>
    <div class="timeline-item">
      <div class="timeline-period">Education</div>
      <div class="timeline-role">B.Tech in Computer Science Engineering</div>
      <div class="timeline-company">Siddartha Institute of Science and Technology · CGPA: 8.7</div>
      <ul class="timeline-bullets">
        <li>Intermediate (Class XII) — Vidyaniketan Junior College · 77.2%</li>
        <li>SSC (Class X) — Z.P. High School · 90%</li>
      </ul>
    </div>
  </div>
</section>

<!-- CERTIFICATIONS -->
<section id="certs">
  <div class="section-header">
    <span class="section-num">05 /</span>
    <h2 class="section-title">Certifications</h2>
    <div class="section-line"></div>
  </div>
  <div class="certs-grid">
    <div class="cert-card">
      <div class="cert-icon">🐍</div>
      <div>
        <div class="cert-name">The Joy of Computing Using Python</div>
        <div class="cert-issuer">NPTEL</div>
      </div>
    </div>
    <div class="cert-card">
      <div class="cert-icon">🤖</div>
      <div>
        <div class="cert-name">Artificial Intelligence &amp; Machine Learning</div>
        <div class="cert-issuer">SmartBridge · Internship Certificate</div>
      </div>
    </div>
    <div class="cert-card">
      <div class="cert-icon">📊</div>
      <div>
        <div class="cert-name">Data Analytics Internship</div>
        <div class="cert-issuer">Codec Technologies Pvt. Ltd.</div>
      </div>
    </div>
    <div class="cert-card">
      <div class="cert-icon">🌐</div>
      <div>
        <div class="cert-name">Web Development Internship</div>
        <div class="cert-issuer">EdunoVerse Tech Solutions</div>
      </div>
    </div>
  </div>
</section>

<!-- CONTACT -->
<section id="contact">
  <h2 class="contact-heading">
    Let's Work<span class="line2">Together.</span>
  </h2>
  <p class="contact-sub">I'm actively looking for Data Analyst roles. If you have an opportunity or just want to connect, my inbox is open.</p>
  <a href="mailto:s80916004@gmail.com" class="contact-email">s80916004@gmail.com</a>
  <div class="social-row">
    <a href="https://www.linkedin.com/in/s-anil-kumar-2820b0295" class="social-link" target="_blank">LinkedIn ↗</a>
    <a href="https://github.com/YOUR_GITHUB" class="social-link" target="_blank">GitHub ↗</a>
    <a href="tel:+919392995493" class="social-link">+91 93929 95493</a>
  </div>
</section>

<!-- FOOTER -->
<footer>
  <span>© 2025 S Anil Kumar</span>
  <span>Chittoor, Andhra Pradesh, India</span>
  <span>Built with 💙 &amp; Data</span>
</footer>

<script>
// Custom cursor
const cursor = document.getElementById('cursor');
const ring = document.getElementById('cursorRing');
let mx = 0, my = 0, rx = 0, ry = 0;
document.addEventListener('mousemove', e => { mx = e.clientX; my = e.clientY; cursor.style.left = mx + 'px'; cursor.style.top = my + 'px'; });
(function animateRing() {
  rx += (mx - rx) * 0.12; ry += (my - ry) *.12;
  ring.style.left = rx + 'px'; ring.style.top = ry + 'px';
  requestAnimationFrame(animateRing);
})();
document.querySelectorAll('a, button').forEach(el => {
  el.addEventListener('mouseenter', () => { cursor.style.transform = 'translate(-50%,-50%) scale(2)'; ring.style.opacity = '0'; });
  el.addEventListener('mouseleave', () => { cursor.style.transform = 'translate(-50%,-50%) scale(1)'; ring.style.opacity = '0.5'; });
});

// Scroll fade-in
const observer = new IntersectionObserver(entries => {
  entries.forEach(e => { if (e.isIntersecting) e.target.classList.add('visible'); });
}, { threshold: 0.12 });
document.querySelectorAll('.fade-up').forEach(el => observer.observe(el));

// Trigger hero fades immediately
setTimeout(() => { document.querySelectorAll('#hero .fade-up').forEach((el, i) => { setTimeout(() => el.classList.add('visible'), i * 120); }); }, 100);

// Observe all section children
document.querySelectorAll('.project-card, .skill-group, .cert-card, .timeline-item, .stat-box').forEach(el => {
  el.classList.add('fade-up'); observer.observe(el);
});
</script>
</body>
</html>
