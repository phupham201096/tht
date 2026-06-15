<!DOCTYPE html>
<html lang="vi">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Catalog Tuấn Huyền 2025–2026</title>
<style>

/* ═══════════════════════════════════════════════════════════
   PRINT SETUP
═══════════════════════════════════════════════════════════ */
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@300;400;500;600;700;800;900&display=swap');

@page {
  size: A4;
  margin: 0;
}

* { margin: 0; padding: 0; box-sizing: border-box; }

body {
  font-family: 'Inter', 'Segoe UI', Arial, sans-serif;
  -webkit-print-color-adjust: exact;
  print-color-adjust: exact;
  background: #e5e5e5;
}

/* ═══════════════════════════════════════════════════════════
   DESIGN TOKENS
═══════════════════════════════════════════════════════════ */
:root {
  /* Brand Greens – 30% of space */
  --forest:  #1B5E20;
  --pine:    #2E7D32;
  --fern:    #388E3C;
  --leaf:    #43A047;
  --sage:    #66BB6A;
  --mint:    #A5D6A7;
  --mist:    #E8F5E9;
  --dew:     #F1F8F1;

  /* Whites – 60% of space */
  --white:   #FFFFFF;
  --snow:    #FAFAFA;
  --pearl:   #F5F7F5;

  /* Gold accent – 10% of space */
  --gold:    #F9A825;
  --amber:   #FFB300;
  --cream:   #FFF8E1;

  /* Text */
  --ink:     #111827;
  --charcoal:#374151;
  --slate:   #6B7280;
  --silver:  #9CA3AF;
  --cloud:   #E5E7EB;
}

/* ═══════════════════════════════════════════════════════════
   PAGE SHELL
═══════════════════════════════════════════════════════════ */
.page {
  width: 210mm;
  min-height: 297mm;
  position: relative;
  overflow: hidden;
  background: var(--white);
  page-break-after: always;
  display: flex;
  flex-direction: column;
}
.page:last-child { page-break-after: avoid; }

/* Screen preview spacing */
@media screen {
  body { padding: 20px; }
  .page {
    margin: 0 auto 30px;
    box-shadow: 0 8px 40px rgba(0,0,0,0.18);
    border-radius: 2px;
  }
}

/* ═══════════════════════════════════════════════════════════
   ██████████████████████████████████████████████████████████
   PAGE 1 – COVER
   ██████████████████████████████████████████████████████████
═══════════════════════════════════════════════════════════ */
.cover {
  min-height: 297mm;
  display: grid;
  grid-template-rows: 1fr auto;
  background: var(--white);
}

/* ── Hero: full-bleed green left + white right ── */
.cover-hero {
  display: grid;
  grid-template-columns: 48% 52%;
  min-height: 240mm;
}

/* LEFT PANEL – deep green */
.cover-left {
  background: var(--forest);
  padding: 10mm 9mm 8mm;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  position: relative;
  overflow: hidden;
}

/* Decorative circles */
.cover-left::before {
  content: '';
  position: absolute;
  width: 80mm; height: 80mm;
  border-radius: 50%;
  border: 1px solid rgba(255,255,255,0.06);
  top: -20mm; right: -20mm;
}
.cover-left::after {
  content: '';
  position: absolute;
  width: 50mm; height: 50mm;
  border-radius: 50%;
  border: 1px solid rgba(255,255,255,0.04);
  bottom: 10mm; left: -10mm;
}

.cover-logo-row {
  display: flex;
  align-items: center;
  gap: 3mm;
  position: relative;
  z-index: 1;
}
.cover-logo-box {
  width: 11mm; height: 11mm;
  border: 1.5px solid var(--gold);
  display: flex; align-items: center; justify-content: center;
  font-size: 7pt; font-weight: 800;
  color: var(--gold);
  letter-spacing: 0.5px;
  flex-shrink: 0;
}
.cover-logo-name {
  font-size: 7.5pt; font-weight: 700;
  color: rgba(255,255,255,0.9);
  line-height: 1.3;
}
.cover-logo-name small {
  display: block;
  font-size: 5.5pt; font-weight: 400;
  color: var(--mint);
  margin-top: 0.5mm;
  letter-spacing: 0.3px;
}

.cover-main { position: relative; z-index: 1; }

.cover-eyebrow {
  font-size: 6pt;
  font-weight: 600;
  color: var(--mint);
  letter-spacing: 2.5px;
  text-transform: uppercase;
  margin-bottom: 5mm;
}

.cover-h1 {
  font-size: 40pt;
  font-weight: 900;
  line-height: 0.92;
  color: var(--white);
  letter-spacing: -1.5px;
  margin-bottom: 4mm;
}
.cover-h1 .accent {
  color: rgba(255,255,255,0.55);
  display: block;
  font-weight: 300;
  font-size: 28pt;
  letter-spacing: -0.5px;
  margin-top: 1mm;
}

.cover-brand-pill {
  display: inline-flex;
  align-items: center;
  gap: 2mm;
  background: rgba(255,255,255,0.1);
  border: 1px solid rgba(255,255,255,0.2);
  border-radius: 20px;
  padding: 2mm 4mm;
  margin-bottom: 5mm;
}
.cover-brand-pill span {
  font-size: 9pt;
  font-weight: 700;
  color: var(--white);
  letter-spacing: 1px;
}
.cover-brand-pill .dot {
  width: 2mm; height: 2mm;
  border-radius: 50%;
  background: var(--gold);
}

.cover-gold-bar {
  width: 14mm; height: 2.5px;
  background: var(--gold);
  margin-bottom: 4mm;
}

.cover-tagline {
  font-size: 9pt;
  color: var(--mint);
  line-height: 1.6;
  font-style: italic;
}

/* Variants */
.cover-variants { position: relative; z-index: 1; }
.cover-variants-title {
  font-size: 5.5pt;
  font-weight: 600;
  color: rgba(255,255,255,0.4);
  letter-spacing: 2px;
  text-transform: uppercase;
  margin-bottom: 2.5mm;
}
.cover-variant-list {
  display: flex;
  flex-direction: column;
  gap: 0;
}
.cover-variant {
  display: flex;
  align-items: center;
  padding: 2mm 0;
  border-bottom: 1px solid rgba(255,255,255,0.07);
  gap: 2.5mm;
}
.cover-variant:last-child { border-bottom: none; }
.cv-dot {
  width: 1.5mm; height: 1.5mm;
  border-radius: 50%;
  background: var(--gold);
  flex-shrink: 0;
}
.cv-name {
  font-size: 8pt;
  font-weight: 700;
  color: var(--white);
  flex: 1;
}
.cv-spec {
  font-size: 7pt;
  color: var(--mint);
  font-weight: 400;
}

/* RIGHT PANEL – white */
.cover-right {
  background: var(--white);
  display: flex;
  flex-direction: column;
  padding: 8mm 8mm 6mm;
  gap: 5mm;
}

.cover-img-wrap {
  flex: 1;
  position: relative;
  overflow: hidden;
  background: var(--mist);
  min-height: 90mm;
}
.cover-img-wrap img {
  width: 100%; height: 100%;
  object-fit: cover;
  display: block;
}
.cover-img-wrap .img-fallback {
  width: 100%; height: 100%;
  display: flex; align-items: center; justify-content: center;
  background: linear-gradient(135deg, var(--mist) 0%, var(--dew) 100%);
  font-size: 8pt; color: var(--sage);
  text-align: center; padding: 5mm;
}

/* Corner marks */
.corner-mark {
  position: absolute;
  width: 6mm; height: 6mm;
  border-color: var(--pine);
  border-style: solid;
}
.cm-tl { top: 3mm; left: 3mm; border-width: 1.5px 0 0 1.5px; }
.cm-tr { top: 3mm; right: 3mm; border-width: 1.5px 1.5px 0 0; }
.cm-bl { bottom: 3mm; left: 3mm; border-width: 0 0 1.5px 1.5px; }
.cm-br { bottom: 3mm; right: 3mm; border-width: 0 1.5px 1.5px 0; }

/* Gold CTA */
.cover-cta {
  background: var(--gold);
  padding: 4mm 5mm;
}
.cover-cta-vi {
  font-size: 9pt;
  font-weight: 800;
  color: var(--forest);
  line-height: 1.3;
}
.cover-cta-en {
  font-size: 6.5pt;
  color: var(--pine);
  margin-top: 1mm;
  font-style: italic;
}

/* Cert badges */
.cover-certs {
  display: flex;
  gap: 2mm;
  flex-wrap: wrap;
}
.cover-cert-badge {
  padding: 1.5mm 3mm;
  background: var(--mist);
  border: 1px solid var(--sage);
  font-size: 6pt;
  font-weight: 700;
  color: var(--pine);
  letter-spacing: 0.3px;
}

/* ── Stats bar ── */
.cover-stats {
  background: var(--forest);
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  border-top: 3px solid var(--gold);
}
.cover-stat {
  padding: 5mm 6mm;
  text-align: center;
  border-right: 1px solid rgba(255,255,255,0.08);
}
.cover-stat:last-child { border-right: none; }
.cs-num {
  font-size: 22pt;
  font-weight: 900;
  color: var(--white);
  line-height: 1;
  letter-spacing: -0.5px;
}
.cs-lbl {
  font-size: 6pt;
  color: var(--mint);
  margin-top: 1.5mm;
  letter-spacing: 0.3px;
}

/* ── Bottom bar ── */
.cover-bottom {
  background: var(--pearl);
  border-top: 1px solid var(--cloud);
  padding: 3mm 8mm;
  display: flex;
  align-items: center;
  justify-content: space-between;
}
.cover-bottom-contact {
  font-size: 6.5pt;
  color: var(--slate);
}
.cover-bottom-contact strong { color: var(--ink); }
.cover-bottom-year {
  font-size: 7pt;
  font-weight: 700;
  color: var(--pine);
  background: var(--mist);
  border: 1px solid var(--sage);
  padding: 1mm 3mm;
}

