
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>ALI — Création de sites web pour restaurants</title>
<meta name="description" content="ALI crée des sites web élégants et modernes pour les restaurants qui souhaitent développer leur visibilité et attirer de nouveaux clients.">
<link rel="preconnect" href="https://fonts.googleapis.com">
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>
<link href="https://fonts.googleapis.com/css2?family=Cormorant+Garamond:wght@400;500;600;700&family=Inter:wght@300;400;500;600;700&display=swap" rel="stylesheet">
<style>
  /* ============ RESET & BASE ============ */
  *, *::before, *::after { box-sizing: border-box; margin: 0; padding: 0; }
  html { scroll-behavior: smooth; -webkit-font-smoothing: antialiased; }
  body {
    font-family: 'Inter', sans-serif;
    background: #f5f1e8;
    color: #1a2e1f;
    line-height: 1.6;
    overflow-x: hidden;
  }
  img { max-width: 100%; display: block; }
  a { text-decoration: none; color: inherit; }
  button { font-family: inherit; cursor: pointer; border: none; background: none; }

  /* ============ PALETTE ============ */
  :root {
    --green-dark: #1f3a2e;
    --green-deep: #2d4a3a;
    --green-sage: #9caf88;
    --green-sage-light: #c5d1b8;
    --cream: #f5f1e8;
    --cream-dark: #ebe5d6;
    --black: #0f1a14;
    --text-muted: #5a6b5e;
  }

  /* ============ TYPOGRAPHY ============ */
  h1, h2, h3, h4 { font-family: 'Cormorant Garamond', serif; font-weight: 500; letter-spacing: -0.01em; }
  .eyebrow {
    font-family: 'Inter', sans-serif;
    font-size: 0.75rem;
    font-weight: 500;
    letter-spacing: 0.25em;
    text-transform: uppercase;
    color: var(--green-sage);
    margin-bottom: 1.25rem;
    display: inline-block;
  }

  /* ============ CONTAINER ============ */
  .container { max-width: 1240px; margin: 0 auto; padding: 0 2rem; }

  /* ============ NAVIGATION ============ */
  .nav {
    position: fixed; top: 0; left: 0; right: 0; z-index: 100;
    padding: 1.25rem 0;
    transition: all 0.4s ease;
    background: rgba(245, 241, 232, 0);
  }
  .nav.scrolled {
    background: rgba(245, 241, 232, 0.92);
    backdrop-filter: blur(12px);
    -webkit-backdrop-filter: blur(12px);
    padding: 0.9rem 0;
    box-shadow: 0 1px 0 rgba(31, 58, 46, 0.08);
  }
  .nav-inner { display: flex; align-items: center; justify-content: space-between; }
  .logo {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.75rem;
    font-weight: 600;
    letter-spacing: 0.15em;
    color: var(--green-dark);
  }
  .logo span { color: var(--green-sage); }
  .nav-links { display: flex; gap: 2.5rem; list-style: none; }
  .nav-links a {
    font-size: 0.85rem;
    font-weight: 500;
    letter-spacing: 0.05em;
    color: var(--green-dark);
    position: relative;
    transition: color 0.3s;
  }
  .nav-links a::after {
    content: ''; position: absolute; bottom: -6px; left: 0;
    width: 0; height: 1px; background: var(--green-sage);
    transition: width 0.3s ease;
  }
  .nav-links a:hover::after { width: 100%; }
  .nav-cta {
    padding: 0.7rem 1.5rem;
    background: var(--green-dark);
    color: var(--cream);
    border-radius: 100px;
    font-size: 0.85rem;
    font-weight: 500;
    transition: all 0.3s;
  }
  .nav-cta:hover { background: var(--green-deep); transform: translateY(-1px); }
  .burger { display: none; flex-direction: column; gap: 5px; cursor: pointer; }
  .burger span { width: 24px; height: 2px; background: var(--green-dark); transition: 0.3s; }

  /* ============ HERO ============ */
  .hero {
    min-height: 100vh;
    position: relative;
    display: flex;
    align-items: center;
    padding: 8rem 0 4rem;
    overflow: hidden;
  }
  .hero-bg {
    position: absolute; inset: 0;
    background-image: url('https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=1920&q=80');
    background-size: cover;
    background-position: center;
    filter: brightness(0.55);
    z-index: 0;
  }
  .hero-bg::after {
    content: ''; position: absolute; inset: 0;
    background: linear-gradient(135deg, rgba(31,58,46,0.6) 0%, rgba(15,26,20,0.4) 100%);
  }
  .hero-content {
    position: relative; z-index: 2;
    max-width: 900px;
    color: var(--cream);
  }
  .hero-eyebrow {
    color: var(--green-sage-light);
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.3em;
    text-transform: uppercase;
    margin-bottom: 1.5rem;
    display: flex; align-items: center; gap: 0.75rem;
  }
  .hero-eyebrow::before {
    content: ''; width: 40px; height: 1px; background: var(--green-sage);
  }
  .hero h1 {
    font-size: clamp(2.5rem, 6vw, 5rem);
    line-height: 1.05;
    font-weight: 500;
    margin-bottom: 1.75rem;
    letter-spacing: -0.02em;
  }
  .hero h1 em {
    font-style: italic;
    color: var(--green-sage-light);
    font-weight: 400;
  }
  .hero-subtitle {
    font-size: 1.15rem;
    max-width: 620px;
    margin-bottom: 2.5rem;
    color: rgba(245, 241, 232, 0.85);
    line-height: 1.7;
    font-weight: 300;
  }
  .hero-buttons { display: flex; gap: 1rem; flex-wrap: wrap; }
  .btn {
    display: inline-flex; align-items: center; gap: 0.5rem;
    padding: 1rem 2rem;
    font-size: 0.9rem;
    font-weight: 500;
    letter-spacing: 0.05em;
    border-radius: 100px;
    transition: all 0.3s ease;
    cursor: pointer;
  }
  .btn-primary {
    background: var(--cream);
    color: var(--green-dark);
  }
  .btn-primary:hover { background: var(--green-sage-light); transform: translateY(-2px); box-shadow: 0 10px 30px rgba(0,0,0,0.2); }
  .btn-outline {
    border: 1px solid rgba(245, 241, 232, 0.4);
    color: var(--cream);
  }
  .btn-outline:hover { background: rgba(245, 241, 232, 0.1); border-color: var(--cream); }
  .btn-arrow { transition: transform 0.3s; }
  .btn:hover .btn-arrow { transform: translateX(4px); }

  .hero-scroll {
    position: absolute;
    bottom: 2rem; left: 50%;
    transform: translateX(-50%);
    color: var(--cream);
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    display: flex; flex-direction: column; align-items: center; gap: 0.75rem;
    opacity: 0.7;
    z-index: 2;
  }
  .hero-scroll::after {
    content: ''; width: 1px; height: 40px; background: var(--cream);
    animation: scrollLine 2s ease-in-out infinite;
  }
  @keyframes scrollLine {
    0%, 100% { transform: scaleY(1); opacity: 0.7; }
    50% { transform: scaleY(0.3); opacity: 0.3; }
  }

  /* ============ STATS ============ */
  .stats {
    background: var(--green-dark);
    color: var(--cream);
    padding: 4rem 0;
    position: relative;
  }
  .stats-grid {
    display: grid;
    grid-template-columns: repeat(3, 1fr);
    gap: 2rem;
    text-align: center;
  }
  .stat-item { padding: 1rem; }
  .stat-number {
    font-family: 'Cormorant Garamond', serif;
    font-size: 3.5rem;
    font-weight: 500;
    color: var(--green-sage-light);
    line-height: 1;
    margin-bottom: 0.5rem;
  }
  .stat-label {
    font-size: 0.85rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: rgba(245, 241, 232, 0.7);
  }
  .stat-divider {
    width: 1px;
    background: rgba(156, 175, 136, 0.2);
    align-self: stretch;
  }

  /* ============ SECTIONS ============ */
  section { padding: 7rem 0; }
  .section-header { text-align: center; max-width: 720px; margin: 0 auto 4rem; }
  .section-header h2 {
    font-size: clamp(2rem, 4vw, 3.25rem);
    color: var(--green-dark);
    line-height: 1.1;
    margin-bottom: 1.25rem;
  }
  .section-header p {
    color: var(--text-muted);
    font-size: 1.05rem;
    line-height: 1.7;
  }

  /* ============ ABOUT ============ */
  .about { background: var(--cream); }
  .about-grid {
    display: grid;
    grid-template-columns: 1fr 1.1fr;
    gap: 5rem;
    align-items: center;
  }
  .about-image {
    position: relative;
    aspect-ratio: 4/5;
    border-radius: 4px;
    overflow: hidden;
  }
  .about-image img {
    width: 100%; height: 100%; object-fit: cover;
    transition: transform 0.8s ease;
  }
  .about-image:hover img { transform: scale(1.03); }
  .about-image::before {
    content: ''; position: absolute;
    top: -20px; left: -20px;
    width: 100%; height: 100%;
    border: 1px solid var(--green-sage);
    z-index: -1;
    border-radius: 4px;
  }
  .about-content h2 {
    font-size: clamp(2rem, 4vw, 3rem);
    color: var(--green-dark);
    margin-bottom: 1.5rem;
    line-height: 1.1;
  }
  .about-text {
    color: var(--text-muted);
    font-size: 1.05rem;
    line-height: 1.8;
    margin-bottom: 2.5rem;
  }
  .about-features {
    display: grid;
    grid-template-columns: 1fr 1fr;
    gap: 1.5rem;
  }
  .about-feature {
    display: flex; align-items: flex-start; gap: 0.75rem;
  }
  .about-feature-icon {
    width: 36px; height: 36px;
    background: var(--green-sage-light);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    color: var(--green-dark);
    flex-shrink: 0;
    font-size: 1rem;
  }
  .about-feature-text { font-size: 0.95rem; font-weight: 500; color: var(--green-dark); }

  /* ============ PORTFOLIO ============ */
  .portfolio {
    background: linear-gradient(180deg, var(--cream) 0%, var(--cream-dark) 100%);
  }
  .portfolio-grid {
    display: grid;
    grid-template-columns: repeat(2, 1fr);
    gap: 2rem;
  }
  .portfolio-card {
    background: var(--cream);
    border-radius: 8px;
    overflow: hidden;
    transition: all 0.5s ease;
    box-shadow: 0 4px 20px rgba(31, 58, 46, 0.06);
    position: relative;
  }
  .portfolio-card:hover {
    transform: translateY(-8px);
    box-shadow: 0 20px 50px rgba(31, 58, 46, 0.15);
  }
  .portfolio-image {
    position: relative;
    aspect-ratio: 16/10;
    overflow: hidden;
  }
  .portfolio-image img {
    width: 100%; height: 100%; object-fit: cover;
    transition: transform 0.8s ease;
  }
  .portfolio-card:hover .portfolio-image img { transform: scale(1.05); }
  .portfolio-badge {
    position: absolute;
    top: 1.25rem; left: 1.25rem;
    background: rgba(31, 58, 46, 0.9);
    color: var(--cream);
    padding: 0.4rem 0.9rem;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    border-radius: 100px;
    backdrop-filter: blur(8px);
    font-weight: 500;
  }
  .portfolio-content { padding: 2rem; }
  .portfolio-category {
    font-size: 0.75rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--green-sage);
    margin-bottom: 0.75rem;
    font-weight: 500;
  }
  .portfolio-title {
    font-size: 1.75rem;
    color: var(--green-dark);
    margin-bottom: 1rem;
    font-weight: 500;
  }
  .portfolio-desc {
    color: var(--text-muted);
    font-size: 0.95rem;
    line-height: 1.7;
    margin-bottom: 1.5rem;
  }
  .portfolio-preview {
    display: flex; gap: 0.5rem;
    margin-bottom: 1.5rem;
  }
  .preview-item {
    flex: 1;
    aspect-ratio: 4/3;
    border-radius: 4px;
    overflow: hidden;
    border: 1px solid var(--cream-dark);
  }
  .preview-item img { width: 100%; height: 100%; object-fit: cover; }
  .portfolio-tags { display: flex; gap: 0.5rem; flex-wrap: wrap; }
  .portfolio-tag {
    font-size: 0.75rem;
    padding: 0.35rem 0.75rem;
    background: var(--cream-dark);
    color: var(--green-dark);
    border-radius: 100px;
    font-weight: 500;
  }

  /* ============ PRICING ============ */
  .pricing { background: var(--cream); }
  .pricing-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 1.5rem;
    align-items: stretch;
  }
  .price-card {
    background: #fff;
    border-radius: 12px;
    padding: 2.5rem 2rem;
    border: 1px solid rgba(31, 58, 46, 0.08);
    display: flex; flex-direction: column;
    transition: all 0.4s ease;
    position: relative;
  }
  .price-card:hover {
    transform: translateY(-6px);
    box-shadow: 0 20px 40px rgba(31, 58, 46, 0.1);
  }
  .price-card.featured {
    background: var(--green-dark);
    color: var(--cream);
    border: 2px solid var(--green-sage);
    transform: scale(1.05);
    box-shadow: 0 25px 60px rgba(31, 58, 46, 0.25);
    z-index: 2;
  }
  .price-card.featured:hover {
    transform: scale(1.05) translateY(-6px);
    box-shadow: 0 30px 70px rgba(31, 58, 46, 0.35);
  }
  .price-badge {
    position: absolute;
    top: -14px; left: 50%;
    transform: translateX(-50%);
    background: var(--green-sage);
    color: var(--green-dark);
    padding: 0.4rem 1rem;
    font-size: 0.7rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    border-radius: 100px;
    font-weight: 600;
    white-space: nowrap;
  }
  .price-name {
    font-family: 'Cormorant Garamond', serif;
    font-size: 1.5rem;
    font-weight: 600;
    letter-spacing: 0.15em;
    margin-bottom: 0.5rem;
    color: var(--green-dark);
  }
  .price-card.featured .price-name { color: var(--cream); }
  .price-desc {
    font-size: 0.85rem;
    color: var(--text-muted);
    margin-bottom: 1.75rem;
    min-height: 2.5rem;
  }
  .price-card.featured .price-desc { color: rgba(245, 241, 232, 0.7); }
  .price-amount {
    font-family: 'Cormorant Garamond', serif;
    font-size: 3rem;
    font-weight: 600;
    line-height: 1;
    margin-bottom: 0.25rem;
    color: var(--green-dark);
  }
  .price-card.featured .price-amount { color: var(--green-sage-light); }
  .price-amount .currency { font-size: 1.5rem; vertical-align: top; margin-right: 2px; }
  .price-period {
    font-size: 0.8rem;
    color: var(--text-muted);
    margin-bottom: 2rem;
    padding-bottom: 2rem;
    border-bottom: 1px solid rgba(31, 58, 46, 0.1);
  }
  .price-card.featured .price-period {
    color: rgba(245, 241, 232, 0.6);
    border-bottom-color: rgba(156, 175, 136, 0.2);
  }
  .price-features {
    list-style: none;
    margin-bottom: 2rem;
    flex: 1;
  }
  .price-features li {
    display: flex; align-items: flex-start; gap: 0.75rem;
    font-size: 0.9rem;
    margin-bottom: 0.85rem;
    color: var(--green-dark);
    line-height: 1.5;
  }
  .price-card.featured .price-features li { color: var(--cream); }
  .price-features li::before {
    content: '✓';
    color: var(--green-sage);
    font-weight: 700;
    flex-shrink: 0;
    margin-top: 1px;
  }
  .price-btn {
    width: 100%;
    padding: 0.95rem;
    border-radius: 100px;
    font-size: 0.85rem;
    font-weight: 600;
    letter-spacing: 0.05em;
    transition: all 0.3s ease;
    background: var(--cream-dark);
    color: var(--green-dark);
    text-align: center;
  }
  .price-btn:hover { background: var(--green-dark); color: var(--cream); }
  .price-card.featured .price-btn {
    background: var(--green-sage-light);
    color: var(--green-dark);
  }
  .price-card.featured .price-btn:hover {
    background: var(--cream);
    transform: translateY(-2px);
    box-shadow: 0 8px 20px rgba(0,0,0,0.2);
  }

  /* ============ WHY ============ */
  .why {
    background: var(--green-dark);
    color: var(--cream);
    position: relative;
    overflow: hidden;
  }
  .why::before {
    content: '';
    position: absolute;
    top: -50%; right: -20%;
    width: 600px; height: 600px;
    background: radial-gradient(circle, rgba(156, 175, 136, 0.15) 0%, transparent 70%);
    border-radius: 50%;
  }
  .why .section-header h2 { color: var(--cream); }
  .why .section-header p { color: rgba(245, 241, 232, 0.7); }
  .why-grid {
    display: grid;
    grid-template-columns: repeat(4, 1fr);
    gap: 2rem;
    position: relative;
    z-index: 1;
  }
  .why-card {
    padding: 2.5rem 2rem;
    background: rgba(245, 241, 232, 0.04);
    border: 1px solid rgba(156, 175, 136, 0.15);
    border-radius: 8px;
    transition: all 0.4s ease;
  }
  .why-card:hover {
    background: rgba(245, 241, 232, 0.08);
    border-color: var(--green-sage);
    transform: translateY(-4px);
  }
  .why-icon {
    width: 56px; height: 56px;
    background: var(--green-sage);
    color: var(--green-dark);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    font-size: 1.5rem;
    margin-bottom: 1.5rem;
  }
  .why-card h3 {
    font-size: 1.4rem;
    margin-bottom: 0.75rem;
    color: var(--cream);
  }
  .why-card p {
    font-size: 0.9rem;
    color: rgba(245, 241, 232, 0.7);
    line-height: 1.7;
  }

  /* ============ CONTACT ============ */
  .contact { background: var(--cream); }
  .contact-grid {
    display: grid;
    grid-template-columns: 1fr 1.2fr;
    gap: 4rem;
    align-items: start;
  }
  .contact-info h2 {
    font-size: clamp(2rem, 4vw, 2.75rem);
    color: var(--green-dark);
    line-height: 1.15;
    margin-bottom: 1.5rem;
  }
  .contact-info p {
    color: var(--text-muted);
    font-size: 1.05rem;
    line-height: 1.7;
    margin-bottom: 2.5rem;
  }
  .contact-methods { display: flex; flex-direction: column; gap: 1.25rem; }
  .contact-method {
    display: flex; align-items: center; gap: 1rem;
    padding: 1.25rem;
    background: #fff;
    border-radius: 8px;
    border: 1px solid rgba(31, 58, 46, 0.08);
    transition: all 0.3s;
  }
  .contact-method:hover {
    border-color: var(--green-sage);
    transform: translateX(4px);
  }
  .contact-method-icon {
    width: 44px; height: 44px;
    background: var(--green-sage-light);
    color: var(--green-dark);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    flex-shrink: 0;
  }
  .contact-method-label {
    font-size: 0.75rem;
    letter-spacing: 0.15em;
    text-transform: uppercase;
    color: var(--green-sage);
    margin-bottom: 0.25rem;
    font-weight: 500;
  }
  .contact-method-value {
    font-size: 0.95rem;
    color: var(--green-dark);
    font-weight: 500;
  }

  .contact-form {
    background: #fff;
    padding: 3rem;
    border-radius: 12px;
    box-shadow: 0 10px 40px rgba(31, 58, 46, 0.06);
  }
  .form-row { display: grid; grid-template-columns: 1fr 1fr; gap: 1.25rem; }
  .form-group { margin-bottom: 1.25rem; }
  .form-group label {
    display: block;
    font-size: 0.8rem;
    font-weight: 500;
    letter-spacing: 0.05em;
    color: var(--green-dark);
    margin-bottom: 0.5rem;
  }
  .form-group input,
  .form-group select,
  .form-group textarea {
    width: 100%;
    padding: 0.85rem 1rem;
    border: 1px solid rgba(31, 58, 46, 0.15);
    border-radius: 6px;
    font-family: inherit;
    font-size: 0.95rem;
    background: var(--cream);
    color: var(--green-dark);
    transition: all 0.3s;
  }
  .form-group input:focus,
  .form-group select:focus,
  .form-group textarea:focus {
    outline: none;
    border-color: var(--green-sage);
    background: #fff;
    box-shadow: 0 0 0 3px rgba(156, 175, 136, 0.15);
  }
  .form-group textarea { resize: vertical; min-height: 120px; }
  .form-submit {
    width: 100%;
    padding: 1.1rem;
    background: var(--green-dark);
    color: var(--cream);
    border-radius: 100px;
    font-size: 0.95rem;
    font-weight: 600;
    letter-spacing: 0.05em;
    transition: all 0.3s;
    margin-top: 0.5rem;
  }
  .form-submit:hover {
    background: var(--green-deep);
    transform: translateY(-2px);
    box-shadow: 0 10px 30px rgba(31, 58, 46, 0.2);
  }

  /* ============ FOOTER ============ */
  footer {
    background: var(--black);
    color: rgba(245, 241, 232, 0.7);
    padding: 5rem 0 2rem;
  }
  .footer-grid {
    display: grid;
    grid-template-columns: 2fr 1fr 1fr 1fr;
    gap: 3rem;
    margin-bottom: 3rem;
    padding-bottom: 3rem;
    border-bottom: 1px solid rgba(245, 241, 232, 0.1);
  }
  .footer-brand .logo { color: var(--cream); margin-bottom: 1rem; display: inline-block; }
  .footer-brand .logo span { color: var(--green-sage); }
  .footer-brand p {
    font-size: 0.9rem;
    line-height: 1.7;
    max-width: 320px;
    margin-bottom: 1.5rem;
  }
  .footer-social { display: flex; gap: 0.75rem; }
  .footer-social a {
    width: 40px; height: 40px;
    border: 1px solid rgba(245, 241, 232, 0.2);
    border-radius: 50%;
    display: flex; align-items: center; justify-content: center;
    transition: all 0.3s;
    font-size: 1.1rem;
  }
  .footer-social a:hover {
    background: var(--green-sage);
    color: var(--green-dark);
    border-color: var(--green-sage);
  }
  .footer-col h4 {
    font-family: 'Inter', sans-serif;
    font-size: 0.8rem;
    letter-spacing: 0.2em;
    text-transform: uppercase;
    color: var(--cream);
    margin-bottom: 1.5rem;
    font-weight: 600;
  }
  .footer-col ul { list-style: none; }
  .footer-col ul li { margin-bottom: 0.75rem; }
  .footer-col ul a {
    font-size: 0.9rem;
    transition: color 0.3s;
  }
  .footer-col ul a:hover { color: var(--green-sage); }
  .footer-bottom {
    display: flex; justify-content: space-between; align-items: center;
    font-size: 0.8rem;
    flex-wrap: wrap;
    gap: 1rem;
  }

  /* ============ ANIMATIONS ============ */
  .reveal {
    opacity: 0;
    transform: translateY(30px);
    transition: opacity 0.8s ease, transform 0.8s ease;
  }
  .reveal.visible { opacity: 1; transform: translateY(0); }
  .reveal-delay-1 { transition-delay: 0.1s; }
  .reveal-delay-2 { transition-delay: 0.2s; }
  .reveal-delay-3 { transition-delay: 0.3s; }

  /* ============ RESPONSIVE ============ */
  @media (max-width: 1024px) {
    .pricing-grid { grid-template-columns: repeat(2, 1fr); }
    .price-card.featured { transform: scale(1); }
    .price-card.featured:hover { transform: translateY(-6px); }
    .why-grid { grid-template-columns: repeat(2, 1fr); }
    .footer-grid { grid-template-columns: 1fr 1fr; }
  }
  @media (max-width: 768px) {
    .container { padding: 0 1.5rem; }
    section { padding: 5rem 0; }
    .nav-links, .nav-cta { display: none; }
    .burger { display: flex; }
    .nav-links.active {
      display: flex;
      position: absolute;
      top: 100%; left: 0; right: 0;
      background: var(--cream);
      flex-direction: column;
      padding: 2rem;
      gap: 1.5rem;
      box-shadow: 0 10px 30px rgba(0,0,0,0.1);
    }
    .hero { padding: 7rem 0 4rem; }
    .stats-grid { grid-template-columns: 1fr; gap: 2rem; }
    .stat-divider { display: none; }
    .about-grid, .contact-grid { grid-template-columns: 1fr; gap: 3rem; }
    .about-image { max-width: 400px; margin: 0 auto; }
    .portfolio-grid { grid-template-columns: 1fr; }
    .pricing-grid { grid-template-columns: 1fr; }
    .why-grid { grid-template-columns: 1fr; }
    .form-row { grid-template-columns: 1fr; }
    .contact-form { padding: 2rem; }
    .footer-grid { grid-template-columns: 1fr; gap: 2rem; }
    .footer-bottom { flex-direction: column; text-align: center; }
    .about-features { grid-template-columns: 1fr; }
  }
