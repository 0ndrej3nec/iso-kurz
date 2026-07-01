<!DOCTYPE html>
<html lang="cs">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  <title>ISO 9001 pro vedoucí pracovníky | Online kurz</title>
  <link rel="preconnect" href="https://fonts.googleapis.com" />
  <link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
  <link href="https://fonts.googleapis.com/css2?family=Inter:opsz,wght@14..32,400;14..32,500;14..32,600;14..32,700;14..32,800&display=swap" rel="stylesheet" />
  <style>
    * {
      margin: 0;
      padding: 0;
      box-sizing: border-box;
    }

    :root {
      --primary: #003366;
      --primary-light: #1a4d7a;
      --primary-dark: #002244;
      --accent: #e6b800;
      --accent-light: #ffd700;
      --bg-light: #f8faff;
      --bg-white: #ffffff;
      --text-dark: #1a1a2e;
      --text-muted: #4a4a6a;
      --text-light: #f0f4ff;
      --shadow: 0 20px 40px -12px rgba(0, 20, 50, 0.15);
      --shadow-hover: 0 30px 50px -12px rgba(0, 20, 50, 0.25);
      --radius: 16px;
      --radius-sm: 10px;
      --transition: 0.3s ease;
      --max-width: 1200px;
    }

    html {
      scroll-behavior: smooth;
    }

    body {
      font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
      background: var(--bg-light);
      color: var(--text-dark);
      line-height: 1.6;
    }

    .container {
      max-width: var(--max-width);
      margin: 0 auto;
      padding: 0 24px;
    }

    /* ----- TYPOGRAPHY ----- */
    h1, h2, h3, h4 {
      font-weight: 700;
      line-height: 1.2;
      letter-spacing: -0.02em;
    }

    h1 { font-size: clamp(2.4rem, 6vw, 4.2rem); }
    h2 { font-size: clamp(2rem, 4vw, 3rem); }
    h3 { font-size: clamp(1.4rem, 2.5vw, 1.8rem); }
    h4 { font-size: 1.2rem; }

    .section-tag {
      display: inline-block;
      background: var(--accent);
      color: var(--primary-dark);
      font-weight: 700;
      font-size: 0.8rem;
      text-transform: uppercase;
      letter-spacing: 0.08em;
      padding: 4px 14px;
      border-radius: 30px;
      margin-bottom: 12px;
    }

    .section-title {
      margin-bottom: 16px;
    }

    .section-subtitle {
      font-size: 1.1rem;
      color: var(--text-muted);
      max-width: 700px;
      margin-bottom: 40px;
    }

    /* ----- BUTTONS ----- */
    .btn {
      display: inline-flex;
      align-items: center;
      gap: 10px;
      padding: 14px 32px;
      border: none;
      border-radius: 50px;
      font-weight: 600;
      font-size: 1rem;
      cursor: pointer;
      transition: var(--transition);
      text-decoration: none;
      background: var(--primary);
      color: #fff;
      box-shadow: 0 4px 12px rgba(0, 51, 102, 0.25);
    }

    .btn:hover {
      transform: translateY(-3px);
      box-shadow: 0 12px 24px rgba(0, 51, 102, 0.35);
      background: var(--primary-light);
    }

    .btn-accent {
      background: var(--accent);
      color: var(--primary-dark);
      box-shadow: 0 4px 12px rgba(230, 184, 0, 0.35);
    }

    .btn-accent:hover {
      background: var(--accent-light);
      box-shadow: 0 12px 24px rgba(230, 184, 0, 0.45);
    }

    .btn-outline {
      background: transparent;
      color: #fff;
      border: 2px solid rgba(255,255,255,0.4);
      box-shadow: none;
    }

    .btn-outline:hover {
      background: rgba(255,255,255,0.08);
      border-color: #fff;
      transform: translateY(-3px);
      box-shadow: 0 12px 24px rgba(0,0,0,0.15);
    }

    /* ----- NAV ----- */
    nav {
      position: fixed;
      top: 0;
      left: 0;
      width: 100%;
      z-index: 1000;
      background: rgba(255,255,255,0.85);
      backdrop-filter: blur(12px);
      border-bottom: 1px solid rgba(0,0,0,0.04);
      padding: 12px 0;
      transition: var(--transition);
    }

    nav .container {
      display: flex;
      align-items: center;
      justify-content: space-between;
    }

    .nav-logo {
      font-weight: 800;
      font-size: 1.25rem;
      color: var(--primary);
      letter-spacing: -0.5px;
      display: flex;
      align-items: center;
      gap: 8px;
    }

    .nav-logo span {
      color: var(--accent);
    }

    .nav-links {
      display: flex;
      align-items: center;
      gap: 28px;
      list-style: none;
    }

    .nav-links a {
      text-decoration: none;
      color: var(--text-dark);
      font-weight: 500;
      font-size: 0.95rem;
      transition: var(--transition);
      border-bottom: 2px solid transparent;
      padding-bottom: 4px;
    }

    .nav-links a:hover {
      color: var(--primary);
      border-bottom-color: var(--accent);
    }

    .nav-cta {
      padding: 8px 20px;
      border-radius: 40px;
      background: var(--primary);
      color: #fff !important;
      font-weight: 600;
      border-bottom: none !important;
    }

    .nav-cta:hover {
      background: var(--primary-light);
      color: #fff !important;
      border-bottom: none !important;
    }

    .nav-toggle {
      display: none;
      flex-direction: column;
      gap: 5px;
      background: none;
      border: none;
      cursor: pointer;
      padding: 4px;
    }

    .nav-toggle span {
      width: 26px;
      height: 3px;
      background: var(--primary);
      border-radius: 4px;
      transition: var(--transition);
    }

    /* ----- HERO ----- */
    .hero {
      padding: 140px 0 80px;
      background: linear-gradient(135deg, var(--primary-dark) 0%, var(--primary) 60%, var(--primary-light) 100%);
      color: #fff;
      position: relative;
      overflow: hidden;
      margin-top: 0;
    }

    .hero::after {
      content: '';
      position: absolute;
      top: -40%;
      right: -10%;
      width: 600px;
      height: 600px;
      background: radial-gradient(circle, rgba(230,184,0,0.08) 0%, transparent 70%);
      border-radius: 50%;
      pointer-events: none;
    }

    .hero .container {
      position: relative;
      z-index: 2;
      display: grid;
      grid-template-columns: 1fr 1fr;
      gap: 60px;
      align-items: center;
    }

    .hero-content h1 {
      margin-bottom: 20px;
    }

    .hero-content h1 span {
      color: var(--accent);
    }

    .hero-content p {
      font-size: 1.15rem;
      opacity: 0.85;
      max-width: 540px;
      margin-bottom: 32px;
      line-height: 1.7;
    }

    .hero-badges {
      display: flex;
      flex-wrap: wrap;
      gap: 14px;
      margin-top: 24px;
    }

    .hero-badge {
      display: flex;
      align-items: center;
      gap: 8px;
      background: rgba(255,255,255,0.08);
      backdrop-filter: blur(4px);
      padding: 8px 18px;
      border-radius: 40px;
      font-size: 0.9rem;
      font-weight: 500;
      border: 1px solid rgba(255,255,255,0.06);
    }

    .hero-badge svg {
      width: 18px;
      height: 18px;
      fill: var(--accent);
    }

    .hero-right {
      display: flex;
      justify-content: center;
      align-items: center;
    }

    .hero-card {
      background: rgba(255,255,255,0.04);
      backdrop-filter: blur(8px);
      border: 1px solid rgba(255,255,255,0.08);
      border-radius: var(--radius);
      padding: 32px 28px;
      width: 100%;
      max-width: 400px;
      box-shadow: 0 30px 60px rgba(0,0,0,0.3);
    }

    .hero-card h3 {
      font-size: 1.1rem;
      margin-bottom: 16px;
      color: var(--accent);
    }

    .hero-card ul {
      list-style: none;
      margin-bottom: 24px;
    }

    .hero-card ul li {
      padding: 8px 0;
      border-bottom: 1px solid rgba(255,255,255,0.05);
      display: flex;
      align-items: center;
      gap: 10px;
      font-weight: 400;
      font-size: 0.95rem;
    }

    .hero-card ul li::before {
      content: '✓';
      color: var(--accent);
      font-weight: 700;
      font-size: 1.1rem;
    }

    .hero-card .btn {
      width: 100%;
      justify-content: center;
    }

    /* ----- SECTION GENERIC ----- */
    section {
      padding: 80px 0;
    }

    section:nth-child(even) {
      background: var(--bg-white);
    }

    /* ----- CÍLE ----- */
    .goals-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
      gap: 24px;
      margin-top: 20px;
    }

    .goal-item {
      background: var(--bg-white);
      border-radius: var(--radius);
      padding: 28px 20px;
      box-shadow: var(--shadow);
      border-left: 5px solid var(--accent);
      transition: var(--transition);
      position: relative;
    }

    .goal-item:hover {
      transform: translateY(-6px);
      box-shadow: var(--shadow-hover);
    }

    .goal-item .num {
      font-size: 2.2rem;
      font-weight: 800;
      color: var(--accent);
      opacity: 0.4;
      position: absolute;
      top: 12px;
      right: 16px;
      line-height: 1;
    }

    .goal-item h4 {
      margin-bottom: 6px;
      color: var(--primary);
    }

    .goal-item p {
      font-size: 0.95rem;
      color: var(--text-muted);
      margin: 0;
    }

    /* ----- STRUKTURA MODULŮ (přehled) ----- */
    .modules-overview {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(150px, 1fr));
      gap: 16px;
      margin: 32px 0 8px;
    }

    .module-pill {
      background: var(--bg-white);
      border-radius: 60px;
      padding: 14px 20px;
      text-align: center;
      box-shadow: var(--shadow);
      font-weight: 600;
      font-size: 0.9rem;
      color: var(--primary);
      transition: var(--transition);
      border: 1px solid rgba(0,51,102,0.05);
      cursor: default;
    }

    .module-pill:hover {
      transform: scale(1.02);
      border-color: var(--accent);
      box-shadow: var(--shadow-hover);
    }

    .module-pill small {
      display: block;
      font-weight: 400;
      font-size: 0.7rem;
      color: var(--text-muted);
      margin-top: 2px;
    }

    /* ----- ACCORDION (detail modulů) ----- */
    .accordion {
      margin-top: 40px;
      display: flex;
      flex-direction: column;
      gap: 12px;
    }

    .accordion-item {
      background: var(--bg-white);
      border-radius: var(--radius-sm);
      box-shadow: 0 2px 8px rgba(0,0,0,0.04);
      border: 1px solid rgba(0,0,0,0.04);
      overflow: hidden;
      transition: var(--transition);
    }

    .accordion-item:hover {
      border-color: rgba(0,51,102,0.12);
    }

    .accordion-header {
      display: flex;
      align-items: center;
      justify-content: space-between;
      padding: 18px 24px;
      cursor: pointer;
      user-select: none;
      gap: 16px;
      background: transparent;
      border: none;
      width: 100%;
      text-align: left;
      font-weight: 600;
      font-size: 1rem;
      color: var(--primary);
      transition: var(--transition);
    }

    .accordion-header:hover {
      background: rgba(0,51,102,0.02);
    }

    .accordion-header .icon {
      font-size: 1.4rem;
      flex-shrink: 0;
      transition: transform 0.3s ease;
    }

    .accordion-item.open .accordion-header .icon {
      transform: rotate(180deg);
    }

    .accordion-body {
      max-height: 0;
      overflow: hidden;
      transition: max-height 0.4s ease, padding 0.3s ease;
      padding: 0 24px;
      color: var(--text-muted);
      font-size: 0.95rem;
      line-height: 1.7;
    }

    .accordion-item.open .accordion-body {
      max-height: 800px;
      padding: 0 24px 24px;
    }

    .accordion-body ul {
      list-style: none;
      margin-top: 12px;
    }

    .accordion-body ul li {
      padding: 6px 0 6px 28px;
      position: relative;
    }

    .accordion-body ul li::before {
      content: '▹';
      position: absolute;
      left: 4px;
      color: var(--accent);
      font-weight: 700;
    }

    .accordion-body .highlight-box {
      background: var(--bg-light);
      border-left: 4px solid var(--accent);
      padding: 16px 20px;
      border-radius: 6px;
      margin: 16px 0;
    }

    .accordion-body .highlight-box strong {
      color: var(--primary);
    }

    /* ----- PRAKTICKÉ PŘÍKLADY ----- */
    .examples-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(280px, 1fr));
      gap: 24px;
      margin-top: 20px;
    }

    .example-card {
      background: var(--bg-white);
      border-radius: var(--radius);
      padding: 24px;
      box-shadow: var(--shadow);
      border-top: 4px solid var(--accent);
      transition: var(--transition);
    }

    .example-card:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-hover);
    }

    .example-card h4 {
      color: var(--primary);
      margin-bottom: 6px;
    }

    .example-card .meta {
      font-size: 0.8rem;
      color: var(--accent);
      font-weight: 600;
      text-transform: uppercase;
      letter-spacing: 0.04em;
    }

    .example-card p {
      font-size: 0.95rem;
      color: var(--text-muted);
      margin: 10px 0 0;
    }

    /* ----- PŘÍNOSY ----- */
    .benefits-grid {
      display: grid;
      grid-template-columns: repeat(auto-fit, minmax(220px, 1fr));
      gap: 24px;
      margin-top: 20px;
    }

    .benefit-item {
      background: var(--bg-white);
      border-radius: var(--radius);
      padding: 28px 20px;
      text-align: center;
      box-shadow: var(--shadow);
      transition: var(--transition);
    }

    .benefit-item:hover {
      transform: translateY(-4px);
      box-shadow: var(--shadow-hover);
    }

    .benefit-item .emoji {
      font-size: 2.6rem;
      margin-bottom: 8px;
    }

    .benefit-item h4 {
      color: var(--primary);
      font-size: 1rem;
      margin-bottom: 4px;
    }

    .benefit-item p {
      font-size: 0.9rem;
      color: var(--text-muted);
      margin: 0;
    }

    /* ----- HODNOCENÍ EFEKTIVITY ----- */
    .timeline {
      display: flex;
      flex-wrap: wrap;
      gap: 20px;
      margin-top: 24px;
      justify-content: center;
    }

    .timeline-step {
      flex: 1 1 180px;
      background: var(--bg-white);
      border-radius: var(--radius);
      padding: 24px 20px;
      box-shadow: var(--shadow);
      text-align: center;
      border-bottom: 4px solid var(--primary);
    }

    .timeline-step .step-num {
      font-size: 1.8rem;
      font-weight: 800;
      color: var(--accent);
      opacity: 0.5;
    }

    .timeline-step h4 {
      font-size: 1rem;
      color: var(--primary);
      margin: 6px 0 4px;
    }

    .timeline-step p {
      font-size: 0.85rem;
      color: var(--text-muted);
      margin: 0;
    }

    /* ----- ZÁVĚREČNÝ TEST (ukázka) ----- */
    .quiz-preview {
      background: var(--bg-white);
      border-radius: var(--radius);
      padding: 32px;
      box-shadow: var(--shadow);
      margin-top: 20px;
    }

    .quiz-preview .question {
      font-weight: 600;
      color: var(--primary);
      margin-bottom: 8px;
    }

    .quiz-preview .options {
      display: flex;
      flex-direction: column;
      gap: 8px;
      margin: 12px 0 20px;
    }

    .quiz-preview .options label {
      display: flex;
      align-items: center;
      gap: 10px;
      font-size: 0.95rem;
      padding: 8px 12px;
      border-radius: 8px;
      background: var(--bg-light);
      cursor: pointer;
      transition: var(--transition);
      border: 1px solid transparent;
    }

    .quiz-preview .options label:hover {
      background: #eef3ff;
      border-color: var(--primary);
    }

    .quiz-preview .options input[type="radio"] {
      accent-color: var(--primary);
      width: 18px;
      height: 18px;
    }

    .quiz-result {
      margin-top: 16px;
      font-weight: 600;
      padding: 12px 16px;
      border-radius: 8px;
      background: #e8f5e9;
      color: #1e5a2e;
      display: none;
    }

    .quiz-result.show {
      display: block;
    }

    /* ----- KONTAKT / ZÁPATÍ ----- */
    .footer {
      background: var(--primary-dark);
      color: rgba(255,255,255,0.7);
      padding: 48px 0 32px;
      margin-top: 20px;
    }

    .footer .container {
      display: grid;
      grid-template-columns: 2fr 1fr 1fr;
      gap: 40px;
    }

    .footer h4 {
      color: #fff;
      margin-bottom: 12px;
      font-size: 1rem;
    }

    .footer a {
      color: rgba(255,255,255,0.6);
      text-decoration: none;
      transition: var(--transition);
      display: inline-block;
    }

    .footer a:hover {
      color: var(--accent);
    }

    .footer .logo {
      font-weight: 800;
      font-size: 1.3rem;
      color: #fff;
      margin-bottom: 8px;
    }

    .footer .logo span {
      color: var(--accent);
    }

    .footer .socials {
      display: flex;
      gap: 16px;
      margin-top: 12px;
    }

    .footer .socials a {
      font-size: 1.3rem;
    }

    .footer-bottom {
      border-top: 1px solid rgba(255,255,255,0.06);
      margin-top: 32px;
      padding-top: 24px;
      text-align: center;
      font-size: 0.85rem;
      color: rgba(255,255,255,0.4);
      grid-column: 1 / -1;
    }

    /* ----- RESPONZIVITA ----- */
    @media (max-width: 992px) {
      .hero .container {
        grid-template-columns: 1fr;
        gap: 40px;
        text-align: center;
      }

      .hero-content p {
        margin-left: auto;
        margin-right: auto;
      }

      .hero-badges {
        justify-content: center;
      }

      .hero-card {
        max-width: 480px;
        margin: 0 auto;
      }

      .nav-links {
        position: fixed;
        top: 0;
        right: -100%;
        width: 280px;
        height: 100vh;
        background: var(--bg-white);
        flex-direction: column;
        padding: 80px 32px 32px;
        box-shadow: -20px 0 40px rgba(0,0,0,0.08);
        transition: right 0.3s ease;
        gap: 20px;
        align-items: flex-start;
        border-left: 1px solid rgba(0,0,0,0.04);
      }

      .nav-links.open {
        right: 0;
      }

      .nav-toggle {
        display: flex;
      }

      .nav-cta {
        margin-top: 8px;
      }

      .footer .container {
        grid-template-columns: 1fr;
        gap: 32px;
      }
    }

    @media (max-width: 640px) {
      .hero {
        padding: 120px 0 60px;
      }
      section {
        padding: 56px 0;
      }
      .goals-grid {
        grid-template-columns: 1fr 1fr;
      }
      .modules-overview {
        grid-template-columns: 1fr 1fr;
      }
      .examples-grid {
        grid-template-columns: 1fr;
      }
      .benefits-grid {
        grid-template-columns: 1fr 1fr;
      }
      .timeline {
        flex-direction: column;
        align-items: stretch;
      }
    }

    @media (max-width: 480px) {
      .goals-grid {
        grid-template-columns: 1fr;
      }
      .modules-overview {
        grid-template-columns: 1fr;
      }
      .benefits-grid {
        grid-template-columns: 1fr;
      }
      .hero-card {
        padding: 24px 16px;
      }
      .accordion-header {
        font-size: 0.9rem;
        padding: 14px 16px;
      }
      .accordion-body {
        font-size: 0.9rem;
      }
      .quiz-preview {
        padding: 20px;
      }
    }
  </style>