/* ═══════════════════════════════════════════════════════════
   SHARED: Page header & footer
═══════════════════════════════════════════════════════════ */
.ph {
  background: var(--forest);
  padding: 4.5mm 8mm;
  display: flex;
  align-items: center;
  border-bottom: 2.5px solid var(--gold);
  flex-shrink: 0;
}
.ph-num {
  font-size: 6pt;
  font-weight: 700;
  color: var(--gold);
  letter-spacing: 1.5px;
  text-transform: uppercase;
  padding-right: 4mm;
  margin-right: 4mm;
  border-right: 1px solid rgba(255,255,255,0.15);
}
.ph-vi {
  font-size: 11pt;
  font-weight: 700;
  color: var(--white);
  letter-spacing: -0.2px;
}
.ph-en {
  font-size: 6.5pt;
  color: var(--mint);
  margin-top: 0.5mm;
  letter-spacing: 0.2px;
}
.ph-brand {
  margin-left: auto;
  font-size: 6.5pt;
  color: var(--mint);
  letter-spacing: 1px;
  font-weight: 500;
}

.pf {
  background: var(--forest);
  padding: 3mm 8mm;
  display: flex;
  align-items: center;
  border-top: 1px solid rgba(255,255,255,0.08);
  flex-shrink: 0;
  margin-top: auto;
}
.pf-l { font-size: 6.5pt; color: var(--mint); }
.pf-l strong { color: var(--gold); }
.pf-c { flex: 1; text-align: center; font-size: 5.5pt; color: rgba(255,255,255,0.3); letter-spacing: 0.3px; }
.pf-r { font-size: 6.5pt; color: rgba(255,255,255,0.4); }

/* ═══════════════════════════════════════════════════════════
   SHARED: Section label
═══════════════════════════════════════════════════════════ */
.slbl {
  display: flex;
  align-items: center;
  gap: 2.5mm;
  font-size: 6.5pt;
  font-weight: 700;
  color: var(--pine);
  letter-spacing: 1.5px;
  text-transform: uppercase;
  margin-bottom: 3.5mm;
  padding-bottom: 2.5mm;
  border-bottom: 1px solid var(--mist);
}
.slbl::before {
  content: '';
  width: 4mm; height: 2px;
  background: var(--pine);
  flex-shrink: 0;
}

/* ═══════════════════════════════════════════════════════════
   ██████████████████████████████████████████████████████████
   PAGE 2 – ECONWRAP PRODUCTS
   ██████████████████████████████████████████████████████████
═══════════════════════════════════════════════════════════ */
.p2-body {
  padding: 5mm 8mm;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4.5mm;
}

/* Product cards */
.prod-cards {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 3mm;
}
.prod-card {
  background: var(--white);
  border: 1px solid var(--cloud);
  border-top: 3px solid var(--pine);
  overflow: hidden;
  display: flex;
  flex-direction: column;
}
.prod-card-code {
  background: var(--forest);
  padding: 2.5mm 3mm;
  font-size: 8pt;
  font-weight: 800;
  color: var(--white);
  letter-spacing: 0.5px;
}
.prod-card-img {
  height: 22mm;
  background: var(--mist);
  overflow: hidden;
  display: flex; align-items: center; justify-content: center;
}
.prod-card-img img {
  width: 100%; height: 100%;
  object-fit: cover;
}
.prod-card-body {
  padding: 3mm;
  flex: 1;
  background: var(--white);
}
.prod-card-size {
  font-size: 8pt;
  font-weight: 700;
  color: var(--ink);
  margin-bottom: 1mm;
}
.prod-card-pack {
  font-size: 6pt;
  color: var(--slate);
  line-height: 1.5;
}

/* Two-col layout */
.two-col {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4mm;
}

/* Benefits card */
.ben-card {
  background: var(--white);
  border: 1px solid var(--cloud);
  border-left: 3px solid var(--pine);
  padding: 4mm;
}
.ben-item {
  display: flex;
  gap: 3mm;
  margin-bottom: 3mm;
}
.ben-item:last-child { margin-bottom: 0; }
.ben-num {
  width: 6mm; height: 6mm;
  background: var(--forest);
  color: var(--white);
  font-size: 7pt; font-weight: 800;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.ben-title {
  font-size: 7.5pt;
  font-weight: 700;
  color: var(--ink);
  margin-bottom: 0.5mm;
}
.ben-desc {
  font-size: 6.5pt;
  color: var(--slate);
  line-height: 1.4;
}

/* Cert card */
.cert-card {
  background: var(--dew);
  border: 1px solid var(--sage);
  padding: 4mm;
}
.cert-item {
  display: flex;
  align-items: flex-start;
  gap: 3mm;
  margin-bottom: 3mm;
}
.cert-item:last-child { margin-bottom: 0; }
.cert-badge {
  background: var(--pine);
  color: var(--white);
  font-size: 6.5pt;
  font-weight: 700;
  padding: 1.5mm 3mm;
  white-space: nowrap;
  flex-shrink: 0;
}
.cert-desc {
  font-size: 6.5pt;
  color: var(--charcoal);
  line-height: 1.4;
}
.cert-desc em { color: var(--slate); font-style: italic; }

/* Origin */
.origin-card {
  background: var(--white);
  border: 1px solid var(--cloud);
  padding: 4mm;
}
.origin-card p {
  font-size: 7pt;
  color: var(--slate);
  line-height: 1.7;
}
.origin-card strong { color: var(--pine); }

/* Gold highlight */
.gold-highlight {
  background: var(--gold);
  padding: 3.5mm 5mm;
  display: flex;
  align-items: center;
  gap: 3mm;
}
.gh-icon { font-size: 14pt; }
.gh-text { font-size: 8pt; font-weight: 700; color: var(--forest); }
.gh-sub { font-size: 6.5pt; color: var(--pine); margin-top: 0.5mm; }

/* ═══════════════════════════════════════════════════════════
   ██████████████████████████████████████████████████████████
   PAGE 3 – INFOGRAPHIC
   ██████████████████████████████████████████████████████████
═══════════════════════════════════════════════════════════ */
.p3 { background: var(--forest); }
.p3 .ph { background: rgba(0,0,0,0.25); border-bottom-color: var(--gold); }
.p3 .pf { background: rgba(0,0,0,0.25); }

.p3-body {
  padding: 5mm 8mm;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4mm;
}

/* KPI row */
.kpi-row {
  display: grid;
  grid-template-columns: repeat(5, 1fr);
  gap: 3mm;
}
.kpi-card {
  background: rgba(255,255,255,0.07);
  border: 1px solid rgba(255,255,255,0.1);
  padding: 4mm 3mm;
  text-align: center;
  position: relative;
}
.kpi-card::after {
  content: '';
  position: absolute;
  bottom: 0; left: 0; right: 0;
  height: 2px;
}
.kpi-card:nth-child(1)::after { background: var(--gold); }
.kpi-card:nth-child(2)::after { background: var(--sage); }
.kpi-card:nth-child(3)::after { background: var(--leaf); }
.kpi-card:nth-child(4)::after { background: var(--fern); }
.kpi-card:nth-child(5)::after { background: var(--mint); }
.kpi-num {
  font-size: 24pt;
  font-weight: 900;
  color: var(--white);
  line-height: 1;
  letter-spacing: -0.5px;
}
.kpi-vi { font-size: 7pt; font-weight: 600; color: var(--mint); margin-top: 1.5mm; }
.kpi-en { font-size: 5.5pt; color: rgba(255,255,255,0.3); margin-top: 0.5mm; }

/* Chart cards */
.chart-row {
  display: grid;
  grid-template-columns: 3fr 2fr;
  gap: 4mm;
}
.chart-card {
  background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.08);
  padding: 4mm;
}
.chart-title {
  font-size: 7pt;
  font-weight: 700;
  color: var(--mint);
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-bottom: 3mm;
  padding-bottom: 2mm;
  border-bottom: 1px solid rgba(255,255,255,0.08);
  display: flex; align-items: center; gap: 2mm;
}
.chart-title::before {
  content: '';
  width: 3mm; height: 2px;
  background: var(--gold);
  flex-shrink: 0;
}
.chart-sub { font-size: 5.5pt; color: rgba(255,255,255,0.3); font-weight: 400; margin-left: 1mm; }

/* Bar chart */
.bar-chart {
  display: flex;
  align-items: flex-end;
  gap: 2.5mm;
  height: 32mm;
  padding-top: 7mm;
}
.bar-col {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.bar-fill {
  width: 100%;
  border-radius: 2px 2px 0 0;
  position: relative;
  min-height: 2mm;
  transition: height 0.3s;
}
.bar-val {
  position: absolute;
  top: -5.5mm;
  left: 50%;
  transform: translateX(-50%);
  font-size: 5.5pt;
  font-weight: 700;
  white-space: nowrap;
}
.bar-lbl {
  font-size: 5pt;
  color: rgba(255,255,255,0.35);
  margin-top: 1.5mm;
  text-align: center;
}

/* Donut */
.donut-list {
  display: flex;
  flex-direction: column;
  gap: 3.5mm;
  justify-content: center;
  height: 100%;
}
.donut-item {
  display: flex;
  align-items: center;
  gap: 3mm;
}
.donut-ring {
  width: 15mm; height: 15mm;
  border-radius: 50%;
  display: flex; align-items: center; justify-content: center;
  flex-shrink: 0;
}
.donut-inner {
  width: 9mm; height: 9mm;
  border-radius: 50%;
  background: rgba(27,94,32,0.9);
  display: flex; align-items: center; justify-content: center;
  font-size: 6pt; font-weight: 800; color: var(--white);
}
.donut-lbl { font-size: 7.5pt; font-weight: 700; color: var(--mint); }
.donut-sub { font-size: 6pt; color: rgba(255,255,255,0.35); margin-top: 0.5mm; }

/* Hbar */
.hbar-list { display: flex; flex-direction: column; gap: 3.5mm; }
.hbar-row {}
.hbar-meta {
  display: flex;
  justify-content: space-between;
  font-size: 7pt;
  color: var(--mint);
  margin-bottom: 1.5mm;
}
.hbar-meta .val { color: var(--gold); font-weight: 700; }
.hbar-track {
  height: 4.5mm;
  background: rgba(255,255,255,0.08);
  border-radius: 2px;
  overflow: hidden;
}
.hbar-fill {
  height: 100%;
  border-radius: 2px;
}

/* Market grid */
.market-grid {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  gap: 2mm;
}
.mkt-item {
  background: rgba(255,255,255,0.06);
  border: 1px solid rgba(255,255,255,0.08);
  border-top: 2px solid var(--sage);
  padding: 3mm 2mm;
  text-align: center;
}
.mkt-flag { font-size: 12pt; display: block; margin-bottom: 1.5mm; }
.mkt-name { font-size: 6.5pt; font-weight: 700; color: var(--mint); }
.mkt-prod { font-size: 5.5pt; color: rgba(255,255,255,0.3); margin-top: 0.5mm; }

/* Bottom row */
.bottom-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4mm;
}