</style>
</head>
<body>

<!-- ============ NAVIGATION ============ -->
<nav class="nav" id="nav">
  <div class="container nav-inner">
    <a href="#" class="logo">ALI<span>.</span></a>
    <ul class="nav-links" id="navLinks">
      <li><a href="#about">À propos</a></li>
      <li><a href="#portfolio">Portfolio</a></li>
      <li><a href="#pricing">Offres</a></li>
      <li><a href="#why">Pourquoi moi</a></li>
      <li><a href="#contact">Contact</a></li>
    </ul>
    <a href="#contact" class="nav-cta">Me contacter</a>
    <div class="burger" id="burger">
      <span></span><span></span><span></span>
    </div>
  </div>
</nav>

<!-- ============ HERO ============ -->
<section class="hero">
  <div class="hero-bg"></div>
  <div class="container">
    <div class="hero-content">
      <div class="hero-eyebrow">Créateur de sites web pour restaurants</div>
      <h1>Votre restaurant mérite une <em>vitrine</em> à sa hauteur.</h1>
      <p class="hero-subtitle">Je crée des sites web élégants et modernes pour les restaurants qui souhaitent développer leur visibilité et attirer de nouveaux clients.</p>
      <div class="hero-buttons">
        <a href="#pricing" class="btn btn-primary">Découvrir les offres <span class="btn-arrow">→</span></a>
        <a href="#contact" class="btn btn-outline">Me contacter</a>
      </div>
    </div>
  </div>
  <div class="hero-scroll">Défiler</div>
