<!DOCTYPE html>
<html lang="en" class="scroll-smooth">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>Aether Studio — Digital Product & Brand Agency</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600&family=Plus+Jakarta+Sans:wght@600;700;800&display=swap" rel="stylesheet" />
  <style>
    :root {
      --bg-primary: #050814;
      --bg-secondary: #0b1021;
      --card-bg: rgba(17, 24, 49, 0.65);
      --card-border: rgba(255, 255, 255, 0.08);
      --text-primary: #f8fafc;
      --text-secondary: #94a3b8;
      --accent-indigo: #6366f1;
      --accent-cyan: #06b6d4;
      --accent-emerald: #10b981;
      --nav-bg: rgba(5, 8, 20, 0.78);
      --shadow: 0 20px 50px rgba(0, 0, 0, 0.45);
    }

    body.light-mode {
      --bg-primary: #f8fafc;
      --bg-secondary: #eef2ff;
      --card-bg: rgba(255, 255, 255, 0.85);
      --card-border: rgba(15, 23, 42, 0.08);
      --text-primary: #0f172a;
      --text-secondary: #475569;
      --nav-bg: rgba(248, 250, 252, 0.85);
      --shadow: 0 20px 45px rgba(15, 23, 42, 0.08);
    }

    * {
      box-sizing: border-box;
      margin: 0;
      padding: 0;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background-color: var(--bg-primary);
      color: var(--text-primary);
      line-height: 1.6;
      overflow-x: hidden;
      transition: background-color 0.35s ease, color 0.35s ease;
    }

    h1, h2, h3, h4, .brand {
      font-family: 'Plus Jakarta Sans', sans-serif;
      letter-spacing: -0.02em;
    }

    /* Ambient Orbs */
    .ambient-bg {
      position: fixed;
      inset: 0;
      z-index: -1;
      overflow: hidden;
      pointer-events: none;
    }

    .orb {
      position: absolute;
      border-radius: 50%;
      filter: blur(110px);
      opacity: 0.38;
      animation: float 16s ease-in-out infinite alternate;
    }

    .orb-1 {
      width: 440px;
      height: 440px;
      background: var(--accent-indigo);
      top: -100px;
      left: -80px;
    }

    .orb-2 {
      width: 380px;
      height: 380px;
      background: var(--accent-cyan);
      bottom: 8%;
      right: -60px;
      animation-delay: -6s;
    }

    @keyframes float {
      0% { transform: translate(0, 0) scale(1); }
      100% { transform: translate(40px, 35px) scale(1.12); }
    }

    .container {
      width: 100%;
      max-width: 1180px;
      margin: 0 auto;
      padding: 0 24px;
    }

    /* Navigation */
    header {
      position: sticky;
      top: 0;
      z-index: 100;
      background: var(--nav-bg);
      backdrop-filter: blur(16px);
      -webkit-backdrop-filter: blur(16px);
      border-bottom: 1px solid var(--card-border);
    }

    .nav-inner {
      display: flex;
      align-items: center;
      justify-content: space-between;
      height: 76px;
    }

    .brand {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 1.25rem;
      font-weight: 800;
      color: var(--text-primary);
      text-decoration: none;
    }

    .brand-badge {
      width: 34px;
      height: 34px;
      border-radius: 10px;
      background: linear-gradient(135deg, var(--accent-indigo), var(--accent-cyan));
      display: grid;
      place-items: center;
      color: #fff;
      font-weight: 800;
      font-size: 1rem;
      box-shadow: 0 6px 20px rgba(99, 102, 241, 0.4);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 30px;
      list-style: none;
    }

    .nav-links a {
      color: var(--text-secondary);
      text-decoration: none;
      font-size: 0.94rem;
      font-weight: 500;
      transition: color 0.2s;
    }

    .nav-links a:hover {
      color: var(--text-primary);
    }

    .nav-actions {
      display: flex;
      align-items: center;
      gap: 12px;
    }

    .icon-btn {
      width: 40px;
      height: 40px;
      border-radius: 10px;
      border: 1px solid var(--card-border);
      background: var(--card-bg);
      color: var(--text-primary);
      cursor: pointer;
      display: grid;
      place-items: center;
      transition: transform 0.2s, border-color 0.2s;
    }

    .icon-btn:hover {
      transform: translateY(-2px);
      border-color: var(--accent-indigo);
    }

    .btn {
      display: inline-flex;
      align-items: center;
      justify-content: center;
      gap: 8px;
      padding: 12px 22px;
      border-radius: 12px;
      font-weight: 600;
      font-size: 0.95rem;
      text-decoration: none;
      cursor: pointer;
      border: none;
      transition: transform 0.2s ease, box-shadow 0.2s ease, background 0.2s ease;
    }

    .btn-primary {
      background: linear-gradient(135deg, var(--accent-indigo), #4f46e5);
      color: #fff;
      box-shadow: 0 10px 25px rgba(99, 102, 241, 0.35);
    }

    .btn-primary:hover {
      transform: translateY(-2px);
      box-shadow: 0 14px 30px rgba(99, 102, 241, 0.5);
    }

    .btn-secondary {
      background: var(--card-bg);
      color: var(--text-primary);
      border: 1px solid var(--card-border);
    }

    .btn-secondary:hover {
      border-color: var(--accent-cyan);
      transform: translateY(-2px);
    }

    .mobile-toggle {
      display: none;
    }

    /* Hero Section */
    .hero {
      padding: 96px 0 72px;
      text-align: center;
    }

    .pill-tag {
      display: inline-flex;
      align-items: center;
      gap: 8px;
      padding: 6px 16px;
      border-radius: 999px;
      background: rgba(99, 102, 241, 0.14);
      border: 1px solid rgba(99, 102, 241, 0.35);
      color: #818cf8;
      font-size: 0.85rem;
      font-weight: 600;
      margin-bottom: 24px;
    }

    .pulse-dot {
      width: 8px;
      height: 8px;
      border-radius: 50%;
      background: var(--accent-emerald);
      box-shadow: 0 0 0 4px rgba(16, 185, 129, 0.25);
    }

    .hero h1 {
      font-size: clamp(2.5rem, 5.5vw, 4.4rem);
      font-weight: 800;
      line-height: 1.1;
      max-width: 860px;
      margin: 0 auto 22px;
    }

    .gradient-text {
      background: linear-gradient(135deg, #818cf8 0%, #22d3ee 50%, #34d399 100%);
      -webkit-background-clip: text;
      -webkit-text-fill-color: transparent;
    }

    .hero p {
      font-size: 1.15rem;
      color: var(--text-secondary);
      max-width: 620px;
      margin: 0 auto 36px;
    }

    .hero-cta {
      display: flex;
      justify-content: center;
      gap: 16px;
      flex-wrap: wrap;
      margin-bottom: 64px;
    }

    .stats-bar {
      display: grid;
      grid-template-columns: repeat(3, 1fr);
      gap: 20px;
      max-width: 780px;
      margin: 0 auto;
      padding: 24px;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 20px;
      backdrop-filter: blur(14px);
      box-shadow: var(--shadow);
    }

    .stat-item h3 {
      font-size: 1.85rem;
      font-weight: 800;
      color: var(--text-primary);
    }

    .stat-item p {
      font-size: 0.88rem;
      color: var(--text-secondary);
      margin: 0;
    }

    /* Section Headings */
    section {
      padding: 84px 0;
    }

    .section-header {
      text-align: center;
      max-width: 640px;
      margin: 0 auto 52px;
    }

    .section-header span {
      display: block;
      font-size: 0.82rem;
      font-weight: 700;
      text-transform: uppercase;
      letter-spacing: 0.12em;
      color: var(--accent-cyan);
      margin-bottom: 10px;
    }

    .section-header h2 {
      font-size: clamp(1.9rem, 3.5vw, 2.75rem);
      margin-bottom: 14px;
    }

    .section-header p {
      color: var(--text-secondary);
      font-size: 1.05rem;
    }

    /* Services Grid */
    .grid-3 {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(290px, 1fr));
      gap: 24px;
    }

    .glass-card {
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      border-radius: 22px;
      padding: 32px;
      backdrop-filter: blur(14px);
      box-shadow: var(--shadow);
      transition: transform 0.25s ease, border-color 0.25s ease;
    }

    .glass-card:hover {
      transform: translateY(-6px);
      border-color: rgba(99, 102, 241, 0.45);
    }

    .service-icon {
      width: 50px;
      height: 50px;
      border-radius: 14px;
      display: grid;
      place-items: center;
      font-size: 1.4rem;
      margin-bottom: 20px;
      background: linear-gradient(135deg, rgba(99, 102, 241, 0.2), rgba(6, 182, 212, 0.2));
      border: 1px solid rgba(99, 102, 241, 0.3);
    }

    .glass-card h3 {
      font-size: 1.3rem;
      margin-bottom: 10px;
    }

    .glass-card p {
      color: var(--text-secondary);
      font-size: 0.96rem;
    }

    /* Portfolio Filter & Cards */
    .filter-tabs {
      display: flex;
      justify-content: center;
      gap: 10px;
      flex-wrap: wrap;
      margin-bottom: 38px;
    }

    .filter-btn {
      padding: 9px 18px;
      border-radius: 999px;
      border: 1px solid var(--card-border);
      background: var(--card-bg);
      color: var(--text-secondary);
      font-weight: 600;
      font-size: 0.88rem;
      cursor: pointer;
      transition: all 0.2s;
    }

    .filter-btn.active,
    .filter-btn:hover {
      background: var(--accent-indigo);
      color: #fff;
      border-color: var(--accent-indigo);
    }

    .work-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(320px, 1fr));
      gap: 26px;
    }

    .work-card {
      border-radius: 22px;
      overflow: hidden;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      box-shadow: var(--shadow);
      transition: transform 0.25s ease;
    }

    .work-card:hover {
      transform: translateY(-6px);
    }

    .work-preview {
      height: 210px;
      padding: 24px;
      display: flex;
      flex-direction: column;
      justify-content: space-between;
      color: #fff;
      position: relative;
    }

    .work-tag {
      align-self: flex-start;
      padding: 5px 12px;
      border-radius: 999px;
      background: rgba(0, 0, 0, 0.3);
      backdrop-filter: blur(8px);
      font-size: 0.78rem;
      font-weight: 600;
    }

    .work-body {
      padding: 24px;
    }

    .work-body h3 {
      font-size: 1.25rem;
      margin-bottom: 8px;
    }

    .work-body p {
      color: var(--text-secondary);
      font-size: 0.93rem;
      margin-bottom: 18px;
    }

    /* Pricing Switcher */
    .billing-toggle {
      display: inline-flex;
      align-items: center;
      gap: 12px;
      background: var(--card-bg);
      border: 1px solid var(--card-border);
      padding: 6px;
      border-radius: 999px;
      margin-top: 18px;
    }

    .billing-btn {
      padding: 8px 18px;
      border-radius: 999px;
      border: none;
      background: transparent;
      color: var(--text-secondary);
      font-weight: 600;
      font-size: 0.88rem;
      cursor: pointer;
    }

    .billing-btn.active {
      background: var(--accent-indigo);
      color: #fff;
    }

    .pricing-card.featured {
      border: 2px solid var(--accent-indigo);
      position: relative;
    }

    .popular-badge {
      position: absolute;
      top: -13px;
      right: 24px;
      background: linear-gradient(135deg, var(--accent-indigo), var(--accent-cyan));
      color: #fff;
      font-size: 0.75rem;
      font-weight: 700;
      padding: 4px 12px;
      border-radius: 999px;
    }

    .price {
      font-size: 2.5rem;
      font-weight: 800;
      margin: 16px 0;
      font-family: 'Plus Jakarta Sans', sans-serif;
    }

    .price small {
      font-size: 0.95rem;
      font-weight: 500;
      color: var(--text-secondary);
    }

    .feature-list {
      list-style: none;
      margin: 20px 0 28px;
      display: grid;
      gap: 12px;
    }

    .feature-list li {
      display: flex;
      align-items: center;
      gap: 10px;
      color: var(--text-secondary);
      font-size: 0.94rem;
    }

    .feature-list li::before {
      content: "✓";
      color: var(--accent-emerald);
      font-weight: 800;
    }

    /* Contact Section */
    .contact-wrapper {
      display: grid;
      grid-template-columns: 1fr 1.2fr;
      gap: 36px;
      align-items: start;
    }

    .form-group {
      margin-bottom: 18px;
    }

    label {
      display: block;
      font-size: 0.88rem;
      font-weight: 600;
      margin-bottom: 8px;
    }

    input, select, textarea {
      width: 100%;
      padding: 13px 16px;
      border-radius: 12px;
      border: 1px solid var(--card-border);
      background: rgba(15, 23, 42, 0.45);
      color: var(--text-primary);
      font-family: inherit;
      font-size: 0.95rem;
      outline: none;
      transition: border-color 0.2s;
    }

    body.light-mode input,
    body.light-mode select,
    body.light-mode textarea {
      background: rgba(241, 245, 249, 0.9);
    }

    input:focus, select:focus, textarea:focus {
      border-color: var(--accent-cyan);
    }

    /* Footer */
    footer {
      border-top: 1px solid var(--card-border);
      padding: 40px 0;
      text-align: center;
      color: var(--text-secondary);
      font-size: 0.9rem;
    }

    /* Toast */
    .toast {
      position: fixed;
      bottom: 24px;
      right: 24px;
      background: #0f172a;
      color: #fff;
      border: 1px solid var(--accent-emerald);
      padding: 14px 20px;
      border-radius: 14px;
      box-shadow: 0 15px 35px rgba(0, 0, 0, 0.4);
      transform: translateY(120px);
      opacity: 0;
      transition: all 0.3s ease;
      z-index: 200;
    }

    .toast.show {
      transform: translateY(0);
      opacity: 1;
    }

    @media (max-width: 860px) {
      .nav-links {
        display: none;
        position: absolute;
        top: 76px;
        left: 0;
        right: 0;
        background: var(--bg-secondary);
        flex-direction: column;
        padding: 24px;
        border-bottom: 1px solid var(--card-border);
      }

      .nav-links.open {
        display: flex;
      }

      .mobile-toggle {
        display: grid;
      }

      .stats-bar {
        grid-template-columns: 1fr;
      }

      .contact-wrapper {
        grid-template-columns: 1fr;
      }
    }
  </style>