/* ═══════════════════════════════════════════════════════════
   ██████████████████████████████████████████████████████████
   PAGE 4 – BRAND STORY
   ██████████████████████████████████████████████████████████
═══════════════════════════════════════════════════════════ */
.p4-body {
  padding: 5mm 8mm;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4mm;
}

/* Timeline */
.timeline {
  position: relative;
  display: flex;
  padding: 0 3mm;
}
.timeline::before {
  content: '';
  position: absolute;
  top: 7mm; left: 3mm; right: 3mm;
  height: 1px;
  background: linear-gradient(90deg,
    var(--forest) 0%,
    var(--fern) 40%,
    var(--gold) 60%,
    var(--fern) 80%,
    var(--forest) 100%
  );
}
.tl-item {
  flex: 1;
  display: flex;
  flex-direction: column;
  align-items: center;
}
.tl-dot {
  width: 14mm; height: 14mm;
  background: var(--forest);
  border: 2px solid var(--sage);
  display: flex; align-items: center; justify-content: center;
  font-size: 7pt; font-weight: 800;
  color: var(--white);
  position: relative; z-index: 1;
  margin-bottom: 2.5mm;
}
.tl-item:last-child .tl-dot {
  border-color: var(--gold);
  color: var(--gold);
}
.tl-year {
  font-size: 8pt;
  font-weight: 700;
  color: var(--pine);
  margin-bottom: 1mm;
}
.tl-item:last-child .tl-year { color: var(--gold); }
.tl-text {
  font-size: 6pt;
  color: var(--slate);
  text-align: center;
  line-height: 1.4;
}

/* 3-col */
.three-col {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 4mm;
  flex: 1;
}
.col-card {
  background: var(--white);
  border: 1px solid var(--cloud);
  display: flex;
  flex-direction: column;
  overflow: hidden;
}
.col-hdr {
  background: var(--forest);
  padding: 3.5mm 4mm;
  display: flex;
  align-items: center;
  gap: 2.5mm;
}
.col-hdr-bar {
  width: 3mm; height: 3mm;
  background: var(--gold);
  flex-shrink: 0;
}
.col-hdr-vi { font-size: 8.5pt; font-weight: 700; color: var(--white); }
.col-hdr-en { font-size: 6pt; color: var(--mint); margin-top: 0.5mm; }
.col-body { padding: 4mm; flex: 1; }

/* Info list */
.info-list { list-style: none; }
.info-item {
  display: flex;
  gap: 2mm;
  padding: 2mm 0;
  border-bottom: 1px solid var(--dew);
  font-size: 7pt;
}
.info-item:last-child { border-bottom: none; }
.info-lbl { font-weight: 700; color: var(--pine); min-width: 18mm; }
.info-val { color: var(--charcoal); }

/* Cap bars */
.cap-item { margin-bottom: 3.5mm; }
.cap-meta {
  display: flex;
  justify-content: space-between;
  font-size: 7pt;
  color: var(--charcoal);
  margin-bottom: 1.5mm;
}
.cap-meta .pct { color: var(--pine); font-weight: 700; }
.cap-track {
  height: 3.5mm;
  background: var(--mist);
  border-radius: 2px;
  overflow: hidden;
}
.cap-fill {
  height: 100%;
  background: linear-gradient(90deg, var(--forest), var(--leaf));
  border-radius: 2px;
}

/* Contact items */
.ct-item {
  display: flex;
  gap: 3mm;
  margin-bottom: 3mm;
}
.ct-icon {
  width: 7mm; height: 7mm;
  background: var(--forest);
  display: flex; align-items: center; justify-content: center;
  font-size: 9pt;
  flex-shrink: 0;
}
.ct-lbl {
  font-size: 6pt;
  font-weight: 700;
  color: var(--pine);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 0.5mm;
}
.ct-val {
  font-size: 7.5pt;
  color: var(--charcoal);
  line-height: 1.5;
}

/* ═══════════════════════════════════════════════════════════
   ██████████████████████████████████████████████████████████
   PAGE 5 – INDUSTRIAL PRODUCTS
   ██████████████████████████████████████████████████████████
═══════════════════════════════════════════════════════════ */
.p5-body {
  padding: 5mm 8mm;
  flex: 1;
  display: flex;
  flex-direction: column;
  gap: 4mm;
}

.ind-cards {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  gap: 4mm;
}
.ind-card {
  background: var(--white);
  border: 1px solid var(--cloud);
  border-top: 2.5px solid var(--pine);
  overflow: hidden;
}
.ind-card-hdr {
  padding: 3mm 4mm;
  border-bottom: 1px solid var(--cloud);
  background: var(--pearl);
}
.ind-card-hdr .vi {
  font-size: 8pt;
  font-weight: 700;
  color: var(--forest);
}
.ind-card-hdr .en {
  font-size: 6pt;
  color: var(--slate);
  margin-top: 0.5mm;
}
.ind-card-img {
  height: 22mm;
  overflow: hidden;
  background: var(--mist);
}
.ind-card-img img {
  width: 100%; height: 100%;
  object-fit: cover;
}
.ind-card-body { padding: 3.5mm 4mm; }
.spec-row {
  display: flex;
  gap: 2mm;
  padding: 1.5mm 0;
  border-bottom: 1px solid var(--dew);
  font-size: 6.5pt;
}
.spec-row:last-child { border-bottom: none; }
.spec-lbl { color: var(--pine); font-weight: 700; min-width: 16mm; }
.spec-val { color: var(--charcoal); }

/* Tape section */
.tape-section {
  background: var(--white);
  border: 1px solid var(--cloud);
  border-left: 3px solid var(--pine);
  padding: 4mm;
}
.tape-grid {
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  gap: 2mm;
  margin-top: 3mm;
}
.tape-item {
  background: var(--dew);
  border: 1px solid var(--sage);
  border-top: 2px solid var(--fern);
  padding: 2.5mm 2mm;
  text-align: center;
}
.tape-name { font-size: 6.5pt; font-weight: 700; color: var(--forest); }
.tape-desc { font-size: 5pt; color: var(--slate); margin-top: 0.5mm; }

/* Order + cert */
.order-cert {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 4mm;
}
.order-card {
  background: var(--forest);
  border-top: 3px solid var(--gold);
  padding: 4mm;
}
.order-title {
  font-size: 7pt;
  font-weight: 700;
  color: var(--gold);
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-bottom: 3mm;
}
.order-item {
  display: flex;
  gap: 2mm;
  padding: 1.5mm 0;
  border-bottom: 1px solid rgba(255,255,255,0.06);
  font-size: 6.5pt;
}
.order-item:last-child { border-bottom: none; }
.order-lbl { color: var(--mint); font-weight: 700; min-width: 20mm; }
.order-val { color: rgba(255,255,255,0.7); }

.cert-grid-card {
  background: var(--white);
  border: 1px solid var(--cloud);
  border-top: 2.5px solid var(--pine);
  padding: 4mm;
}
.cert-grid-title {
  font-size: 7pt;
  font-weight: 700;
  color: var(--pine);
  letter-spacing: 1px;
  text-transform: uppercase;
  margin-bottom: 3mm;
}
.cert-mini-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 2mm;
  margin-bottom: 3mm;
}
.cert-mini {
  background: var(--dew);
  border: 1px solid var(--sage);
  border-top: 2px solid var(--fern);
  padding: 3mm;
  text-align: center;
}
.cert-mini-name { font-size: 7.5pt; font-weight: 800; color: var(--forest); }
.cert-mini-desc { font-size: 6pt; color: var(--slate); margin-top: 1mm; line-height: 1.4; }

.prod-list-mini {
  background: var(--pearl);
  border: 1px solid var(--cloud);
  padding: 3mm;
}
.prod-list-mini-title {
  font-size: 6pt;
  font-weight: 700;
  color: var(--pine);
  letter-spacing: 0.5px;
  margin-bottom: 2mm;
}
.prod-list-mini-grid {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 0.5mm;
  font-size: 5.5pt;
  color: var(--slate);
}

/* ═══════════════════════════════════════════════════════════
   ██████████████████████████████████████████████████████████
   PAGE 6 – CONTACT
   ██████████████████████████████████████████████████████████
═══════════════════════════════════════════════════════════ */
.p6 {
  background: var(--white);
  min-height: 297mm;
}

.p6-nav {
  background: var(--forest);
  padding: 5mm 8mm;
  display: flex;
  align-items: center;
  gap: 4mm;
  border-bottom: 3px solid var(--gold);
}
.p6-logo-sq {
  width: 12mm; height: 12mm;
  border: 2px solid var(--gold);
  display: flex; align-items: center; justify-content: center;
  font-size: 7.5pt; font-weight: 900;
  color: var(--gold);
  flex-shrink: 0;
}
.p6-co-vi { font-size: 10pt; font-weight: 700; color: var(--white); }
.p6-co-en { font-size: 6.5pt; color: var(--mint); margin-top: 1mm; }
.p6-nav-web { margin-left: auto; font-size: 7pt; color: var(--mint); letter-spacing: 0.5px; }

.p6-hero {
  display: grid;
  grid-template-columns: 1fr 1fr;
  flex: 1;
  min-height: 200mm;
}

/* Left – white */
.p6-left {
  background: var(--white);
  padding: 9mm 8mm;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  border-right: 1px solid var(--cloud);
}

.p6-h2 {
  font-size: 30pt;
  font-weight: 900;
  line-height: 0.95;
  color: var(--ink);
  letter-spacing: -1px;
  margin-bottom: 4mm;
}
.p6-h2 em {
  font-style: normal;
  color: var(--pine);
  display: block;
}

