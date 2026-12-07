<!DOCTYPE html>
<html lang="es">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Herramientas Multimedia</title>
<link rel="preconnect" href="https://fonts.googleapis.com">
<link href="https://fonts.googleapis.com/css2?family=Bricolage+Grotesque:opsz,wght@12..96,500;600;700;800&family=Inter:wght@400;500;600&display=swap" rel="stylesheet">
<style>
  :root{
    --font-titulos: 'Bricolage Grotesque', 'Segoe UI', sans-serif;
    --bg: #F7F9FC;
    --bg-alt: #FFFFFF;
    --panel: #FFFFFF;
    --accent: #2F6FED;
    --accent-2: #1CC29F;
    --text: #14213D;
    --text-dim: #6B7A99;
    --line: #E3E8F1;
    --header-bg: rgba(255, 255, 255, 0.92);

    /* Paleta ampliada */
    --azul: #7A5AF8;
    --azul-soft: #EFEAFF;
    --coral: #FF5C7A;
    --coral-soft: #FFE8ED;
    --ambar: #FFA51F;
    --ambar-soft: #FFF1DC;
    --menta: #12B886;
    --menta-soft: #DFF7EE;
    --cielo: #2F6FED;
    --cielo-soft: #E4EDFF;
    --violeta: #7A5AF8;
    --violeta-soft: #EFEAFF;
  }

  /* ---------- PALETA MODO OSCURO ---------- */
  body.dark-mode {
    --bg: #0F172A;
    --bg-alt: #1E293B;
    --panel: #1E293B;
    --accent: #3B82F6;
    --accent-2: #10B981;
    --text: #F8FAFC;
    --text-dim: #94A3B8;
    --line: #334155;
    --header-bg: rgba(15, 23, 42, 0.92);

    /* Variaciones suaves adaptadas a fondo oscuro */
    --azul-soft: rgba(122, 90, 248, 0.2);
    --coral-soft: rgba(255, 92, 122, 0.2);
    --ambar-soft: rgba(255, 165, 31, 0.2);
    --menta-soft: rgba(18, 184, 134, 0.2);
    --cielo-soft: rgba(47, 111, 237, 0.2);
    --violeta-soft: rgba(122, 90, 248, 0.2);
  }

  *{ box-sizing:border-box; margin:0; padding:0; }

  html{ scroll-behavior: smooth; }

  body{
    background:
      radial-gradient(900px 500px at 8% -5%, var(--azul-soft) 0%, transparent 60%),
      radial-gradient(800px 500px at 95% 5%, var(--menta-soft) 0%, transparent 55%),
      radial-gradient(700px 500px at 50% 100%, var(--ambar-soft) 0%, transparent 60%),
      var(--bg);
    background-attachment: fixed;
    color: var(--text);
    font-family: 'Inter', sans-serif;
    line-height: 1.6;
    transition: background-color 0.3s ease, color 0.3s ease;
  }

  h1, h2, h3, h4, .logo-mark, .logo-text{
    font-family: var(--font-titulos);
  }

  a{ color: inherit; }

  /* ---------- HEADER / LOGO ---------- */
  header{
    padding: 24px 6vw;
    display: flex;
    align-items: center;
    justify-content: space-between;
    border-bottom: 3px solid transparent;
    border-image: linear-gradient(90deg, var(--violeta), var(--cielo), var(--menta), var(--ambar), var(--coral)) 1;
    position: sticky;
    top: 0;
    background: var(--header-bg);
    backdrop-filter: blur(8px);
    z-index: 10;
    transition: background 0.3s ease;
  }

  .logo{
    display: flex;
    align-items: center;
    gap: 14px;
  }

  .logo-mark{
    width: 50px;
    height: 50px;
    border-radius: 12px;
    overflow: hidden;
    flex-shrink: 0;
    padding: 2px;
  }

  .logo-mark img{
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 10px;
  }

  .logo-text{
    font-weight: 700;
    font-size: 1.2rem;
    letter-spacing: 0.02em;
  }

  .logo-text span{
    display: block;
    font-family: 'Inter', sans-serif;
    font-weight: 600;
    font-size: 0.75rem;
    color: var(--violeta);
  }

  nav{
    display: flex;
    align-items: center;
    gap: 20px;
  }

  nav ul{
    list-style: none;
    display: flex;
    gap: 20px;
    font-size: 0.92rem;
  }

  nav a{
    text-decoration: none;
    color: var(--text-dim);
    transition: color 0.2s ease, background 0.2s ease;
    padding: 6px 12px;
    border-radius: 999px;
  }
  nav li:nth-child(1) a:hover{ color: var(--violeta); background: var(--violeta-soft); }
  nav li:nth-child(2) a:hover{ color: var(--cielo);   background: var(--cielo-soft); }
  nav li:nth-child(3) a:hover{ color: var(--menta);   background: var(--menta-soft); }

  /* BOTÓN MODO OSCURO */
  .dark-mode-toggle {
    background: var(--bg-alt);
    border: 1px solid var(--line);
    color: var(--text);
    padding: 8px 14px;
    border-radius: 999px;
    cursor: pointer;
    font-size: 0.85rem;
    font-weight: 600;
    display: flex;
    align-items: center;
    gap: 6px;
    transition: all 0.2s ease;
  }

  .dark-mode-toggle:hover {
    border-color: var(--azul);
    background: var(--azul-soft);
  }

  /* ---------- HERO / BIENVENIDA ---------- */
  .hero{
    padding: 80px 6vw 60px;
    max-width: 900px;
  }

  .hero .eyebrow-shape, .eyebrow-shape{
    width: 120px;
    height: 6px;
    background: linear-gradient(90deg, var(--violeta), var(--cielo), var(--menta), var(--ambar), var(--coral));
    margin-bottom: 24px;
    border-radius: 3px;
  }

  #inicio h1{
    font-size: clamp(2.1rem, 5vw, 3.4rem);
    font-weight: 700;
    line-height: 1.15;
    margin-bottom: 20px;
    background: linear-gradient(100deg, var(--violeta), var(--cielo) 45%, var(--menta));
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
  }

  #inicio{
    color: var(--text-dim);
    font-size: 1.05rem;
  }

  /* ---------- SECCIONES GENERALES ---------- */
  section{
    padding: 60px 6vw;
    border-bottom: 1px solid var(--line);
  }

  section:last-of-type{ border-bottom: none; }

  .section-head{
    display: flex;
    align-items: baseline;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 12px;
    margin-bottom: 36px;
  }

  .section-head h2{
    font-size: 1.7rem;
    font-weight: 700;
    padding-left: 14px;
    border-left: 6px solid var(--azul);
    line-height: 1.2;
  }

  #Unidades .section-head h2{ border-color: var(--azul); }

  .section-head p{
    color: var(--text-dim);
    font-size: 0.92rem;
  }

  /* ---------- MATERIAS ---------- */
  .subject-grid{
    display: grid;
    grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
    gap: 18px;
  }

  .subject-card{
    position: relative;
    background: var(--panel);
    border: 1px solid var(--line);
    border-radius: 14px;
    padding: 26px 22px 22px;
    cursor: pointer;
    overflow: hidden;
    transition: border-color 0.2s ease, box-shadow 0.2s ease, transform 0.2s ease, background 0.3s ease;
    box-shadow: 0 2px 10px rgba(0,0,0,0.1);
    margin:10px;
  }

  .subject-card::before{
    content: "";
    position: absolute;
    top: 0; left: 0; right: 0;
    height: 6px;
    background: var(--c);
  }

  .subject-card:hover{
    border-color: var(--c);
    box-shadow: 0 10px 26px var(--c-shadow);
    transform: translateY(-3px);
  }

  .subject-card .tag{
    display: inline-block;
    color: var(--c);
    background: var(--c-soft);
    padding: 3px 12px;
    border-radius: 999px;
    font-size: 0.75rem;
    font-weight: 600;
    margin-bottom: 10px;
  }

  .subject-card:nth-child(1){ --c: var(--azul); --c-soft: var(--azul-soft); --c-shadow: rgba(122,90,248,0.28); }
  .subject-card:nth-child(2){ --c: var(--menta);   --c-soft: var(--menta-soft);   --c-shadow: rgba(18,184,134,0.28); }
  .subject-card:nth-child(3){ --c: var(--ambar);   --c-soft: var(--ambar-soft);   --c-shadow: rgba(255,165,31,0.30); }

  .subject-card h3{ font-size: 1.05rem; margin-bottom: 6px; }
  .subject-card p{ color: var(--text-dim); font-size: 0.88rem; }

  /* ---------- FOOTER ---------- */
  footer{
    padding: 28px 6vw;
    border-top: 4px solid transparent;
    border-image: linear-gradient(90deg, var(--coral), var(--ambar), var(--menta), var(--cielo), var(--azul)) 1;
    background: var(--header-bg);
    color: var(--text-dim);
    font-size: 0.85rem;
    display: flex;
    justify-content: space-between;
    flex-wrap: wrap;
    gap: 10px;
    transition: background 0.3s ease;
  }

  @media (max-width: 640px){
    header{ flex-direction: column; align-items: flex-start; gap: 16px; }
    nav{ flex-direction: column; align-items: flex-start; width: 100%; }
    nav ul{ gap: 10px; flex-wrap: wrap; }
  }

  /* ---------- SPLASH DE INTRODUCCIÓN ---------- */
  #splash{
    position: fixed;
    inset: 0;
    background:
      radial-gradient(700px 500px at 20% 15%, var(--azul-soft) 0%, transparent 65%),
      radial-gradient(700px 500px at 80% 20%, var(--coral-soft) 0%, transparent 65%),
      radial-gradient(700px 500px at 50% 95%, var(--menta-soft) 0%, transparent 65%),
      var(--bg-alt);
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 22px;
    z-index: 1000;
    text-align: center;
    padding: 24px;
    animation: splash-fade 0.6s ease forwards;
    animation-delay: 4.4s;
  }

  #splash .splash-logo{
    width: 110px;
    height: 110px;
    border-radius: 24px;
    overflow: hidden;
    padding: 4px;
  }

  #splash .splash-logo img{
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 20px;
  }

  #splash h1{
    font-size: 1.6rem;
    font-weight: 700;
    background: linear-gradient(100deg, var(--azul), var(--coral) 55%, var(--ambar));
    -webkit-background-clip: text;
    background-clip: text;
    color: transparent;
  }

  #splash .splash-sub{
    color: var(--cielo);
    font-weight: 600;
    font-size: 0.85rem;
    letter-spacing: 0.03em;
  }

  #splash .splash-names{
    color: var(--text-dim);
    font-size: 0.85rem;
    max-width: 380px;
  }

  #splash .splash-names strong{
    display: block;
    color: var(--azul);
    font-weight: 500;
    margin-top: 4px;
  }

  /* SPLASH 2 */
  #splash-2{
    position: fixed;
    inset: 0;
    background:
      radial-gradient(700px 500px at 20% 15%, var(--azul-soft) 0%, transparent 65%),
      radial-gradient(700px 500px at 80% 20%, var(--coral-soft) 0%, transparent 65%),
      radial-gradient(700px 500px at 50% 95%, var(--menta-soft) 0%, transparent 65%),
      var(--bg-alt);
    flex-direction: column;
    align-items: center;
    justify-content: center;
    gap: 22px;
    z-index: 1000;
    text-align: center;
    padding: 24px;
    animation: splash-fade 0.6s ease forwards;
    animation-delay: 4.4s;
  }

  #splash-2 .splash-logo{
    width: 300px;
    border-radius: 24px;
    overflow: hidden;
    padding: 4px;
  }

  #splash-2 .splash-logo img{
    width: 100%;
    height: 100%;
    object-fit: cover;
    border-radius: 20px;
  }

  @keyframes splash-fade{
    to{
      opacity: 0;
      visibility: hidden;
      pointer-events: none;
    }
  }

  /* HIMNO */