</section>

<!-- ============ STATS ============ -->
<section class="stats">
  <div class="container">
    <div class="stats-grid">
      <div class="stat-item reveal">
        <div class="stat-number">2</div>
        <div class="stat-label">Années d'expérience</div>
      </div>
      <div class="stat-divider"></div>
      <div class="stat-item reveal reveal-delay-1">
        <div class="stat-number">6</div>
        <div class="stat-label">Clients satisfaits</div>
      </div>
      <div class="stat-divider"></div>
      <div class="stat-item reveal reveal-delay-2">
        <div class="stat-number">100%</div>
        <div class="stat-label">Projets personnalisés</div>
      </div>
    </div>
  </div>
</section>

<!-- ============ ABOUT ============ -->
<section class="about" id="about">
  <div class="container">
    <div class="about-grid">
      <div class="about-image reveal">
        <img src="https://images.unsplash.com/photo-1559339352-11d035aa65de?w=800&q=80" alt="Ambiance de restaurant">
      </div>
      <div class="about-content reveal reveal-delay-1">
        <span class="eyebrow">Qui suis-je ?</span>
        <h2>Un créateur passionné par la restauration et le digital.</h2>
        <p class="about-text">Je m'appelle Manu, j'ai 16 ans et je suis créateur de sites web depuis 2 ans. Je développe mon activité en parallèle de mes études, avec une véritable passion pour la création digitale. Je propose aux restaurateurs des sites web modernes et accessibles pour mettre en valeur leur établissement et faciliter la découverte de leur restaurant.</p>
        <div class="about-features">
          <div class="about-feature">
            <div class="about-feature-icon">✦</div>
            <div class="about-feature-text">2 ans d'expérience</div>
          </div>
          <div class="about-feature">
            <div class="about-feature-icon">✦</div>
            <div class="about-feature-text">6 clients satisfaits</div>
          </div>
          <div class="about-feature">
            <div class="about-feature-icon">✦</div>
            <div class="about-feature-text">Tarifs accessibles</div>
          </div>
          <div class="about-feature">
            <div class="about-feature-icon">✦</div>
            <div class="about-feature-text">Accompagnement personnalisé</div>
          </div>
        </div>
      </div>
    </div>
  </div>