.p6-gold-div {
  width: 14mm; height: 3px;
  background: var(--gold);
  margin-bottom: 4mm;
}

.p6-tagline {
  font-size: 10.5pt;
  font-weight: 700;
  color: var(--pine);
  line-height: 1.4;
  margin-bottom: 1mm;
}
.p6-tagline-en {
  font-size: 8pt;
  color: var(--slate);
  font-style: italic;
  margin-bottom: 6mm;
}

.p6-cards {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 3mm;
  margin-bottom: 4mm;
}
.p6-card {
  background: var(--dew);
  border: 1px solid var(--sage);
  border-top: 2.5px solid var(--pine);
  padding: 3mm;
}
.p6-card-lbl {
  font-size: 6pt;
  font-weight: 700;
  color: var(--pine);
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 1.5mm;
}
.p6-card-val {
  font-size: 7.5pt;
  color: var(--ink);
  line-height: 1.5;
}

/* Gold CTA */
.p6-cta {
  background: var(--gold);
  padding: 4.5mm 5mm;
  margin-bottom: 3mm;
}
.p6-cta-vi { font-size: 10pt; font-weight: 900; color: var(--forest); }
.p6-cta-en { font-size: 7pt; color: var(--pine); margin-top: 0.5mm; }

.p6-person {
  display: flex;
  align-items: center;
  gap: 3mm;
  padding: 3mm;
  background: var(--mist);
  border: 1px solid var(--sage);
}
.p6-avatar {
  width: 11mm; height: 11mm;
  border-radius: 50%;
  background: var(--forest);
  display: flex; align-items: center; justify-content: center;
  font-size: 7pt; color: var(--white); font-weight: 700;
  flex-shrink: 0;
}
.p6-person-name { font-size: 8.5pt; font-weight: 700; color: var(--ink); }
.p6-person-title { font-size: 6.5pt; color: var(--slate); margin-top: 0.5mm; }

/* Right – green */
.p6-right {
  background: var(--forest);
  position: relative;
  overflow: hidden;
}
.p6-right img {
  width: 100%; height: 100%;
  object-fit: cover;
  opacity: 0.2;
  display: block;
}
.p6-right-overlay {
  position: absolute; inset: 0;
  background: linear-gradient(to bottom, transparent 30%, var(--forest) 100%);
}
.p6-right .corner-mark { border-color: var(--sage); }
.p6-right-content {
  position: absolute;
  bottom: 8mm; left: 6mm; right: 6mm;
  z-index: 2;
}
.p6-right-title {
  font-size: 10pt;
  font-weight: 700;
  color: var(--white);
  margin-bottom: 4mm;
}
.p6-right-items { display: flex; flex-direction: column; gap: 2.5mm; }
.p6-right-item {
  display: flex;
  align-items: flex-start;
  gap: 2.5mm;
  font-size: 7.5pt;
  color: var(--mint);
  line-height: 1.4;
}
.p6-right-dot {
  width: 2mm; height: 2mm;
  border-radius: 50%;
  background: var(--gold);
  flex-shrink: 0;
  margin-top: 1.5mm;
}

/* Product strip */
.p6-strip {
  background: var(--pine);
  display: grid;
  grid-template-columns: repeat(8, 1fr);
  border-top: 1px solid rgba(255,255,255,0.1);
}
.p6-strip-item {
  padding: 3mm 2mm;
  text-align: center;
  border-right: 1px solid rgba(255,255,255,0.08);
  font-size: 5.5pt;
  font-weight: 600;
  color: var(--mint);
}
.p6-strip-item:last-child { border-right: none; }

/* Bottom gold */
.p6-bottom {
  background: var(--gold);
  padding: 3mm 8mm;
  text-align: center;
  font-size: 7pt;
  font-weight: 700;
  color: var(--forest);
  letter-spacing: 0.3px;
}

</style>
</head>
<body>

<!-- ═══════════════════════════════════════════════════════════
     PAGE 1 – COVER
═══════════════════════════════════════════════════════════ -->
<div class="page">
  <div class="cover">
    <div class="cover-hero">

      <!-- LEFT: 30% green -->
      <div class="cover-left">
        <div class="cover-logo-row">
          <div class="cover-logo-box">THT</div>
          <div class="cover-logo-name">
            TUẤN HUYỀN
            <small>Công ty TNHH TM &amp; DV Công Nghiệp · Est. 2012</small>
          </div>
        </div>

        <div class="cover-main">
          <div class="cover-eyebrow">Hồ sơ năng lực &amp; Catalog · 2025–2026</div>
          <div class="cover-h1">
            MÀNG BỌC
            <span class="accent">THỰC PHẨM</span>
          </div>
          <div class="cover-brand-pill">
            <div class="dot"></div>
            <span>ECONWRAP™</span>
            <div class="dot"></div>
            <span>ECOFILM™</span>
          </div>
          <div class="cover-gold-bar"></div>
          <div class="cover-tagline">
            "Thực phẩm tươi lâu – Thêm giàu hạnh phúc"<br>
            Fresh Food Lasts Longer, Getting More Happiness
          </div>
        </div>

        <div class="cover-variants">
          <div class="cover-variants-title">Dòng sản phẩm ECONWRAP</div>
          <div class="cover-variant-list">
            <div class="cover-variant"><div class="cv-dot"></div><div class="cv-name">ECON 130</div><div class="cv-spec">30cm × 100m</div></div>
            <div class="cover-variant"><div class="cv-dot"></div><div class="cv-name">ECON 230</div><div class="cv-spec">30cm × 200m</div></div>
            <div class="cover-variant"><div class="cv-dot"></div><div class="cv-name">ECON 330</div><div class="cv-spec">30cm × 300m</div></div>
            <div class="cover-variant"><div class="cv-dot"></div><div class="cv-name">ECON 345</div><div class="cv-spec">45cm × 300m</div></div>
            <div class="cover-variant"><div class="cv-dot"></div><div class="cv-name">ECON 530</div><div class="cv-spec">30cm × 150m</div></div>
          </div>
        </div>
      </div>

      <!-- RIGHT: 60% white -->
      <div class="cover-right">
        <div class="cover-img-wrap">
          <img src="https://images.slurrp.com/prodarticles/k7obxbyg7ac.webp?impolicy=slurrp-20210601&width=1200&height=900&q=75"
               alt="Food wrap in use"
               onerror="this.style.display='none';this.nextElementSibling.style.display='flex'">
          <div class="img-fallback" style="display:none;">
            Ảnh sản phẩm ECONWRAP<br>
            <small style="margin-top:2mm;color:#81C784;">Thay bằng ảnh thực tế của công ty</small>
          </div>
          <div class="corner-mark cm-tl"></div>
          <div class="corner-mark cm-tr"></div>
          <div class="corner-mark cm-bl"></div>
          <div class="corner-mark cm-br"></div>
        </div>

        <div class="cover-cta">
          <div class="cover-cta-vi">THỰC PHẨM TƯƠI LÂU – THÊM GIÀU HẠNH PHÚC</div>
          <div class="cover-cta-en">Fresh Food Lasts Longer, Getting More Happiness!</div>
        </div>

        <div class="cover-certs">
          <div class="cover-cert-badge">TUV Rheinland EU</div>
          <div class="cover-cert-badge">QCVN 12-1:2011</div>
          <div class="cover-cert-badge">ISO 9001</div>
          <div class="cover-cert-badge">Made in Vietnam</div>
        </div>
      </div>
    </div>

    <!-- STATS: 30% dark green -->
    <div class="cover-stats">
      <div class="cover-stat">
        <div class="cs-num">16+</div>
        <div class="cs-lbl">Năm kinh nghiệm · Years</div>
      </div>
      <div class="cover-stat">
        <div class="cs-num">100+</div>
        <div class="cs-lbl">Khách hàng FDI · Clients</div>
      </div>
      <div class="cover-stat">
        <div class="cs-num">5+</div>
        <div class="cs-lbl">Quốc gia xuất khẩu · Countries</div>
      </div>
      <div class="cover-stat">
        <div class="cs-num">24</div>
        <div class="cs-lbl">Dòng sản phẩm · Products</div>
      </div>
    </div>

    <!-- BOTTOM: 60% off-white -->
    <div class="cover-bottom">
      <div class="cover-bottom-contact">
        <strong>Số 206 Khu II, Quán Toan, Hồng Bàng, Hải Phòng, Việt Nam</strong><br>
        (+84) 225 3534 745 · kinhdoanh@tuanhuyen.vn · www.tuanhuyen.vn
      </div>
      <div class="cover-bottom-year">2025 – 2026</div>
    </div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════
     PAGE 2 – ECONWRAP PRODUCTS
