# Cv-impact-
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<meta name="description" content="CV IMPACT — Conception de CV professionnels, lettres de motivation et optimisation LinkedIn au Cameroun. Commandez en ligne et recevez votre dossier via WhatsApp.">
<meta name="keywords" content="création CV Cameroun, CV professionnel, lettre de motivation, CV Yaoundé, Douala, CV Impact, LinkedIn">
<meta name="theme-color" content="#0f2338">
<title>CV IMPACT | Conception de CV & Candidatures Professionnelles</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700;800;900&display=swap" rel="stylesheet">
<style>
:root {
  --navy: #0f2338;
  --navy-light: #183a5c;
  --blue: #1565c0;
  --blue-soft: #eef5fc;
  --gold: #f4b43a;
  --gold-soft: #fff6e5;
  --green: #169c53;
  --green-hover: #117e42;
  --ink: #162231;
  --muted: #5a6a7e;
  --line: #dce4ee;
  --bg: #f4f7fb;
  --white: #ffffff;
  --shadow: 0 12px 32px rgba(15, 35, 56, 0.07);
}
* { box-sizing: border-box; }
html { scroll-behavior: smooth; }
body {
  margin: 0;
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  background: var(--bg);
  color: var(--ink);
  line-height: 1.6;
  -webkit-font-smoothing: antialiased;
}
header {
  background: linear-gradient(135deg, var(--navy) 0%, var(--navy-light) 100%);
  color: var(--white);
  padding: 20px 18px 54px;
  position: relative;
  overflow: hidden;
}
header::after {
  content: "";
  position: absolute;
  right: -80px;
  top: -80px;
  width: 340px;
  height: 340px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(244, 180, 58, 0.14) 0%, transparent 70%);
  pointer-events: none;
}
.wrap { max-width: 1080px; margin: auto; }
.topbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 16px;
  padding-bottom: 24px;
  border-bottom: 1px solid rgba(255, 255, 255, 0.12);
}
.brand-group { display: flex; align-items: center; gap: 12px; }
.logo-mark {
  width: 40px;
  height: 40px;
  border-radius: 10px;
  background: var(--gold);
  color: var(--navy);
  font-weight: 900;
  font-size: 16px;
  display: grid;
  place-items: center;
  letter-spacing: -0.5px;
}
.brand { font-weight: 900; letter-spacing: 1.2px; font-size: 21px; line-height: 1.1; }
.brand span { color: var(--gold); }
.tag { font-size: 12px; color: #c8d8e8; display: block; font-weight: 400; letter-spacing: 0; }
.nav-actions { display: flex; align-items: center; gap: 14px; }
.nav-links { display: flex; gap: 18px; }
.nav-links a {
  color: #dce8f5;
  text-decoration: none;
  font-size: 13px;
  font-weight: 600;
  transition: color 0.2s;
}
.nav-links a:hover { color: var(--gold); }
.lang-switch {
  display: inline-flex;
  background: rgba(255, 255, 255, 0.1);
  border: 1px solid rgba(255, 255, 255, 0.2);
  border-radius: 999px;
  padding: 3px;
}
.lang-btn {
  border: 0;
  background: transparent;
  color: #dce8f5;
  font-size: 12px;
  font-weight: 700;
  padding: 5px 11px;
  border-radius: 999px;
  cursor: pointer;
  width: auto;
  transition: all 0.2s;
}
.lang-btn.active {
  background: var(--gold);
  color: var(--navy);
}
.hero { padding: 38px 0 8px; max-width: 740px; }
.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  background: rgba(244, 180, 58, 0.16);
  border: 1px solid rgba(244, 180, 58, 0.35);
  color: var(--gold);
  padding: 6px 14px;
  border-radius: 999px;
  font-size: 12px;
  font-weight: 700;
  margin-bottom: 16px;
}
.hero h1 {
  font-size: clamp(28px, 4.5vw, 44px);
  line-height: 1.15;
  margin: 0 0 14px;
  font-weight: 800;
}
.hero p { color: #d6e4f2; margin: 0 0 24px; font-size: 16px; max-width: 640px; }
.hero-metrics {
  display: flex;
  flex-wrap: wrap;
  gap: 20px;
  padding-top: 8px;
}
.metric {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 13px;
  color: #e6eff8;
  font-weight: 500;
}
.metric svg { width: 18px; height: 18px; color: var(--gold); flex-shrink: 0; }
main { padding: 30px 16px 70px; margin-top: -26px; }
.layout {
  display: grid;
  grid-template-columns: 1fr 330px;
  gap: 24px;
  align-items: start;
}
.card {
  background: var(--white);
  border: 1px solid var(--line);
  border-radius: 18px;
  padding: 26px;
  box-shadow: var(--shadow);
}
h2 { font-size: 22px; margin: 0 0 6px; color: var(--navy); font-weight: 800; }
.intro { margin: 0 0 22px; color: var(--muted); font-size: 14px; }
.offers-showcase {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 12px;
  margin-bottom: 22px;
}
.offer-box {
  border: 1.5px solid var(--line);
  border-radius: 14px;
  padding: 15px;
  background: #fafcff;
  cursor: pointer;
  transition: all 0.2s;
  position: relative;
}
.offer-box:hover, .offer-box.selected {
  border-color: var(--blue);
  background: var(--blue-soft);
  transform: translateY(-2px);
}
.offer-box.popular { border-color: var(--gold); }
.popular-tag {
  position: absolute;
  top: -10px;
  right: 12px;
  background: var(--gold);
  color: var(--navy);
  font-size: 10px;
  font-weight: 800;
  padding: 2px 8px;
  border-radius: 999px;
  text-transform: uppercase;
}
.offer-box h4 { margin: 0 0 4px; font-size: 14px; color: var(--navy); }
.offer-price { font-size: 17px; font-weight: 800; color: var(--blue); margin-bottom: 8px; }
.offer-box ul { margin: 0; padding-left: 16px; font-size: 12px; color: var(--muted); }
.offer-box li { margin-bottom: 3px; }
.section { border-top: 1px solid var(--line); padding-top: 20px; margin-top: 22px; }
.section h3 {
  font-size: 15px;
  margin: 0 0 14px;
  color: var(--blue);
  display: flex;
  align-items: center;
  gap: 8px;
  font-weight: 700;
}
.grid { display: grid; grid-template-columns: 1fr 1fr; gap: 14px; }
.field { display: flex; flex-direction: column; gap: 6px; margin-bottom: 14px; }
.field.full { grid-column: 1 / -1; }
label { font-size: 13px; font-weight: 700; color: #2d3e50; }
input, select, textarea {
  width: 100%;
  border: 1px solid #c7d4e2;
  border-radius: 10px;
  padding: 12px 13px;
  font: inherit;
  font-size: 14px;
  background: var(--white);
  color: var(--ink);
  transition: border-color 0.2s, box-shadow 0.2s;
}
textarea { min-height: 92px; resize: vertical; }
input:focus, select:focus, textarea:focus {
  outline: none;
  border-color: var(--blue);
  box-shadow: 0 0 0 3px rgba(21, 101, 192, 0.15);
}
small.help { font-size: 12px; color: var(--muted); display: block; margin-top: 4px; }
.express-box {
  display: flex;
  align-items: center;
  justify-content: space-between;
  gap: 12px;
  background: var(--gold-soft);
  border: 1px solid #f5d89a;
  border-radius: 12px;
  padding: 13px 15px;
  margin-top: 8px;
  cursor: pointer;
}
.express-box input[type="checkbox"] {
  width: 19px;
  height: 19px;
  accent-color: var(--navy);
  cursor: pointer;
  flex-shrink: 0;
}
.express-info strong { display: block; font-size: 13px; color: var(--navy); }
.express-info span { font-size: 12px; color: #785312; }
.express-cost { font-weight: 800; font-size: 13px; color: var(--navy); white-space: nowrap; }
.summary {
  background: var(--blue-soft);
  border: 1px solid #cde0f5;
  border-radius: 14px;
  padding: 18px;
  margin: 22px 0;
}
.summaryline {
  display: flex;
  justify-content: space-between;
  gap: 10px;
  font-size: 14px;
  margin-bottom: 6px;
}
.summaryline.total {
  font-size: 21px;
  font-weight: 800;
  color: var(--navy);
  margin-top: 10px;
  padding-top: 10px;
  border-top: 1px dashed #b6d1ee;
  margin-bottom: 0;
}
.btn-submit {
  width: 100%;
  border: 0;
  border-radius: 12px;
  background: var(--green);
  color: var(--white);
  padding: 16px 20px;
  font-weight: 800;
  font-size: 16px;
  cursor: pointer;
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 10px;
  box-shadow: 0 8px 20px rgba(22, 156, 83, 0.25);
  transition: background 0.2s, transform 0.1s;
}
.btn-submit:hover { background: var(--green-hover); transform: translateY(-1px); }
.privacy { font-size: 11.5px; color: var(--muted); margin: 12px 0 0; line-height: 1.5; }
.side-stack { display: flex; flex-direction: column; gap: 20px; }
.side h3 { margin: 10px 0 12px; color: var(--navy); font-size: 17px; }
.side p { font-size: 13px; color: var(--muted); margin: 0 0 10px; }
.step { display: flex; gap: 12px; margin: 14px 0; font-size: 13px; align-items: flex-start; }
.num {
  width: 26px;
  height: 26px;
  flex: none;
  border-radius: 50%;
  background: var(--blue-soft);
  color: var(--blue);
  font-weight: 800;
  display: grid;
  place-items: center;
  font-size: 12px;
}
.pill {
  display: inline-block;
  background: var(--gold-soft);
  color: #855608;
  border-radius: 999px;
  padding: 5px 12px;
  font-size: 11px;
  font-weight: 800;
}
.payment-badges {
  display: flex;
  flex-wrap: wrap;
  gap: 8px;
  margin-top: 10px;
}
.pay-badge {
  font-size: 11px;
  font-weight: 700;
  padding: 5px 10px;
  border-radius: 8px;
  background: #f1f5f9;
  color: var(--navy);
  border: 1px solid var(--line);
}
.faq-item { border-bottom: 1px solid var(--line); padding: 11px 0; }
.faq-item:last-child { border-bottom: 0; padding-bottom: 0; }
.faq-q {
  font-size: 13px;
  font-weight: 700;
  color: var(--navy);
  cursor: pointer;
  display: flex;
  justify-content: space-between;
  align-items: center;
  gap: 8px;
}
.faq-a {
  font-size: 12.5px;
  color: var(--muted);
  margin-top: 6px;
  display: none;
}
.faq-item.open .faq-a { display: block; }
.wa-float {
  position: fixed;
  bottom: 20px;
  right: 20px;
  background: #25d366;
  color: #fff;
  width: 56px;
  height: 56px;
  border-radius: 50%;
  display: grid;
  place-items: center;
  box-shadow: 0 8px 24px rgba(37, 211, 102, 0.35);
  text-decoration: none;
  z-index: 99;
  transition: transform 0.2s;
}
.wa-float:hover { transform: scale(1.07); }
footer {
  text-align: center;
  color: #6b7b8f;
  font-size: 12.5px;
  padding: 26px 16px 40px;
  border-top: 1px solid var(--line);
  background: var(--white);
}
@media (max-width: 840px) {
  .layout { grid-template-columns: 1fr; }
  .offers-showcase { grid-template-columns: 1fr; }
  .nav-links { display: none; }
}
@media (max-width: 560px) {
  .grid { grid-template-columns: 1fr; }
  .card { padding: 20px 16px; }
  .topbar { flex-wrap: wrap; }
}
</style>
</head>
<body>
<header>
  <div class="wrap">
    <div class="topbar">
      <div class="brand-group">
        <div class="logo-mark">CV</div>
        <div>
          <div class="brand">CV <span>IMPACT</span></div>
          <span class="tag" data-i18n="tagline">Des candidatures qui font la différence</span>
        </div>
      </div>
      <div class="nav-actions">
        <nav class="nav-links">
          <a href="#formules" data-i18n="nav_offers">Formules</a>
          <a href="#commande" data-i18n="nav_order">Commander</a>
          <a href="#faq" data-i18n="nav_faq">FAQ</a>
        </nav>
        <div class="lang-switch" role="group" aria-label="Language selector">
          <button type="button" class="lang-btn active" id="btn-fr" onclick="setLang('fr')">FR</button>
          <button type="button" class="lang-btn" id="btn-en" onclick="setLang('en')">EN</button>
        </div>
      </div>
    </div>
    <div class="hero">
      <div class="hero-badge" data-i18n="hero_badge">✦ Service clé en main • Livraison rapide 24h–48h</div>
      <h1 data-i18n="hero_title">Décrochez plus d'entretiens avec un CV professionnel et percutant.</h1>
      <p data-i18n="hero_desc">Nous rédigeons, structurons et mettons en page votre CV et votre lettre de motivation sur-mesure. Remplissez le formulaire ci-dessous et finalisez directement sur WhatsApp.</p>
      <div class="hero-metrics">
        <div class="metric">
          <svg fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
          <span data-i18n="metric_1">Compatibles filtres recruteurs (ATS)</span>
        </div>
        <div class="metric">
          <svg fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
          <span data-i18n="metric_2">Correction orthographique incluse</span>
        </div>
        <div class="metric">
          <svg fill="none" stroke="currentColor" stroke-width="2.2" viewBox="0 0 24 24"><path stroke-linecap="round" stroke-linejoin="round" d="M5 13l4 4L19 7"/></svg>
          <span data-i18n="metric_3">Format PDF Haute Définition</span>
        </div>
      </div>
    </div>
  </div>
</header>
<main>
  <div class="wrap layout">
    <section class="card" id="commande">
      <h2 data-i18n="form_title">Formulaire de commande</h2>
      <p class="intro" data-i18n="form_intro">Sélectionnez une formule ou cliquez directement sur l'un de nos packs populaires ci-dessous.</p>
      <div class="offers-showcase" id="formules">
        <div class="offer-box" onclick="quickSelect('CV professionnel', 'Moderne', 3500, this)">
          <h4 data-i18n="pack1_title">CV Moderne</h4>
          <div class="offer-price">3 500 FCFA</div>
          <ul>
            <li data-i18n="pack1_f1">Design moderne & aéré</li>
            <li data-i18n="pack1_f2">Reformulation & correction</li>
            <li data-i18n="pack1_f3">1 modification gratuite</li>
          </ul>
        </div>
        <div class="offer-box popular" onclick="quickSelect('CV + lettre de motivation', 'Classique + personnalisée', 4500, this)">
          <span class="popular-tag" data-i18n="popular_badge">Le plus choisi</span>
          <h4 data-i18n="pack2_title">Pack Candidature</h4>
          <div class="offer-price">4 500 FCFA</div>
          <ul>
            <li data-i18n="pack2_f1">CV Classique sur-mesure</li>
            <li data-i18n="pack2_f2">Lettre de motivation ciblée</li>
            <li data-i18n="pack2_f3">Design harmonisé PDF</li>
          </ul>
        </div>
        <div class="offer-box" onclick="quickSelect('CV + lettre de motivation', 'Premium + premium', 8000, this)">
          <h4 data-i18n="pack3_title">Pack Executive</h4>
          <div class="offer-price">8 000 FCFA</div>
          <ul>
            <li data-i18n="pack3_f1">CV + Lettre Premium</li>
            <li data-i18n="pack3_f2">Version Word modifiable</li>
            <li data-i18n="pack3_f3">Conseils profil LinkedIn</li>
          </ul>
        </div>
      </div>
      <form id="orderForm">
        <div class="section" style="border:0;padding:0;margin:0">
          <h3 data-i18n="sec1_title">1. Choix du service et de la formule</h3>
          <div class="grid">
            <div class="field">
              <label for="service" data-i18n="lbl_service">Service souhaité *</label>
              <select id="service" required></select>
            </div>
            <div class="field">
              <label for="formula" data-i18n="lbl_formula">Formule / tarif *</label>
              <select id="formula" required></select>
            </div>
          </div>
          <label class="express-box" for="expressOption">
            <div style="display:flex;align-items:center;gap:12px;">
              <input type="checkbox" id="expressOption">
              <div class="express-info">
                <strong data-i18n="express_title">Option Urgence Express (Livraison en 2h à 4h)</strong>
                <span data-i18n="express_desc">Traitement prioritaire immédiat pour dépôt de dossier urgent.</span>
              </div>
            </div>
            <span class="express-cost">+ 1 500 FCFA</span>
          </label>
        </div>
        <div class="section">
          <h3 data-i18n="sec2_title">2. Vos coordonnées personnelles</h3>
          <div class="grid">
            <div class="field">
              <label for="name" data-i18n="lbl_name">Nom et prénom(s) *</label>
              <input id="name" required data-placeholder-fr="Ex. Jean Calvin Ananga" data-placeholder-en="e.g. Jean Calvin Ananga" placeholder="Ex. Jean Calvin Ananga">
            </div>
            <div class="field">
              <label for="phone" data-i18n="lbl_phone">Numéro WhatsApp / Téléphone *</label>
              <input id="phone" required type="tel" data-placeholder-fr="Ex. 652 99 13 58" data-placeholder-en="e.g. 652 99 13 58" placeholder="Ex. 652 99 13 58">
            </div>
            <div class="field">
              <label for="email" data-i18n="lbl_email">Adresse e-mail (à afficher sur le CV)</label>
              <input id="email" type="email" data-placeholder-fr="Ex. nom@email.com" data-placeholder-en="e.g. name@email.com" placeholder="Ex. nom@email.com">
            </div>
            <div class="field">
              <label for="city" data-i18n="lbl_city">Ville & Quartier *</label>
              <input id="city" required data-placeholder-fr="Ex. Yaoundé, Bastos" data-placeholder-en="e.g. Yaoundé, Bastos" placeholder="Ex. Yaoundé, Bastos">
            </div>
          </div>
        </div>
        <div class="section">
          <h3 data-i18n="sec3_title">3. Contenu de votre parcours professionnel</h3>
          <div class="grid">
            <div class="field">
              <label for="target" data-i18n="lbl_target">Poste ou domaine recherché *</label>
              <input id="target" required data-placeholder-fr="Ex. Technicien électrotechnique / Comptable" data-placeholder-en="e.g. Electrical Technician / Accountant" placeholder="Ex. Technicien électrotechnique / Comptable">
            </div>
            <div class="field">
              <label for="level" data-i18n="lbl_level">Niveau d'études actuel</label>
              <input id="level" data-placeholder-fr="Ex. BAC, BTS, Licence, Master..." data-placeholder-en="e.g. High School, HND, Bachelor's, Master's..." placeholder="Ex. BAC, BTS, Licence, Master...">
            </div>
            <div class="field full">
              <label for="education" data-i18n="lbl_education">Formations, diplômes et établissements</label>
              <textarea id="education" data-placeholder-fr="Indiquez vos diplômes, spécialités, écoles/universités et années d'obtention..." data-placeholder-en="List your degrees, majors, schools/universities, and graduation years..." placeholder="Indiquez vos diplômes, spécialités, écoles/universités et années d'obtention..."></textarea>
            </div>
            <div class="field full">
              <label for="experience" data-i18n="lbl_experience">Expériences professionnelles, stages ou projets</label>
              <textarea id="experience" data-placeholder-fr="Pour chaque poste : Entreprise, titre du poste, période (dates) et vos principales réalisations..." data-placeholder-en="For each role: Company, job title, dates, and key achievements/responsibilities..." placeholder="Pour chaque poste : Entreprise, titre du poste, période (dates) et vos principales réalisations..."></textarea>
            </div>
            <div class="field full">
              <label for="skills" data-i18n="lbl_skills">Compétences techniques et logiciels maîtrisés</label>
              <textarea id="skills" data-placeholder-fr="Ex. Installation électrique, gestion commerciale, Word, Excel, AutoCAD, permis B..." data-placeholder-en="e.g. Electrical installation, sales management, Word, Excel, AutoCAD, Driver's license..." placeholder="Ex. Installation électrique, gestion commerciale, Word, Excel, AutoCAD, permis B..."></textarea>
            </div>
            <div class="field full">
              <label for="languages" data-i18n="lbl_languages">Langues parlées, qualités et certifications</label>
              <textarea id="languages" data-placeholder-fr="Ex. Français (courant), Anglais (intermédiaire), rigueur, esprit d'équipe..." data-placeholder-en="e.g. French (fluent), English (intermediate), leadership, teamwork..." placeholder="Ex. Français (courant), Anglais (intermédiaire), rigueur, esprit d'équipe..."