</section>

<!-- ============ PORTFOLIO ============ -->
<section class="portfolio" id="portfolio">
  <div class="container">
    <div class="section-header reveal">
      <span class="eyebrow">Portfolio</span>
      <h2>Des univers culinaires mis en valeur avec élégance.</h2>
      <p>Découvrez quatre démonstrations de sites web conçus pour différents types d'établissements. Chaque projet est une occasion de créer une identité digitale unique.</p>
    </div>
    <div class="portfolio-grid">

      <!-- Démonstration 1 : Gastronomique -->
      <div class="portfolio-card reveal">
        <div class="portfolio-image">
          <img src="https://images.unsplash.com/photo-1577219491135-ce391730fb2c?w=1000&q=80" alt="Restaurant gastronomique">
          <span class="portfolio-badge">Démonstration</span>
        </div>
        <div class="portfolio-content">
          <div class="portfolio-category">Restaurant gastronomique</div>
          <h3 class="portfolio-title">L'Écrin — Table d'exception</h3>
          <p class="portfolio-desc">Un site épuré et raffiné qui reflète l'excellence culinaire. Typographie soignée, photographies en pleine page, navigation fluide.</p>
          <div class="portfolio-preview">
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1414235077428-338989a2e8c0?w=400&q=80" alt="Aperçu accueil"></div>
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1551218808-94e220e084d2?w=400&q=80" alt="Aperçu carte"></div>
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1559339352-11d035aa65de?w=400&q=80" alt="Aperçu intérieur"></div>
          </div>
          <div class="portfolio-tags">
            <span class="portfolio-tag">Accueil immersif</span>
            <span class="portfolio-tag">Carte détaillée</span>
            <span class="portfolio-tag">Réservation</span>
          </div>
        </div>
      </div>

      <!-- Démonstration 2 : Pizzeria -->
      <div class="portfolio-card reveal reveal-delay-1">
        <div class="portfolio-image">
          <img src="https://images.unsplash.com/photo-1513104890138-7c749659a591?w=1000&q=80" alt="Pizzeria traditionnelle">
          <span class="portfolio-badge">Démonstration</span>
        </div>
        <div class="portfolio-content">
          <div class="portfolio-category">Pizzeria traditionnelle</div>
          <h3 class="portfolio-title">Forno — Pizza au feu de bois</h3>
          <p class="portfolio-desc">Une ambiance chaleureuse et authentique. Mise en avant des pizzas signatures, du four traditionnel et de l'histoire de la maison.</p>
          <div class="portfolio-preview">
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1565299624946-b28f40a0ae38?w=400&q=80" alt="Aperçu accueil"></div>
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1571407970349-bc81e7e96d47?w=400&q=80" alt="Aperçu carte"></div>
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?w=400&q=80" alt="Aperçu pizzas"></div>
          </div>
          <div class="portfolio-tags">
            <span class="portfolio-tag">Menu illustré</span>
            <span class="portfolio-tag">Commande en ligne</span>
            <span class="portfolio-tag">Galerie</span>
          </div>
        </div>
      </div>

      <!-- Démonstration 3 : Italien -->
      <div class="portfolio-card reveal">
        <div class="portfolio-image">
          <img src="https://images.unsplash.com/photo-1555396273-367ea4eb4db5?w=1000&q=80" alt="Restaurant italien">
          <span class="portfolio-badge">Démonstration</span>
        </div>
        <div class="portfolio-content">
          <div class="portfolio-category">Restaurant italien</div>
          <h3 class="portfolio-title">Trattoria — Saveurs d'Italie</h3>
          <p class="portfolio-desc">Un site qui évoque les trattorias authentiques. Couleurs chaudes, typographie italienne, présentation des pâtes fraîches et des vins.</p>
          <div class="portfolio-preview">
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1551183053-bf91a1d81141?w=400&q=80" alt="Aperçu accueil"></div>
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1473093295043-cdd812d0e601?w=400&q=80" alt="Aperçu carte"></div>
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1551024506-0bccd828d307?w=400&q=80" alt="Aperçu desserts"></div>
          </div>
          <div class="portfolio-tags">
            <span class="portfolio-tag">Carte des vins</span>
            <span class="portfolio-tag">Spécialités</span>
            <span class="portfolio-tag">Ambiance</span>
          </div>
        </div>
      </div>

      <!-- Démonstration 4 : Café brunch -->
      <div class="portfolio-card reveal reveal-delay-1">
        <div class="portfolio-image">
          <img src="https://images.unsplash.com/photo-1554118811-1e0d58224f24?w=1000&q=80" alt="Café et brunch">
          <span class="portfolio-badge">Démonstration</span>
        </div>
        <div class="portfolio-content">
          <div class="portfolio-category">Café & brunch</div>
          <h3 class="portfolio-title">Maison Matin — Café de quartier</h3>
          <p class="portfolio-desc">Un site doux et lumineux pour un lieu de vie. Mise en avant du brunch du week-end, des pâtisseries maison et de l'ambiance cosy.</p>
          <div class="portfolio-preview">
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1509042239860-f550ce710b93?w=400&q=80" alt="Aperçu accueil"></div>
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1495474472287-4d71bcdd2085?w=400&q=80" alt="Aperçu carte"></div>
            <div class="preview-item"><img src="https://images.unsplash.com/photo-1484723091739-30a097e8f929?w=400&q=80" alt="Aperçu brunch"></div>
          </div>
          <div class="portfolio-tags">
            <span class="portfolio-tag">Brunch du weekend</span>
            <span class="portfolio-tag">Pâtisseries</span>
            <span class="portfolio-tag">Horaires</span>
          </div>
        </div>
      </div>

    </div>
  </div>