═══════════════════════════════════════════════════════════ -->
<div class="page">
  <div class="ph">
    <div class="ph-num">01 · PRODUCTS</div>
    <div>
      <div class="ph-vi">MÀNG BỌC THỰC PHẨM ECONWRAP – DÒNG SẢN PHẨM</div>
      <div class="ph-en">ECONWRAP Food Wrap – Complete Product Range &amp; Specifications</div>
    </div>
    <div class="ph-brand">TUẤN HUYỀN · THT</div>
  </div>

  <div class="p2-body">
    <!-- Product cards -->
    <div class="prod-cards">
      <div class="prod-card">
        <div class="prod-card-code">ECON 130</div>
        <div class="prod-card-img">
          <img src="https://ae01.alicdn.com/kf/S19cdcdf924cb424cbb783e2298c713c0F.jpg" alt="ECON 130"
               onerror="this.parentElement.style.background='#E8F5E9'">
        </div>
        <div class="prod-card-body">
          <div class="prod-card-size">30cm × 100m</div>
          <div class="prod-card-pack">1 cuộn/hộp · 12 hộp/thùng<br>1 roll/box · 12 boxes/carton</div>
        </div>
      </div>
      <div class="prod-card">
        <div class="prod-card-code">ECON 230</div>
        <div class="prod-card-img">
          <img src="https://ae01.alicdn.com/kf/S19cdcdf924cb424cbb783e2298c713c0F.jpg" alt="ECON 230"
               onerror="this.parentElement.style.background='#E8F5E9'">
        </div>
        <div class="prod-card-body">
          <div class="prod-card-size">30cm × 200m</div>
          <div class="prod-card-pack">1 cuộn/hộp · 12 hộp/thùng<br>1 roll/box · 12 boxes/carton</div>
        </div>
      </div>
      <div class="prod-card">
        <div class="prod-card-code">ECON 330</div>
        <div class="prod-card-img">
          <img src="https://ae01.alicdn.com/kf/S19cdcdf924cb424cbb783e2298c713c0F.jpg" alt="ECON 330"
               onerror="this.parentElement.style.background='#E8F5E9'">
        </div>
        <div class="prod-card-body">
          <div class="prod-card-size">30cm × 300m</div>
          <div class="prod-card-pack">1 cuộn/hộp · 06 hộp/thùng<br>1 roll/box · 06 boxes/carton</div>
        </div>
      </div>
      <div class="prod-card">
        <div class="prod-card-code">ECON 345</div>
        <div class="prod-card-img">
          <img src="https://ae01.alicdn.com/kf/S19cdcdf924cb424cbb783e2298c713c0F.jpg" alt="ECON 345"
               onerror="this.parentElement.style.background='#E8F5E9'">
        </div>
        <div class="prod-card-body">
          <div class="prod-card-size">45cm × 300m</div>
          <div class="prod-card-pack">1 cuộn/hộp · 06 hộp/thùng<br>1 roll/box · 06 boxes/carton</div>
        </div>
      </div>
      <div class="prod-card">
        <div class="prod-card-code">ECON 530</div>
        <div class="prod-card-img">
          <img src="https://ae01.alicdn.com/kf/S19cdcdf924cb424cbb783e2298c713c0F.jpg" alt="ECON 530"
               onerror="this.parentElement.style.background='#E8F5E9'">
        </div>
        <div class="prod-card-body">
          <div class="prod-card-size">30cm × 150m</div>
          <div class="prod-card-pack">1 cuộn/hộp · 12 hộp/thùng<br>1 roll/box · 12 boxes/carton</div>
        </div>
      </div>
    </div>

    <!-- Benefits + Cert -->
    <div class="two-col">
      <div class="ben-card">
        <div class="slbl">Giá trị sản phẩm · Product Value</div>
        <div class="ben-item">
          <div class="ben-num">01</div>
          <div>
            <div class="ben-title">Bảo quản thực phẩm tươi lâu hơn</div>
            <div class="ben-desc">Kéo dài thời gian sử dụng, giữ độ tươi ngon · Extends shelf life significantly</div>
          </div>
        </div>
        <div class="ben-item">
          <div class="ben-num">02</div>
          <div>
            <div class="ben-title">Bữa ăn gia đình lành mạnh hơn</div>
            <div class="ben-desc">Ngăn vi khuẩn xâm nhập, bảo vệ sức khỏe · Prevents bacterial contamination</div>
          </div>
        </div>
        <div class="ben-item">
          <div class="ben-num">03</div>
          <div>
            <div class="ben-title">Giảm lãng phí thực phẩm</div>
            <div class="ben-desc">Tiết kiệm chi phí, bảo vệ môi trường · Reduces waste, saves money</div>
          </div>
        </div>
        <div class="ben-item">
          <div class="ben-num">04</div>
          <div>
            <div class="ben-title">Ngăn mùi trong tủ lạnh</div>
            <div class="ben-desc">Bọc kín hoàn toàn · Completely seals, prevents odor transfer</div>
          </div>
        </div>
        <div class="ben-item">
          <div class="ben-num">05</div>
          <div>
            <div class="ben-title">An toàn tuyệt đối</div>
            <div class="ben-desc">100% PE nguyên sinh, TUV Rheinland EU · 100% virgin PE, EU certified</div>
          </div>
        </div>
      </div>

      <div class="cert-card">
        <div class="slbl">Chứng nhận chất lượng · Certifications</div>
        <div class="cert-item">
          <div class="cert-badge">TUV Rheinland</div>
          <div class="cert-desc">An toàn tiếp xúc thực phẩm theo tiêu chuẩn Châu Âu<br><em>European food contact safety standard</em></div>
        </div>
        <div class="cert-item">
          <div class="cert-badge">QCVN 12-1:2011</div>
          <div class="cert-desc">Quy chuẩn kỹ thuật quốc gia VN về an toàn thực phẩm<br><em>Vietnam national food safety regulation</em></div>
        </div>
        <div class="cert-item">
          <div class="cert-badge">ISO 9001</div>
          <div class="cert-desc">Hệ thống quản lý chất lượng quốc tế<br><em>International quality management system</em></div>
        </div>
        <div class="cert-item">
          <div class="cert-badge">Made in VN</div>
          <div class="cert-desc">Sản xuất tại Việt Nam – Chất lượng xuất khẩu<br><em>Made in Vietnam – Export quality</em></div>
        </div>
      </div>
    </div>

    <!-- Origin -->
    <div class="origin-card">
      <div class="slbl">Nguồn gốc xuất xứ · Origin</div>
      <p>
        <strong>Sản xuất bởi:</strong> Công ty TNHH TM &amp; DV Công Nghiệp Tuấn Huyền ·
        <strong>Địa chỉ:</strong> Số 206 Khu II, Quán Toan, Hồng Bàng, Hải Phòng ·
        <strong>Kinh nghiệm:</strong> Hơn 15 năm sản xuất màng PE ·
        <strong>Nguyên liệu:</strong> LLDPE nguyên sinh nhập khẩu từ Mỹ và Châu Âu ·
        <em>Manufactured by Tuan Huyen Co., Ltd. Over 15 years of PE film production using premium LLDPE virgin plastic imported from USA and Europe.</em>
      </p>
    </div>

    <!-- Gold highlight – 10% accent -->
    <div class="gold-highlight">
      <div class="gh-icon">⭐</div>
      <div>
        <div class="gh-text">ECONWRAP™ – Thương hiệu màng bọc thực phẩm duy nhất tại Hải Phòng đạt chứng nhận TUV Rheinland EU</div>
        <div class="gh-sub">Only brand in Hai Phong with TUV Rheinland EU food contact safety certification</div>
      </div>
    </div>
  </div>

  <div class="pf">
    <div class="pf-l"><strong>TUẤN HUYỀN</strong> · THT</div>
    <div class="pf-c">Hồ sơ năng lực &amp; Catalog sản phẩm 2025–2026 · Company Profile &amp; Product Catalog</div>
    <div class="pf-r">www.tuanhuyen.vn · (+84) 225 3534 745</div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════
     PAGE 3 – INFOGRAPHIC (dark green bg)
