# Otv-CSR
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>OTV CARES | Caring for Odisha, Every Day</title>
<meta name="description" content="OTV CARES is the CSR initiative of Odisha Television, working across Odisha in education, health, disaster relief, environment, women empowerment and rural development.">
<link rel="canonical" href="https://otvcares.org/">
<link rel="icon" type="image/png" href="logo.png">

<!-- Open Graph -->
<meta property="og:title" content="OTV CARES | Caring for Odisha, Every Day">
<meta property="og:description" content="The CSR initiative of Odisha Television — bringing education, healthcare, relief and hope to communities across Odisha.">
<meta property="og:type" content="website">

<!-- Fonts -->
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@500;600;700;800&family=Inter:wght@400;500;600;700&display=swap" rel="stylesheet">

<!-- Structured data -->
<script type="application/ld+json">
{
  "@context": "https://schema.org",
  "@type": "NGO",
  "name": "OTV CARES",
  "description": "CSR initiative of Odisha Television Limited, working across education, health, disaster relief, environment, women empowerment and rural development in Odisha, India.",
  "areaServed": "Odisha, India",
  "parentOrganization": {
    "@type": "Organization",
    "name": "Odisha Television Limited"
  }
}
</script>

<style>
  /* ============================================================
     0. RESET
  ============================================================ */
  *, *::before, *::after { box-sizing: border-box; }
  html { scroll-behavior: smooth; }
  @media (prefers-reduced-motion: reduce) {
    html { scroll-behavior: auto; }
    *, *::before, *::after { animation-duration: 0.001ms !important; animation-iteration-count: 1 !important; transition-duration: 0.001ms !important; scroll-behavior: auto !important; }
  }
  body, h1, h2, h3, h4, p, ul, figure { margin: 0; }
  ul { padding: 0; list-style: none; }
  img { max-width: 100%; display: block; }
  a { color: inherit; text-decoration: none; }
  button { font: inherit; cursor: pointer; }

  /* ============================================================
     1. DESIGN TOKENS
  ============================================================ */
  :root {
    --blue: #1B4F9C;
    --blue-deep: #0D2E5C;
    --blue-tint: #EAF1FB;
    --white: #FFFFFF;
    --orange: #F0532D;
    --orange-dark: #CE3F1C;
    --ink: #1C2733;
    --muted: #5C6B7A;
    --surface: #F7F4EF;
    --border: #E7E2D8;

    --font-display: 'Poppins', 'Segoe UI', sans-serif;
    --font-body: 'Inter', 'Segoe UI', sans-serif;

    --radius-lg: 24px;
    --radius-md: 16px;
    --radius-sm: 10px;

    --shadow-soft: 0 12px 32px -12px rgba(13,46,92,0.18);
    --shadow-lift: 0 20px 44px -14px rgba(13,46,92,0.28);

    --container: 1240px;
  }

  body {
    font-family: var(--font-body);
    color: var(--ink);
    background: var(--white);
    line-height: 1.6;
    -webkit-font-smoothing: antialiased;
  }

  h1, h2, h3, h4 {
    font-family: var(--font-display);
    color: var(--blue-deep);
    line-height: 1.15;
    font-weight: 700;
  }

  .container {
    width: 100%;
    max-width: var(--container);
    margin-inline: auto;
    padding-inline: 24px;
  }

  .eyebrow {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-family: var(--font-display);
    font-weight: 600;
    font-size: 0.78rem;
    letter-spacing: 0.14em;
    text-transform: uppercase;
    color: var(--orange);
  }
  .eyebrow::before {
    content: "";
    width: 22px;
    height: 2px;
    background: var(--orange);
    border-radius: 2px;
  }
  .eyebrow.with-mark { gap: 10px; }
  .eyebrow.with-mark::before { display: none; }

  .section-head { max-width: 640px; margin-bottom: 48px; }
  .section-head.center { margin-inline: auto; text-align: center; }
  .section-head h2 { font-size: clamp(1.8rem, 3.4vw, 2.5rem); margin-top: 14px; }
  .section-head p { margin-top: 14px; color: var(--muted); font-size: 1.05rem; }

  /* Signature wave underline for headings */
  .wave-rule {
    display: block;
    width: 64px;
    height: 12px;
    margin-top: 16px;
  }
  .section-head.center .wave-rule { margin-inline: auto; }

  section { position: relative; }
  .py { padding-block: clamp(56px, 8vw, 96px); }
  .bg-surface { background: var(--surface); }

  /* Skip link */
  .skip-link {
    position: absolute; left: -9999px; top: 0;
    background: var(--orange); color: #fff; padding: 12px 20px;
    border-radius: 0 0 8px 0; z-index: 999; font-weight: 600;
  }
  .skip-link:focus { left: 0; }

  /* Focus visibility */
  a:focus-visible, button:focus-visible, input:focus-visible {
    outline: 3px solid var(--orange);
    outline-offset: 3px;
    border-radius: 4px;
  }

  /* ============================================================
     2. BUTTONS
  ============================================================ */
  .btn {
    display: inline-flex;
    align-items: center;
    gap: 8px;
    font-family: var(--font-display);
    font-weight: 600;
    font-size: 0.95rem;
    padding: 14px 28px;
    border-radius: 100px;
    border: 2px solid transparent;
    transition: transform 0.25s ease, box-shadow 0.25s ease, background 0.25s ease, color 0.25s ease;
    white-space: nowrap;
  }
  .btn-primary { background: var(--orange); color: #fff; box-shadow: 0 10px 24px -8px rgba(240,83,45,0.55); }
  .btn-primary:hover { background: var(--orange-dark); transform: translateY(-2px); box-shadow: 0 14px 30px -8px rgba(240,83,45,0.6); }
  .btn-ghost { background: transparent; border-color: rgba(255,255,255,0.55); color: #fff; }
  .btn-ghost:hover { background: rgba(255,255,255,0.14); transform: translateY(-2px); }
  .btn-outline-blue { background: transparent; border-color: var(--blue); color: var(--blue); }
  .btn-outline-blue:hover { background: var(--blue); color: #fff; transform: translateY(-2px); }
  .btn-sm { padding: 10px 18px; font-size: 0.85rem; }

  /* ============================================================
     3. HEADER / NAV
  ============================================================ */
  .site-header {
    position: sticky; top: 0; z-index: 500;
    background: #fff;
    border-bottom: 1px solid var(--border);
  }
  .nav-row {
    display: flex; align-items: center; justify-content: space-between;
    height: 78px;
    width: 100%;
    padding-inline: clamp(20px, 4vw, 48px);
  }
  .brand { display: flex; align-items: center; gap: 10px; font-family: var(--font-display); font-weight: 800; font-size: 1.25rem; color: var(--blue-deep); }
  .brand-mark {
    width: 44px; height: 44px;
    display: grid; place-items: center; flex-shrink: 0;
  }
  .brand-mark img { width: 100%; height: 100%; object-fit: contain; }
  .brand small { display: block; font-family: var(--font-body); font-weight: 500; font-size: 0.68rem; color: var(--muted); letter-spacing: 0.03em; }

  /* Footer logo on a soft plate for contrast against the deep-blue background */
  .footer-logo-plate {
    width: 84px; height: 84px; border-radius: 20px; background: #fff;
    display: grid; place-items: center; padding: 12px; box-shadow: var(--shadow-soft);
  }
  .footer-logo-plate img { width: 100%; height: 100%; object-fit: contain; }

  /* Hero watermark seal */
  .hero-seal {
    position: absolute; z-index: 2; right: 6%; top: 30%;
    width: clamp(90px, 11vw, 150px); opacity: 0.16; pointer-events: none;
  }
  @media (max-width: 700px) { .hero-seal { display: none; } }

  .eyebrow-mark { width: 22px; height: 22px; object-fit: contain; flex-shrink: 0; }

  .primary-nav { display: flex; align-items: center; gap: 4px; }
  .primary-nav > ul { display: flex; align-items: center; gap: 2px; }
  .primary-nav a.nav-link {
    display: flex; align-items: center; gap: 4px;
    padding: 10px 16px; font-weight: 600; font-size: 0.94rem; color: var(--blue-deep);
    border-bottom: 2px solid transparent;
    position: relative;
  }
  .primary-nav a.nav-link:hover, .primary-nav li.has-dropdown:hover > a.nav-link, .primary-nav a.nav-link:focus-visible {
    color: var(--orange);
  }
  .primary-nav a.nav-link::after {
    content:""; position:absolute; left:16px; right:16px; bottom:4px; height:2px;
    background: var(--orange); transform: scaleX(0); transform-origin: left; transition: transform .25s ease;
  }
  .primary-nav a.nav-link:hover::after, .primary-nav li.has-dropdown:hover > a.nav-link::after { transform: scaleX(1); }

  li.has-dropdown { position: relative; }
  .dropdown-panel {
    position: absolute; top: 100%; left: 0;
    background: #fff; border: 1px solid var(--border); border-radius: var(--radius-md);
    box-shadow: var(--shadow-lift);
    min-width: 260px; padding: 10px;
    opacity: 0; visibility: hidden; transform: translateY(8px);
    transition: opacity .2s ease, transform .2s ease, visibility .2s;
  }
  li.has-dropdown:hover .dropdown-panel,
  li.has-dropdown:focus-within .dropdown-panel {
    opacity: 1; visibility: visible; transform: translateY(0);
  }
  .dropdown-panel a {
    display: block; padding: 10px 14px; border-radius: 10px; font-weight: 500; font-size: 0.92rem; color: var(--ink);
  }
  .dropdown-panel a:hover { background: var(--blue-tint); color: var(--blue-deep); }

  .nav-cta-wrap { display: flex; align-items: center; gap: 18px; }
  .nav-toggle {
    display: none; background: none; border: none; padding: 8px; border-radius: 8px;
  }
  .nav-toggle span { display: block; width: 24px; height: 2px; background: var(--blue-deep); margin: 5px 0; transition: transform .25s ease, opacity .25s ease; }

  @media (max-width: 940px) {
    .primary-nav { position: fixed; inset: 78px 0 0 0; background: #fff; flex-direction: column; align-items: stretch;
      padding: 20px 24px 40px; overflow-y: auto; transform: translateX(100%); transition: transform .3s ease; }
    .primary-nav.open { transform: translateX(0); }
    .primary-nav > ul { flex-direction: column; align-items: stretch; gap: 0; }
    .primary-nav a.nav-link { padding: 16px 4px; border-bottom: 1px solid var(--border); }
    .primary-nav a.nav-link::after { display: none; }
    .dropdown-panel { position: static; opacity: 1; visibility: visible; transform: none; box-shadow: none; border: none; display: none; padding-left: 12px; }
    li.has-dropdown.mobile-open .dropdown-panel { display: block; }
    .nav-cta-desktop { display: none; }
    .nav-toggle { display: block; }
  }

  /* ============================================================
     4. HERO  — signature: illustrated Odisha coastline + ripple motif
  ============================================================ */
  .hero {
    position: relative;
    background: linear-gradient(160deg, var(--blue) 0%, var(--blue-deep) 78%);
    color: #fff;
    overflow: hidden;
    padding-top: clamp(64px, 10vw, 110px);
  }
  .hero-inner {
    position: relative; z-index: 3;
    max-width: 720px; padding-bottom: clamp(90px, 12vw, 140px);
  }
  .hero .eyebrow { color: #FFD9C9; }
  .hero .eyebrow::before { background: #FFD9C9; }
  .hero h1 {
    color: #fff;
    font-size: clamp(2.3rem, 5.4vw, 3.7rem);
    margin-top: 18px;
    letter-spacing: -0.01em;
  }
  .hero p.lede {
    margin-top: 22px; font-size: clamp(1.02rem, 1.6vw, 1.2rem);
    color: rgba(255,255,255,0.86); max-width: 560px;
  }
  .hero-actions { margin-top: 34px; display: flex; flex-wrap: wrap; gap: 16px; }

  /* Illustrated coastal scene, absolutely positioned, decorative */
  .hero-scene {
    position: absolute; inset: 0; z-index: 1; pointer-events: none;
  }
  .hero-scene svg { width: 100%; height: 100%; }
  .ripple-group circle {
    fill: none; stroke: rgba(255,255,255,0.35); stroke-width: 1.4;
    transform-origin: center;
    animation: ripple-out 6s ease-out infinite;
  }
  .ripple-group circle:nth-child(2) { animation-delay: 1.6s; }
  .ripple-group circle:nth-child(3) { animation-delay: 3.2s; }
  @keyframes ripple-out {
    0% { opacity: 0.7; transform: scale(0.6); }
    100% { opacity: 0; transform: scale(1.9); }
  }
  @media (prefers-reduced-motion: reduce) {
    .ripple-group circle { animation: none; opacity: 0.25; }
  }

  .hero-wave { position: absolute; left:0; right:0; bottom:-2px; z-index: 2; line-height:0; }
  .hero-wave svg { width: 100%; height: auto; display: block; }

  /* ============================================================
     5. IMPACT STRIP — floating card
  ============================================================ */
  .impact-wrap { margin-top: -86px; position: relative; z-index: 10; }
  .impact-card {
    background: #fff; border-radius: var(--radius-lg); box-shadow: var(--shadow-lift);
    padding: clamp(24px, 4vw, 40px);
    display: grid; grid-template-columns: repeat(4, 1fr); gap: 20px;
  }
  .impact-item { text-align: center; position: relative; padding: 12px 8px; }
  .impact-item:not(:last-child)::after {
    content:""; position:absolute; right:-10px; top:10%; bottom:10%; width:1px; background: var(--border);
  }
  .impact-ripple-bg { position:absolute; inset:0; display:flex; align-items:center; justify-content:center; z-index:0; opacity:0.5; }
  .impact-ripple-bg svg { width: 92px; height: 92px; }
  .impact-ripple-bg circle { fill:none; stroke: var(--blue-tint); stroke-width: 2; }
  .impact-number {
    position: relative; z-index: 1;
    font-family: var(--font-display); font-weight: 800; font-size: clamp(1.8rem, 3vw, 2.5rem);
    color: var(--orange);
  }
  .impact-label {
    position: relative; z-index: 1;
    margin-top: 6px; font-weight: 600; color: var(--blue-deep); font-size: 0.92rem;
  }
  @media (max-width: 760px) {
    .impact-card { grid-template-columns: repeat(2, 1fr); }
    .impact-item:nth-child(2)::after { display:none; }
  }

  /* ============================================================
     6. FOCUS AREAS
  ============================================================ */
  .focus-grid {
    display: grid; grid-template-columns: repeat(3, 1fr); gap: 24px; margin-top: 12px;
  }
  .focus-card {
    background: #fff; border: 1px solid var(--border); border-radius: var(--radius-md);
    padding: 30px 26px; box-shadow: var(--shadow-soft);
    transition: transform .3s ease, box-shadow .3s ease, border-color .3s ease;
    display: flex; flex-direction: column;
  }
  .focus-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-lift); border-color: transparent; }
  .focus-icon {
    width: 56px; height: 56px; border-radius: 14px;
    background: var(--blue-tint); display: grid; place-items: center; margin-bottom: 18px;
    color: var(--blue);
  }
  .focus-card:hover .focus-icon { background: var(--orange); color: #fff; transition: background .3s ease, color .3s ease; }
  .focus-icon svg { width: 28px; height: 28px; }
  .focus-card h3 { font-size: 1.15rem; }
  .focus-card p { color: var(--muted); margin-top: 10px; font-size: 0.95rem; flex-grow: 1; }
  .focus-link { margin-top: 18px; font-weight: 700; color: var(--orange); font-size: 0.92rem; display: inline-flex; align-items: center; gap: 6px; }
  .focus-link svg { width: 16px; height: 16px; transition: transform .25s ease; }
  .focus-card:hover .focus-link svg { transform: translateX(4px); }

  @media (max-width: 940px) { .focus-grid { grid-template-columns: repeat(2, 1fr); } }
  @media (max-width: 600px) { .focus-grid { grid-template-columns: 1fr; } }

  .section-foot-link { margin-top: 42px; text-align: center; }

  /* ============================================================
     6.5 REACH MAP — Odisha map with interactive pins
  ============================================================ */
  .reach-wrap {
    display: grid; grid-template-columns: 1.3fr 1fr; gap: 32px; align-items: stretch;
  }
  .reach-map-card {
    background: #fff; border: 1px solid var(--border); border-radius: var(--radius-lg);
    box-shadow: var(--shadow-soft); padding: 28px 28px 18px;
  }
  .map-stage { position: relative; width: 100%; max-width: 520px; margin-inline: auto; }
  .map-svg { width: 100%; height: auto; display: block; border-radius: 14px; }
  .map-shape { fill: var(--blue-tint); stroke: var(--blue); stroke-width: 2.5; stroke-linejoin: round; }
  .map-caption { margin-top: 10px; text-align: center; font-size: 0.78rem; color: var(--muted); }

  .map-pin {
    position: absolute; transform: translate(-50%, -50%);
    background: none; border: none; padding: 0; margin: 0;
    width: 22px; height: 22px; display: grid; place-items: center; cursor: pointer;
  }
  .pin-dot {
    width: 14px; height: 14px; border-radius: 50%;
    background: var(--orange); border: 3px solid #fff;
    box-shadow: 0 2px 8px rgba(13,46,92,0.35);
    position: relative; z-index: 2;
    transition: transform .2s ease, background .2s ease;
  }
  .pin-ripple {
    position: absolute; inset: -10px; border-radius: 50%;
    border: 2px solid var(--orange); opacity: 0;
    animation: pin-pulse 2.6s ease-out infinite;
  }
  @keyframes pin-pulse {
    0% { transform: scale(0.5); opacity: 0.6; }
    100% { transform: scale(1.8); opacity: 0; }
  }
  @media (prefers-reduced-motion: reduce) { .pin-ripple { animation: none; opacity: 0; } }

  .pin-label {
    position: absolute; bottom: 135%; left: 50%; transform: translateX(-50%);
    background: var(--blue-deep); color: #fff; font-family: var(--font-display);
    font-size: 0.68rem; font-weight: 600; padding: 4px 9px; border-radius: 6px;
    white-space: nowrap; opacity: 0; pointer-events: none; transition: opacity .2s ease;
  }
  .map-pin:hover .pin-label, .map-pin:focus-visible .pin-label, .map-pin.active .pin-label { opacity: 1; }
  .map-pin:hover .pin-dot, .map-pin.active .pin-dot { transform: scale(1.3); background: var(--blue-deep); }
  .map-pin.active .pin-ripple { border-color: var(--blue); }

  .reach-panel {
    background: #fff; border: 1px solid var(--border); border-radius: var(--radius-lg);
    box-shadow: var(--shadow-soft); padding: clamp(24px, 3vw, 34px);
    display: flex; flex-direction: column;
  }
  .reach-panel-icon {
    width: 52px; height: 52px; border-radius: 14px; background: var(--blue-tint);
    display: grid; place-items: center; color: var(--blue); flex-shrink: 0;
  }
  .reach-panel-icon svg { width: 26px; height: 26px; }
  .reach-panel .tag { font-size: 0.72rem; font-weight: 700; color: var(--orange); text-transform: uppercase; letter-spacing: 0.06em; margin-top: 16px; }
  .reach-panel h3 { font-size: 1.35rem; margin-top: 8px; }
  .reach-panel p.desc { margin-top: 12px; color: var(--muted); flex-grow: 1; }
  .reach-panel .reach-cta { margin-top: 22px; align-self: flex-start; }

  @media (max-width: 860px) {
    .reach-wrap { grid-template-columns: 1fr; }
  }



  /* ============================================================
     7. PHOTO PLACEHOLDER TREATMENT
  ============================================================ */
  .photo-frame {
    position: relative; border-radius: var(--radius-md); overflow: hidden;
    background: linear-gradient(135deg, var(--blue-tint) 0%, #fdece6 100%);
    display: flex; align-items: center; justify-content: center; flex-direction: column;
    gap: 10px; text-align:center; padding: 18px;
  }
  .photo-frame svg { width: 34px; height: 34px; color: var(--blue); opacity: 0.55; }
  .photo-frame span {
    font-size: 0.72rem; font-weight: 600; color: var(--muted); letter-spacing: 0.02em;
    max-width: 220px;
  }

  /* ============================================================
     8. STORIES CAROUSEL
  ============================================================ */
  .stories-head-row { display: flex; align-items: flex-end; justify-content: space-between; gap: 24px; margin-bottom: 32px; }
  .carousel-controls { display: flex; gap: 10px; flex-shrink: 0; }
  .carousel-btn {
    width: 44px; height: 44px; border-radius: 50%; border: 2px solid var(--blue);
    background: #fff; color: var(--blue); display: grid; place-items: center;
    transition: background .25s ease, color .25s ease;
  }
  .carousel-btn:hover { background: var(--blue); color: #fff; }
  .carousel-btn svg { width: 18px; height: 18px; }

  .stories-track {
    display: flex; gap: 24px; overflow-x: auto; scroll-snap-type: x mandatory;
    padding-bottom: 12px; scrollbar-width: none;
  }
  .stories-track::-webkit-scrollbar { display: none; }
  .story-card {
    scroll-snap-align: start; flex: 0 0 320px;
    border-radius: var(--radius-md); overflow: hidden; border: 1px solid var(--border);
    box-shadow: var(--shadow-soft); background: #fff;
    display: flex; flex-direction: column;
    transition: transform .3s ease, box-shadow .3s ease;
  }
  .story-card:hover { transform: translateY(-6px); box-shadow: var(--shadow-lift); }
  .story-card .photo-frame { height: 190px; border-radius: 0; }
  .story-body { padding: 22px 22px 26px; display: flex; flex-direction: column; flex-grow: 1; }
  .story-tag { font-size: 0.72rem; font-weight: 700; color: var(--orange); text-transform: uppercase; letter-spacing: 0.06em; }
  .story-body h3 { font-size: 1.08rem; margin-top: 10px; }
  .story-body p { font-size: 0.92rem; color: var(--muted); margin-top: 10px; flex-grow: 1; }
  .story-read { margin-top: 16px; font-weight: 700; font-size: 0.9rem; color: var(--blue); display: inline-flex; align-items: center; gap: 6px; }
  .story-read svg { width: 15px; height: 15px; }

  /* ============================================================
     9. PARTNERS
  ============================================================ */
  .partners-grid {
    display: grid; grid-template-columns: repeat(5, 1fr); gap: 18px; align-items: stretch;
  }
  .partner-slot {
    background: #fff; border: 1px dashed var(--border); border-radius: var(--radius-sm);
    height: 84px; display: flex; align-items: center; justify-content: center;
    font-family: var(--font-display); font-weight: 700; font-size: 0.78rem; color: var(--muted);
    text-align: center; padding: 10px; filter: grayscale(1); opacity: 0.75;
    transition: opacity .25s ease, filter .25s ease, border-color .25s ease;
  }
  .partner-slot:hover { filter: grayscale(0); opacity: 1; border-color: var(--orange); color: var(--blue-deep); }
  @media (max-width: 900px) { .partners-grid { grid-template-columns: repeat(3, 1fr); } }
  @media (max-width: 560px) { .partners-grid { grid-template-columns: repeat(2, 1fr); } }

  /* ============================================================
     10. NEWSLETTER BAND
  ============================================================ */
  .newsletter-band {
    background: linear-gradient(120deg, var(--orange), var(--orange-dark));
    color: #fff; position: relative; overflow: hidden;
  }
  .newsletter-inner {
    display: flex; align-items: center; justify-content: space-between; gap: 32px; flex-wrap: wrap;
    position: relative; z-index: 2;
  }
  .newsletter-copy h2 { color: #fff; font-size: clamp(1.5rem, 2.6vw, 2.1rem); }
  .newsletter-copy p { color: rgba(255,255,255,0.9); margin-top: 10px; max-width: 460px; }
  .newsletter-form { display: flex; gap: 12px; flex-wrap: wrap; }
  .newsletter-form input[type="email"] {
    padding: 15px 20px; border-radius: 100px; border: none; min-width: 260px;
    font-family: var(--font-body); font-size: 0.95rem;
  }
  .newsletter-form .btn-primary { background: var(--blue-deep); box-shadow:none; }
  .newsletter-form .btn-primary:hover { background: var(--blue); }
  .newsletter-band .ripple-decor { position: absolute; right: -60px; top: -60px; opacity: 0.25; z-index: 1; }
  .newsletter-band .ripple-decor svg { width: 260px; height: 260px; }

  /* ============================================================
     11. FOOTER
  ============================================================ */
  .site-footer { background: var(--blue-deep); color: rgba(255,255,255,0.85); }
  .footer-top { display: grid; grid-template-columns: 1.4fr 1fr 1fr 1.2fr; gap: 40px; padding-block: 64px 40px; }
  .footer-brand .brand { color: #fff; }
  .footer-brand p { margin-top: 16px; color: rgba(255,255,255,0.68); font-size: 0.92rem; max-width: 280px; }
  .footer-social { display: flex; gap: 10px; margin-top: 22px; }
  .footer-social a { width: 38px; height: 38px; border-radius: 50%; background: rgba(255,255,255,0.1); display: grid; place-items: center; transition: background .25s ease; }
  .footer-social a:hover { background: var(--orange); }
  .footer-social svg { width: 17px; height: 17px; }
  .footer-col h4 { color: #fff; font-size: 0.95rem; margin-bottom: 18px; }
  .footer-col ul li { margin-bottom: 12px; }
  .footer-col a { font-size: 0.92rem; color: rgba(255,255,255,0.72); transition: color .2s ease; }
  .footer-col a:hover { color: var(--orange); }
  .footer-contact li { font-size: 0.92rem; color: rgba(255,255,255,0.72); margin-bottom: 14px; display: flex; gap: 10px; align-items: flex-start; }
  .footer-contact svg { width: 17px; height: 17px; flex-shrink: 0; margin-top: 2px; color: var(--orange); }
  .footer-newsletter { margin-top: 18px; display: flex; gap: 8px; }
  .footer-newsletter input { flex-grow: 1; min-width: 0; padding: 12px 14px; border-radius: 8px; border: 1px solid rgba(255,255,255,0.25); background: rgba(255,255,255,0.06); color: #fff; }
  .footer-newsletter input::placeholder { color: rgba(255,255,255,0.5); }
  .footer-newsletter button { padding: 12px 16px; border-radius: 8px; border: none; background: var(--orange); color: #fff; font-weight: 700; }
  .footer-bottom {
    border-top: 1px solid rgba(255,255,255,0.14); padding-block: 22px;
    display: flex; justify-content: space-between; align-items: center; flex-wrap: wrap; gap: 12px;
    font-size: 0.82rem; color: rgba(255,255,255,0.6);
  }
  @media (max-width: 900px) { .footer-top { grid-template-columns: 1fr 1fr; } }
  @media (max-width: 560px) { .footer-top { grid-template-columns: 1fr; padding-block: 48px 28px; } }

  /* ============================================================
     12. BACK TO TOP
  ============================================================ */
  .back-to-top {
    position: fixed; right: 24px; bottom: 24px; z-index: 400;
    width: 48px; height: 48px; border-radius: 50%; border: none;
    background: var(--blue-deep); color: #fff; display: grid; place-items: center;
    box-shadow: var(--shadow-lift); opacity: 0; visibility: hidden; transform: translateY(10px);
    transition: opacity .3s ease, transform .3s ease, visibility .3s, background .25s ease;
  }
  .back-to-top.visible { opacity: 1; visibility: visible; transform: translateY(0); }
  .back-to-top:hover { background: var(--orange); }
  .back-to-top svg { width: 20px; height: 20px; }

  /* ============================================================
     13. SCROLL REVEAL
  ============================================================ */
  [data-reveal] { opacity: 0; transform: translateY(24px); transition: opacity .7s ease, transform .7s ease; }
  [data-reveal].is-visible { opacity: 1; transform: translateY(0); }
  @media (prefers-reduced-motion: reduce) { [data-reveal] { opacity: 1; transform: none; } }
</style>
</head>
<body>

<a href="#main" class="skip-link">Skip to main content</a>

<!-- ============================================================
     HEADER / NAVIGATION
============================================================ -->
<header class="site-header">
  <div class="nav-row">
    <a href="index.html" class="brand" aria-label="OTV CARES home">
      <span class="brand-mark">
        <img src="logo.png" alt="OTV CARES logo">
      </span>
      <span>OTV CARES<small>CSR initiative of Odisha Television</small></span>
    </a>

    <nav class="primary-nav" id="primaryNav" aria-label="Primary">
      <ul>
        <li><a class="nav-link" href="index.html">Home</a></li>
        <li><a class="nav-link" href="about.html">About Us</a></li>
        <li class="has-dropdown">
          <a class="nav-link" href="initiatives.html" aria-haspopup="true">Our Initiatives
            <svg width="14" height="14" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M6 9l6 6 6-6"/></svg>
          </a>
          <div class="dropdown-panel">
            <a href="initiative-education.html">Education &amp; Skill Development</a>
            <a href="initiative-health.html">Health &amp; Wellness Camps</a>
            <a href="initiative-disaster-relief.html">Disaster Relief &amp; Response</a>
            <a href="initiative-environment.html">Environment &amp; Sustainability</a>
            <a href="initiative-women-empowerment.html">Women Empowerment</a>
            <a href="initiative-rural-development.html">Rural Development</a>
          </div>
        </li>
        <li><a class="nav-link" href="impact-stories.html">Impact Stories</a></li>
        <li><a class="nav-link" href="get-involved.html">Get Involved</a></li>
        <li><a class="nav-link" href="media-gallery.html">Media &amp; Gallery</a></li>
        <li><a class="nav-link" href="contact.html">Contact Us</a></li>
      </ul>
    </nav>

    <div class="nav-cta-wrap">
      <a href="get-involved.html" class="btn btn-primary btn-sm nav-cta-desktop">Get Involved</a>
      <button class="nav-toggle" id="navToggle" aria-expanded="false" aria-controls="primaryNav" aria-label="Toggle menu">
        <span></span><span></span><span></span>
      </button>
    </div>
  </div>
</header>

<main id="main">

  <!-- ============================================================
       HERO
  ============================================================ -->
  <section class="hero">
    <div class="hero-scene" aria-hidden="true">
      <svg viewBox="0 0 1440 760" preserveAspectRatio="xMidYMid slice">
        <g class="ripple-group" transform="translate(1120,180)">
          <circle r="40"/><circle r="40"/><circle r="40"/>
        </g>
        <!-- sun -->
        <circle cx="1120" cy="180" r="46" fill="rgba(255,217,201,0.9)"/>
        <!-- Eastern Ghats hill ranges -->
        <path d="M0,410 C140,352 300,338 430,372 C560,406 660,372 780,346 C900,322 1040,348 1150,384 C1260,418 1360,388 1440,402 L1440,760 L0,760 Z" fill="rgba(255,255,255,0.045)"/>
        <path d="M0,420 C200,380 350,400 520,430 C700,462 850,390 1050,410 C1200,426 1320,400 1440,420 L1440,760 L0,760 Z" fill="rgba(255,255,255,0.05)"/>
        <!-- trees on the ridges -->
        <g fill="rgba(255,255,255,0.22)">
          <g transform="translate(70,470) scale(1.4)"><path d="M-1.5,0 L-1.5,-13 L1.5,-13 L1.5,0 Z"/><circle cx="0" cy="-19" r="8"/><circle cx="-6.5" cy="-13" r="5.5"/><circle cx="6.5" cy="-13" r="5.5"/></g>
          <g transform="translate(122,456) scale(1.1)"><path d="M-1.5,0 L-1.5,-13 L1.5,-13 L1.5,0 Z"/><circle cx="0" cy="-19" r="8"/><circle cx="-6.5" cy="-13" r="5.5"/><circle cx="6.5" cy="-13" r="5.5"/></g>
          <g transform="translate(950,436) scale(1.25)"><path d="M-1.5,0 L-1.5,-13 L1.5,-13 L1.5,0 Z"/><circle cx="0" cy="-19" r="8"/><circle cx="-6.5" cy="-13" r="5.5"/><circle cx="6.5" cy="-13" r="5.5"/></g>
          <g transform="translate(1006,443) scale(1.0)"><path d="M-1.5,0 L-1.5,-13 L1.5,-13 L1.5,0 Z"/><circle cx="0" cy="-19" r="8"/><circle cx="-6.5" cy="-13" r="5.5"/><circle cx="6.5" cy="-13" r="5.5"/></g>
          <g transform="translate(1330,462) scale(1.2)"><path d="M-1.5,0 L-1.5,-13 L1.5,-13 L1.5,0 Z"/><circle cx="0" cy="-19" r="8"/><circle cx="-6.5" cy="-13" r="5.5"/><circle cx="6.5" cy="-13" r="5.5"/></g>
          <g transform="translate(1392,452) scale(0.95)"><path d="M-1.5,0 L-1.5,-13 L1.5,-13 L1.5,0 Z"/><circle cx="0" cy="-19" r="8"/><circle cx="-6.5" cy="-13" r="5.5"/><circle cx="6.5" cy="-13" r="5.5"/></g>
        </g>
        <!-- Shree Jagannath Temple, Puri — coastal silhouette -->
        <g transform="translate(1235,472)" fill="rgba(255,255,255,0.30)">
          <path d="M-160,8 L60,8 L60,0 L-160,0 Z"/>
          <path d="M-52,0 L-52,-26 C-50,-88 -34,-148 0,-182 C34,-148 50,-88 52,-26 L52,0 Z"/>
          <ellipse cx="0" cy="-188" rx="14" ry="6"/>
          <circle cx="0" cy="-199" r="5"/>
          <path d="M0,-204 L0,-228" stroke="rgba(255,255,255,0.38)" stroke-width="2.5" fill="none" stroke-linecap="round"/>
          <path d="M0,-228 L-26,-220 L0,-212 Z"/>
          <path d="M-150,0 L-150,-16 L-138,-16 L-138,-36 L-124,-36 L-124,-54 L-110,-54 L-110,-68 L-84,-68 L-84,-54 L-70,-54 L-70,-36 L-56,-36 L-56,-16 L-52,-16 L-52,0 Z"/>
          <circle cx="-97" cy="-73" r="4"/>
        </g>
        <!-- sea -->
        <path d="M0,470 C180,450 320,500 520,480 C740,458 900,510 1120,486 C1260,470 1360,500 1440,486 L1440,760 L0,760 Z" fill="rgba(255,255,255,0.08)"/>
        <path d="M0,540 C200,520 380,560 600,540 C820,520 980,566 1200,546 C1320,534 1400,552 1440,546 L1440,760 L0,760 Z" fill="rgba(255,255,255,0.10)"/>
        <!-- boat -->
        <g transform="translate(230,560)" opacity="0.85">
          <path d="M-38,10 L38,10 L26,26 L-26,26 Z" fill="rgba(255,255,255,0.5)"/>
          <line x1="0" y1="10" x2="0" y2="-34" stroke="rgba(255,255,255,0.5)" stroke-width="2"/>
          <path d="M0,-34 L26,4 L0,4 Z" fill="rgba(255,255,255,0.35)"/>
        </g>
        <!-- tribal dance chain (dhemsa/sambalpuri style, hands joined and raised) -->
        <g transform="translate(870,632) scale(1.15)" stroke="rgba(255,255,255,0.55)" stroke-width="3" stroke-linecap="round" fill="rgba(255,255,255,0.55)">
          <path d="M-20,-42 L0,-28 L23,-42 L46,-28 L69,-42 L92,-28 L115,-42 L138,-28 L161,-42 L184,-28 L207,-42 L230,-28 L250,-42" fill="none"/>
          <circle cx="0" cy="-38" r="5.5" stroke="none"/><path d="M0,-32 L0,-12" fill="none"/><path d="M-7,-12 L7,-12 L3,2 L-3,2 Z" stroke="none"/><path d="M-2,2 L-5,10 M2,2 L5,10" fill="none"/>
          <circle cx="46" cy="-38" r="5.5" stroke="none"/><path d="M46,-32 L46,-12" fill="none"/><path d="M39,-12 L53,-12 L49,2 L43,2 Z" stroke="none"/><path d="M44,2 L41,10 M48,2 L51,10" fill="none"/>
          <circle cx="92" cy="-38" r="5.5" stroke="none"/><path d="M92,-32 L92,-12" fill="none"/><path d="M85,-12 L99,-12 L95,2 L89,2 Z" stroke="none"/><path d="M90,2 L87,10 M94,2 L97,10" fill="none"/>
          <circle cx="138" cy="-38" r="5.5" stroke="none"/><path d="M138,-32 L138,-12" fill="none"/><path d="M131,-12 L145,-12 L141,2 L135,2 Z" stroke="none"/><path d="M136,2 L133,10 M140,2 L143,10" fill="none"/>
          <circle cx="184" cy="-38" r="5.5" stroke="none"/><path d="M184,-32 L184,-12" fill="none"/><path d="M177,-12 L191,-12 L187,2 L181,2 Z" stroke="none"/><path d="M182,2 L179,10 M186,2 L189,10" fill="none"/>
          <circle cx="230" cy="-38" r="5.5" stroke="none"/><path d="M230,-32 L230,-12" fill="none"/><path d="M223,-12 L237,-12 L233,2 L227,2 Z" stroke="none"/><path d="M228,2 L225,10 M232,2 L235,10" fill="none"/>
        </g>
        <!-- village family by the shore -->
        <g transform="translate(408,618)" stroke="rgba(255,255,255,0.5)" stroke-width="3" stroke-linecap="round" fill="rgba(255,255,255,0.5)">
          <circle cx="0" cy="-44" r="6.5" stroke="none"/><path d="M0,-37 L0,-14" fill="none"/><path d="M0,-32 L-9,-20 M0,-32 L9,-22" fill="none"/><path d="M0,-14 L-5,4 M0,-14 L5,4" fill="none"/>
          <circle cx="20" cy="-28" r="5" stroke="none"/><path d="M20,-23 L20,-8" fill="none"/><path d="M20,-20 L9,-22 M20,-20 L27,-12" fill="none"/><path d="M20,-8 L16,4 M20,-8 L24,4" fill="none"/>
        </g>
        <!-- palm silhouettes -->
        <g transform="translate(120,560)" fill="rgba(13,46,92,0.35)">
          <path d="M0,120 C-4,80 -2,40 4,0 C-14,6 -34,2 -46,-14 C-30,-10 -12,-14 2,-24 C-16,-22 -34,-32 -42,-48 C-24,-40 -8,-40 4,-46 C-6,-52 -18,-66 -18,-82 C-4,-66 8,-58 16,-56 C14,-70 22,-86 34,-94 C28,-76 28,-62 34,-52 C46,-58 58,-56 68,-46 C54,-46 42,-40 34,-30 C46,-26 56,-16 58,-2 C46,-10 32,-12 20,-8 C26,32 24,76 18,120 Z"/>
        </g>
        <g transform="translate(1340,600) scale(0.8)" fill="rgba(13,46,92,0.3)">
          <path d="M0,120 C-4,80 -2,40 4,0 C-14,6 -34,2 -46,-14 C-30,-10 -12,-14 2,-24 C-16,-22 -34,-32 -42,-48 C-24,-40 -8,-40 4,-46 C-6,-52 -18,-66 -18,-82 C-4,-66 8,-58 16,-56 C14,-70 22,-86 34,-94 C28,-76 28,-62 34,-52 C46,-58 58,-56 68,-46 C54,-46 42,-40 34,-30 C46,-26 56,-16 58,-2 C46,-10 32,-12 20,-8 C26,32 24,76 18,120 Z"/>
        </g>
        <!-- birds -->
        <g stroke="rgba(255,255,255,0.5)" stroke-width="2" fill="none" stroke-linecap="round">
          <path d="M760,120 q10,-14 20,0 q10,-14 20,0"/>
          <path d="M840,90 q8,-11 16,0 q8,-11 16,0"/>
          <path d="M700,160 q7,-10 14,0 q7,-10 14,0"/>
        </g>
      </svg>
    </div>

    <div class="container hero-inner">
      <p class="eyebrow with-mark"><img src="logo.png" alt="" class="eyebrow-mark">OTV CARES · CSR of Odisha Television</p>
      <h1>Caring for Odisha, Every Day</h1>
      <p class="lede">From the villages of Ganjam to the highlands of Koraput, OTV CARES stands beside Odisha's families — in classrooms, health camps, disaster response and everyday moments of rebuilding.</p>
      <div class="hero-actions">
        <a href="get-involved.html" class="btn btn-primary">Join Our Mission</a>
        <a href="#focus-areas" class="btn btn-ghost">See Our Impact</a>
      </div>
    </div>

    <div class="hero-wave" aria-hidden="true">
      <svg viewBox="0 0 1440 110" preserveAspectRatio="none">
        <path d="M0,64 C240,120 480,10 720,40 C960,70 1200,118 1440,58 L1440,110 L0,110 Z" fill="#ffffff"/>
      </svg>
    </div>
  </section>

  <!-- ============================================================
       IMPACT NUMBERS STRIP
  ============================================================ -->
  <div class="container impact-wrap" data-reveal>
    <div class="impact-card" role="group" aria-label="OTV CARES impact at a glance">
      <div class="impact-item">
        <div class="impact-ripple-bg" aria-hidden="true"><svg viewBox="0 0 92 92"><circle cx="46" cy="46" r="44"/><circle cx="46" cy="46" r="32"/></svg></div>
        <div class="impact-number" data-count="250000" data-suffix="+">0</div>
        <div class="impact-label">Lives Touched <span style="font-weight:400;">[PLACEHOLDER]</span></div>
      </div>
      <div class="impact-item">
        <div class="impact-ripple-bg" aria-hidden="true"><svg viewBox="0 0 92 92"><circle cx="46" cy="46" r="44"/><circle cx="46" cy="46" r="32"/></svg></div>
        <div class="impact-number" data-count="480" data-suffix="+">0</div>
        <div class="impact-label">Villages Reached <span style="font-weight:400;">[PLACEHOLDER]</span></div>
      </div>
      <div class="impact-item">
        <div class="impact-ripple-bg" aria-hidden="true"><svg viewBox="0 0 92 92"><circle cx="46" cy="46" r="44"/><circle cx="46" cy="46" r="32"/></svg></div>
        <div class="impact-number" data-count="3200" data-suffix="+">0</div>
        <div class="impact-label">Volunteers <span style="font-weight:400;">[PLACEHOLDER]</span></div>
      </div>
      <div class="impact-item">
        <div class="impact-ripple-bg" aria-hidden="true"><svg viewBox="0 0 92 92"><circle cx="46" cy="46" r="44"/><circle cx="46" cy="46" r="32"/></svg></div>
        <div class="impact-number" data-count="620" data-suffix="+">0</div>
        <div class="impact-label">Camps Conducted <span style="font-weight:400;">[PLACEHOLDER]</span></div>
      </div>
    </div>
  </div>

  <!-- ============================================================
       FOCUS AREAS
  ============================================================ -->
  <section class="py" id="focus-areas">
    <div class="container">
      <div class="section-head center" data-reveal>
        <p class="eyebrow" style="justify-content:center;">Our Focus Areas</p>
        <h2>Six ways we show up for Odisha</h2>
        <p>Every initiative starts the same way — by listening to a community, then building something that lasts.</p>
      </div>

      <div class="focus-grid">
        <article class="focus-card" data-reveal>
          <div class="focus-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg></div>
          <h3>Education &amp; Skill Development</h3>
          <p>Scholarships, digital classrooms and vocational training that open doors for Odisha's youth.</p>
          <a class="focus-link" href="initiative-education.html">Explore <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
        </article>

        <article class="focus-card" data-reveal>
          <div class="focus-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg></div>
          <h3>Health &amp; Wellness Camps</h3>
          <p>Free medical camps, eye checkups and awareness drives that bring healthcare to every doorstep.</p>
          <a class="focus-link" href="initiative-health.html">Explore <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
        </article>

        <article class="focus-card" data-reveal>
          <div class="focus-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5M2 12l10 5 10-5"/></svg></div>
          <h3>Disaster Relief &amp; Response</h3>
          <p>Rapid relief during cyclones and floods, and steady support through the long road to recovery.</p>
          <a class="focus-link" href="initiative-disaster-relief.html">Explore <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
        </article>

        <article class="focus-card" data-reveal>
          <div class="focus-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 5.24 2 10 0 5.5-4.78 10-10 10z"/><path d="M2 20c0-4 3-6 8-8"/></svg></div>
          <h3>Environment &amp; Sustainability</h3>
          <p>Tree plantations, coastal clean-ups and clean-energy pilots that protect Odisha's landscapes.</p>
          <a class="focus-link" href="initiative-environment.html">Explore <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
        </article>

        <article class="focus-card" data-reveal>
          <div class="focus-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6"/><path d="M15 15c3 0 5 2 5 6"/><path d="M17 9l1.5 1.5L21 8"/></svg></div>
          <h3>Women Empowerment</h3>
          <p>Self-help groups, livelihood training and mentorship that help women lead their own futures.</p>
          <a class="focus-link" href="initiative-women-empowerment.html">Explore <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
        </article>

        <article class="focus-card" data-reveal>
          <div class="focus-icon"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12l9-9 9 9"/><path d="M5 10v10h14V10"/></svg></div>
          <h3>Rural Development</h3>
          <p>Clean water, sanitation and infrastructure projects that strengthen villages from the ground up.</p>
          <a class="focus-link" href="initiative-rural-development.html">Explore <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
        </article>
      </div>

      <div class="section-foot-link" data-reveal>
        <a href="initiatives.html" class="btn btn-outline-blue">See All Our Initiatives</a>
      </div>
    </div>
  </section>

  <!-- ============================================================
       OUR REACH ACROSS ODISHA — interactive map
  ============================================================ -->
  <section class="py" id="our-reach">
    <div class="container">
      <div class="section-head center" data-reveal>
        <p class="eyebrow" style="justify-content:center;">Where We Work</p>
        <h2>Our Reach Across Odisha</h2>
        <p>Tap a pin to see how OTV CARES shows up in that district.</p>
      </div>

      <div class="reach-wrap" data-reveal>
        <div class="reach-map-card">
          <div class="map-stage">
            <img class="map-svg" src="odisha-map.png" alt="3D map of Odisha with OTV CARES district locations">

            <!-- Pins: positioned by percentage to match the map image above -->
            <button type="button" class="map-pin" style="left:66%; top:14%"    data-loc="mayurbhanj"  aria-pressed="false"><span class="pin-ripple"></span><span class="pin-dot"></span><span class="pin-label">Mayurbhanj</span></button>
            <button type="button" class="map-pin" style="left:79%; top:23%"    data-loc="balasore"    aria-pressed="false"><span class="pin-ripple"></span><span class="pin-dot"></span><span class="pin-label">Balasore</span></button>
            <button type="button" class="map-pin" style="left:64%; top:38%"    data-loc="cuttack"     aria-pressed="false"><span class="pin-ripple"></span><span class="pin-dot"></span><span class="pin-label">Cuttack</span></button>
            <button type="button" class="map-pin" style="left:60%; top:45%"    data-loc="bhubaneswar" aria-pressed="false"><span class="pin-ripple"></span><span class="pin-dot"></span><span class="pin-label">Bhubaneswar · HQ</span></button>
            <button type="button" class="map-pin" style="left:65%; top:51%"    data-loc="puri"        aria-pressed="false"><span class="pin-ripple"></span><span class="pin-dot"></span><span class="pin-label">Puri</span></button>
            <button type="button" class="map-pin" style="left:33%; top:52%"    data-loc="kalahandi"   aria-pressed="false"><span class="pin-ripple"></span><span class="pin-dot"></span><span class="pin-label">Kalahandi</span></button>
            <button type="button" class="map-pin" style="left:22%; top:70%"    data-loc="koraput"     aria-pressed="false"><span class="pin-ripple"></span><span class="pin-dot"></span><span class="pin-label">Koraput</span></button>
          </div>
          <p class="map-caption">Odisha districts — tap a pin to see what's happening there.</p>
        </div>


        <div class="reach-panel" id="reachPanel" aria-live="polite">
          <!-- Populated by JS on load / pin click -->
        </div>
      </div>
    </div>
  </section>


  <section class="py bg-surface">
    <div class="container">
      <div class="stories-head-row" data-reveal>
        <div class="section-head" style="margin-bottom:0;">
          <p class="eyebrow">Latest Impact Stories</p>
          <h2>Stories from the ground</h2>
        </div>
        <div class="carousel-controls">
          <button class="carousel-btn" id="storiesPrev" aria-label="Previous stories"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M15 6l-6 6 6 6"/></svg></button>
          <button class="carousel-btn" id="storiesNext" aria-label="Next stories"><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M9 6l6 6-6 6"/></svg></button>
        </div>
      </div>

      <div class="stories-track" id="storiesTrack" tabindex="0" aria-label="Impact stories carousel">
        <article class="story-card">
          <div class="photo-frame" role="img" aria-label="Placeholder: rebuilding after cyclone in Ganjam district">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="11" r="2"/><path d="M3 16l5-4 4 3 4-5 5 6"/></svg>
            <span>[PLACEHOLDER PHOTO — Ganjam coast, post-cyclone rebuilding]</span>
          </div>
          <div class="story-body">
            <p class="story-tag">Disaster Relief</p>
            <h3>Rebuilding After the Storm on the Ganjam Coast</h3>
            <p>[PLACEHOLDER] A fishing village returns to its feet with new roofs, fresh wells and a community that refused to give up.</p>
            <a class="story-read" href="impact-story-ganjam.html">Read story <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
          </div>
        </article>

        <article class="story-card">
          <div class="photo-frame" role="img" aria-label="Placeholder: classroom in Mayurbhanj">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="11" r="2"/><path d="M3 16l5-4 4 3 4-5 5 6"/></svg>
            <span>[PLACEHOLDER PHOTO — new classroom in Mayurbhanj]</span>
          </div>
          <div class="story-body">
            <p class="story-tag">Education</p>
            <h3>A Classroom Comes to Life in Mayurbhanj</h3>
            <p>[PLACEHOLDER] Forty children, one new digital classroom, and a teacher who never stopped believing in them.</p>
            <a class="story-read" href="impact-story-mayurbhanj.html">Read story <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
          </div>
        </article>

        <article class="story-card">
          <div class="photo-frame" role="img" aria-label="Placeholder: self-help group meeting">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="11" r="2"/><path d="M3 16l5-4 4 3 4-5 5 6"/></svg>
            <span>[PLACEHOLDER PHOTO — women's self-help group, Ganjam]</span>
          </div>
          <div class="story-body">
            <p class="story-tag">Women Empowerment</p>
            <h3>Meenakshi's New Beginning</h3>
            <p>[PLACEHOLDER] A small loan and a sewing machine became a livelihood — and a lesson in quiet courage.</p>
            <a class="story-read" href="impact-story-meenakshi.html">Read story <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
          </div>
        </article>

        <article class="story-card">
          <div class="photo-frame" role="img" aria-label="Placeholder: health camp">
            <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="1.6"><rect x="3" y="5" width="18" height="14" rx="2"/><circle cx="9" cy="11" r="2"/><path d="M3 16l5-4 4 3 4-5 5 6"/></svg>
            <span>[PLACEHOLDER PHOTO — rural health camp, Koraput]</span>
          </div>
          <div class="story-body">
            <p class="story-tag">Health &amp; Wellness</p>
            <h3>620 Camps, One Mission: Healthcare Reaches Home</h3>
            <p>[PLACEHOLDER] How a mobile health unit brought free checkups to villages that had never seen a doctor.</p>
            <a class="story-read" href="impact-story-healthcamps.html">Read story <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M5 12h14M13 6l6 6-6 6"/></svg></a>
          </div>
        </article>
      </div>

      <div class="section-foot-link" data-reveal>
        <a href="impact-stories.html" class="btn btn-outline-blue">Read More Stories</a>
      </div>
    </div>
  </section>

  <!-- ============================================================
       PARTNER STRIP
  ============================================================ -->
  <section class="py">
    <div class="container">
      <div class="section-head center" data-reveal>
        <p class="eyebrow" style="justify-content:center;">Working Together</p>
        <h2>Organizations who share our vision</h2>
      </div>
      <div class="partners-grid" data-reveal>
        <div class="partner-slot">[PARTNER LOGO]</div>
        <div class="partner-slot">[PARTNER LOGO]</div>
        <div class="partner-slot">[PARTNER LOGO]</div>
        <div class="partner-slot">[PARTNER LOGO]</div>
        <div class="partner-slot">[PARTNER LOGO]</div>
      </div>
      <div class="section-foot-link" data-reveal>
        <a href="get-involved.html#partner" class="btn btn-outline-blue">Become a Partner</a>
      </div>
    </div>
  </section>

  <!-- ============================================================
       NEWSLETTER BAND
  ============================================================ -->
  <section class="newsletter-band py">
    <div class="ripple-decor" aria-hidden="true">
      <svg viewBox="0 0 260 260"><circle cx="130" cy="130" r="60" fill="none" stroke="#fff" stroke-width="2"/><circle cx="130" cy="130" r="100" fill="none" stroke="#fff" stroke-width="2"/><circle cx="130" cy="130" r="128" fill="none" stroke="#fff" stroke-width="2"/></svg>
    </div>
    <div class="container newsletter-inner" data-reveal>
      <div class="newsletter-copy">
        <h2>Stay Close to the Cause</h2>
        <p>Get monthly stories of impact, upcoming camps, and simple ways to help — straight to your inbox.</p>
      </div>
      <form class="newsletter-form" action="#" method="post">
        <label for="newsletterEmail" class="sr-only" style="position:absolute; left:-9999px;">Email address</label>
        <input type="email" id="newsletterEmail" name="email" placeholder="Enter your email address" required>
        <button type="submit" class="btn btn-primary">Subscribe</button>
      </form>
    </div>
  </section>

</main>

<!-- ============================================================
     FOOTER
============================================================ -->
<footer class="site-footer">
  <div class="container footer-top">
    <div class="footer-brand">
      <a href="index.html" class="brand" aria-label="OTV CARES home">
        <span class="footer-logo-plate">
          <img src="logo.png" alt="OTV CARES logo">
        </span>
        <span>OTV CARES</span>
      </a>
      <p>The CSR initiative of Odisha Television Limited — bringing education, health, relief and hope to communities across Odisha.</p>
      <div class="footer-social">
        <a href="#" aria-label="Facebook"><svg viewBox="0 0 24 24" fill="#fff"><path d="M13.5 21v-8h2.7l.4-3.1h-3.1V8c0-.9.25-1.5 1.55-1.5H17V3.7c-.27-.04-1.2-.12-2.28-.12-2.26 0-3.8 1.38-3.8 3.9V10H8.2v3.1h2.7v8h2.6z"/></svg></a>
        <a href="#" aria-label="Instagram"><svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="1.8"><rect x="3" y="3" width="18" height="18" rx="5"/><circle cx="12" cy="12" r="4"/><circle cx="17.2" cy="6.8" r="1"/></svg></a>
        <a href="#" aria-label="YouTube"><svg viewBox="0 0 24 24" fill="none" stroke="#fff" stroke-width="1.8"><rect x="2.5" y="6" width="19" height="12" rx="3"/><path d="M10.5 9.5l5 2.5-5 2.5z" fill="#fff" stroke="none"/></svg></a>
        <a href="#" aria-label="X (Twitter)"><svg viewBox="0 0 24 24" fill="#fff"><path d="M4 4l7 8.5L4.4 20H6l5-5.8L15 20h5l-7.4-8.8L19.4 4H18l-4.6 5.4L9.3 4H4z"/></svg></a>
      </div>
    </div>

    <div class="footer-col">
      <h4>Quick Links</h4>
      <ul>
        <li><a href="index.html">Home</a></li>
        <li><a href="about.html">About Us</a></li>
        <li><a href="initiatives.html">Our Initiatives</a></li>
        <li><a href="impact-stories.html">Impact Stories</a></li>
        <li><a href="get-involved.html">Get Involved</a></li>
        <li><a href="media-gallery.html">Media &amp; Gallery</a></li>
        <li><a href="contact.html">Contact Us</a></li>
      </ul>
    </div>

    <div class="footer-col">
      <h4>Initiatives</h4>
      <ul>
        <li><a href="initiative-education.html">Education &amp; Skill Development</a></li>
        <li><a href="initiative-health.html">Health &amp; Wellness Camps</a></li>
        <li><a href="initiative-disaster-relief.html">Disaster Relief &amp; Response</a></li>
        <li><a href="initiative-environment.html">Environment &amp; Sustainability</a></li>
        <li><a href="initiative-women-empowerment.html">Women Empowerment</a></li>
        <li><a href="initiative-rural-development.html">Rural Development</a></li>
      </ul>
    </div>

    <div class="footer-col">
      <h4>Contact</h4>
      <ul class="footer-contact">
        <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M21 10c0 6-9 12-9 12s-9-6-9-12a9 9 0 0 1 18 0z"/><circle cx="12" cy="10" r="3"/></svg> [PLACEHOLDER ADDRESS] OTV Campus, Bhubaneswar, Odisha, India</li>
        <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M22 16.9v3a2 2 0 0 1-2.2 2 19.8 19.8 0 0 1-8.6-3.1 19.5 19.5 0 0 1-6-6 19.8 19.8 0 0 1-3.1-8.7A2 2 0 0 1 4.1 2h3a2 2 0 0 1 2 1.7c.1.9.3 1.8.6 2.7a2 2 0 0 1-.5 2.1L8 9.7a16 16 0 0 0 6 6l1.2-1.2a2 2 0 0 1 2.1-.5c.9.3 1.8.5 2.7.6a2 2 0 0 1 1.7 2z"/></svg> [PLACEHOLDER] +91 674 XXX XXXX</li>
        <li><svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2"><path d="M4 4h16v16H4z" opacity="0"/><path d="M3 6l9 7 9-7"/><rect x="3" y="5" width="18" height="14" rx="2"/></svg> [PLACEHOLDER] care@otvcares.org</li>
      </ul>
      <form class="footer-newsletter" action="#" method="post">
        <input type="email" placeholder="Your email" aria-label="Email for newsletter" required>
        <button type="submit">Join</button>
      </form>
    </div>
  </div>

  <div class="container footer-bottom">
    <span>© 2026 OTV CARES · A CSR Initiative of Odisha Television Limited. All rights reserved.</span>
    <span>[PLACEHOLDER] Privacy Policy &nbsp;·&nbsp; Terms of Use</span>
  </div>
</footer>

<button class="back-to-top" id="backToTop" aria-label="Back to top">
  <svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2.5" stroke-linecap="round"><path d="M12 19V5M5 12l7-7 7 7"/></svg>
</button>

<script>
  // ============================================================
  // MOBILE NAV TOGGLE
  // ============================================================
  const navToggle = document.getElementById('navToggle');
  const primaryNav = document.getElementById('primaryNav');
  navToggle.addEventListener('click', () => {
    const isOpen = primaryNav.classList.toggle('open');
    navToggle.setAttribute('aria-expanded', isOpen);
  });

  // Mobile accordion for "Our Initiatives" dropdown
  document.querySelectorAll('.has-dropdown > .nav-link').forEach(link => {
    link.addEventListener('click', (e) => {
      if (window.innerWidth <= 940) {
        e.preventDefault();
        link.parentElement.classList.toggle('mobile-open');
      }
    });
  });

  // Close mobile nav on link click (except dropdown parent)
  document.querySelectorAll('.primary-nav a.nav-link:not(.has-dropdown > .nav-link)').forEach(link => {
    link.addEventListener('click', () => {
      primaryNav.classList.remove('open');
      navToggle.setAttribute('aria-expanded', 'false');
    });
  });

  // ============================================================
  // ANIMATED IMPACT COUNTERS
  // ============================================================
  const counters = document.querySelectorAll('.impact-number');
  const reduceMotion = window.matchMedia('(prefers-reduced-motion: reduce)').matches;

  function animateCounter(el) {
    const target = parseInt(el.getAttribute('data-count'), 10);
    const suffix = el.getAttribute('data-suffix') || '';
    if (reduceMotion) { el.textContent = target.toLocaleString('en-IN') + suffix; return; }
    const duration = 1800;
    const start = performance.now();
    function tick(now) {
      const progress = Math.min((now - start) / duration, 1);
      const eased = 1 - Math.pow(1 - progress, 3);
      const value = Math.floor(eased * target);
      el.textContent = value.toLocaleString('en-IN') + suffix;
      if (progress < 1) requestAnimationFrame(tick);
    }
    requestAnimationFrame(tick);
  }

  const counterObserver = new IntersectionObserver((entries, obs) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        animateCounter(entry.target);
        obs.unobserve(entry.target);
      }
    });
  }, { threshold: 0.4 });
  counters.forEach(c => counterObserver.observe(c));

  // ============================================================
  // SCROLL REVEAL
  // ============================================================
  const revealEls = document.querySelectorAll('[data-reveal]');
  const revealObserver = new IntersectionObserver((entries, obs) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('is-visible');
        obs.unobserve(entry.target);
      }
    });
  }, { threshold: 0.15 });
  revealEls.forEach(el => revealObserver.observe(el));

  // ============================================================
  // OUR REACH ACROSS ODISHA — map pin interactions
  // ============================================================
  const reachData = {
    bhubaneswar: {
      tag: 'Head Office · Rural Development',
      title: 'Bhubaneswar',
      desc: '[PLACEHOLDER] The coordination hub for OTV CARES — where relief logistics, volunteer scheduling and every initiative across Odisha come together.',
      href: 'initiative-rural-development.html',
      icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12l9-9 9 9"/><path d="M5 10v10h14V10"/></svg>'
    },
    balasore: {
      tag: 'Disaster Relief & Response',
      title: 'Balasore',
      desc: '[PLACEHOLDER] Cyclone-preparedness drives and rapid-response relief kits for coastal families along Odisha\'s northern shoreline.',
      href: 'initiative-disaster-relief.html',
      icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M12 2L2 7l10 5 10-5-10-5z"/><path d="M2 17l10 5 10-5M2 12l10 5 10-5"/></svg>'
    },
    mayurbhanj: {
      tag: 'Education & Skill Development',
      title: 'Mayurbhanj',
      desc: '[PLACEHOLDER] Digital classrooms and scholarship support helping first-generation learners near the Similipal hills stay in school.',
      href: 'initiative-education.html',
      icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M4 19.5A2.5 2.5 0 0 1 6.5 17H20"/><path d="M6.5 2H20v20H6.5A2.5 2.5 0 0 1 4 19.5v-15A2.5 2.5 0 0 1 6.5 2z"/></svg>'
    },
    cuttack: {
      tag: 'Health & Wellness Camps',
      title: 'Cuttack',
      desc: '[PLACEHOLDER] Free medical and eye-care camps bringing routine checkups to families along the Mahanadi delta.',
      href: 'initiative-health.html',
      icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M22 12h-4l-3 9L9 3l-3 9H2"/></svg>'
    },
    puri: {
      tag: 'Rural Development · Community Outreach',
      title: 'Puri',
      desc: '[PLACEHOLDER] Our Ratha Yatra CARE Pack distribution reaches pilgrims and local families each year with essentials and support.',
      href: 'initiative-rural-development.html',
      icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M3 12l9-9 9 9"/><path d="M5 10v10h14V10"/></svg>'
    },
    kalahandi: {
      tag: 'Women Empowerment',
      title: 'Kalahandi',
      desc: '[PLACEHOLDER] Self-help groups and livelihood training giving women in Kalahandi\'s villages new sources of income and confidence.',
      href: 'initiative-women-empowerment.html',
      icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><circle cx="12" cy="8" r="4"/><path d="M4 21c0-4 4-6 8-6"/><path d="M15 15c3 0 5 2 5 6"/><path d="M17 9l1.5 1.5L21 8"/></svg>'
    },
    koraput: {
      tag: 'Environment & Sustainability',
      title: 'Koraput',
      desc: '[PLACEHOLDER] Tree-plantation drives and clean-energy pilots protecting the highland forests and water sources around Koraput.',
      href: 'initiative-environment.html',
      icon: '<svg viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2" stroke-linecap="round" stroke-linejoin="round"><path d="M11 20A7 7 0 0 1 9.8 6.1C15.5 5 17 4.48 19 2c1 2 2 5.24 2 10 0 5.5-4.78 10-10 10z"/><path d="M2 20c0-4 3-6 8-8"/></svg>'
    }
  };

  const reachPanel = document.getElementById('reachPanel');
  const mapPins = document.querySelectorAll('.map-pin');

  function renderReachPanel(locId) {
    const d = reachData[locId];
    if (!d) return;
    reachPanel.innerHTML = `
      <div class="reach-panel-icon">${d.icon}</div>
      <p class="tag">${d.tag}</p>
      <h3>${d.title}</h3>
      <p class="desc">${d.desc}</p>
      <a href="${d.href}" class="btn btn-outline-blue btn-sm reach-cta">See this initiative</a>
    `;
  }

  mapPins.forEach(pin => {
    pin.addEventListener('click', () => {
      mapPins.forEach(p => { p.classList.remove('active'); p.setAttribute('aria-pressed', 'false'); });
      pin.classList.add('active');
      pin.setAttribute('aria-pressed', 'true');
      renderReachPanel(pin.getAttribute('data-loc'));
    });
  });

  // Default view on page load
  if (mapPins.length) {
    mapPins[0].classList.add('active');
    mapPins[0].setAttribute('aria-pressed', 'true');
    renderReachPanel(mapPins[0].getAttribute('data-loc'));
  }

  // ============================================================
  // STORIES CAROUSEL CONTROLS
  // ============================================================
  const track = document.getElementById('storiesTrack');
  const prevBtn = document.getElementById('storiesPrev');
  const nextBtn = document.getElementById('storiesNext');
  function scrollAmount() {
    const card = track.querySelector('.story-card');
    return card ? card.offsetWidth + 24 : 320;
  }
  prevBtn.addEventListener('click', () => track.scrollBy({ left: -scrollAmount(), behavior: 'smooth' }));
  nextBtn.addEventListener('click', () => track.scrollBy({ left: scrollAmount(), behavior: 'smooth' }));

  // ============================================================
  // BACK TO TOP
  // ============================================================
  const backToTop = document.getElementById('backToTop');
  window.addEventListener('scroll', () => {
    backToTop.classList.toggle('visible', window.scrollY > 500);
  });
  backToTop.addEventListener('click', () => {
    window.scrollTo({ top: 0, behavior: reduceMotion ? 'auto' : 'smooth' });
  });

  // ============================================================
  // NEWSLETTER FORM (placeholder handlers — no backend yet)
  // ============================================================
  document.querySelectorAll('.newsletter-form, .footer-newsletter').forEach(form => {
    form.addEventListener('submit', (e) => {
      e.preventDefault();
      alert('Thank you for subscribing! [PLACEHOLDER — connect to real email service]');
      form.reset();
    });
  });
</script>

</body>
</html>