</section>

<!-- ============ PRICING ============ -->
<section class="pricing" id="pricing">
  <div class="container">
    <div class="section-header reveal">
      <span class="eyebrow">Offres & tarifs</span>
      <h2>Des formules claires, adaptées à chaque établissement.</h2>
      <p>Choisissez l'offre qui correspond le mieux à vos besoins. Tous les prix sont transparents, sans mauvaise surprise.</p>
    </div>
    <div class="pricing-grid">

      <!-- START -->
      <div class="price-card reveal">
        <div class="price-name">START</div>
        <div class="price-desc">L'essentiel pour être présent en ligne.</div>
        <div class="price-amount"><span class="currency">€</span>24,99</div>
        <div class="price-period">Paiement unique</div>
        <ul class="price-features">
          <li>Site web simple</li>
          <li>Présentation du restaurant</li>
          <li>Design responsive</li>
          <li>Informations pratiques</li>
          <li>Mise en page professionnelle</li>
        </ul>
        <a href="#contact" class="price-btn">Choisir cette offre</a>
      </div>

      <!-- PRO -->
      <div class="price-card reveal reveal-delay-1">
        <div class="price-name">PRO</div>
        <div class="price-desc">Pour mettre en valeur votre carte et votre univers.</div>
        <div class="price-amount"><span class="currency">€</span>54,99</div>
        <div class="price-period">Paiement unique</div>
        <ul class="price-features">
          <li>Toutes les fonctionnalités START</li>
          <li>Présentation détaillée du restaurant</li>
          <li>Présentation de la carte</li>
          <li>Galerie de photographies</li>
          <li>Horaires et coordonnées</li>
        </ul>
        <a href="#contact" class="price-btn">Choisir cette offre</a>
      </div>

      <!-- PREMIUM -->
      <div class="price-card featured reveal reveal-delay-2">
        <div class="price-badge">★ Recommandé</div>
        <div class="price-name">PREMIUM</div>
        <div class="price-desc">L'offre complète pour un site qui convertit.</div>
        <div class="price-amount"><span class="currency">€</span>99,99</div>
        <div class="price-period">Paiement unique</div>
        <ul class="price-features">
          <li>Toutes les fonctionnalités PRO</li>
          <li>Design personnalisé</li>
          <li>Carte du restaurant plus détaillée</li>
          <li>Galerie photographique avancée</li>
          <li>Présentation des spécialités</li>
          <li>Boutons de réservation ou de contact</li>
        </ul>
        <a href="#contact" class="price-btn">Choisir cette offre</a>
      </div>

      <!-- ELITE -->
      <div class="price-card reveal reveal-delay-3">
        <div class="price-name">ELITE</div>
        <div class="price-desc">Le haut de gamme, sans compromis.</div>
        <div class="price-amount"><span class="currency">€</span>129,99</div>
        <div class="price-period">Paiement unique</div>
        <ul class="price-features">
          <li>Toutes les fonctionnalités PREMIUM</li>
          <li>Personnalisation avancée</li>
          <li>Design haut de gamme</li>
          <li>Sections supplémentaires</li>
          <li>Accompagnement personnalisé</li>
          <li>Ajustements convenus avant livraison</li>
        </ul>
        <a href="#contact" class="price-btn">Choisir cette offre</a>
      </div>

    </div>
  </div>