═══════════════════════════════════════════════════════════ -->
<div class="page p3">
  <div class="ph">
    <div class="ph-num">02 · DATA</div>
    <div>
      <div class="ph-vi">TỔNG QUAN CÔNG TY &amp; TĂNG TRƯỞNG</div>
      <div class="ph-en">Company Overview &amp; Growth Infographic · Illustrative Data</div>
    </div>
    <div class="ph-brand">TUẤN HUYỀN · THT</div>
  </div>

  <div class="p3-body">
    <!-- KPI -->
    <div class="kpi-row">
      <div class="kpi-card">
        <div class="kpi-num">16+</div>
        <div class="kpi-vi">Năm kinh nghiệm</div>
        <div class="kpi-en">Years of Experience</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-num">100+</div>
        <div class="kpi-vi">Khách hàng FDI</div>
        <div class="kpi-en">FDI Clients Served</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-num">5+</div>
        <div class="kpi-vi">Quốc gia xuất khẩu</div>
        <div class="kpi-en">Export Countries</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-num">24</div>
        <div class="kpi-vi">Dòng sản phẩm</div>
        <div class="kpi-en">Product Lines</div>
      </div>
      <div class="kpi-card">
        <div class="kpi-num">15+</div>
        <div class="kpi-vi">Năm SX màng PE</div>
        <div class="kpi-en">Years PE Mfg</div>
      </div>
    </div>

    <!-- Charts row -->
    <div class="chart-row">
      <!-- Bar chart -->
      <div class="chart-card">
        <div class="chart-title">
          Tăng trưởng khách hàng
          <span class="chart-sub">· Customer Growth 2018–2025</span>
        </div>
        <div class="bar-chart">
          <div class="bar-col">
            <div class="bar-fill" style="height:30%;background:#43A047;">
              <div class="bar-val" style="color:#66BB6A;">20</div>
            </div>
            <div class="bar-lbl">2018</div>
          </div>
          <div class="bar-col">
            <div class="bar-fill" style="height:42%;background:#43A047;">
              <div class="bar-val" style="color:#66BB6A;">32</div>
            </div>
            <div class="bar-lbl">2019</div>
          </div>
          <div class="bar-col">
            <div class="bar-fill" style="height:45%;background:#4CAF50;">
              <div class="bar-val" style="color:#81C784;">45</div>
            </div>
            <div class="bar-lbl">2020</div>
          </div>
          <div class="bar-col">
            <div class="bar-fill" style="height:55%;background:#4CAF50;">
              <div class="bar-val" style="color:#81C784;">55</div>
            </div>
            <div class="bar-lbl">2021</div>
          </div>
          <div class="bar-col">
            <div class="bar-fill" style="height:68%;background:#66BB6A;">
              <div class="bar-val" style="color:#A5D6A7;">68</div>
            </div>
            <div class="bar-lbl">2022</div>
          </div>
          <div class="bar-col">
            <div class="bar-fill" style="height:80%;background:#81C784;">
              <div class="bar-val" style="color:#A5D6A7;">80</div>
            </div>
            <div class="bar-lbl">2023</div>
          </div>
          <div class="bar-col">
            <div class="bar-fill" style="height:90%;background:#A5D6A7;">
              <div class="bar-val" style="color:#C8E6C9;">90</div>
            </div>
            <div class="bar-lbl">2024</div>
          </div>
          <div class="bar-col">
            <div class="bar-fill" style="height:100%;background:#F9A825;">
              <div class="bar-val" style="color:#F9A825;">100+</div>
            </div>
            <div class="bar-lbl">2025</div>
          </div>
        </div>
      </div>

      <!-- Donut -->
      <div class="chart-card">
        <div class="chart-title">
          Tỷ lệ khách hàng
          <span class="chart-sub">· Client Breakdown</span>
        </div>
        <div class="donut-list">
          <div class="donut-item">
            <div class="donut-ring" style="background:conic-gradient(#43A047 0% 65%, rgba(255,255,255,0.08) 65% 100%);">
              <div class="donut-inner">65%</div>
            </div>
            <div>
              <div class="donut-lbl">FDI Clients</div>
              <div class="donut-sub">Doanh nghiệp FDI</div>
            </div>
          </div>
          <div class="donut-item">
            <div class="donut-ring" style="background:conic-gradient(#66BB6A 0% 25%, rgba(255,255,255,0.08) 25% 100%);">
              <div class="donut-inner">25%</div>
            </div>
            <div>
              <div class="donut-lbl">Domestic</div>
              <div class="donut-sub">Nội địa</div>
            </div>
          </div>
          <div class="donut-item">
            <div class="donut-ring" style="background:conic-gradient(#F9A825 0% 10%, rgba(255,255,255,0.08) 10% 100%);">
              <div class="donut-inner">10%</div>
            </div>
            <div>
              <div class="donut-lbl">Direct Export</div>
              <div class="donut-sub">XK trực tiếp</div>
            </div>
          </div>
        </div>
      </div>
    </div>

    <!-- Capacity + Markets -->
    <div class="bottom-row">
      <div class="chart-card">
        <div class="chart-title">
          Năng lực sản xuất
          <span class="chart-sub">· Production Capacity</span>
        </div>
        <div class="hbar-list">
          <div class="hbar-row">
            <div class="hbar-meta"><span>Màng bọc TP ECONWRAP</span><span class="val">90%</span></div>
            <div class="hbar-track"><div class="hbar-fill" style="width:90%;background:linear-gradient(90deg,#2E7D32,#66BB6A);"></div></div>
          </div>
          <div class="hbar-row">
            <div class="hbar-meta"><span>Màng quấn PE ECOFILM</span><span class="val">85%</span></div>
            <div class="hbar-track"><div class="hbar-fill" style="width:85%;background:linear-gradient(90deg,#388E3C,#81C784);"></div></div>
          </div>
          <div class="hbar-row">
            <div class="hbar-meta"><span>Túi Nylon PE</span><span class="val">70%</span></div>
            <div class="hbar-track"><div class="hbar-fill" style="width:70%;background:linear-gradient(90deg,#43A047,#A5D6A7);"></div></div>
          </div>
          <div class="hbar-row">
            <div class="hbar-meta"><span>Công suất tổng thể</span><span class="val">82%</span></div>
            <div class="hbar-track"><div class="hbar-fill" style="width:82%;background:linear-gradient(90deg,#1B5E20,#43A047);"></div></div>
          </div>
        </div>
      </div>

      <div class="chart-card">
        <div class="chart-title">
          Thị trường xuất khẩu
          <span class="chart-sub">· Export Markets</span>
        </div>
        <div class="market-grid">
          <div class="mkt-item"><span class="mkt-flag">🇺🇸</span><div class="mkt-name">USA</div><div class="mkt-prod">ECONWRAP</div></div>
          <div class="mkt-item"><span class="mkt-flag">🇯🇵</span><div class="mkt-name">Japan</div><div class="mkt-prod">PE Film</div></div>
          <div class="mkt-item"><span class="mkt-flag">🇦🇺</span><div class="mkt-name">Australia</div><div class="mkt-prod">ECONWRAP</div></div>
          <div class="mkt-item"><span class="mkt-flag">🇦🇪</span><div class="mkt-name">UAE</div><div class="mkt-prod">PE Film</div></div>
          <div class="mkt-item"><span class="mkt-flag">🇨🇱</span><div class="mkt-name">Chile</div><div class="mkt-prod">ECONWRAP</div></div>
          <div class="mkt-item"><span class="mkt-flag">🇸🇪</span><div class="mkt-name">Sweden</div><div class="mkt-prod">ECONWRAP</div></div>
          <div class="mkt-item"><span class="mkt-flag">🇨🇺</span><div class="mkt-name">Cuba</div><div class="mkt-prod">ECONWRAP</div></div>
          <div class="mkt-item"><span class="mkt-flag">🇻🇳</span><div class="mkt-name">Vietnam</div><div class="mkt-prod">Full Range</div></div>
        </div>
      </div>
    </div>

    <!-- Service capability -->
    <div class="chart-card">
      <div class="chart-title">
        Năng lực dịch vụ
        <span class="chart-sub">· Service Capabilities</span>
      </div>
      <div style="display:grid;grid-template-columns:1fr 1fr;gap:3mm 8mm;">
        <div class="hbar-row">
          <div class="hbar-meta"><span>Chất lượng sản phẩm · Quality</span><span class="val">92%</span></div>
          <div class="hbar-track"><div class="hbar-fill" style="width:92%;background:#4CAF50;"></div></div>
        </div>
        <div class="hbar-row">
          <div class="hbar-meta"><span>Giao hàng đúng hẹn · Delivery</span><span class="val">88%</span></div>
          <div class="hbar-track"><div class="hbar-fill" style="width:88%;background:#66BB6A;"></div></div>
        </div>
        <div class="hbar-row">
          <div class="hbar-meta"><span>Tùy chỉnh theo YC · Custom</span><span class="val">85%</span></div>
          <div class="hbar-track"><div class="hbar-fill" style="width:85%;background:#81C784;"></div></div>
        </div>
        <div class="hbar-row">
          <div class="hbar-meta"><span>Giá cạnh tranh · Price</span><span class="val">90%</span></div>
          <div class="hbar-track"><div class="hbar-fill" style="width:90%;background:#F9A825;"></div></div>
        </div>
      </div>
    </div>

    <div style="text-align:center;font-size:5.5pt;color:rgba(255,255,255,0.2);letter-spacing:0.5px;">
      * SỐ LIỆU MANG TÍNH MINH HỌA TƯƠNG ĐỐI · ILLUSTRATIVE FIGURES FOR REFERENCE ONLY
    </div>
  </div>

  <div class="pf">
    <div class="pf-l"><strong>TUẤN HUYỀN</strong> · THT</div>
    <div class="pf-c">Hồ sơ năng lực &amp; Catalog sản phẩm 2025–2026 · Company Profile &amp; Product Catalog</div>
    <div class="pf-r">www.tuanhuyen.vn · (+84) 225 3534 745</div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════
     PAGE 4 – BRAND STORY