.himno-ipn{
  position: relative;
}
  .estrofa p{ padding:10px 30px; }
  .estrofa h3{ padding:10px 0px; }

  /* ---------- GOOGLE TRANSLATE ---------- */
  /* Ocultar barra y widget de Google Translate */
  #google_translate_element{ display:none; }
  .goog-te-banner-frame.skiptranslate,
  iframe.VIpgJd-ZVi9od-ORHb-OEVmcd{ display:none !important; }
  body{ top:0 !important; }

  /* ---------- PÁGINAS / PESTAÑAS ---------- */
  .pagina{ display:none; }
  .pagina.activa{ display:block; }
  nav a.activo{ color: var(--violeta); background: var(--violeta-soft); }
  .logo{ cursor:pointer; }
  /* ---------- VIDEO DE FONDO EN 3.1 ---------- */
.con-video-fondo{
  position: relative;
  overflow: hidden;
}

.con-video-fondo .video-fondo{
  position: absolute;
  top: 0; left: 0;
  width: 100%;
  height: 100%;
  object-fit: cover;   /* el video cubre todo el recuadro */
  z-index: 0;
}

/* Capa oscura para que el texto se lea bien */
.con-video-fondo .video-overlay{
  position: absolute;
  inset: 0;
  background: rgba(15, 23, 42, 0.65);
  z-index: 1;
}

/* El contenido va por encima del video */
.con-video-fondo .contenido-sobre-video{
  position: relative;
  z-index: 2;
  color: #F8FAFC;
}

.con-video-fondo .contenido-sobre-video h3,
.con-video-fondo .contenido-sobre-video p{
  color: #F8FAFC;
}
/* ---------- IMAGEN DE FONDO EN 3.2 (se adapta al tema) ---------- */
.con-imagen-fondo{
  position: relative;
  overflow: hidden;
  background-image: url('imagenes/textura.png');
  background-size: cover;
  background-position: center;

  /* Modo claro */
  --overlay: rgba(255, 255, 255, 0.82);
  --texto-fondo: #14213D;
  --link-fondo: #2F6FED;
}

/* Modo oscuro */
body.dark-mode .con-imagen-fondo{
  --overlay: rgba(15, 23, 42, 0.75);
  --texto-fondo: #F8FAFC;
  --link-fondo: #7DD3FC;
}

.con-imagen-fondo::before{
  content: "";
  position: absolute;
  inset: 0;
  background: var(--overlay);
  z-index: 0;
  transition: background 0.3s ease;
}

.con-imagen-fondo summary,
.con-imagen-fondo .detalle-contenido{
  position: relative;
  z-index: 1;
}

.con-imagen-fondo summary,
.con-imagen-fondo .detalle-contenido,
.con-imagen-fondo .detalle-contenido h3,
.con-imagen-fondo .detalle-contenido p{
  color: var(--texto-fondo);
  transition: color 0.3s ease;
}