</section>

<!-- ============ WHY ============ -->
<section class="why" id="why">
  <div class="container">
    <div class="section-header reveal">
      <span class="eyebrow" style="color: var(--green-sage-light);">Pourquoi choisir Manu ?</span>
      <h2>Un accompagnement pensé pour les restaurateurs.</h2>
      <p>Parce qu'un restaurant mérite bien plus qu'une simple page web, je m'engage à créer une véritable expérience digitale à votre image.</p>
    </div>
    <div class="why-grid">
      <div class="why-card reveal">
        <div class="why-icon">€</div>
        <h3>Des tarifs accessibles</h3>
        <p>Des formules claires et honnêtes, pensées pour s'adapter au budget de chaque établissement, du petit café au restaurant gastronomique.</p>
      </div>
      <div class="why-card reveal reveal-delay-1">
        <div class="why-icon">✦</div>
        <h3>Un design moderne</h3>
        <p>Des interfaces élégantes, inspirées des plus belles tables, qui reflètent le standing de votre établissement et captivent vos visiteurs.</p>
      </div>
      <div class="why-card reveal reveal-delay-2">
        <div class="why-icon">◈</div>
        <h3>Une présentation valorisante</h3>
        <p>Votre carte, vos plats signatures, votre histoire : chaque élément est mis en scène pour donner envie à vos futurs clients de pousser la porte.</p>
      </div>
      <div class="why-card reveal reveal-delay-3">
        <div class="why-icon">♡</div>
        <h3>Un accompagnement personnalisé</h3>
        <p>Un échange humain, à l'écoute de vos besoins. Je vous accompagne de la conception à la livraison, avec des conseils adaptés à votre activité.</p>
      </div>
    </div>
  </div>