═══════════════════════════════════════════════════════════ -->
<div class="page">
  <div class="ph">
    <div class="ph-num">03 · STORY</div>
    <div>
      <div class="ph-vi">CÂU CHUYỆN THƯƠNG HIỆU &amp; NĂNG LỰC</div>
      <div class="ph-en">Brand Story &amp; Company Capabilities</div>
    </div>
    <div class="ph-brand">TUẤN HUYỀN · THT</div>
  </div>

  <div class="p4-body">
    <div>
      <div style="font-size:6pt;font-weight:700;color:var(--pine);letter-spacing:1.5px;text-transform:uppercase;margin-bottom:3mm;">
        Hành trình phát triển · Development Journey
      </div>
      <div class="timeline">
        <div class="tl-item">
          <div class="tl-dot">'12</div>
          <div class="tl-year">2012</div>
          <div class="tl-text">Thành lập<br>tại Hải Phòng</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot">'15</div>
          <div class="tl-year">2015</div>
          <div class="tl-text">Xuất khẩu<br>Nhật &amp; Úc</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot">'18</div>
          <div class="tl-year">2018</div>
          <div class="tl-text">Ra mắt<br>ECOFILM™</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot">'20</div>
          <div class="tl-year">2020</div>
          <div class="tl-text">TUV Rheinland<br>ECONWRAP™</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot">'22</div>
          <div class="tl-year">2022</div>
          <div class="tl-text">5+ quốc gia<br>xuất khẩu</div>
        </div>
        <div class="tl-item">
          <div class="tl-dot">'25</div>
          <div class="tl-year">2025</div>
          <div class="tl-text">16 năm<br>100+ FDI</div>
        </div>
      </div>
    </div>

    <div class="three-col">
      <!-- About -->
      <div class="col-card">
        <div class="col-hdr">
          <div class="col-hdr-bar"></div>
          <div>
            <div class="col-hdr-vi">VỀ CÔNG TY</div>
            <div class="col-hdr-en">About Us</div>
          </div>
        </div>
        <div class="col-body">
          <ul class="info-list">
            <li class="info-item"><span class="info-lbl">Thành lập</span><span class="info-val">2012 tại Hải Phòng</span></li>
            <li class="info-item"><span class="info-lbl">Kinh nghiệm</span><span class="info-val">16+ năm SX màng PE</span></li>
            <li class="info-item"><span class="info-lbl">Nguyên liệu</span><span class="info-val">LLDPE nhập Mỹ &amp; EU</span></li>
            <li class="info-item"><span class="info-lbl">Quy mô</span><span class="info-val">11–50 nhân viên</span></li>
            <li class="info-item"><span class="info-lbl">Loại hình</span><span class="info-val">Sản xuất &amp; Thương mại</span></li>
            <li class="info-item"><span class="info-lbl">Xuất khẩu</span><span class="info-val">5+ quốc gia</span></li>
          </ul>
          <div style="margin-top:4mm;padding:3mm;background:var(--dew);border-left:2.5px solid var(--pine);">
            <div style="font-size:6.5pt;font-weight:700;color:var(--pine);margin-bottom:2mm;">Sản phẩm chủ lực:</div>
            <div style="font-size:6.5pt;color:var(--charcoal);line-height:1.8;">
              · Màng bọc thực phẩm ECONWRAP™<br>
              · Màng quấn hàng hóa ECOFILM™<br>
              · Túi Nylon PE<br>
              · Bao bì đóng gói công nghiệp<br>
              · Bảo hộ lao động (PPE)<br>
              · Phụ trợ sản xuất
            </div>
          </div>
        </div>
      </div>

      <!-- Capabilities -->
      <div class="col-card">
        <div class="col-hdr">
          <div class="col-hdr-bar"></div>
          <div>
            <div class="col-hdr-vi">NĂNG LỰC</div>
            <div class="col-hdr-en">Capabilities</div>
          </div>
        </div>
        <div class="col-body">
          <div class="cap-item">
            <div class="cap-meta"><span>Chất lượng sản phẩm</span><span class="pct">92%</span></div>
            <div class="cap-track"><div class="cap-fill" style="width:92%;"></div></div>
          </div>
          <div class="cap-item">
            <div class="cap-meta"><span>Giao hàng đúng hẹn</span><span class="pct">88%</span></div>
            <div class="cap-track"><div class="cap-fill" style="width:88%;"></div></div>
          </div>
          <div class="cap-item">
            <div class="cap-meta"><span>Tùy chỉnh theo YC</span><span class="pct">85%</span></div>
            <div class="cap-track"><div class="cap-fill" style="width:85%;"></div></div>
          </div>
          <div class="cap-item">
            <div class="cap-meta"><span>Hỗ trợ kỹ thuật</span><span class="pct">80%</span></div>
            <div class="cap-track"><div class="cap-fill" style="width:80%;"></div></div>
          </div>
          <div class="cap-item">
            <div class="cap-meta"><span>Giá cạnh tranh</span><span class="pct">90%</span></div>
            <div class="cap-track"><div class="cap-fill" style="width:90%;"></div></div>
          </div>
          <div style="margin-top:4mm;display:grid;grid-template-columns:1fr 1fr;gap:2mm;">
            <div style="background:var(--forest);color:var(--white);padding:3mm;border-top:2px solid var(--gold);text-align:center;font-size:6.5pt;font-weight:700;">
              ECONWRAP™<br><span style="font-weight:400;color:var(--mint);font-size:5.5pt;">Brand riêng · EU cert</span>
            </div>
            <div style="background:var(--forest);color:var(--white);padding:3mm;border-top:2px solid var(--sage);text-align:center;font-size:6.5pt;font-weight:700;">
              HAI PHONG<br><span style="font-weight:400;color:var(--mint);font-size:5.5pt;">Cảng lớn nhất BắcVN</span>
            </div>
            <div style="background:var(--forest);color:var(--white);padding:3mm;border-top:2px solid var(--sage);text-align:center;font-size:6.5pt;font-weight:700;">
              END-TO-END<br><span style="font-weight:400;color:var(--mint);font-size:5.5pt;">Chuỗi khép kín</span>
            </div>
            <div style="background:var(--forest);color:var(--white);padding:3mm;border-top:2px solid var(--leaf);text-align:center;font-size:6.5pt;font-weight:700;">
              MULTI-CERT<br><span style="font-weight:400;color:var(--mint);font-size:5.5pt;">ISO+RoHS+TUV+AAR</span>
            </div>
          </div>
        </div>
      </div>

      <!-- Contact -->
      <div class="col-card">
        <div class="col-hdr">
          <div class="col-hdr-bar"></div>
          <div>
            <div class="col-hdr-vi">LIÊN HỆ</div>
            <div class="col-hdr-en">Contact Information</div>
          </div>
        </div>
        <div class="col-body">
          <div class="ct-item">
            <div class="ct-icon">📍</div>
            <div>
              <div class="ct-lbl">Địa chỉ</div>
              <div class="ct-val">Số 206 Khu II, Quán Toan<br>Hồng Bàng, Hải Phòng, VN</div>
            </div>
          </div>
          <div class="ct-item">
            <div class="ct-icon">📞</div>
            <div>
              <div class="ct-lbl">Điện thoại</div>
              <div class="ct-val">(+84) 225 3534 745<br>Fax: (0225) 3534 465</div>
            </div>
          </div>
          <div class="ct-item">
            <div class="ct-icon">✉</div>
            <div>
              <div class="ct-lbl">Email</div>
              <div class="ct-val">kinhdoanh@tuanhuyen.vn<br>lienhe@tuanhuyen.vn</div>
            </div>
          </div>
          <div class="ct-item">
            <div class="ct-icon">🌐</div>
            <div>
              <div class="ct-lbl">Website</div>
              <div class="ct-val">www.tuanhuyen.vn</div>
            </div>
          </div>
          <div class="ct-item">
            <div class="ct-icon">👤</div>
            <div>
              <div class="ct-lbl">Người liên hệ</div>
              <div class="ct-val">Nguyễn Đình Trung<br>Phó Giám Đốc · Deputy Director</div>
            </div>
          </div>
          <div style="margin-top:3mm;background:var(--forest);border-top:2px solid var(--gold);padding:3mm;text-align:center;">
            <div style="font-size:7.5pt;font-weight:700;color:var(--gold);">NHẬN BÁO GIÁ MIỄN PHÍ</div>
            <div style="font-size:6pt;color:var(--mint);margin-top:1mm;">GET FREE QUOTE TODAY</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="pf">
    <div class="pf-l"><strong>TUẤN HUYỀN</strong> · THT</div>
    <div class="pf-c">Hồ sơ năng lực &amp; Catalog sản phẩm 2025–2026 · Company Profile &amp; Product Catalog</div>
    <div class="pf-r">www.tuanhuyen.vn · (+84) 225 3534 745</div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════
     PAGE 5 – INDUSTRIAL PRODUCTS
═══════════════════════════════════════════════════════════ -->
<div class="page">
  <div class="ph">
    <div class="ph-num">04 · INDUSTRIAL</div>
    <div>
      <div class="ph-vi">SẢN PHẨM CÔNG NGHIỆP &amp; THÔNG TIN ĐẶT HÀNG</div>
      <div class="ph-en">Industrial Products &amp; Order Information</div>
    </div>
    <div class="ph-brand">TUẤN HUYỀN · THT</div>
  </div>

  <div class="p5-body">
    <div class="ind-cards">
      <div class="ind-card">
        <div class="ind-card-hdr">
          <div class="vi">MÀNG QUẤN HÀNG HÓA PE ECOFILM™</div>
          <div class="en">PE Stretch Film / Pallet Wrap – ECOFILM Brand</div>
        </div>
        <div class="ind-card-img">
          <img src="https://giathan.com/upload/product/121-1.jpg" alt="ECOFILM"
               onerror="this.parentElement.style.background='#E8F5E9'">
        </div>
        <div class="ind-card-body">
          <div class="spec-row"><span class="spec-lbl">Chất liệu</span><span class="spec-val">PE cao cấp / Premium PE</span></div>
          <div class="spec-row"><span class="spec-lbl">Độ dày</span><span class="spec-val">17 mic | 14–50 mic custom</span></div>
          <div class="spec-row"><span class="spec-lbl">Khổ rộng</span><span class="spec-val">50mm – 1,000mm</span></div>
          <div class="spec-row"><span class="spec-lbl">Chứng chỉ</span><span class="spec-val">RoHS EU | Made in VN</span></div>
          <div class="spec-row"><span class="spec-lbl">MOQ</span><span class="spec-val">Liên hệ để nhận báo giá</span></div>
        </div>
      </div>

      <div class="ind-card">
        <div class="ind-card-hdr">
          <div class="vi">TÚI KHÍ CHÈN HÀNG – DUNNAGE AIRBAG</div>
          <div class="en">Dunnage Airbag / Container Air Bag</div>
        </div>
        <div class="ind-card-img">
          <img src="https://irp.cdn-website.com/545d59c1/dms3rep/multi/Dunnage-airbag-3-0f380214.jpg" alt="Dunnage"
               onerror="this.parentElement.style.background='#E8F5E9'">
        </div>
        <div class="ind-card-body">
          <div class="spec-row"><span class="spec-lbl">Lớp ngoài</span><span class="spec-val">Giấy Kraft / PP dệt</span></div>
          <div class="spec-row"><span class="spec-lbl">Kích thước</span><span class="spec-val">120×120 – 120×240 cm</span></div>
          <div class="spec-row"><span class="spec-lbl">Chứng chỉ</span><span class="spec-val">SGS | ISO9001 | AAR</span></div>
          <div class="spec-row"><span class="spec-lbl">Tái sử dụng</span><span class="spec-val">Nhiều lần / Multiple times</span></div>
          <div class="spec-row"><span class="spec-lbl">MOQ</span><span class="spec-val">Liên hệ để nhận báo giá</span></div>
        </div>
      </div>

      <div class="ind-card">
        <div class="ind-card-hdr">
          <div class="vi">TÚI NYLON PE &amp; TEM IN MÃ VẠCH</div>
          <div class="en">PE Nylon Bag &amp; Barcode Label</div>
        </div>
        <div class="ind-card-img">
          <img src="https://stickerprintingchina.com/wp-content/uploads/2020/12/barcode-label-sticker-printing-2-scaled.jpg" alt="Barcode"
               onerror="this.parentElement.style.background='#E8F5E9'">
        </div>
        <div class="ind-card-body">
          <div class="spec-row"><span class="spec-lbl">Túi PE</span><span class="spec-val">PE nguyên sinh, trong suốt</span></div>
          <div class="spec-row"><span class="spec-lbl">Kích thước túi</span><span class="spec-val">20×30 – 45×65 cm</span></div>
          <div class="spec-row"><span class="spec-lbl">Tem chất liệu</span><span class="spec-val">Decal Giấy | PVC | PP</span></div>
          <div class="spec-row"><span class="spec-lbl">Tem kích thước</span><span class="spec-val">24×14mm | 35×22mm</span></div>
          <div class="spec-row"><span class="spec-lbl">MOQ</span><span class="spec-val">Liên hệ để nhận báo giá</span></div>
        </div>
      </div>
    </div>

    <div class="tape-section">
      <div class="slbl">Băng dính các loại (13+ chủng loại) · Adhesive Tapes (13+ types)</div>
      <div class="tape-grid">
        <div class="tape-item"><div class="tape-name">Simili PVC</div><div class="tape-desc">Chịu ẩm, nước</div></div>
        <div class="tape-item"><div class="tape-name">Băng vải</div><div class="tape-desc">Chịu lực cao</div></div>
        <div class="tape-item"><div class="tape-name">Nhôm</div><div class="tape-desc">Cách nhiệt</div></div>
        <div class="tape-item"><div class="tape-name">Hai mặt</div><div class="tape-desc">Dán cố định</div></div>
        <div class="tape-item"><div class="tape-name">NITTO</div><div class="tape-desc">Chịu nhiệt</div></div>
        <div class="tape-item"><div class="tape-name">Cảnh báo</div><div class="tape-desc">An toàn LĐ</div></div>
        <div class="tape-item"><div class="tape-name">Trong suốt</div><div class="tape-desc">Đóng thùng</div></div>
        <div class="tape-item"><div class="tape-name">Đục</div><div class="tape-desc">Đóng thùng</div></div>
      </div>
    </div>

    <div class="order-cert">
      <div class="order-card">
        <div class="order-title">Thông tin đặt hàng · Order Information</div>
        <div class="order-item"><span class="order-lbl">MOQ</span><span class="order-val">Liên hệ để nhận báo giá theo số lượng</span></div>
        <div class="order-item"><span class="order-lbl">Lead Time</span><span class="order-val">7–15 ngày làm việc tùy đơn hàng</span></div>
        <div class="order-item"><span class="order-lbl">Incoterms</span><span class="order-val">EXW / FOB Hải Phòng | CIF theo YC</span></div>
        <div class="order-item"><span class="order-lbl">Thanh toán</span><span class="order-val">T/T 30% đặt cọc, 70% trước giao</span></div>
        <div class="order-item"><span class="order-lbl">Đóng gói XK</span><span class="order-val">Pallet + màng quấn PE + thùng carton</span></div>
        <div class="order-item"><span class="order-lbl">Cảng xuất</span><span class="order-val">Cảng Hải Phòng (Đình Vũ / Nam Đình Vũ)</span></div>
        <div class="order-item"><span class="order-lbl">OEM/Custom</span><span class="order-val">Có – logo, màu sắc, kích thước theo YC</span></div>
      </div>

      <div class="cert-grid-card">
        <div class="cert-grid-title">Chứng chỉ &amp; Danh mục · Certifications &amp; Full List</div>
        <div class="cert-mini-grid">
          <div class="cert-mini">
            <div class="cert-mini-name">ISO 9001</div>
            <div class="cert-mini-desc">Quản lý chất lượng quốc tế<br>Quality Management System</div>
          </div>
          <div class="cert-mini">
            <div class="cert-mini-name">RoHS EU ×7</div>
            <div class="cert-mini-desc">7 sản phẩm đạt chuẩn EU<br>7 products EU RoHS compliant</div>
          </div>
          <div class="cert-mini">
            <div class="cert-mini-name">TUV Rheinland</div>
            <div class="cert-mini-desc">An toàn thực phẩm EU<br>EU Food Contact Safety</div>
          </div>
          <div class="cert-mini">
            <div class="cert-mini-name">AAR / SGS</div>
            <div class="cert-mini-desc">Túi khí chèn hàng QT<br>Dunnage Airbag Intl. Std.</div>
          </div>
        </div>
        <div class="prod-list-mini">
          <div class="prod-list-mini-title">24 DÒNG SẢN PHẨM · 24 PRODUCT LINES</div>
          <div class="prod-list-mini-grid">
            <div>P01 Màng bọc TP ECONWRAP™</div>
            <div>P02 Màng quấn PE ECOFILM™</div>
            <div>P03 Túi khí Dunnage Airbag</div>
            <div>P04 Túi Nylon PE</div>
            <div>P05 Tem in mã vạch</div>
            <div>P06–P17 Băng dính 13 loại</div>
            <div>P18–P21 Bảo hộ lao động</div>
            <div>P22–P24 Phụ trợ sản xuất</div>
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="pf">
    <div class="pf-l"><strong>TUẤN HUYỀN</strong> · THT</div>
    <div class="pf-c">Hồ sơ năng lực &amp; Catalog sản phẩm 2025–2026 · Company Profile &amp; Product Catalog</div>
    <div class="pf-r">www.tuanhuyen.vn · (+84) 225 3534 745</div>
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════
     PAGE 6 – CONTACT
