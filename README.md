
<!DOCTYPE html>
<html lang="fr">
<head>
<meta charset="utf-8">
<meta name="viewport" content="width=device-width, initial-scale=1">
<title>GUEI Joël Mardochée, portfolio cybersécurité</title>
<link href="https://fonts.googleapis.com/css2?family=Sora:wght@400;600;700&display=swap" rel="stylesheet">
<style>
:root{color-scheme:light;--bg:#f3f6fb;--card:#fff;--text:#14213d;--muted:#52607a;--blue:#1d4ed8;--line:#d5ddeb;--hero:#10234a}
@media (prefers-color-scheme:dark){:root{color-scheme:dark;--bg:#0d1526;--card:#15213a;--text:#eaf0fb;--muted:#a9b6d0;--blue:#7ea6ff;--line:#2a3a5c;--hero:#162a55}}
*{box-sizing:border-box;margin:0;padding:0}
html{scroll-behavior:smooth}
body{font-family:Sora,system-ui,sans-serif;background:var(--bg);color:var(--text);line-height:1.65}
.wrap{max-width:920px;margin:auto;padding:0 22px}
header{background:var(--hero);color:#fff;padding:22px 0 72px}
nav{display:flex;gap:22px;flex-wrap:wrap;justify-content:flex-end}
nav a{color:#fff;text-decoration:none;font-size:.9rem}
nav a:hover{text-decoration:underline}
h1{font-size:clamp(2.1rem,7vw,3.8rem);line-height:1.15;margin:56px 0 18px}
header p{max-width:52ch;color:#d5e0fa}
.btn{display:inline-block;margin-top:28px;padding:12px 22px;border-radius:8px;background:#fff;color:#10234a;font-weight:600;text-decoration:none}
section{padding:52px 0;border-bottom:1px solid var(--line)}
h2{font-size:1.5rem;margin-bottom:20px}
.skills{display:flex;flex-wrap:wrap;gap:10px;list-style:none}
.skills li{border:1px solid var(--line);background:var(--card);padding:8px 16px;border-radius:30px}
article{background:var(--card);border:1px solid var(--line);border-left:5px solid var(--blue);border-radius:8px;padding:20px;margin-bottom:14px}
article h3{font-size:1.1rem}
article p,.note{color:var(--muted)}
.status{font-size:.85rem;color:var(--blue);font-weight:600}
a{color:var(--blue)}
a:focus-visible{outline:3px solid #f5b700;outline-offset:3px}
footer{padding:28px 0;font-size:.85rem}
</style>
</head>
<body>
<header>
  <div class="wrap">
    <nav><a href="#competences">Compétences</a><a href="#projets">Projets</a><a href="#certifications">Certifications</a><a href="#contact">Contact</a></nav>
    <h1>GUEI Joël<br>Mardochée</h1>
    <p>Étudiant en Master 1 en Côte d’Ivoire, je me forme à la cybersécurité.</p>
    <a class="btn" href="#projets">Voir mes projets</a>
  </div>
</header>
<main class="wrap">
  <section id="competences">
    <h2>Compétences en apprentissage</h2>
    <ul class="skills"><li>Linux</li><li>Réseaux</li><li>SQL</li><li>Python</li></ul>
  </section>
  <section id="projets">
    <h2>Projets</h2>
    <article>
      <h3>Serveur de fichiers Linux</h3>
      <p>Serveur pour une petite entreprise : utilisateurs, permissions et sauvegarde.</p>
      <span class="status">À compléter</span>
    </article>
    <article>
      <h3>Supervision avec Wazuh</h3>
      <p>Plateforme de supervision et de détection des menaces.</p>
      <span class="status">À venir</span>
    </article>
  </section>
  <section id="certifications">
    <h2>Certifications en préparation</h2>
    <ul class="skills"><li>CompTIA Security+</li><li>Fortinet FortiGate</li></ul>
  </section>
  <section id="contact">
    <h2>Contact</h2>
    <p>Retrouvez mon travail sur <a href="https://github.com/Joelguei154">GitHub</a>.</p>
  </section>
</main>
<footer class="wrap note">© 2026 GUEI Joël Mardochée</footer>
</body>
</html>