</section>

<!-- ============ CONTACT ============ -->
<section class="contact" id="contact">
  <div class="container">
    <div class="contact-grid">
      <div class="contact-info reveal">
        <span class="eyebrow">Contact</span>
        <h2>Donnons à votre restaurant la visibilité qu'il mérite.</h2>
        <p>Vous souhaitez présenter votre restaurant sur internet avec un site professionnel ? Parlons de votre projet !</p>
        <div class="contact-methods">
          <div class="contact-method">
            <div class="contact-method-icon">✉</div>
            <div>
              <div class="contact-method-label">E-mail</div>
              <a href="mailto:tyslag3@gmail.com" class="contact-method-value" style="color: var(--green-dark);">tyslag3@gmail.com</a>
            </div>
          </div>
          <div class="contact-method">
            <div class="contact-method-icon">◉</div>
            <div>
              <div class="contact-method-label">Instagram</div>
              <a href="https://instagram.com/ali.websitess" target="_blank" rel="noopener noreferrer" class="contact-method-value" style="color: var(--green-dark);">@ali.websitess</a>
            </div>
          </div>
          <div class="contact-method">
            <div class="contact-method-icon">◷</div>
            <div>
              <div class="contact-method-label">Réponse</div>
              <div class="contact-method-value">Sous 24 à 48h</div>
            </div>
          </div>
        </div>
      </div>

      <form class="contact-form reveal reveal-delay-1" id="contactForm">
        <div class="form-row">
          <div class="form-group">
            <label for="restaurant">Nom du restaurant</label>
            <input type="text" id="restaurant" name="restaurant" required>
          </div>
          <div class="form-group">
            <label for="responsable">Nom du responsable</label>
            <input type="text" id="responsable" name="responsable" required>
          </div>
        </div>
        <div class="form-row">
          <div class="form-group">
            <label for="email">Adresse e-mail</label>
            <input type="email" id="email" name="email" required>
          </div>
          <div class="form-group">
            <label for="offre">Offre souhaitée</label>
            <select id="offre" name="offre" required>
              <option value="">Sélectionner une offre</option>
              <option value="start">START — 24,99 €</option>
              <option value="pro">PRO — 54,99 €</option>
              <option value="premium">PREMIUM — 99,99 €</option>
              <option value="elite">ELITE — 129,99 €</option>
            </select>
          </div>
        </div>
        <div class="form-group">
          <label for="projet">Description du projet</label>
          <textarea id="projet" name="projet" placeholder="Parlez-moi de votre restaurant, de vos envies, de votre style..." required></textarea>
        </div>
        <button type="submit" class="form-submit">Envoyer ma demande →</button>
      </form>
    </div>
  </div>