.con-imagen-fondo a{
  color: var(--link-fondo);
}

  /* ---------- CARRUSEL ALEATORIO (UNIDAD 3) ---------- */
  .ruleta{
    margin: 14px 0 22px;
    padding: 18px;
    border: 1px solid var(--line);
    border-radius: 14px;
    background: var(--bg-alt);
    cursor: default;
  }
  .ruleta-titulo{ font-family:var(--font-titulos); font-size:1.05rem; margin-bottom:12px; }
  .ruleta-viewport{
    position: relative;
    overflow: hidden;
    padding: 16px 0;
    border-radius: 12px;
    background: var(--bg);
    -webkit-mask-image: linear-gradient(90deg, transparent, #000 12%, #000 88%, transparent);
            mask-image: linear-gradient(90deg, transparent, #000 12%, #000 88%, transparent);
  }
  .ruleta-viewport::after{            /* marcador central */
    content:""; position:absolute; top:0; bottom:0; left:50%;
    width:3px; margin-left:-1.5px; background: var(--coral); z-index:2; border-radius:2px;
  }
  .ruleta-track{ display:flex; gap:16px; will-change: transform; }
  .ruleta-item{
    flex: 0 0 200px; height: 110px; padding: 8px;
    display:flex; flex-direction:column; align-items:center; justify-content:center; gap:4px;
    text-align:center; font-size:.85rem; font-weight:600; line-height:1.25;
    color: var(--text); background: var(--c-soft);
    border: 2px solid var(--c); border-radius: 12px;
    transition: transform .3s ease, box-shadow .3s ease;
  }
  .ruleta-item b{ font-family:var(--font-titulos); font-size:1.5rem; color: var(--c); }
  .ruleta-item.c1{ --c: var(--azul); --c-shadow: rgba(122,90,248,.35); --c-soft: var(--azul-soft); }
  .ruleta-item.c2{ --c: var(--menta); --c-shadow: rgba(18,184,134,.35); --c-soft: var(--menta-soft); }
  .ruleta-item.c3{ --c: var(--ambar); --c-shadow: rgba(255,165,31,.38); --c-soft: var(--ambar-soft); }
  .ruleta-item.ganador{ transform: scale(1.07); box-shadow: 0 0 0 4px var(--c), 0 10px 26px var(--c-shadow); }
  .ruleta-barra{ display:flex; align-items:center; flex-wrap:wrap; gap:14px; margin-top:14px; }
  .ruleta-btn{
    border:none; cursor:pointer; color:#fff; font-weight:700; font-size:.92rem;
    padding:10px 22px; border-radius:999px;
    background: linear-gradient(100deg, var(--violeta), var(--cielo));
    transition: transform .15s ease, opacity .2s ease;
  }
  .ruleta-btn:hover:not(:disabled){ transform: translateY(-2px); }
  .ruleta-btn:disabled{ opacity:.55; cursor:progress; }
  .ruleta-resultado{ color: var(--text-dim); font-size:.9rem; }
  .ruleta-sonido{
    border:1px solid var(--line); background: var(--bg); color: var(--text);
    cursor:pointer; font-weight:600; font-size:.85rem;
    padding:8px 14px; border-radius:999px;
    transition: border-color .2s ease, background .2s ease;
  }
  .ruleta-sonido:hover{ border-color: var(--violeta); background: var(--violeta-soft); }

  /* ---------- CONCLUSIONES Y BIBLIOGRAFÍA ---------- */
  .con-imagen-fondo .detalle-contenido ul,
  .con-imagen-fondo .detalle-contenido ol{ margin: 6px 0 14px 22px; }
  .con-imagen-fondo .detalle-contenido li{ color: var(--texto-fondo); margin-bottom: 8px; line-height: 1.55; }
  .biblio li{ padding-left: 6px; word-break: break-word; }
  .biblio a{ text-decoration: underline; }

  /* ---------- TÍTULOS ---------- */
  h1, h2{ letter-spacing: -0.02em; }
  h3, h4{ letter-spacing: -0.01em; }
  #inicio h1, #splash h1{ font-weight: 800; letter-spacing: -0.03em; }
  .section-head h2{ font-weight: 800; }

  /* ---------- TEMAS DE LA UNIDAD 3 (tarjetas) ---------- */
  .temas-lista{ display:grid; gap:14px; margin: 6px 0 18px; }
  .tema-card{
    display:flex; align-items:center; gap:16px; width:100%;
    text-align:left; font:inherit; cursor:pointer;
    padding:16px 20px; color:var(--text);
    background: var(--c-soft); border:2px solid var(--c); border-radius:12px;
    transition: transform .2s ease, box-shadow .2s ease;
  }
  .tema-card b{ font-family:var(--font-titulos); font-size:1.6rem; font-weight:800; color:var(--c); min-width:3ch; }
  .tema-card span{ flex:1; font-family:var(--font-titulos); font-weight:600; font-size:1.08rem; line-height:1.25; }
  .tema-card i{ font-style:normal; font-size:1.8rem; line-height:1; color:var(--c); }
  .tema-card:hover{ transform: translateY(-3px); box-shadow: 0 10px 26px var(--c-shadow); }
  .tema-card:focus-visible{ outline:3px solid var(--c); outline-offset:3px; }
  .tema-card.c1{ --c: var(--azul);  --c-soft: var(--azul-soft);  --c-shadow: rgba(122,90,248,.35); }
  .tema-card.c2{ --c: var(--menta); --c-soft: var(--menta-soft); --c-shadow: rgba(18,184,134,.35); }
  .tema-card.c3{ --c: var(--ambar); --c-soft: var(--ambar-soft); --c-shadow: rgba(255,165,31,.38); }
  .tema-card.c4{ --c: var(--coral); --c-soft: var(--coral-soft); --c-shadow: rgba(255,92,122,.35); }

  /* ---------- PANTALLA DE UN TEMA ---------- */
  .tema-pagina{ min-height: 80vh; }
  .tema-volver{
    border:1px solid var(--line); background: var(--bg-alt); color: var(--text);
    cursor:pointer; font:inherit; font-weight:600; font-size:.88rem;
    padding:8px 16px; border-radius:999px;
    transition: border-color .2s ease, background .2s ease;
  }
  .tema-volver:hover{ border-color: var(--violeta); background: var(--violeta-soft); }
  .tema-titulo{
    font-size: clamp(1.9rem, 4.6vw, 3rem); font-weight: 800; line-height: 1.1;
    letter-spacing: -0.03em; max-width: 24ch; margin: 22px 0 28px;
  }
  .con-video-fondo .contenido-sobre-video h2{ color:#F8FAFC; }
  .con-imagen-fondo .detalle-contenido h2{ color: var(--texto-fondo); }
</style>
</head>


<body>

<div id="splash">
  <div class="splash-logo"><img src="imagenes/logo.png" alt="Logo Herramientas Multimedia"></div>
  <div>
    <h1>Herramientas Multimedia</h1>
    <div class="splash-sub"> Bienvenido</div>
  </div>
  <div class="splash-names">
    Elaborado por
    <strong>Sánchez López María Fernanda</strong>
    <strong>Oscar Uriel Cardoso Méndez</strong>
  </div>
</div>

<div id="splash-2" style="display:none;">
  <div class="splash-logo"><img src="imagenes/da.png" alt="Logo Herramientas Multimedia"></div>
  <section id="inicio">
    <div class="eyebrow-shape"></div>
    <h1>Bienvenido al portal</h1>
    Encontrarás todo lo relacionado con Herramientas Multimedia, pensadas<br>
    para hacer tu vida estudiantil más fácil.
  </section>

</div>

<div id="main" style="display:none;">
<header>
  <div class="logo">
    <div class="logo-mark"><img src="imagenes/da.png" alt="Logo UPIICSA"></div>
    <div class="logo-text">
      HERRAMIENTAS MULTIMEDIA
      <span>UPIICSA</span>
    </div>
  </div>
  <nav>
    <ul>
      <li><a href="#Himno">Himno</a></li>
      <li><a href="#Unidades">Unidades</a></li>
      <li><a href="#Somos">Quiénes somos</a></li>
    </ul>
    <!-- Botón para alternar Modo Oscuro / Claro -->
    <button class="dark-mode-toggle" id="theme-toggle">
      <span id="theme-icon">🌙</span> <span id="theme-text">Oscuro</span>
    </button>
    <!-- Botón para traducir Español / Inglés -->
    <button class="dark-mode-toggle notranslate" id="lang-toggle">
      🌐 <span id="lang-text">Inglés</span>
    </button>
  </nav>
</header>

<section id="inicio" class="pagina activa">
  <div class="eyebrow-shape"></div>
  <h1>Comenzemos</h1>
  <section id="mv">
  <div class="section-head">
      <h2>Misión & Visión</h2>
  <p>Misión:<br>
     Crear una página web que facilite la vida académica de los<br>
    y organizado donde puedan encontrar herramientas,<br>
    ue les ayuden a mejorar su aprendizaje.<br>
<br>
    Visión:<br>
    Convertirnos en una plataforma web útil y confiable para,<br>
    estudiantes, capaz de adaptarse a sus diferentes necesidades<br>
    académicas y convertirse en un apoyo constante,<br>
    durante su formación.
    <p>
</div>

</section>

</section>

<section id="Himno" class="himno-ipn pagina">
  <div class="section-head">
      <h2>Himno: del Instituto Politécnico Nacional</h2>
      <div class="qr"><img src="imagenes/ipn.webp" alt="ejemplo 3d" style="width: 7cm; height: auto; border-radius:15px;"></div>


  </div>
  <div>
      <p class="autor">...
  <div>
      <p class="autor">Letra: Carmen de la fuente | Música: Armando González Domínguez</p>
      <audio controls>
        <source src="hpo.mp3" type="audio/mpeg">
        <sourse src="hpo.ogv" type="audio/ogg">
      </audio>
  </div>

  <div class="estrofa">
    <details class="detalle">
      <summary>Ver contenido</summary>
          <div class="detalle-contenido">
    <h3>Estrofa </h3>
      <p>
        Politécnico, fragua encendida con la,<br>
        chispa del genio creador en ti forja su,<br>
        nueva estructura nuestra noble y pujante nación,<br>
        En la aurora de un día venturoso te dio vida la Revolución,<br>
        una estrella te puso en las manos, ¡que no apague su limpio fulgor!,
      </p>
  </div>
  <div class="estrofa">
    <h3>Coro</h3>
    <blockquote>
      <p>
        Su libertad México crea, surge la Patria nace la luz;<br>
        nos convoca tu voz, Politécnico, nos conduce tu amor, juventud.<br>
        en tu pecho late la esperanza <br>
        un México grande y triunfador.
      </p>
    </blockquote>
  </div>
  <div class="estrofa">
    <h3>Segunda Estrofa</h3>
      <p>
        Mueve al hombre tu fe constructiva,<br>
        se oye el ritmo de su despertar,<br>
        sinfonía de las urbes fabriles alma agreste de un himno rural.
      </p>
  </div>
  <div class="estrofa">
    <h3>Coro</h3>
    <blockquote>
      <p>
        Su libertad México crea, surge la Patria nace la luz;<br>
        nos convoca tu voz, Politécnico, nos conduce tu amor, juventud.<br>
        en tu pecho late la esperanza <br>
        un México grande y triunfador.
      </p>
    </blockquote>
  </div>
</section>

<section id="Unidades" class="pagina">
  <div class="section-head">
    <h2>Unidades</h2>
  </div>

  <div class="">
    <div class="subject-card">
      <div class="tag">Parcial</div>
      <h3>Unidad temática 1 :<br>
      Contexto de la multimedia para aplicaciones informáticas</h3>
      <p>2 tareas activas</p>
      <details class="detalle">
        <summary>Ver contenido</summary>
        <div class="detalle-contenido">
          <details class="detalle">
            <summary>1.1 Antecedentes y fundamentos de las herramientas multimedia</summary>
                <div class="detalle-contenido">
                  <h3>1.1 Elementos de la multimedia</h3><br>
                  La multimedia se compone de dos tipos de elementos:<br>
                  Estáticos:<br>
                  Texto: La base para transmitir datos clave, títulos e instrucciones.<br>
                  Imagen: Fotos, ilustraciones o esquemas gráficos que apoyan el texto.<br><br>
                  Dinámicos:
                  Audio: Voces en off, música de fondo y efectos de sonido.<br>
                  Video: Grabaciones o secuencias de imágenes en movimiento.<br>
                  Animación: Gráficos en 2D o 3D generados por computadora para simular movimiento.<br>
                </div>
            </details>
            <details class="detalle">
              <summary>1.2 Antecedentes y fundamentos de las herramientas multimedia</summary>
                  <div class="detalle-contenido">
                    <h3>1.1.2 La evolución de la computación gráfica en la multimedia</h3>
                    <br>
                    <p>Los gráficos por computadora han pasado por etapas muy claras:<br>
                    Años 60-70: Pantallas monocromáticas, interfaces solo con texto y líneas de vectores básicas.<br>
                    Años 80: Aparecen las interfaces gráficas con ratón, imágenes por mapa de bits y primeros colores.<br>
                    Años 90: Llega el 3D a los videojuegos y software, las tarjetas de video dedicadas y el formato CD-ROM.<br>
                    2000 en adelante: Gráficos fotorrealistas en tiempo real, pantallas 4K/8K, Ray Tracing y visores de realidad virtual o aumentada.<br>
                    </p>
                  </div>
              </details>
              <details class="detalle">
                <summary>1.3 Antecedentes y fundamentos de las herramientas multimedia</summary>
                    <div class="detalle-contenido">
                      <h3>1.3 Elementos de la multimedia</h3><br>
                      La multimedia se compone de dos tipos de elementos:<br>
                      Estáticos:<br>
                      Texto: La base para transmitir datos clave, títulos e instrucciones.<br>
                      Imagen: Fotos, ilustraciones o esquemas gráficos que apoyan el texto.<br><br>
                      Dinámicos:
                      Audio: Voces en off, música de fondo y efectos de sonido.<br>
                      Video: Grabaciones o secuencias de imágenes en movimiento.<br>
                      Animación: Gráficos en 2D o 3D generados por computadora para simular movimiento.<br>
                    </div>
      </details>
      </div>
      </details>

      </p>
      </div>


<div class="subject-card">
  <div class="tag">Parcial</div>
  <h3>Unidad temática 2 :<br>
  Tecnologías emergentes en las herramientas multimedias</h3>
  <p>10 tareas activas</p>
  <details class="detalle">
    <summary>Ver contenido</summary>
    <div class="detalle-contenido">
    <details class="detalle subject-card">
    <summary>Ver Ejemplos de RV Y RA</summary>
    <div class="detalle-contenido">
    <h3>Ejemplo de Realidad Virtual y Aumentada</h3>
    <div class="contenedor-imagenes">
    <div class="qr"><img src="imagenes/qr.png" alt="ejemplo 3d" style="width: 5cm; height: auto; border-radius:15px;"></div>
    <div class="qr"><img src="imagenes/eje.png" alt="ejemplo 3d" style="width: 7cm; height: auto; border-radius:15px;"></div>
    <a href="https://ar-code.com/lbKnBbpGj?view=previewuser">CLICK PARA VISUALIZAR</a>


                  <style>
                  .contenedor-imagenes {
                    display:flex;
                    gap:2cm;
                    align-items: center;
                  }
                  .contenedor-imagenes {
                    display:flex;
                    gap:2cm;
                    align-items: center;
                  }
                  </style>
                  <h3>Se utilizaron herramientas como ar-code para creacion del modelo 3d </h3>


                  </video>
              </div>
            </details>
            <details class="detalle subject-card">
            <summary>Ver Videos</summary>
            <div class="detalle-contenido">
            <div class="section-head">
            <div>
            <h3>Ejemplo realidad virtual: Sin edición</h3>

            <video controls="" width="500" height="360">
            <source src="imagenes/RV.mp4" type="video/mp4">

            </video>
            </div>
            <div>
            <h3>Ejemplo realidad virtual: Con edición</h3><br>
            <h3>Herramienta utilizada capcut</h3>
            <p> Se utilizo cap-cut como herramienta ya que permite colocar diversas acciones como imagenes,videos,audios<br>
            y subtitulos.y de esta forma darle mayor calidad al video antes grabado ya que no contiene ningun tipo de <br>
            materiales visuales.<br>
            <video controls width="500" height="360">
            <source src="imagenes/RvE.mp4" type="video/mp4">

            </video>
            </div>
            </div>
            </div>
            </details>


            <details class="detalle subject-card">
            <summary>2.2 ENTORNOS VIRTUALES</summary>
            <div class="detalle-contenido">
            <p>
                  Entorno virtual es un espacio simulado o generado por computadora que permite a los usuarios interactuar entre sí y con objetos digitales<br>
                  en tiempo real o asíncrono,eliminando las barreras físicas de espacio y tiempo.</p><br>
                  <h3>Características principales<h3>
                  <p>Espacio sin barreras físicas: Permite la interacción educativa sin necesidad de coincidir en el mismo lugar o tiempo (comunicación sincrónica<br>
                    y asincrónica)
                  Flexibilidad horaria: Los estudiantes pueden avanzar a su propio ritmo y acceder a los contenidos desde cualquier dispositivo con internet.<br>
                  Centralización de recursos: Permite almacenar y distribuir materiales didácticos, tareas, evaluaciones y herramientas de comunicación<br>
                  <h3>Ubicuidad y flexibilidad:</h3> <p>Se puede acceder desde cualquier dispositivo con conexión a internet y en cualquier momento.<br></p>
                  <h3>Interactividad: </h3> <p>Favorecen la participación activa mediante recursos multimedia, simulaciones y mensajería en tiempo real.<br></p>
                  <h3>Centralización de datos:</h3> <p>Permiten llevar un registro del progreso, evaluaciones o flujos de trabajo de manera ordenada</p><br>
                  <h3>Entornos Virtuales de Trabajo (Colaboración y Teletrabajo)</h3>
                <P> Microsoft Teams / Slack: Espacios digitales centralizados que combinan chats, canales temáticos, llamadas y archivos compartidos.<br>
                  Google Workspace: Un ecosistema en la nube que permite a múltiples personas editar documentos, hojas de cálculo y presentaciones en tiempo real.<br>
                  Trello / Asana: Tableros digitales para la gestión de proyectos, asignación de tareas y seguimiento de flujos de trabajo.</P><br>
                 <p>Horizon Worlds / VRChat: Espacios sociales en 3D donde los usuarios interactúan mediante avatares y visores de realidad virtual.<br>
                   Simuladores médicos (ej. Osso VR): Entornos virtuales de alta precisión utilizados por cirujanos para practicar operaciones antes de entrar al quirófano.<br>
                   <h3>Entornos Virtuales de Desarrollo (Informática)</h3>
                  <p> Docker: Permite crear contenedores virtuales aislados para que el software funcione igual en cualquier computadora.<br>
                      Virtualenv (Python): Herramienta que aísla los proyectos de programación para evitar conflictos entre diferentes versiones de librerías.<br>
                  <P>
                  </p>
                  <br>
                  <div class="contenedor-imagenes">
                  <div class="qr"><img src="imagenes/entornov.jpg" alt="entornos" style="width: 6cm; height: auto; border-radius:15px;"></div>
                  <div class="qr"><img src="imagenes/entorno2.jpg" alt="entornos2" style="width: 6cm; height: auto; border-radius:15px;"></div>
                  <div class="qr"><img src="imagenes/imagen3.jpg" alt="entornos3" style="width: 6cm; height: auto; border-radius:15px;"></div>

                  <style>
                  .contenedor-imagenes {
                    display:flex;
                    gap:2cm;
                    align-items: center;
                  }
                  .contenedor-imagenes {
                    display:flex;
                    gap:2cm;
                    align-items: center;
                  }
                  </style>
                  </details>
                  </div>
                  <details class="detalle subject-card">
                  <summary>2.2.1 TECNOLOGIA DE RECORRIDOS VIRTUALES</summary>
                  <div class="detalle-contenido">
                    <P> es una simulación digital interactiva que permite explorar un espacio físico o arquitectónico a través de fotografías de 360 grados,<br>
                       videos o modelos tridimensionales en tiempo real.<br></p>
                       <h3>Tipos principales de tecnología</h3>
                       <p>Recorridos 360°: Utilizan fotografías panorámicas conectadas entre sí para navegar por distintas estancias. Ofrecen gran calidad,<br>
                         visual, pero su interactividad es limitada y los cambios requieren volver a renderizar las imágenes<br>
                         <p>Recorridos 3D en tiempo real: Emplean modelos interactivos creados con software de diseño (como Blender o Unity) o captura láser/Lidar<br>
                           Permiten desplazarse libremente, tomar medidas y actualizarse de forma automática en la nube.<br></p>
                           <h3>Sectores donde se utiliza</h3>
                          <p> Inmobiliario: Para mostrar viviendas en venta o preventa sin necesidad de desplazamientos físicos.<br>
                           Turismo y Hotelería: Permite a los huéspedes recorrer habitaciones, salones de eventos o áreas comunes antes de reservar.<br>
                           Cultura y Museos: Ofrece visitas guiadas a exposiciones y galerías abiertas a todo el público en línea.<br>
                           Comercio y Arquitectura: Ayuda a visualizar locales comerciales, oficinas o proyectos constructivos antes de que se edifiquen</p><br>
                           <h3> Educación y Patrimonio Histórico</h3>
                           <p>• Sitios Arqueológicos: Explorar ruinas antiguas o monumentos (como las pirámides de Giza o Chichén Itzá) con reconstrucciones
                           digitales de cómo eran en su época de esplendor.<br>
                           • Campus Universitarios: Recorrer las aulas, laboratorios, bibliotecas y zonas deportivas para atraer a estudiantes internacionales o foráneos.<br>
                           Aulas Virtuales Médicas: Estudiantes de medicina que caminan por salas de operaciones virtuales para aprender protocolos de cirugía o identificar
                           instrumental médico en 3D.</p><br>
                            <h3>Industria, Ingeniería y Construcción</h3>
                          <p> Gemelos Digitales de Fábricas: Recorrer plantas de producción para realizar auditorías de seguridad, capacitar a nuevos empleados o planificar
                             la instalación de maquinaria pesada sin detener la operación.<br>
                             Inspección de Obras (BIM): Arquitectos e ingenieros que revisan el avance de una construcción comparando el mundo real con el modelo plano en 3D
                             para detectar errores estructurales a tiempo.</p><br>
                             <h3> Comercio, Eventos y Entretenimiento </h3>
                             <p>• Tiendas de Retail Virtuales: Conectarse a una tienda de lujo en línea en formato 360°, caminar por los pasillos, hacer clic sobre un bolso}
                                  o ropa en exhibición y comprarlo directamente mediante el carrito integrado (e-commerce).<br>
                                  • Salones y Centros de Convenciones: Empresas que organizan ferias comerciales y permiten a los expositores elegir su stand o planificar
                                  la logística del montaje de forma remota.</p><br>


                           <br>
                           <div class="contenedor-imagenes">
                           <div class="qr"><img src="imagenes/rev.jpg" alt="rrecorrido" style="width: 6cm; height: auto; border-radius:15px;"></div>
                           <div class="qr"><img src="imagenes/rev2.png" alt="recorrido2" style="width: 6cm; height: auto; border-radius:15px;"></div>
                           <div class="qr"><img src="imagenes/entornos3.jpg" alt="recorrido2" style="width: 7cm; height: auto; border-radius:15px;"></div>

                           <style>
                           .contenedor-imagenes {
                             display:flex;
                             gap:3cm;
                             align-items: center;
                           }
                           .contenedor-imagenes {
                             display:flex;
                             gap:3cm;
                             align-items: center;
                           }

            </style>
            </details>
            <details class="detalle subject-card">
             <summary>2.2.3 HERRAMIENTAS DE RV Y RA </summary>
              <div class="detalle-contenido">
              <P> se dividen principalmente entre motores de desarrollo, SDKs y plataformas de creación:<br>
               • Unity: Motor líder para crear experiencias interactivas en 3D, RV y RA con soporte multiplataforma y su sistema AR Foundation.<br>
               •  Unreal Engine: Motor enfocado en gráficos de alta gama y fotorrealismo para simulaciones avanzadas y videojuegos de RV/RA<br></p>
              <h3>SDKs y Marcos de Trabajo para RA</h3>
              <p> • ARKit (Apple): Kit de desarrollo para integrar RA en dispositivos iOS.
              • ARCore (Google): Plataforma para construir experiencias de RA en dispositivos Android.<br></p>
             <h3>Plataformas Sin Código o Bajo Código (No-Code / Low-Code)</h3>
             <p>• Spark AR (Meta) / Lens Studio (Snapchat): Ideales para crear filtros interactivos y efectos visuales de RA en redes sociales y móviles.<br>
           • 8th Wall (Niantic): Permite desarrollar WebAR (experiencias de realidad aumentada directamente en el navegador web sin descargar aplicaciones).<br>
             <h3>  Cómo funciona la RV: Componentes Clave </h3>
             <p> Visor o Casco (HMD): Contiene pantallas de alta resolución frente a los ojos y lentes que crean un efecto óptico en 3D.<br>
              Seguimiento del movimiento (Tracking): Sensores y cámaras (en el visor o externas) que rastrean los movimientos de tu cabeza, manos y cuerpo en <br>
              tiempo real.
              Audio Espacial: Sonido en 3D que cambia según la dirección a la que mires, aumentando el realismo.<br>
              Controladores hápticos: Mandos para las manos que vibran o resisten la presión para simular que estás tocando objetos virtuales.</p><br>
              <h3>Desafíos Actuales de la Tecnología</h3>
              <p>• Cinetosis (Motion Sickness): Mareo o náusea que sufren algunos usuarios cuando el movimiento de sus ojos en el mundo virtual no coincide con<br>
              el equilibrio de su cuerpo real.
              Aislamiento social: Al cubrir por completo los ojos y oídos, desconecta temporalmente al usuario de las personas a su alrededor.</p><br>
              <h3> La Realidad Aumentada (RA)</h3>
              <P>Es una tecnología que superpone elementos digitales (imágenes, modelos 3D, texto o animaciones) sobre el entorno real del usuario en tiempo real.<br>
              a diferencia de la realidad virtual,es una tecnología que superpone elementos digitales (imágenes, modelos 3D, texto o animaciones) sobre el entorno<br>
              real del usuario en tiempo real. A diferencia de la realidad virtual.</p><br>
              <h3>🛠️ Tipos de Realidad Aumentada</h3>
              <p>Basada en Marcadores: Se activa cuando la cámara escanea un código QR, una imagen específica o un logotipo impreso.<br>
              • Sin Marcadores (Geolocalización / Espacial): Utiliza el GPS o los sensores de profundidad para colocar objetos en un lugar exacto del espacio físico<br>
              sin necesidad de un código (como los muebles de IKEA en tu sala).<br>
              • Filtros Faciales: Reconoce los puntos clave del rostro para aplicar maquillaje virtual, máscaras o deformaciones en tiempo real<br>
              (común en Instagram, TikTok o Snapchat).<br>
              <div class="contenedor-imagenes">
             <div class="qr"><img src="imagenes/rva.jpg" alt="rva" style="width: 7cm; height: auto; border-radius:15px;"></div>
             <div class="qr"><img src="imagenes/aum2.jpg" alt="rva" style="width: 8cm; height: auto; border-radius:15px;"></div>
             <div class="qr"><img src="imagenes/aum3.jpg" alt="rva" style="width: 10cm; height: auto; border-radius:15px;"></div>

               <style>
                .contenedor-imagenes {
                 display:flex;
                 gap:3cm;
                align-items: center;
                                     }
                 .contenedor-imagenes {
                  display:flex;
                  gap:3cm;
                 align-items: center;
                                      }

                 </style>
                </details>


            <details class="detalle subject-card">
            <summary>2.2.4 APLICACIÓN DE ENTORNOS VIRTUALES </summary>
            <div class="detalle-contenido">
            <P> Los Entornos Virtuales de Aprendizaje (EVA) son plataformas digitales que permiten la interacción, gestión y desarrollo de procesos educativos<br>
                a distancia o mixtos Sistemas de Gestión de Aprendizaje (LMS): Plataformas integrales para administrar clases, contenidos y evaluaciones:<br>
                • Moodle: Software libre de código abierto ideal para cursos en línea personalizados.<br>
                • Google Classroom: Herramienta conectada a Google Drive, Meet y Calendar para organizar tareas de forma sencilla.<br>
                • Chamilo: Campus virtual libr e de código abierto.<br>
                Videoconferencia y Comunicación: Para clases en tiempo real (sincrónicas):• Zoom Education
                • Google Meet
                • Microsoft Teams</P><br>
                <h3>Estructura interna de un Entorno Virtual (Componentes esenciales)</h3>
                <p>Para que un entorno virtual funcione correctamente, debe integrar cuatro áreas funcionales:<br>
                 • Gestión de contenidos: Espacio donde los creadores o docentes suben materiales (videos, PDF, lecturas interactivos, audios).<br>
                 Comunicación y colaboración: Herramientas que permiten la interacción (foros de discusión, chats en vivo, videoconferencias y mensajería interna).<br>
                 • Evaluación y seguimiento: Sistemas para aplicar exámenes automatizados, rúbricas de calificación, entrega de tareas y visualización de estadísticas<br>
                 de progreso.
                 • Administración de usuarios: Control de inscripciones, asignación de roles (profesor, estudiante, administrador) y reportes de acceso.</p><br>
                 <h3>📊 Ventajas y Limitaciones</h3>
                 <p>El uso de estas plataformas transforma la forma de aprender y trabajar, pero también presenta desafíos técnicos y humanos</p>
                 <h3> Tipos de Entornos Virtuales según su estructura</h3>
                 <p> Sistemas de Gestión de Aprendizaje (LMS): Plataformas estructuradas (como Moodle o Canvas) que organizan cursos, lecciones, calificaciones y usuarios<br>
                  en un ambiente cerrado.
                  Entornos Inmersivos (Realidad Virtual/Aumentada): Espacios tridimensionales donde el usuario interactúa mediante avatares, ideales para simulaciones médicas,<br>
                   mecánicas o de aviación.
                  Redes Sociales Educativas: Espacios interactivos menos formales que fomentan el aprendizaje colaborativo e informal mediante publicaciones y foros temáticos.<br>
                  Entornos de Aprendizaje Personalizados (PLE): Espacios configurados por el propio estudiante utilizando diferentes herramientas web para gestionar su propio<br>
                  proceso de adquisición de conocimiento.<br>

                 <div class="contenedor-imagenes">
                 <div class="qr"><img src="imagenes/cu2.jpg" alt="recorrido2" style="width: 6cm; height: auto; border-radius:15px;"></div>
                 <div class="qr"><img src="imagenes/virt.png" alt="Herramientasrv" style="width: 6cm; height: auto;border-radius:15px;"></div>
                 <style>
                 .contenedor-imagenes {
                   display:flex;
                   gap:3cm;
                   align-items: center;
                 }
                 .contenedor-imagenes {
                   display:flex;
                   gap:3cm;
                   align-items: center;
                 }

                 </style>
                 </p>
                 </div>
                 </details>

       <details class="detalle subject-card">
       <summary>2.3 DESARROLLO EN LAS HERRAMIENTAS MULTIMEDIA </summary>
       <div class="detalle-contenido">
       <P> es el proceso de diseñar, programar e integrar elementos de audio, video, gráficos, texto e interactividad para crear productos o servicios<br>
       digitales.<br>
       • Análisis y planificación: Definición de objetivos, público objetivo, estructura de contenidos y presupuesto. Diseño y prototipado: Creación<br>
        de guiones gráficos (storyboards), interfaces visuales y prototipos funcionales.<br>
       • Producción y edición: Captura o generación de elementos (audios, imágenes, animaciones, videos y código)<br>
        Implementación y pruebas: Integración en la plataforma final y testeo de errores o fallos de usabilidad (alfa, beta, release candidate).<br>
       Mantenimiento y actualización: Corrección de errores y mejora continua tras el lanzamiento<br>
        <h3>Tipos de herramientas de desarrollo</h3>
       <p>• Diseño gráfico e imágenes: Canva, GIMP, Inkscape.<br>
         • Edición de audio y video: Audacity, OpenShot, VLC.<br>
         • Presentaciones e interactividad: Genially, Sway, Emaze.<br>
         • Inteligencia Artificial aplicada: Midjourney, Adobe Firefly, Figma AI, GitHub Copilot para optimizar flujos creativos y de programación.</p><br>
         <h3>🚀 Tendencias Tecnológicas Actuales</h3>
         <p>• Realidad Virtual y Aumentada (VR/AR): Desarrollo de entornos 3D interactivos con motores como Unity o Unreal Engine para sectores como la medicina,<br>
            la educación y el entretenimiento.
            Integración de Inteligencia Artificial (IA): Uso de algoritmos para la generación automática de subtítulos, clonación de voz, diseño de assets visuales<br>
             y personalización de contenido en tiempo real según el usuario.<br>
             Streaming y Computación en la Nube: Herramientas de edición colaborativa en tiempo real (como Figma para interfaces o la suite de Adobe en la nube) <br>
             que eliminan la necesidad de hardware ultra potente en local.<br>
             Audio Espacial e Inmersivo: Programación de audio 3D (como Dolby Atmos) para videojuegos y simuladores, donde el sonido cambia según la posición del<br>
              usuario.</p>
              <h3>🛠️ Áreas de Aplicación e Impacto</h3>
              <p>E-learning (Educación en línea): Creación de cursos interactivos mediante plataformas como Articulate Storyline o Adobe Captivate que utilizan gamificación<br>
           (aprender jugando).
            Marketing y Publicidad: Anuncios dinámicos que cambian su contenido automáticamente según el perfil demográfico de quien los mira.<br>
            Periodismo de Datos e Infografía Digital: Reportajes interactivos donde el lector puede manipular gráficas, mapas y líneas de tiempo para explorar la información <br>
            a su propio ritmo.

            <div class="contenedor-imagenes">
              <div class="qr"><img src="imagenes/des.jpg" alt="desarrollo" style="width: 7cm; height: auto; border-radius:15px;"></div>
            <div class="qr"><img src="imagenes/des3.jpg" alt="desarrollo" style="width: 7cm; height: auto; border-radius:15px;"></div>
            <style>
            .contenedor-imagenes {
              display:flex;
              gap:3cm;
              align-items: center;
            }
            .contenedor-imagenes {
              display:flex;
              gap:3cm;
              align-items: center;
            }

        </style>
        </div>
        </details>
         <details class="detalle subject-card">
         <summary>2.4 CREACION DE HERRAMIENTAS MULTIMEDIA CON EL USO DE TECNOLGIAS EMERGENTES </summary>
         <div class="detalle-contenido">
         <p>con el uso de tecnologías emergentes Este punto aborda cómo las tecnologías actuales y de vanguardia potencian la creación de herramientas multimedia,<br>
           transformándolas en experiencias más inmersivas, inteligentes y accesibles. Principales tecnologías emergentes aplicadas:<br>
           inteligencia Artificial (IA): Uso de herramientas generativas para la creación automatizada de recursos visuales, transcripción de voz a texto, avatares interactivos<br>
           y personalización de contenidos en tiempo real. Realidad Virtual (VR) y Realidad Aumentada (AR): Desarrollo de entornos tridimensionales inmersivos y capas de información<br>
          interactiva superpuestas al mundo físico.<br>
          Computac0ión en la nube: Plataformas colaborativas en línea que permiten el almacenamiento masivo y el procesamiento distribuido para editar y renderizar proyectos multimedia<br>
          sin depender exclusivamente del hardware local. Diseño Web Responsivo Avanzado y WebXR: Estandarización para que las.<br>
          Experiencias multimedia complejas corran directamente desde el navegador web sin necesidad de instalar plugins adicionales.<br></p>
          <h3>Ventajas de su uso</h3><br>
          <p> Mayor interactividad: Pasas de un consumo de contenido pasivo a experiencias inmersivas y participativas.<br>
            Optimización de tiempos: La IA y las plantillas inteligentes aceleran la producción gráfica y audiovisual.<br>
            Accesibilidad y personalización: Facilita la creación de material multilingüe, adaptable a distintos ritmos de aprendizaje o necesidades del usuario </p><br>
            <h3>🛠️ Herramientas clave por tipo de tecnología</h3><br>
            <p>La oferta de software y plataformas de desarrollo se ha democratizado, permitiendo crear contenido avanzado sin necesidad de escribir código complejo:<br>
            🤖 Inteligencia Artificial (IA Generativa).<br>
            ° Runway Gen-3 / Sora: Creación y edición de video hiperrealista a partir de descripciones de texto.<br>
            ° ElevenLabs: Generación de voz artificial con entonación humana y clonación de voz para podcasts o narraciones multilingües.<br>
            ° Midjourney / DALL-E 3: Generación de gráficos, ilustraciones y Assets visuales listos para integrar en interfaces.<br>
            <h3>📐 Proceso de desarrollo (Workflow Emergente)</h3>
            <p>El ciclo de creación de una herramienta multimedia ha cambiado drásticamente gracias a la automatización:<br>
              1. Ideación y Guionizado: Se utilizan modelos de lenguaje (como ChatGPT o Claude) para estructurar el guion, el Storyboard y definir<br>
               la experiencia del usuario (UX).<br>
               2. Generación de Assets: La IA produce las imágenes, música de fondo (con herramientas como Suno o Udio) y locuciones en minutos.<br>
               3. Integración y Programación Visual: Se ensamblan los elementos en plataformas No-Code (sin código) o motores gráficos interactivas.<br>
               4. Despliegue Multiplataforma: El producto final se aloja en la nube para ser consumido en navegadores web, visores<br>
                de RV o dispositivos móviles.
                <div class="contenedor-imagenes">
                  <div class="qr"><img src="imagenes/des2.jpg" alt="des2" style="width: 7cm; height: auto; border-radius:15px;"></div>
                  <div class="qr"><img src="imagenes/ul2.png" alt="des2" style="width: 7cm; height: auto; border-radius:15px;"></div>
                  <div class="qr"><img src="imagenes/ul3.jpg" alt="des2" style="width: 7cm; height: auto; border-radius:15px;"></div>

                <style>
                .contenedor-imagenes {
                  display:flex;
                  gap:3cm;
                  align-items: center;
                }
                .contenedor-imagenes {
                  display:flex;
                  gap:3cm;
                  align-items: center;
                }

             </style>
             </div>
             </details>
             </details>
             </p>
      </div>

      <div class="subject-card">
        <div class="tag">Parcial</div>
        <h3>Unidad temática 3 :<br>
        DESARROLLO E INTEGRACIÓN DE HERRAMMIENTAS MULTIMEDIA A LOS SISTEMAS INFORMÁTICOS</h3>
        <p>3 tareas activas</p>
<div class="ruleta" id="ruleta">
  <h4 class="ruleta-titulo">🎰 ¿Qué tema te toca?</h4>
  <div class="ruleta-viewport" id="ruleta-viewport">
    <div class="ruleta-track" id="ruleta-track"></div>
  </div>
  <div class="ruleta-barra">
    <button type="button" class="ruleta-btn" id="ruleta-btn">Girar carrusel</button>
    <button type="button" class="ruleta-sonido" id="ruleta-sonido" aria-pressed="true" title="Activar o silenciar el sonido de la ruleta">🔊 Sonido: activado</button>
    <span class="ruleta-resultado" id="ruleta-resultado" aria-live="polite">Presiona el botón y se abrirá un tema al azar.</span>
  </div>
</div>

<details class="detalle">
  <summary>Ver contenido</summary>
  <div class="detalle-contenido">


        <div class="temas-lista" id="temas-u3">
    <button type="button" class="tema-card c1" data-tema="tema-3-1"><b>3.1</b><span>El video en las herramientas multimedia</span><i aria-hidden="true">›</i></button>
    <button type="button" class="tema-card c2" data-tema="tema-3-2"><b>3.2</b><span>La autoría de los elementos multimedia</span><i aria-hidden="true">›</i></button>
    <button type="button" class="tema-card c3" data-tema="tema-3-3"><b>3.3</b><span>Aplicaciones informáticas</span><i aria-hidden="true">›</i></button>
    <button type="button" class="tema-card c4" data-tema="tema-conclusiones"><b>✓</b><span>Conclusiones y bibliografía</span><i aria-hidden="true">›</i></button>
</div>
                  </div>
                  </div>
                </section>



<section id="tema-3-1" class="pagina tema-pagina con-video-fondo">
  <video class="video-fondo" autoplay muted loop playsinline><source src="imagenes/fondor.mp4" type="video/mp4"></video>
  <div class="video-overlay"></div>
  <div class="detalle-contenido contenido-sobre-video">
    <button type="button" class="tema-volver" data-volver>← Volver a la Unidad 3</button>
    <h2 class="tema-titulo">3.1 El video en las herramientas multimedia</h2>
<p>El video digital es ...
          <p>El video digital es el componente multimedia con mayor capacidad de retención y carga informativa, ya que integra imágenes en movimiento,<br>
            audio sincronizado y texto dentro de un mismo flujo temporal. Su correcta implementación en sistemas informáticos exige equilibrar la fidelidad <br>
            visual con el consumo de almacenamiento y ancho de banda.</p><br>
            <h3> Fundamentos Técnicos y Digitalización<h3>
          <p>  •  Tasa de fotogramas (FPS): Cantidad de imágenes fijas proyectadas por segundo. Los estándares habituales son 24 fps para cine, 30 fps para televisión y contenido <br>
              web general, y 60 fps o superior para videojuegos, simulaciones y transmisiones deportivas.<br><br>
              •  Resolución y relación de aspecto Dimensiones en píxeles de cada fotograma (como Full HD 1920x1080 o 4K 3840x2160) y la proporción geométrica entre ancho y alto <br>
              (16:9 panorámico para monitores y pantallas, o 9:16 vertical para dispositivos móviles).<br><br>
            •  Códecs y Contenedores: El códec (codificador/decodificador) aplica algoritmos matemáticos para comprimir y descomprimir los datos de video (ej. H.264/AVC, <br>
              H.265/HEVC, VP9 y AV1). Por su parte, el contenedor empaqueta el flujo de video, las pistas de audio, los subtítulos y los metadatos en un solo archivo<br>
               (ej. .mp4, .mkv, .webm, .mov).<br><br>
               •  Bitrate (Tasa de bits): Cantidad de datos procesados por unidad de tiempo, medida en megabits por segundo (Mbps). Un bitrate elevado conserva mayor <br>
               detalle visual en escenas con mucho movimiento, pero incrementa el peso del archivo y el ancho de banda necesario.</p><br><br>
               <div class="contenedor-imagenes">
                 <img src="imagenes/vid.jpg" alt="rva" style="width: 5cm; height: 5cm; border-radius: 50%; object-fit: cover;">
                 <img src="imagenes/vid2.jpg" alt="rva" style="width: 5cm; height: 5cm; border-radius: 50%; object-fit: cover;">
                 <img src="imagenes/vid3.jpg" alt="rva" style="width: 5cm; height: 5cm; border-radius: 50%; object-fit: cover;">
                 <style>
                 .contenedor-imagenes {
                   display:flex;
                   gap:5cm;
                   align-items: center;
                 }
                 .contenedor-imagenes {
                   display:flex;
                   gap:5cm;
                   align-items: center;
                 }

             </style>
</div>
            <h3> Muestreo de Color y Profundidad de Bits</h3>
            <p> •  Submuestreo de crominancia (Chroma Subsampling): Aprovecha que el ojo humano es más sensible a los cambios de brillo (luminancia, Y) que a las variaciones
              de color (crominancia, CbCr). El esquema 4:2:0 es el estándar en streaming y web por su ahorro de datos, mientras que 4:2:2 y 4:4:4 se reservan para edición <br>
              profesional y composición de efectos (chroma key).<br><br>
              •  Profundidad de color (Bit Depth): Define cuántos tonos distintos puede representar cada canal RGB. Un video de 8 bits maneja 256 niveles por canal (16.7 <br>
              millones de colores), mientras que uno de 10 bits alcanza 1,024 niveles (1.07 mil millones de colores), eliminando bandas en degradados (banding) y habilitando <br>
              formatos de alto rango dinámico (HDR10, Dolby Vision).</p><br><br>
            <h3> Flujo de Producción y Protocolos de Transmisión Adaptativa</h3>
            <p>1. Preproducción: Elaboración de guion técnico, storyboard, planificación de recursos y definición de especificaciones de captura y salida.<br><br>
              2. Producción: Captura mediante cámaras digitales o grabación de pantalla (screencasting), controlando iluminación, encuadre y limpieza de audio.<br><br>
              3. Postproducción: Edición no lineal (NLE), corrección de color, mezcla de audio, inserción de gráficos en movimiento (motion graphics) y renderizado final.<br><br>
              En sistemas conectados a red, el video se distribuye mediante transmisión adaptativa (Adaptive Bitrate Streaming), fragmentando el contenido en segmentos <br><br>
              de 2 a 10 segundos codificados a distintas calidades:</p><br>


              <div class="contenedor-imagenes">
                <img src="imagenes/vid4.jpg" alt="rva" style="width: 5cm; height: 5cm; border-radius: 50%; object-fit: cover;">
                <img src="imagenes/vid5.jpg" alt="rva" style="width: 5cm; height: 5cm; border-radius: 50%; object-fit: cover;">
                <img src="imagenes/vid6.jpg" alt="rva" style="width: 5cm; height: 5cm; border-radius: 50%; object-fit: cover;">
                <style>
                .contenedor-imagenes {
                  display:flex;
                  gap:5cm;
                  align-items: center;
                }
                .contenedor-imagenes {
                  display:flex;
                  gap:5cm;
                  align-items: center;
                }

            </style>
            </div>
             <br>
            <p>Investigación elaborada por sanchez lopez maria fernanda y cardoso mendez oscar uriel.<br>
              bibiografias:</p><br>
              <a href="https://adlnet.gov/projects/xapi/">CLICK PARA VISUALIZAR</a>
    <p style="margin-top:28px"><button type="button" class="tema-volver" data-volver>← Volver a la Unidad 3</button></p>
  </div>
</section>

<section id="tema-3-2" class="pagina tema-pagina con-imagen-fondo">
  <div class="detalle-contenido">
    <button type="button" class="tema-volver" data-volver>← Volver a la Unidad 3</button>
    <h2 class="tema-titulo">3.2 La autoría de los elementos multimedia</h2>
<div class="section-head">
                  <div>
                  <h3>La autoría de los Elementos Multimedia</h3>
                  <P>La autoría multimedia (multimedia authoring) es el proceso de estructurar, sincronizar e integrar diversos medios (texto, gráficos, audio, animación y video) <br>
                    dentro de una aplicación interactiva coherente mediante software especializado denominado herramientas de autor.</p><br>
                    <h3>Paradigmas de las Herramientas de Autor</h3><br>
                    <div class="contenedor-imagenes">
                      <div class="qr"><img src="imagenes/tabl.png" alt="rrecorrido" style="width: 15cm; height: auto; border-radius:15px;"></div><br>
                    <div class="qr"><img src="imagenes/aut.jpg" alt="recorrido2" style="width: 10cm; height: auto; border-radius:15px;"></div>
                  </div>


                    <h3>Fases de Ingeniería y Estándares de Interoperabilidad</h3>
                    <h3>1. Análisis y Diseño Conceptual:</h3> <p>Definición de requerimientos, mapa de navegación (lineal, jerárquico, en red o compuesto) y guion multimedia<br>
                       con tiempos y disparadores.</p><br>
                       <h3>2. Adquisición y Digitalización:</h3> <p>Captura y normalización de activos (audio PCM/AAC a 44.1 o 48 kHz, gráficos vectoriales SVG escalables y mapas de bits WebP/AVIF).<br>
                      <h3> 3. Integración y Sincronización:</h3> <p>Ensamblaje mediante scripting garantizando la sincronización intramodal (continuidad interna de un video) e intermodal <br>
                       (coordinación entre audio, subtítulos y animaciones).</p><br>
                      <h3> 4. Pruebas y Empaquetado:</h3> <p>Validación de tiempos de carga, accesibilidad y exportación bajo estándares como SCORM (paquetes .zip con manifiesto XML), xAPI <br>
                       (registro granular de eventos JSON en un LRS) y SMIL (lenguaje XML del W3C para sincronización espacio-temporal).</p><br>
                       <div class="contenedor-imagenes">
                       <div class="qr"><img src="imagenes/aut2.webp" alt="rrecorrido" style="width: 6cm; height: auto; border-radius:15px;"></div>
                       <div class="qr"><img src="imagenes/aut3.jpg" alt="recorrido2" style="width: 6cm; height: auto; border-radius:15px;"></div>
                       <div class="qr"><img src="imagenes/aut4.jpg" alt="recorrido2" style="width: 7cm; height: auto; border-radius:15px;"></div>
                     </div>
                     <h3>Aspectos Legales y Derechos de Autoría</h3>
                     <h3>•  Derechos de autor (Copyright):</h3> <p>Protección legal automática sobre obras originales (código fuente, música, ilustraciones, video) que exige autorización expresa<br>
                        del titular para su reproducción o distribución.</p><br>
                       <h3>  •  Licencias Creative Commons (CC):</h3>  <p>Esquemas estandarizados donde el autor autoriza usos específicos bajo condiciones claras, como Atribución (CC BY), No Comercial<br>
                         (CC BY-NC) o Compartir Igual (CC BY-SA).</p><br>
                       <h3>   •  Dominio Público y Royalty-Free: </h3> <p>Obras cuyos derechos patrimoniales han expirado o recursos libres de regalías utilizables tras una licencia única o gratuita según <br>
                         los términos del repositorio</p><br>
                         <br>
                        <p>Investigación elaborada por:<br>
                        Sanchez lopez  Maria Fernanda y Cardoso Mendez Oscar Uriel<br>
                       Bibliografías:<br>
                      Chapman, N., & Chapman, J. (2009). Digital Multimedia (3.ª ed.). John Wiley & Sons.</p>
                     <a href="https://creativecommons.org/licenses/">CLICK PARA VISUALIZAR</a>


                  </div></div>
    <p style="margin-top:28px"><button type="button" class="tema-volver" data-volver>← Volver a la Unidad 3</button></p>
  </div>
</section>

<section id="tema-3-3" class="pagina tema-pagina con-video-fondo">
  <video class="video-fondo" autoplay muted loop playsinline><source src="imagenes/FONDO.mp4" type="video/mp4"></video>
  <div class="video-overlay"></div>
  <div class="detalle-contenido contenido-sobre-video">
    <button type="button" class="tema-volver" data-volver>← Volver a la Unidad 3</button>
    <h2 class="tema-titulo">3.3 Aplicaciones informáticas</h2>
<p>Las aplicaciones informáticas contemporáneas combinan componentes dinámicos de interfaz gráfica con tecnologías de realidad extendida para mejorar la experiencia de usuario (UX), la visualización<br>
                     de datos y la interacción en tiempo real.<br>
                     Las aplicaciones informáticas (o software de aplicación) son programas diseñados para que el usuario realice tareas específicas en computadoras, teléfonos, tabletas o en la web<br>
                     software de aplicación) son programas diseñados para que el usuario realice tareas específicas en computadoras, teléfonos, tabletas o en la web. A diferencia del software de sistema (como Windows o iOS) <br>
                     o de las herramientas de programación, están orientadas directamente al trabajo o entretenimiento del usuario<br>
                     <h3>Tipos principales</h3><br>
                    <h3> Ofimática y productividad:</h3> <p>procesadores de texto, hojas de cálculo y presentaciones (por ejemplo, Word, Excel o Google Docs)</p><br>
                     <h3> Comunicación y colaboración:</h3>  <p>mensajería, correo electrónico y videollamadas (como WhatsApp, Telegram o Zoom).</p><br>
                     <h3> Web y comercio electrónico:</h3> <p> sitios dinámicos, sistemas de gestión de contenidos (CMS), aplicaciones web progresivas (PWA) y tiendas en línea</p><br>
                     <h3> Gestión y especialidad:</h3>  <p>contabilidad, facturación, inventarios, diseño gráfico o edición multimedia (como QuickBooks, Zoho Books o GIMP</p><br>
                    <h3>  Entretenimiento y aprendizaje:</h3>  <p>plataformas de streaming, videojuegos y apps educativas</p><br>

                     <h3>Componentes Visuales y Dinámicos de Interfaz</h3><br>
                    <h3> •  Carrusel (Carousel / Slider):</h3> <P>Componente que permite rotar múltiples elementos (imágenes, tarjetas o videos) en un mismo espacio de pantalla. Técnicamente emplea un contenedor con desbordamiento oculto<br>
                      (overflow: hidden) y desplazamientos acelerados por GPU (transform: translateX). Para cumplir las pautas de accesibilidad WAI-ARIA y WCAG 2.2, debe incluir navegación por teclado y un botón visible para<br>
                       pausar la rotación automática.</p><br>
                       <div class="contenedor-imagenes">
                       <img src="imagenes/carr.jpg" alt="rva" style="width: 5cm; height: 5cm; border-radius: 50%; object-fit: cover;">
                       <img src="imagenes/texturaa.jpg" alt="rva" style="width: 5cm; height: 5cm; border-radius: 50%; object-fit: cover;">
                       <div class="qr"><img src="imagenes/carr3.jpg" alt="rrecorrido" style="width: 6cm; height: auto; border-radius:15px;"></div>

                       <style>
                       .contenedor-imagenes {
                         display:flex;
                         gap:5cm;
                         align-items: center;
                       }
                       .contenedor-imagenes {
                         display:flex;
                         gap:5cm;
                         align-items: center;
                       }

                   </style>
                     </div>



                    <h3> •  Fondos con textura:</h3> <p>Uso de patrones vectoriales SVG ligeros, degradados, ruido procedural mediante shaders GLSL o efectos de desenfoque (backdrop-filter: blur) que aportan profundidad y jerarquía <br>
                        sin comprometer la legibilidad del texto.</p><br>
                     <h3>•  Fondos con movimiento:</h3> <p>Microinteracciones, animaciones vectoriales ligeras (como archivos JSON de Lottie) y efectos parallax optimizados mediante requestAnimationFrame e IntersectionObserver para evitar <br>
                        consumo innecesario de CPU y batería.</p><br>
                    <h3> •  Fondos con sonido:</h3> <p>Retroalimentación auditiva (earcons en botones o notificaciones) y audio ambiental gestionados mediante la Web Audio API, respetando las políticas de reproducción automática de los<<br>
                         navegadores e incluyendo siempre controles accesibles de silencio (mute).</p><br>
                    <h3>Realidad Aumentada (RA) y Realidad Virtual (RV)</h3><br>
                    <div class="contenedor-imagenes">
                    <div class="qr"><img src="imagenes/app.jpg" alt="rrecorrido" style="width: 6cm; height: auto; border-radius:15px;"></div>
                    <div class="qr"><img src="imagenes/app2.jpg" alt="recorrido2" style="width: 6cm; height: auto; border-radius:15px;"></div>
                    <div class="qr"><img src="imagenes/app3.jpg" alt="recorrido2" style="width: 7cm; height: auto; border-radius:15px;"></div>
                  </div>
    <p style="margin-top:28px"><button type="button" class="tema-volver" data-volver>← Volver a la Unidad 3</button></p>
  </div>
</section>

<section id="tema-conclusiones" class="pagina tema-pagina con-imagen-fondo">
  <div class="detalle-contenido">
    <button type="button" class="tema-volver" data-volver>← Volver a la Unidad 3</button>
    <h2 class="tema-titulo">Conclusiones y bibliografía</h2>
<h3>Conclusiones</h3>
                        <ul>
                          <li><b>Video (3.1):</b> el video integra imagen en movimiento, audio sincronizado y texto en un mismo flujo temporal; elegir bien el códec y el contenedor permite equilibrar calidad visual, peso del archivo y compatibilidad con los dispositivos.</li>
                          <li><b>Autoría multimedia (3.2):</b> crear un producto multimedia no es solo reunir archivos, sino estructurar, digitalizar, sincronizar e integrar texto, gráficos, audio, animación y video con un objetivo claro y pensando en el usuario.</li>
                          <li><b>Aplicaciones informáticas (3.3):</b> componentes como el carrusel, los fondos con textura, movimiento y sonido, y las tecnologías de realidad aumentada y virtual enriquecen la experiencia de usuario, siempre que se cuiden la accesibilidad, el rendimiento y el control del usuario (pausa, silencio, navegación por teclado).</li>
                          <li><b>En conjunto:</b> el desarrollo de herramientas multimedia exige combinar creatividad con criterios técnicos; esta página muestra esa integración con video de fondo, texturas, un carrusel interactivo con sonido y modo claro/oscuro.</li>
                        </ul>

                        <h3>Bibliografía</h3>
                        <ol class="biblio">
                          <a href="https://adlnet.gov/projects/xapi/">CLICK PARA VISUALIZAR</a><br>
                          <a href="https://creativecommons.org/licenses/">CLICK PARA VISUALIZAR</a><br>
                          <a href="https://developer.mozilla.org/">CLICK PARA VISUALIZAR</a><br>
                          <a href="https://developer.mozilla.org/">CLICK PARA VISUALIZAR</a><br>
                          <a href="https://www.w3.org/TR/WCAG22/">CLICK PARA VISUALIZAR</a><br></ol>
    <p style="margin-top:28px"><button type="button" class="tema-volver" data-volver>← Volver a la Unidad 3</button></p>
  </div>
</section>

<section id="Somos" class="pagina">
  <div class="section-head">
    <h2>Quiénes somos</h2>
  </div>
  <div class="section-head">
    <p>
      <img src="imagenes/fer.jpg" alt="Fotografía formal Fernanda" style="width: 5cm; height: auto; border-radius: 8px;">
      <p style="margin-top: 10px;">Fernanda López </p> <br>
    </p>
    <p>
      <img src="imagenes/osc.jpeg" alt="Fotografía formal Oscar" style="width: 5cm; height: auto; border-radius: 8px;"><br>
      <p style="margin-top: 10px;">Oscar mendez </p> <br>
    </p>


  </div><br>
  <div>
    <div>
    <h2>Cualquier duda o aclaración.</h2><br>
    <p>Correo electrónico: <a href="mailto:sanchezfernanda131@gmail.com">sanchezfernanda131@gmail.com</a></p><br>
    <p>Correo electrónico: <a href="mailto:oscarurielcardoso@gmail.com">oscarurielcardoso@gmail.com</a></p>
  </div>
</section>

<footer>
  <span>©️ 2026 Sánchez López María Fernanda y Oscar Uriel Cardoso Méndez</span>
  <span>UPIICSA</span>
</footer>

</div>

<script>
  // Temporizadores para las pantallas Splash
  setTimeout(function() {
    document.getElementById('splash').style.display = 'none';
    document.getElementById('splash-2').style.display = 'flex';

    setTimeout(function() {
      document.getElementById('splash-2').style.display = 'none';
      document.getElementById('main').style.display = 'block';
    }, 5000);

  }, 5000);

  // Lógica de Modo Oscuro
  const themeToggle = document.getElementById('theme-toggle');
  const themeIcon = document.getElementById('theme-icon');
  const themeText = document.getElementById('theme-text');

  // Recuperar preferencia previa guardada en el navegador
  if (localStorage.getItem('theme') === 'dark') {
    document.body.classList.add('dark-mode');
    themeIcon.textContent = '☀️';
    themeText.textContent = 'Claro';
  }

  themeToggle.addEventListener('click', function() {
    document.body.classList.toggle('dark-mode');

    if (document.body.classList.contains('dark-mode')) {
      themeIcon.textContent = '☀️';
      themeText.textContent = 'Claro';
      localStorage.setItem('theme', 'dark');
    } else {
      themeIcon.textContent = '🌙';
      themeText.textContent = 'Oscuro';
      localStorage.setItem('theme', 'light');
    }
  });

  // Navegación por pestañas
  const paginas = document.querySelectorAll('.pagina');
  const enlaces = document.querySelectorAll('nav ul a');

  function mostrar(id) {
    paginas.forEach(function(p) {
      p.classList.toggle('activa', p.id === id);
    });
    enlaces.forEach(function(a) {
      a.classList.toggle('activo', a.getAttribute('href') === '#' + id);
    });
    window.scrollTo({ top: 0 });
  }

  enlaces.forEach(function(a) {
    a.addEventListener('click', function(e) {
      e.preventDefault();
      mostrar(a.getAttribute('href').slice(1));
    });
  });

  // Al hacer clic en el logo, vuelve al inicio
  document.querySelector('.logo').addEventListener('click', function() {
    mostrar('inicio');
  });

  // ---------- Pantallas de los temas de la Unidad 3 ----------
  (function () {
    const main = document.getElementById('main');
    const pie = main.querySelector('footer');
    document.querySelectorAll('.tema-pagina').forEach(function (p) {
      if (p.parentNode !== main) main.insertBefore(p, pie && pie.parentNode === main ? pie : null);
    });
  })();

  function mostrarTema(id) {
    mostrar(id);
    enlaces.forEach(function (a) { a.classList.toggle('activo', a.getAttribute('href') === '#Unidades'); });
  }

  function volverUnidad3() {
    mostrar('Unidades');
    enlaces.forEach(function (a) { a.classList.toggle('activo', a.getAttribute('href') === '#Unidades'); });
    const lista = document.getElementById('ruleta');
    if (lista) window.scrollTo({ top: lista.getBoundingClientRect().top + window.scrollY - 110 });
  }

  document.addEventListener('click', function (e) {
    const tema = e.target.closest('[data-tema]');
    if (tema) { mostrarTema(tema.dataset.tema); return; }
    if (e.target.closest('[data-volver]')) volverUnidad3();
  });

  // ---------- Carrusel aleatorio de la Unidad 3 ----------
  (function () {
    const temas = [
      { id: 'tema-3-1', num: '3.1', titulo: 'El video en las herramientas multimedia', cls: 'c1' },
      { id: 'tema-3-2', num: '3.2', titulo: 'La autoría de los elementos multimedia',  cls: 'c2' },
      { id: 'tema-3-3', num: '3.3', titulo: 'Aplicaciones informáticas',               cls: 'c3' }
    ];
    const REPS = 12;                 // veces que se repite la tira de tarjetas
    const DURACION = window.matchMedia('(prefers-reduced-motion: reduce)').matches ? 0.6 : 4.5; // segundos

    const viewport = document.getElementById('ruleta-viewport');
    const track    = document.getElementById('ruleta-track');
    const btn      = document.getElementById('ruleta-btn');
    const texto    = document.getElementById('ruleta-resultado');
    if (!viewport || !track || !btn) return;

    // Construir las tarjetas (la tira se repite para que parezca infinita)
    for (let r = 0; r < REPS; r++) {
      temas.forEach(function (t) {
        const d = document.createElement('div');
        d.className = 'ruleta-item ' + t.cls;
        d.innerHTML = '<b>' + t.num + '</b><span>' + t.titulo + '</span>';
        track.appendChild(d);
      });
    }
    const items = track.children;
    const n = temas.length;

    let girando = false, ultimoK = n, ultimoTema = -1, bolsa = [];

    // ---------- Sonido (Web Audio API, sin archivos externos) ----------
    const btnSonido = document.getElementById('ruleta-sonido');
    let audioCtx = null;
    let sonidoOn = true;
    try { sonidoOn = localStorage.getItem('ruleta-sonido') !== 'off'; } catch (e) {}

    function pintarSonido() {
      if (!btnSonido) return;
      btnSonido.textContent = sonidoOn ? '🔊 Sonido: activado' : '🔇 Sonido: silenciado';
      btnSonido.setAttribute('aria-pressed', String(sonidoOn));
    }
    pintarSonido();

    function ctx() {
      if (!sonidoOn) return null;
      try {
        if (!audioCtx) {
          const AC = window.AudioContext || window.webkitAudioContext;
          if (!AC) return null;
          audioCtx = new AC();
        }
        if (audioCtx.state === 'suspended') audioCtx.resume();
        return audioCtx;
      } catch (e) { return null; }
    }

    // Nota corta con envolvente (para tics y fanfarria)
    function nota(freq, inicio, dur, tipo, vol) {
      const c = ctx(); if (!c) return;
      const t0 = c.currentTime + (inicio || 0);
      const osc = c.createOscillator();
      const g = c.createGain();
      osc.type = tipo || 'sine';
      osc.frequency.setValueAtTime(freq, t0);
      g.gain.setValueAtTime(0.0001, t0);
      g.gain.exponentialRampToValueAtTime(vol || 0.15, t0 + 0.008);
      g.gain.exponentialRampToValueAtTime(0.0001, t0 + dur);
      osc.connect(g); g.connect(c.destination);
      osc.start(t0); osc.stop(t0 + dur + 0.02);
    }
    function tic(velocidad) {
      // el tono sube un poco cuando gira rápido
      nota(700 + Math.min(velocidad, 1) * 500, 0, 0.05, 'square', 0.06);
    }
    function sonidoInicio() {
      nota(330, 0, 0.12, 'triangle', 0.15);
      nota(440, 0.07, 0.12, 'triangle', 0.15);
      nota(587, 0.14, 0.16, 'triangle', 0.15);
    }
    function sonidoGanador() {
      [523.25, 659.25, 783.99, 1046.5].forEach(function (f, i) {
        nota(f, i * 0.11, 0.35, 'triangle', 0.17);
      });
      nota(1046.5, 0.5, 0.7, 'sine', 0.12);
    }

    if (btnSonido) {
      btnSonido.addEventListener('click', function () {
        sonidoOn = !sonidoOn;
        try { localStorage.setItem('ruleta-sonido', sonidoOn ? 'on' : 'off'); } catch (e) {}
        pintarSonido();
        if (sonidoOn) tic(0.5);
      });
    }

    function medidas() {
      const w = items[0].offsetWidth;
      const paso = items[1].offsetLeft - items[0].offsetLeft;
      return { w: w, paso: paso };
    }
    // translateX que deja la tarjeta k (más un desplazamiento) bajo el marcador central
    function posicion(k, extra) {
      const m = medidas();
      return viewport.clientWidth / 2 - (k * m.paso + m.w / 2 + (extra || 0));
    }
    function colocar(k) {
      track.style.transition = 'none';
      track.style.transform = 'translateX(' + posicion(k) + 'px)';
    }

    // Tema "distinto": se reparten los 3 temas al azar sin repetir hasta agotarlos
    function elegirTema() {
      if (bolsa.length === 0) {
        bolsa = temas.map(function (_, i) { return i; });
      }
      let opciones = bolsa.filter(function (i) { return i !== ultimoTema; });
      if (opciones.length === 0) {           // solo queda el mismo: rellenar la bolsa
        bolsa = temas.map(function (_, i) { return i; });
        opciones = bolsa.filter(function (i) { return i !== ultimoTema; });
      }
      const elegido = opciones[Math.floor(Math.random() * opciones.length)];
      bolsa.splice(bolsa.indexOf(elegido), 1);
      return elegido;
    }

    // Deja ver el resultado un momento y abre la pantalla del tema
    function abrirTema(id) {
      setTimeout(function () { mostrarTema(id); }, 1100);
    }

    function girar() {
      if (girando) return;
      girando = true;
      btn.disabled = true;
      texto.textContent = 'Girando…';
      Array.prototype.forEach.call(items, function (it) { it.classList.remove('ganador'); });

      const idx = elegirTema();
      sonidoInicio();
      // 1) volver (sin animación) a la misma tarjeta en un ciclo del inicio
      colocar(n + (ultimoK % n));
      void track.offsetWidth;                       // forzar reflow
      // 2) animar hacia la tarjeta ganadora, varios ciclos más adelante
      const ciclo = 6 + Math.floor(Math.random() * 4);
      const k = ciclo * n + idx;
      const extra = (Math.random() - 0.5) * 80;     // cae en un punto distinto de la tarjeta
      track.style.transition = 'transform ' + DURACION + 's cubic-bezier(.12,.7,.1,1)';
      track.style.transform = 'translateX(' + posicion(k, extra) + 'px)';

      // Un "tic" cada vez que una tarjeta cruza el marcador central
      let terminado = false;
      let tarjetaPrevia = -1, tUltimoTic = 0, xPrevio = null, tPrevio = 0;
      function vigilarTics(ahora) {
        if (terminado) return;
        const m = medidas();
        const matriz = new DOMMatrix(getComputedStyle(track).transform);
        const x = matriz.m41;
        const centro = viewport.clientWidth / 2 - x;
        const tarjeta = Math.floor(centro / m.paso);
        if (tarjetaPrevia !== -1 && tarjeta !== tarjetaPrevia && ahora - tUltimoTic > 30) {
          let vel = 0;
          if (xPrevio !== null && ahora > tPrevio) vel = Math.abs(x - xPrevio) / (ahora - tPrevio) / 4; // px/ms normalizado
          tic(vel);
          tUltimoTic = ahora;
        }
        tarjetaPrevia = tarjeta; xPrevio = x; tPrevio = ahora;
        requestAnimationFrame(vigilarTics);
      }
      requestAnimationFrame(vigilarTics);

      function terminar() {
        if (terminado) return;
        terminado = true;
        sonidoGanador();
        track.removeEventListener('transitionend', alFinal);
        girando = false;
        btn.disabled = false;
        btn.textContent = 'Girar otra vez';
        ultimoK = k;
        ultimoTema = idx;
        items[k].classList.add('ganador');
        texto.textContent = 'Te tocó: ' + temas[idx].num + ' ' + temas[idx].titulo;
        abrirTema(temas[idx].id);
      }
      function alFinal(e) { if (e.target === track && e.propertyName === 'transform') terminar(); }
      track.addEventListener('transitionend', alFinal);
      setTimeout(terminar, DURACION * 1000 + 400);  // respaldo
    }

    btn.addEventListener('click', girar);

    // Mantener centrado al cambiar de tamaño o cuando la sección pasa de oculta a visible
    if ('ResizeObserver' in window) {
      new ResizeObserver(function () { if (!girando && viewport.clientWidth) colocar(ultimoK); }).observe(viewport);
    }
  })();
</script>

<!-- Traductor Español / Inglés (Google Translate) -->
<div id="google_translate_element"></div>

<script>
  function googleTranslateElementInit() {
    new google.translate.TranslateElement({
      pageLanguage: 'es',
      includedLanguages: 'en,es',
      autoDisplay: false
    }, 'google_translate_element');
  }

  const langBtn  = document.getElementById('lang-toggle');
  const langText = document.getElementById('lang-text');
  let enIngles   = document.cookie.includes('googtrans=/es/en');

  langText.textContent = enIngles ? 'Español' : 'Inglés';

  function cambiarIdioma(lang) {
    const combo = document.querySelector('.goog-te-combo');
    if (!combo) return false;
    combo.value = lang;
    combo.dispatchEvent(new Event('change'));
    return true;
  }

  langBtn.addEventListener('click', function () {
    if (cambiarIdioma(enIngles ? 'es' : 'en')) {
      enIngles = !enIngles;
      langText.textContent = enIngles ? 'Español' : 'Inglés';
    }
  });
</script>
<script src="https://translate.google.com/translate_a/element.js?cb=googleTranslateElementInit"></script>

</body>
</html>