═══════════════════════════════════════════════════════════ -->
<div class="page p6">
  <div class="p6-nav">
    <div class="p6-logo-sq">THT</div>
    <div>
      <div class="p6-co-vi">CÔNG TY TNHH THƯƠNG MẠI &amp; DỊCH VỤ CÔNG NGHIỆP TUẤN HUYỀN</div>
      <div class="p6-co-en">Tuan Huyen Industrial Trading &amp; Services Co., Ltd · Hai Phong, Vietnam · Est. 2012</div>
    </div>
    <div class="p6-nav-web">www.tuanhuyen.vn</div>
  </div>

  <div class="p6-hero">
    <!-- LEFT: 60% white -->
    <div class="p6-left">
      <div>
        <div class="p6-h2">
          LIÊN HỆ
          <em>NGAY HÔM NAY</em>
        </div>
        <div class="p6-gold-div"></div>
        <div class="p6-tagline">THỰC PHẨM TƯƠI LÂU – THÊM GIÀU HẠNH PHÚC</div>
        <div class="p6-tagline-en">Fresh Food Lasts Longer, Getting More Happiness!</div>
      </div>

      <div>
        <div class="p6-cards">
          <div class="p6-card">
            <div class="p6-card-lbl">Địa chỉ · Address</div>
            <div class="p6-card-val">Số 206 Khu II, Quán Toan<br>Hồng Bàng, Hải Phòng, VN</div>
          </div>
          <div class="p6-card">
            <div class="p6-card-lbl">Điện thoại · Phone</div>
            <div class="p6-card-val">(+84) 225 3534 745<br>Fax: (0225) 3534 465</div>
          </div>
          <div class="p6-card">
            <div class="p6-card-lbl">Email</div>
            <div class="p6-card-val">kinhdoanh@tuanhuyen.vn<br>lienhe@tuanhuyen.vn</div>
          </div>
          <div class="p6-card">
            <div class="p6-card-lbl">Website</div>
            <div class="p6-card-val">www.tuanhuyen.vn</div>
          </div>
        </div>

        <div class="p6-cta">
          <div class="p6-cta-vi">NHẬN BÁO GIÁ MIỄN PHÍ NGAY HÔM NAY</div>
          <div class="p6-cta-en">Get Your Free Quote Today – Contact Us Now!</div>
        </div>

        <div class="p6-person">
          <div class="p6-avatar">NĐT</div>
          <div>
            <div class="p6-person-name">Nguyễn Đình Trung</div>
            <div class="p6-person-title">Phó Giám Đốc · Deputy Director</div>
          </div>
        </div>
      </div>
    </div>

    <!-- RIGHT: 30% green -->
    <div class="p6-right">
      <img src="https://haiphongport.com.vn/FileUpload/Images/bannertanvu2.jpg" alt="Hai Phong Port"
           onerror="this.style.display='none'">
      <div class="p6-right-overlay"></div>
      <div class="corner-mark cm-tl"></div>
      <div class="corner-mark cm-tr"></div>
      <div class="corner-mark cm-bl"></div>
      <div class="corner-mark cm-br"></div>
      <div class="p6-right-content">
        <div class="p6-right-title">Tại sao chọn Tuấn Huyền?</div>
        <div class="p6-right-items">
          <div class="p6-right-item">
            <div class="p6-right-dot"></div>
            ECONWRAP™ – Thương hiệu màng bọc TP riêng, TUV Rheinland EU
          </div>
          <div class="p6-right-item">
            <div class="p6-right-dot"></div>
            16+ năm kinh nghiệm sản xuất màng PE tại Hải Phòng
          </div>
          <div class="p6-right-item">
            <div class="p6-right-dot"></div>
            Chuỗi cung ứng khép kín – Tư vấn đến Giao hàng
          </div>
          <div class="p6-right-item">
            <div class="p6-right-dot"></div>
            Xuất khẩu sang 5+ quốc gia: Mỹ, Nhật, Úc, UAE, Chile
          </div>
          <div class="p6-right-item">
            <div class="p6-right-dot"></div>
            ISO 9001 · RoHS EU ×7 · TUV Rheinland · AAR/SGS
          </div>
        </div>
      </div>
    </div>
  </div>

  <div class="p6-strip">
    <div class="p6-strip-item">Màng bọc TP ECONWRAP™</div>
    <div class="p6-strip-item">Màng quấn PE ECOFILM™</div>
    <div class="p6-strip-item">Túi khí Dunnage</div>
    <div class="p6-strip-item">Túi Nylon PE</div>
    <div class="p6-strip-item">Tem mã vạch</div>
    <div class="p6-strip-item">Băng dính 13+ loại</div>
    <div class="p6-strip-item">Bảo hộ lao động</div>
    <div class="p6-strip-item">Phụ trợ sản xuất</div>
  </div>

  <div class="p6-bottom">
    Số 206 Khu II, Quán Toan, Hồng Bàng, Hải Phòng · (+84) 225 3534 745 · kinhdoanh@tuanhuyen.vn · www.tuanhuyen.vn
  </div>
</div>

<!-- ═══════════════════════════════════════════════════════════
     PRINT INSTRUCTIONS (screen only)
═══════════════════════════════════════════════════════════ -->
<div style="display:block;max-width:210mm;margin:0 auto 30px;padding:15px 20px;background:#1B5E20;color:white;border-radius:4px;font-family:Arial,sans-serif;font-size:13px;line-height:1.6;">
  <strong style="font-size:15px;display:block;margin-bottom:8px;">📄 Hướng dẫn in PDF từ Chrome:</strong>
  1. Nhấn <strong>Ctrl+P</strong> (Windows) hoặc <strong>Cmd+P</strong> (Mac)<br>
  2. Chọn <strong>"Save as PDF"</strong> hoặc máy in PDF<br>
  3. Khổ giấy: <strong>A4</strong> · Hướng: <strong>Portrait (Dọc)</strong><br>
  4. Lề: <strong>None / Không có lề</strong><br>
  5. Bật <strong>"Background graphics"</strong> (Đồ họa nền) ✓<br>
  6. Tỷ lệ: <strong>100%</strong> · Nhấn <strong>Save / Lưu</strong>
</div>

</body>
</html>