</head>
<body>
  <div class="ambient-bg">
    <div class="orb orb-1"></div>
    <div class="orb orb-2"></div>
  </div>

  <!-- Navigation -->
  <header>
    <div class="container nav-inner">
      <a href="#" class="brand">
        <span class="brand-badge">A</span>
        <span>Aether Studio</span>
      </a>

      <ul class="nav-links" id="navLinks">
        <li><a href="#services">Services</a></li>
        <li><a href="#work">Selected Work</a></li>
        <li><a href="#pricing">Pricing</a></li>
        <li><a href="#contact">Contact</a></li>
      </ul>

      <div class="nav-actions">
        <button class="icon-btn" id="themeToggle" aria-label="Toggle theme" title="Switch theme">☀️</button>
        <a href="#contact" class="btn btn-primary">Start a Project</a>
        <button class="icon-btn mobile-toggle" id="menuToggle" aria-label="Toggle menu">☰</button>
      </div>
    </div>
  </header>

  <!-- Hero -->
  <main>
    <section class="hero container">
      <div class="pill-tag">
        <span class="pulse-dot"></span>
        <span>Available for Q1/Q2 Product Launches</span>
      </div>
      <h1>We craft <span class="gradient-text">digital products</span> &amp; brands built to stand out.</h1>
      <p>Aether Studio blends conversion-focused UI/UX design, expressive brand identities, and high-speed web engineering for ambitious teams.</p>
      <div class="hero-cta">
        <a href="#work" class="btn btn-primary">Explore Our Work →</a>
        <a href="#pricing" class="btn btn-secondary">View Packages</a>
      </div>

      <div class="stats-bar">
        <div class="stat-item">
          <h3>98%</h3>
          <p>Client Satisfaction Score</p>
        </div>
        <div class="stat-item">
          <h3>120+</h3>
          <p>Products Shipped Globally</p>
        </div>
        <div class="stat-item">
          <h3>3.4x</h3>
          <p>Average Conversion Lift</p>
        </div>
      </div>
    </section>

    <!-- Services -->
    <section id="services" class="container">
      <div class="section-header">
        <span>What We Do</span>
        <h2>End-to-end execution from concept to launch</h2>
        <p>Every engagement pairs senior product designers with full-stack frontend engineers.</p>
      </div>

      <div class="grid-3">
        <div class="glass-card">
          <div class="service-icon">✦</div>
          <h3>Product UI/UX Design</h3>
          <p>User research, interactive Figma prototypes, and scalable design systems engineered for clarity and retention.</p>
        </div>
        <div class="glass-card">
          <div class="service-icon">⚡</div>
          <h3>Web Engineering</h3>
          <p>Lightning-fast marketing sites and web applications built with clean, accessible, semantic code and 99+ Lighthouse scores.</p>
        </div>
        <div class="glass-card">
          <div class="service-icon">◈</div>
          <h3>Brand Identity Systems</h3>
          <p>Distinctive visual identities, typography hierarchies, and art direction that turn visitors into loyal advocates.</p>
        </div>
      </div>
    </section>

    <!-- Portfolio -->
    <section id="work" class="container">
      <div class="section-header">
        <span>Selected Work</span>
        <h2>Recent launches &amp; case studies</h2>
        <p>Filter by discipline to explore how we help startups and modern enterprises scale.</p>
      </div>

      <div class="filter-tabs" id="filterTabs">
        <button class="filter-btn active" data-filter="all">All Work</button>
        <button class="filter-btn" data-filter="uiux">Product UI/UX</button>
        <button class="filter-btn" data-filter="brand">Brand Systems</button>
        <button class="filter-btn" data-filter="web">Web Engineering</button>
      </div>

      <div class="work-grid" id="workGrid">
        <article class="work-card" data-category="uiux">
          <div class="work-preview" style="background: linear-gradient(135deg, #4f46e5, #06b6d4);">
            <span class="work-tag">Product UI/UX</span>
            <h4>NovaPay Treasury</h4>
          </div>
          <div class="work-body">
            <h3>Real-Time Cashflow OS</h3>
            <p>Redesigned multi-currency analytics and automated approvals, cutting onboarding drop-off by 42%.</p>
            <button class="btn btn-secondary" onclick="showToast('Case study preview opened for NovaPay Treasury')">View Case Study</button>
          </div>
        </article>

        <article class="work-card" data-category="brand">
          <div class="work-preview" style="background: linear-gradient(135deg, #059669, #0284c7);">
            <span class="work-tag">Brand Systems</span>
            <h4>Solstice Climate</h4>
          </div>
          <div class="work-body">
            <h3>Clean Energy Rebrand</h3>
            <p>Created a bold visual language, 3D data visuals, and modular web guidelines for Series B expansion.</p>
            <button class="btn btn-secondary" onclick="showToast('Case study preview opened for Solstice Climate')">View Case Study</button>
          </div>
        </article>

        <article class="work-card" data-category="web">
          <div class="work-preview" style="background: linear-gradient(135deg, #7c3aed, #ec4899);">
            <span class="work-tag">Web Engineering</span>
            <h4>Kinetix AI Studio</h4>
          </div>
          <div class="work-body">
            <h3>Interactive Web Platform</h3>
            <p>Built a sub-second interactive product showcase with fluid micro-interactions and zero layout shift.</p>
            <button class="btn btn-secondary" onclick="showToast('Case study preview opened for Kinetix AI Studio')">View Case Study</button>
          </div>
        </article>
      </div>
    </section>

    <!-- Pricing -->
    <section id="pricing" class="container">
      <div class="section-header">
        <span>Transparent Plans</span>
        <h2>Flexible retainers &amp; launch sprints</h2>
        <p>Switch to annual billing to save 20% on ongoing product partnerships.</p>
        <div class="billing-toggle">
          <button class="billing-btn active" id="monthlyBtn">Monthly</button>
          <button class="billing-btn" id="annualBtn">Annual (Save 20%)</button>
        </div>
      </div>

      <div class="grid-3">
        <div class="glass-card pricing-card">
          <h3>Launch Sprint</h3>
          <p>Ideal for high-converting landing pages &amp; MVP launches.</p>
          <div class="price" data-monthly="$3,900" data-annual="$3,120">$3,900 <small>/ project</small></div>
          <ul class="feature-list">
            <li>Custom UI/UX up to 5 pages</li>
            <li>Responsive frontend build</li>
            <li>2-week turnaround</li>
          </ul>
          <a href="#contact" class="btn btn-secondary" style="width:100%;" onclick="selectPlan('Launch Sprint')">Choose Launch Sprint</a>
        </div>

        <div class="glass-card pricing-card featured">
          <span class="popular-badge">Most Popular</span>
          <h3>Growth Partner</h3>
          <p>Dedicated senior design &amp; engineering squad on demand.</p>
          <div class="price" data-monthly="$6,500" data-annual="$5,200">$6,500 <small>/ month</small></div>
          <ul class="feature-list">
            <li>Unlimited design &amp; dev requests</li>
            <li>Full Figma component library</li>
            <li>48-hour average delivery</li>
            <li>Slack &amp; async Loom updates</li>
          </ul>
          <a href="#contact" class="btn btn-primary" style="width:100%;" onclick="selectPlan('Growth Partner')">Choose Growth Partner</a>
        </div>

        <div class="glass-card pricing-card">
          <h3>Scale Enterprise</h3>
          <p>Full-scale product transformation and multi-brand systems.</p>
          <div class="price" data-monthly="$11,000" data-annual="$8,800">$11,000 <small>/ month</small></div>
          <ul class="feature-list">
            <li>2 dedicated senior product teams</li>
            <li>Custom design tokens &amp; docs</li>
            <li>Priority roadmap workshops</li>
          </ul>
          <a href="#contact" class="btn btn-secondary" style="width:100%;" onclick="selectPlan('Scale Enterprise')">Choose Scale Enterprise</a>
        </div>
      </div>
    </section>

    <!-- Contact -->
    <section id="contact" class="container">
      <div class="contact-wrapper glass-card">
        <div>
          <span style="color:var(--accent-cyan);font-weight:700;font-size:0.82rem;text-transform:uppercase;letter-spacing:0.1em;">Let’s Build Together</span>
          <h2 style="font-size:2.1rem;margin:10px 0 14px;">Tell us about your next milestone</h2>
          <p style="color:var(--text-secondary);margin-bottom:24px;">Send over a quick brief and we will reply within one business day with tailored ideas and timeline estimates.</p>
          <button type="button" class="btn btn-secondary" onclick="copyEmail()">📋 Copy hello@aetherstudio.design</button>
        </div>

        <form id="contactForm">
          <div class="form-group">
            <label for="name">Your Name</label>
            <input type="text" id="name" placeholder="Alex Rivera" required />
          </div>
          <div class="form-group">
            <label for="email">Work Email</label>
            <input type="email" id="email" placeholder="alex@company.com" required />
          </div>
          <div class="form-group">
            <label for="planSelect">Interested Package</label>
            <select id="planSelect">
              <option value="Launch Sprint">Launch Sprint</option>
              <option value="Growth Partner" selected>Growth Partner</option>
              <option value="Scale Enterprise">Scale Enterprise</option>
            </select>
          </div>
          <div class="form-group">
            <label for="message">Project Goals</label>
            <textarea id="message" rows="4" placeholder="Share your timeline, goals, or links..." required></textarea>
          </div>
          <button type="submit" class="btn btn-primary" style="width:100%;">Send Inquiry →</button>
        </form>
      </div>
    </section>
  </main>

  <footer>
    <div class="container">
      <p>© 2026 Aether Studio. Crafted with precision and clean code.</p>
    </div>
  </footer>

  <div class="toast" id="toast"></div>

  <script>
    // Theme Toggle
    const themeToggle = document.getElementById('themeToggle');
    themeToggle.addEventListener('click', () => {
      document.body.classList.toggle('light-mode');
      const isLight = document.body.classList.contains('light-mode');
      themeToggle.textContent = isLight ? '🌙' : '☀️';
    });

    // Mobile Menu
    const menuToggle = document.getElementById('menuToggle');
    const navLinks = document.getElementById('navLinks');
    menuToggle.addEventListener('click', () => navLinks.classList.toggle('open'));

    // Portfolio Filtering
    const filterBtns = document.querySelectorAll('.filter-btn');
    const workCards = document.querySelectorAll('.work-card');
    filterBtns.forEach(btn => {
      btn.addEventListener('click', () => {
        filterBtns.forEach(b => b.classList.remove('active'));
        btn.classList.add('active');
        const filter = btn.dataset.filter;
        workCards.forEach(card => {
          card.style.display = (filter === 'all' || card.dataset.category === filter) ? 'block' : 'none';
        });
      });
    });

    // Pricing Switcher
    const monthlyBtn = document.getElementById('monthlyBtn');
    const annualBtn = document.getElementById('annualBtn');
    const priceEls = document.querySelectorAll('.price');

    function setBilling(mode) {
      monthlyBtn.classList.toggle('active', mode === 'monthly');
      annualBtn.classList.toggle('active', mode === 'annual');
      priceEls.forEach(el => {
        const suffix = el.querySelector('small').outerHTML;
        el.innerHTML = `${el.dataset[mode]} ${suffix}`;
      });
    }

    monthlyBtn.addEventListener('click', () => setBilling('monthly'));
    annualBtn.addEventListener('click', () => setBilling('annual'));

    function selectPlan(planName) {
      document.getElementById('planSelect').value = planName;
    }

    // Toast Notification
    function showToast(msg) {
      const toast = document.getElementById('toast');
      toast.textContent = msg;
      toast.classList.add('show');
      setTimeout(() => toast.classList.remove('show'), 3200);
    }

    function copyEmail() {
      navigator.clipboard?.writeText('hello@aetherstudio.design');
      showToast('Copied hello@aetherstudio.design to clipboard!');
    }

    // Contact Form Submission
    document.getElementById('contactForm').addEventListener('submit', (e) => {
      e.preventDefault();
      const name = document.getElementById('name').value.trim();
      showToast(`Thanks ${name}! Your inquiry has been received.`);
      e.target.reset();
    });
  </script>
</body>
</html>