</section>

<!-- ============ FOOTER ============ -->
<footer>
  <div class="container">
    <div class="footer-grid">
      <div class="footer-brand">
        <a href="#" class="logo">ALI<span>.</span></a>
        <p>Création de sites web élégants et modernes pour les restaurants qui souhaitent développer leur visibilité et attirer de nouveaux clients.</p>
        <div class="footer-social">
          <a href="https://instagram.com/ali.websitess" target="_blank" rel="noopener noreferrer" aria-label="Instagram">◉</a>
          <a href="mailto:tyslag3@gmail.com" aria-label="E-mail">✉</a>
        </div>
      </div>
      <div class="footer-col">
        <h4>Navigation</h4>
        <ul>
          <li><a href="#about">À propos</a></li>
          <li><a href="#portfolio">Portfolio</a></li>
          <li><a href="#pricing">Offres</a></li>
          <li><a href="#why">Pourquoi moi</a></li>
          <li><a href="#contact">Contact</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Offres</h4>
        <ul>
          <li><a href="#pricing">START — 24,99 €</a></li>
          <li><a href="#pricing">PRO — 54,99 €</a></li>
          <li><a href="#pricing">PREMIUM — 99,99 €</a></li>
          <li><a href="#pricing">ELITE — 129,99 €</a></li>
        </ul>
      </div>
      <div class="footer-col">
        <h4>Légal</h4>
        <ul>
          <li><a href="#">Mentions légales</a></li>
          <li><a href="#">Politique de confidentialité</a></li>
          <li><a href="#">Conditions générales</a></li>
        </ul>
      </div>
    </div>
    <div class="footer-bottom">
      <div>© 2026 ALI — Tous droits réservés.</div>
      <div>Créé avec passion par Manu.</div>
    </div>
  </div>
</footer>

<script>
  // ============ NAVIGATION SCROLL ============
  const nav = document.getElementById('nav');
  window.addEventListener('scroll', () => {
    if (window.scrollY > 50) nav.classList.add('scrolled');
    else nav.classList.remove('scrolled');
  });

  // ============ BURGER MENU ============
  const burger = document.getElementById('burger');
  const navLinks = document.getElementById('navLinks');
  burger.addEventListener('click', () => {
    navLinks.classList.toggle('active');
  });
  document.querySelectorAll('.nav-links a').forEach(link => {
    link.addEventListener('click', () => navLinks.classList.remove('active'));
  });

  // ============ REVEAL ON SCROLL ============
  const observer = new IntersectionObserver((entries) => {
    entries.forEach(entry => {
      if (entry.isIntersecting) {
        entry.target.classList.add('visible');
      }
    });
  }, { threshold: 0.1, rootMargin: '0px 0px -50px 0px' });
  document.querySelectorAll('.reveal').forEach(el => observer.observe(el));

  // ============ FORM HANDLING ============
  const form = document.getElementById('contactForm');
  form.addEventListener('submit', (e) => {
    e.preventDefault();
    const formData = new FormData(form);
    const data = Object.fromEntries(formData.entries());
    console.log('Données du formulaire :', data);
    const btn = form.querySelector('.form-submit');
    const originalText = btn.textContent;
    btn.textContent = '✓ Demande envoyée !';
    btn.style.background = 'var(--green-sage)';
    setTimeout(() => {
      btn.textContent = originalText;
      btn.style.background = '';
      form.reset();
    }, 3000);
  });

  // ============ SMOOTH SCROLL OFFSET ============
  document.querySelectorAll('a[href^="#"]').forEach(anchor => {
    anchor.addEventListener('click', function(e) {
      const href = this.getAttribute('href');
      if (href === '#') return;
      const target = document.querySelector(href);
      if (target) {
        e.preventDefault();
        const offset = 80;
        const top = target.getBoundingClientRect().top + window.scrollY - offset;
        window.scrollTo({ top, behavior: 'smooth' });
      }
    });
  });
</script>

</body>
</html>