</head>
<body>
  <!-- NAV -->
  <nav id="navbar">
    <div class="container">
      <div class="nav-logo">ISO<span>9001</span> kurz</div>
      <ul class="nav-links" id="navLinks">
        <li><a href="#cil">Cíle</a></li>
        <li><a href="#struktura">Struktura</a></li>
        <li><a href="#moduly">Moduly</a></li>
        <li><a href="#priklady">Příklady</a></li>
        <li><a href="#prinosy">Přínosy</a></li>
        <li><a href="#kontakt" class="nav-cta">Kontakt</a></li>
      </ul>
      <button class="nav-toggle" id="navToggle" aria-label="Menu">
        <span></span><span></span><span></span>
      </button>
    </div>
  </nav>

  <!-- HERO -->
  <header class="hero" id="hero">
    <div class="container">
      <div class="hero-content">
        <div class="section-tag" style="background: rgba(230,184,0,0.2); color: #ffd700; border: 1px solid rgba(230,184,0,0.15);">Online kurz 2026</div>
        <h1>ISO 9001 <span>pro vedoucí</span> pracovníky</h1>
        <p>Praktické řízení kvality, rizik a výkonnosti procesů – kurz šitý na míru manažerům, kteří potřebují výsledky hned.</p>
        <div class="hero-badges">
          <span class="hero-badge">
            <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
            7 praktických modulů
          </span>
          <span class="hero-badge">
            <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
            Ihned použitelné nástroje
          </span>
          <span class="hero-badge">
            <svg viewBox="0 0 24 24"><path d="M12 2C6.48 2 2 6.48 2 12s4.48 10 10 10 10-4.48 10-10S17.52 2 12 2zm-2 15l-5-5 1.41-1.41L10 14.17l7.59-7.59L19 8l-9 9z"/></svg>
            Certifikát po absolvování
          </span>
        </div>
      </div>
      <div class="hero-right">
        <div class="hero-card">
          <h3>Co získáte?</h3>
          <ul>
            <li>Odpovědnost za kvalitu ve vašem týmu</li>
            <li>Identifikaci rizik dříve, než nastanou</li>
            <li>Rozhodování na základě dat</li>
            <li>Systematické zlepšování procesů</li>
          </ul>
          <a href="#moduly" class="btn btn-accent">Prozkoumat kurz →</a>
        </div>
      </div>
    </div>
  </header>

  <!-- PRO KOHO -->
  <section id="pro-koho" style="padding-top: 40px;">
    <div class="container">
      <span class="section-tag">Pro koho</span>
      <h2 class="section-title">Kurz je určen <span style="color: var(--primary);">manažerům a vedoucím</span></h2>
      <p class="section-subtitle">Nejste specialisté na kvalitu? Nevadí. Potřebujete prakticky porozumět ISO 9001 v každodenním řízení firmy.</p>
      <div style="display: flex; flex-wrap: wrap; gap: 16px; margin-top: 8px;">
        <span style="background: var(--bg-white); padding: 10px 20px; border-radius: 40px; box-shadow: var(--shadow); font-weight: 500;">✓ Vedoucí týmů</span>
        <span style="background: var(--bg-white); padding: 10px 20px; border-radius: 40px; box-shadow: var(--shadow); font-weight: 500;">✓ Manažeři výroby</span>
        <span style="background: var(--bg-white); padding: 10px 20px; border-radius: 40px; box-shadow: var(--shadow); font-weight: 500;">✓ Projektoví manažeři</span>
        <span style="background: var(--bg-white); padding: 10px 20px; border-radius: 40px; box-shadow: var(--shadow); font-weight: 500;">✓ Ředitelé oddělení</span>
        <span style="background: var(--bg-white); padding: 10px 20px; border-radius: 40px; box-shadow: var(--shadow); font-weight: 500;">✓ Podnikoví lídři</span>
      </div>
    </div>
  </section>

  <!-- HLAVNÍ CÍLE -->
  <section id="cil">
    <div class="container">
      <span class="section-tag">Cíle kurzu</span>
      <h2 class="section-title">6 kroků k <span style="color: var(--primary);">excelentnímu vedení</span></h2>
      <p class="section-subtitle">Každý modul vás posune blíž k praktickému zvládnutí ISO 9001.</p>
      <div class="goals-grid">
        <div class="goal-item"><span class="num">01</span><h4>Porozumění</h4><p>Praktický význam ISO 9001 v řízení firmy a odpovědnosti vedení</p></div>
        <div class="goal-item"><span class="num">02</span><h4>Identifikace</h4><p>Rizika a příležitosti v procesech a při rozhodování</p></div>
        <div class="goal-item"><span class="num">03</span><h4>Odpovědnost</h4><p>Za fungování a výkonnost procesů</p></div>
        <div class="goal-item"><span class="num">04</span><h4>Řízení</h4><p>Neshody, reklamace a změny procesů efektivně</p></div>
        <div class="goal-item"><span class="num">05</span><h4>Hodnocení</h4><p>Výkonnost pomocí vhodných KPI a dat</p></div>
        <div class="goal-item"><span class="num">06</span><h4>Zlepšování</h4><p>Systematické zlepšování jako běžná součást řízení týmu</p></div>
      </div>
    </div>
  </section>

  <!-- STRUKTURA KURZU (přehled) -->
  <section id="struktura" style="background: var(--bg-white);">
    <div class="container">
      <span class="section-tag">Struktura</span>
      <h2 class="section-title">7 modulů <span style="color: var(--primary);">pro systematické řízení</span></h2>
      <p class="section-subtitle">Každý modul obsahuje teorii, praktické příklady a aktivitu pro okamžité využití.</p>
      <div class="modules-overview">
        <div class="module-pill">1. Kontext <small>strategie &amp; rizika</small></div>
        <div class="module-pill">2. Role vedení <small>odpovědnost</small></div>
        <div class="module-pill">3. Plánování <small>SMART cíle</small></div>
        <div class="module-pill">4. Podpora <small>zdroje &amp; kompetence</small></div>
        <div class="module-pill">5. Provoz <small>FMEA &amp; rizika</small></div>
        <div class="module-pill">6. Hodnocení <small>KPI &amp; audity</small></div>
        <div class="module-pill">7. Zlepšování <small>neshody &amp; 5 proč</small></div>
      </div>
      <p style="margin-top: 20px; color: var(--text-muted); font-size: 0.95rem;">⏱ Celková časová náročnost: 8–10 hodin &nbsp;|&nbsp; Každý modul: 45–60 min teorie + 15–30 min aktivita</p>
    </div>
  </section>

  <!-- DETAIL MODULŮ (ACCORDION) -->
  <section id="moduly">
    <div class="container">
      <span class="section-tag">Detail modulů</span>
      <h2 class="section-title">Prozkoumejte <span style="color: var(--primary);">každý modul</span></h2>
      <p class="section-subtitle">Kliknutím rozbalíte obsah a praktické výstupy.</p>

      <div class="accordion">
        <!-- Modul 1 -->
        <div class="accordion-item open">
          <button class="accordion-header" aria-expanded="true">
            <span><strong>01</strong> &nbsp; Kontext organizace</span>
            <span class="icon">▼</span>
          </button>
          <div class="accordion-body">
            <p><strong>Cíl:</strong> Porozumět vlivu vnějších a vnitřních faktorů na firmu a identifikovat klíčová rizika a příležitosti.</p>
            <ul>
              <li>PESTLE – analýza makroprostředí</li>
              <li>SWOT – silné/slabé stránky, příležitosti, hrozby</li>
              <li>Propojení kontextu s řízením procesů</li>
            </ul>
            <div class="highlight-box">
              <strong>Praktický přínos:</strong> Identifikujete klíčové faktory a rizika vlastního útvaru a propojíte je s každodenním řízením.
            </div>
            <p><strong>Aktivita:</strong> SWOT analýza vlastního týmu – 2 silné stránky, 2 slabiny, 1 příležitost, 1 hrozba.</p>
          </div>
        </div>

        <!-- Modul 2 -->
        <div class="accordion-item">
          <button class="accordion-header" aria-expanded="false">
            <span><strong>02</strong> &nbsp; Role vedení</span>
            <span class="icon">▼</span>
          </button>
          <div class="accordion-body">
            <p><strong>Cíl:</strong> Pochopit očekávání ISO 9001 od vedení a podpořit kulturu kvality a risk-based thinking.</p>
            <ul>
              <li>Stanovení směrů a cílů kvality</li>
              <li>Zajištění zdrojů a efektivní komunikace</li>
              <li>Politika kvality jako nástroj vedení</li>
              <li>Motivace a řízení týmu s ohledem na rizika</li>
            </ul>
            <div class="highlight-box">
              <strong>Reflexní otázka:</strong> Jaká rozhodnutí děláte s ohledem na rizika – a jak to změní vaši každodenní práci vedoucího?
            </div>
          </div>
        </div>

        <!-- Modul 3 -->
        <div class="accordion-item">
          <button class="accordion-header" aria-expanded="false">
            <span><strong>03</strong> &nbsp; Plánování – cíle, rizika a změny</span>
            <span class="icon">▼</span>
          </button>
          <div class="accordion-body">
            <p><strong>Cíl:</strong> Systematicky plánovat cíle a změny s ohledem na rizika a příležitosti.</p>
            <ul>
              <li>Definice SMART cílů a identifikace rizik (klauzule 6.1)</li>
              <li>Matice pravděpodobnost × dopad pro hodnocení rizik</li>
              <li>Řízení změn a plánování opatření</li>
            </ul>
            <div class="highlight-box">
              <strong>Praktické cvičení:</strong> Identifikujte 2 hlavní rizika ve vašem týmu, ohodnoťte je, navrhněte opatření, určete odpovědnou osobu a termín.
            </div>
          </div>
        </div>

        <!-- Modul 4 -->
        <div class="accordion-item">
          <button class="accordion-header" aria-expanded="false">
            <span><strong>04</strong> &nbsp; Podpora – zdroje, kompetence, dokumentace</span>
            <span class="icon">▼</span>
          </button>
          <div class="accordion-body">
            <p><strong>Cíl:</strong> Zajistit potřebné zdroje a kompetence pro efektivní fungování týmu a procesů.</p>
            <ul>
              <li>Řízení kompetencí – identifikace potřeb, rozvoj, hodnocení</li>
              <li>Řízení infrastruktury a pracovního prostředí</li>
              <li>Interní a externí komunikace</li>
              <li>Efektivní dokumentace a řízení znalostí</li>
            </ul>
            <div class="highlight-box">
              <strong>Aktivita:</strong> Identifikujte ve svém týmu místo, kde chybí potřebná kompetence nebo zdroj. Navrhněte řešení (školení, nábor, sdílení znalostí).
            </div>
          </div>
        </div>

        <!-- Modul 5 -->
        <div class="accordion-item">
          <button class="accordion-header" aria-expanded="false">
            <span><strong>05</strong> &nbsp; Provoz – řízení procesů a rizik v praxi</span>
            <span class="icon">▼</span>
          </button>
          <div class="accordion-body">
            <p><strong>Cíl:</strong> Praktické řízení procesů a aplikace risk-based thinking v každodenním provozu.</p>
            <ul>
              <li>Řízení procesů: vstupy, výstupy, monitorování</li>
              <li>Metoda FMEA – analýza možných vad a dopadů</li>
              <li>Matice rizik (pravděpodobnost × dopad)</li>
              <li>Řízení dodavatelů a změn procesů</li>
            </ul>
            <div class="highlight-box">
              <strong>Případová studie:</strong> Identifikujte rizika v nákupním procesu – zmapujte vstupy/výstupy, najděte 3 rizika, ohodnoťte je a navrhněte opatření.
            </div>
          </div>
        </div>

        <!-- Modul 6 -->
        <div class="accordion-item">
          <button class="accordion-header" aria-expanded="false">
            <span><strong>06</strong> &nbsp; Hodnocení výkonnosti, reklamace a audity</span>
            <span class="icon">▼</span>
          </button>
          <div class="accordion-body">
            <p><strong>Cíl:</strong> Rozhodovat na základě dat, efektivně řešit reklamace a využívat interní audity jako nástroj vedení.</p>
            <ul>
              <li>KPI a sběr dat – výběr vhodných ukazatelů</li>
              <li>Interní audit jako nástroj vedení a řízení</li>
              <li>Analýza reklamací: metoda 5 proč</li>
              <li>Přezkoumání vedením – vstupy a výstupy</li>
            </ul>
            <div class="highlight-box">
              <strong>Aktivita:</strong> Analyzujte konkrétní reklamaci z vaší praxe pomocí 5 proč, identifikujte kořenovou příčinu a navrhněte nápravné opatření.
            </div>
          </div>
        </div>

        <!-- Modul 7 -->
        <div class="accordion-item">
          <button class="accordion-header" aria-expanded="false">
            <span><strong>07</strong> &nbsp; Zlepšování a řízení neshod</span>
            <span class="icon">▼</span>
          </button>
          <div class="accordion-body">
            <p><strong>Cíl:</strong> Efektivní řešení problémů a integrace zlepšování do každodenní práce vedoucího.</p>
            <ul>
              <li>Systematický přístup k neshodám</li>
              <li>Nápravná a preventivní opatření</li>
              <li>Metoda 5 proč a Ishikawa diagram</li>
              <li>Kultura neustálého zlepšování v týmu</li>
            </ul>
            <div class="highlight-box">
              <strong>Modelová situace:</strong> Opakující se neshoda – zákazník reklamuje zpoždění dodávek. Aplikujte 5 proč a navrhněte nápravné opatření (např. automatické upozornění při poklesu zásob).
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>

  <!-- PRAKTICKÉ PŘÍKLADY -->
  <section id="priklady" style="background: var(--bg-white);">
    <div class="container">
      <span class="section-tag">Praktické příklady</span>
      <h2 class="section-title">Reálné situace <span style="color: var(--primary);">z praxe</span></h2>
      <p class="section-subtitle">Všechny příklady vycházejí z reálných situací a jsou propojeny s požadavky ISO 9001.</p>
      <div class="examples-grid">
        <div class="example-card">
          <div class="meta">Neshoda v montáži</div>
          <h4>Analýza kořenové příčiny</h4>
          <p>Identifikace častých chyb v montážním procesu pomocí Ishikawa diagramu a zavedení nového kontrolního bodu.</p>
        </div>
        <div class="example-card">
          <div class="meta">Reklamace opožděné dodávky</div>
          <h4>Řešení a komunikace se zákazníkem</h4>
          <p>Metoda 5 proč odhalila chybějící systém sledování zásob. Zavedeno automatické upozornění.</p>
        </div>
        <div class="example-card">
          <div class="meta">Interní audit logistiky</div>
          <h4>Zjištění, závěry a opatření</h4>
          <p>Audit odhalil nejednotnou evidenci skladu. Zavedena standardizace a školení, expedice se zrychlila o 30 %.</p>
        </div>
        <div class="example-card">
          <div class="meta">Přezkoumání vedením</div>
          <h4>Hodnocení výkonnosti a rozhodování</h4>
          <p>Analýza trendů reklamací a KPI vedla k systematickému zlepšování a snížení neshod o 45 %.</p>
        </div>
      </div>
    </div>
  </section>

  <!-- PŘÍNOSY PRO MANAGEMENT -->
  <section id="prinosy">
    <div class="container">
      <span class="section-tag">Přínosy</span>
      <h2 class="section-title">Co kurz přináší <span style="color: var(--primary);">vaší firmě</span></h2>
      <div class="benefits-grid">
        <div class="benefit-item"><div class="emoji">💰</div><h4>Snížení nákladů</h4><p>Náklady na neshody klesnou až o 40 %</p></div>
        <div class="benefit-item"><div class="emoji">📈</div><h4>Vyšší produktivita</h4><p>Zvýšení o 15–25 % díky lepšímu plánování</p></div>
        <div class="benefit-item"><div class="emoji">⭐</div><h4>Spokojenost zákazníků</h4><p>Vyšší loajalita a méně reklamací</p></div>
        <div class="benefit-item"><div class="emoji">🧠</div><h4>Kultura kvality</h4><p>Risk-based thinking v každodenním rozhodování</p></div>
        <div class="benefit-item"><div class="emoji">📊</div><h4>Data-driven řízení</h4><p>Rozhodování na základě KPI a faktů</p></div>
        <div class="benefit-item"><div class="emoji">🛡️</div><h4>Předvídatelné výsledky</h4><p>Systematické zlepšování a menší krizovost</p></div>
      </div>
    </div>
  </section>

  <!-- HODNOCENÍ EFEKTIVITY -->
  <section style="background: var(--bg-white);">
    <div class="container">
      <span class="section-tag">Sledování efektivity</span>
      <h2 class="section-title">Jak měříme <span style="color: var(--primary);">úspěšnost kurzu</span></h2>
      <p class="section-subtitle">Zajišťujeme, že získané znalosti skutečně vedou ke změnám v praxi.</p>
      <div class="timeline">
        <div class="timeline-step"><div class="step-num">1</div><h4>Před kurzem</h4><p>Pre-test znalostí a sebehodnocení</p></div>
        <div class="timeline-step"><div class="step-num">2</div><h4>Během kurzu</h4><p>7 praktických aktivit a průběžná zpětná vazba</p></div>
        <div class="timeline-step"><div class="step-num">3</div><h4>Po kurzu</h4><p>Post-test, porovnání sebehodnocení</p></div>
        <div class="timeline-step"><div class="step-num">4</div><h4>2 měsíce po</h4><p>Follow-up dotazník a rozhovor s manažerem</p></div>
      </div>
    </div>
  </section>

  <!-- ZÁVĚREČNÝ TEST (ukázka) -->
  <section id="test">
    <div class="container">
      <span class="section-tag">Závěrečný test</span>
      <h2 class="section-title">Ověřte své <span style="color: var(--primary);">znalosti</span></h2>
      <p class="section-subtitle">Ukázka otázek z testu. Po absolvování kurzu získáte certifikát.</p>
      <div class="quiz-preview">
        <div class="question">1. Co je risk-based thinking a proč je klíčové v ISO 9001?</div>
        <div class="options">
          <label><input type="radio" name="q1" value="a" /> A) Metoda pro snižování nákladů</label>
          <label><input type="radio" name="q1" value="b" /> B) Systematický přístup k identifikaci a řízení rizik</label>
          <label><input type="radio" name="q1" value="c" /> C) Způsob dokumentace procesů</label>
          <label><input type="radio" name="q1" value="d" /> D) Nástroj pro hodnocení dodavatelů</label>
        </div>
        <button class="btn" id="quizBtn" style="padding: 10px 28px; font-size: 0.9rem;">Odpovědět</button>
        <div class="quiz-result" id="quizResult">✅ Správně! Risk-based thinking je systematický přístup k identifikaci a řízení rizik v celém systému managementu.</div>
      </div>
    </div>
  </section>

  <!-- KONTAKT / ZÁPATÍ -->
  <footer class="footer" id="kontakt">
    <div class="container">
      <div>
        <div class="logo">ISO<span>9001</span> kurz</div>
        <p style="max-width: 300px; margin: 8px 0 16px;">Online kurz pro vedoucí pracovníky – praktické řízení kvality, rizik a výkonnosti procesů.</p>
        <p style="font-size: 0.9rem;">
          📧 <a href="mailto:info@iso9001kurz.cz">info@iso9001kurz.cz</a><br />
          📞 <a href="tel:+420123456789">+420 123 456 789</a>
        </p>
        <div class="socials">
          <a href="#" aria-label="LinkedIn">in</a>
          <a href="#" aria-label="Twitter">𝕏</a>
          <a href="#" aria-label="YouTube">▶</a>
        </div>
      </div>
      <div>
        <h4>Odkazy</h4>
        <a href="#cil">Cíle kurzu</a><br />
        <a href="#struktura">Struktura</a><br />
        <a href="#moduly">Moduly</a><br />
        <a href="#priklady">Příklady</a>
      </div>
      <div>
        <h4>Další kroky</h4>
        <a href="#test">Závěrečný test</a><br />
        <a href="#">Certifikát</a><br />
        <a href="#">Individuální konzultace</a><br />
        <a href="#">Firemní varianta</a>
      </div>
      <div class="footer-bottom">
        &copy; 2026 ISO 9001 kurz. Všechna práva vyhrazena. Verze 2026.
      </div>
    </div>
  </footer>

  <!-- SCRIPTS -->
  <script>
    // NAV TOGGLE
    const navToggle = document.getElementById('navToggle');
    const navLinks = document.getElementById('navLinks');

    navToggle.addEventListener('click', () => {
      navLinks.classList.toggle('open');
    });

    // Close nav on link click (mobile)
    document.querySelectorAll('.nav-links a').forEach(link => {
      link.addEventListener('click', () => {
        navLinks.classList.remove('open');
      });
    });

    // ACCORDION
    const accordionHeaders = document.querySelectorAll('.accordion-header');

    accordionHeaders.forEach(header => {
      header.addEventListener('click', () => {
        const item = header.closest('.accordion-item');
        const isOpen = item.classList.contains('open');

        // Close all siblings (optional – keep only one open at a time)
        // If you want multiple open, remove this block
        const parent = item.closest('.accordion');
        parent.querySelectorAll('.accordion-item').forEach(other => {
          if (other !== item) {
            other.classList.remove('open');
            other.querySelector('.accordion-header').setAttribute('aria-expanded', 'false');
          }
        });

        if (isOpen) {
          item.classList.remove('open');
          header.setAttribute('aria-expanded', 'false');
        } else {
          item.classList.add('open');
          header.setAttribute('aria-expanded', 'true');
        }
      });
    });

    // QUIZ
    const quizBtn = document.getElementById('quizBtn');
    const quizResult = document.getElementById('quizResult');

    quizBtn.addEventListener('click', () => {
      const selected = document.querySelector('input[name="q1"]:checked');
      if (selected && selected.value === 'b') {
        quizResult.textContent = '✅ Správně! Risk-based thinking je systematický přístup k identifikaci a řízení rizik v celém systému managementu.';
        quizResult.className = 'quiz-result show';
        quizResult.style.background = '#e8f5e9';
        quizResult.style.color = '#1e5a2e';
      } else if (selected) {
        quizResult.textContent = '❌ Zkuste to znovu. Správná odpověď je B – risk-based thinking je systematický přístup k identifikaci a řízení rizik.';
        quizResult.className = 'quiz-result show';
        quizResult.style.background = '#ffebee';
        quizResult.style.color = '#b71c1c';
      } else {
        quizResult.textContent = '⚠️ Vyberte prosím jednu z možností.';
        quizResult.className = 'quiz-result show';
        quizResult.style.background = '#fff3e0';
        quizResult.style.color = '#bf360c';
      }
    });

    // Smooth scroll for anchor links (optional)
    document.querySelectorAll('a[href^="#"]').forEach(anchor => {
      anchor.addEventListener('click', function (e) {
        const target = document.querySelector(this.getAttribute('href'));
        if (target) {
          e.preventDefault();
          target.scrollIntoView({ behavior: 'smooth', block: 'start' });
        }
      });
    });
  </script>
</body>
</html>
