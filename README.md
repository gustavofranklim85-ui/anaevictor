!DOCTYPE html>
<html lang="pt-BR">
<head>
  <meta charset="UTF-8" />
  <meta name="viewport" content="width=device-width, initial-scale=1.0"/>
  <meta name="description" content="Victor & Ana Filmes - Produções cinematográficas, videomaker, drone e cobertura de eventos." />

  <title>Victor & Ana Filmes</title>

  <link rel="preconnect" href="https://fonts.googleapis.com">
  <link href="https://fonts.googleapis.com/css2?family=Cinzel:wght@400;600;700&family=Poppins:wght@300;400;500;600;700&display=swap" rel="stylesheet">

  <style>

    *{
      margin:0;
      padding:0;
      box-sizing:border-box;
      scroll-behavior:smooth;
    }

    body{
      background:#070707;
      color:#fff;
      font-family:'Poppins',sans-serif;
      overflow-x:hidden;
    }

    body::-webkit-scrollbar{
      width:8px;
    }

    body::-webkit-scrollbar-thumb{
      background:#c49b3d;
      border-radius:10px;
    }

    /* LOADING */

    #loader{
      position:fixed;
      width:100%;
      height:100vh;
      background:#000;
      display:flex;
      justify-content:center;
      align-items:center;
      z-index:9999;
      transition:1s;
    }

    .loader-text{
      font-size:2.5rem;
      color:#c49b3d;
      letter-spacing:5px;
      font-family:'Cinzel',serif;
      animation:pulse 2s infinite;
    }

    @keyframes pulse{
      0%{opacity:.3;}
      50%{opacity:1;}
      100%{opacity:.3;}
    }

    /* HEADER */

    header{
      position:fixed;
      width:100%;
      top:0;
      left:0;
      padding:20px 8%;
      display:flex;
      justify-content:space-between;
      align-items:center;
      backdrop-filter:blur(15px);
      background:rgba(0,0,0,.4);
      z-index:1000;
    }

    .logo{
      font-family:'Cinzel',serif;
      font-size:2rem;
      color:#fff;
      font-weight:700;
    }

    .logo span{
      color:#c49b3d;
    }

    nav a{
      text-decoration:none;
      color:#fff;
      margin-left:30px;
      transition:.4s;
      font-weight:500;
    }

    nav a:hover{
      color:#c49b3d;
    }

    /* HERO */

    .hero{
      min-height:100vh;
      position:relative;
      display:flex;
      justify-content:center;
      align-items:center;
      text-align:center;
      padding:0 8%;
      overflow:hidden;
    }

    .hero video{
      position:absolute;
      width:100%;
      height:100%;
      object-fit:cover;
      top:0;
      left:0;
      z-index:-2;
      filter:brightness(.35);
    }

    .hero::after{
      content:'';
      position:absolute;
      inset:0;
      background:linear-gradient(to bottom, rgba(0,0,0,.4), #070707);
      z-index:-1;
    }

    .hero-content h1{
      font-size:4.5rem;
      max-width:950px;
      margin:auto;
      line-height:1.1;
      font-family:'Cinzel',serif;
    }

    .hero-content h1 span{
      color:#c49b3d;
    }

    .hero-content p{
      margin-top:25px;
      font-size:1.2rem;
      color:#ddd;
      max-width:700px;
      margin-inline:auto;
    }

    .buttons{
      margin-top:40px;
      display:flex;
      justify-content:center;
      gap:20px;
      flex-wrap:wrap;
    }

    .btn{
      padding:16px 38px;
      border-radius:50px;
      text-decoration:none;
      color:#fff;
      font-weight:600;
      transition:.4s;
      background:linear-gradient(135deg,#c49b3d,#8a6422);
      box-shadow:0 0 25px rgba(196,155,61,.35);
    }

    .btn:hover{
      transform:translateY(-5px);
      box-shadow:0 0 40px rgba(196,155,61,.6);
    }

    .btn-outline{
      background:transparent;
      border:2px solid #c49b3d;
    }

    /* SECTIONS */

    section{
      padding:100px 8%;
    }

    .title{
      text-align:center;
      margin-bottom:70px;
      font-size:3rem;
      font-family:'Cinzel',serif;
    }

    .title span{
      color:#c49b3d;
    }

    /* ABOUT */

    .about{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:50px;
      align-items:center;
    }

    .about img{
      width:100%;
      border-radius:30px;
      box-shadow:0 0 40px rgba(196,155,61,.2);
    }

    .about-text p{
      line-height:1.9;
      color:#d7d7d7;
      font-size:1.1rem;
    }

    .cards{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(200px,1fr));
      gap:20px;
      margin-top:40px;
    }

    .card{
      padding:30px;
      border-radius:25px;
      background:rgba(255,255,255,.05);
      backdrop-filter:blur(15px);
      border:1px solid rgba(255,255,255,.08);
      transition:.4s;
      text-align:center;
    }

    .card:hover{
      transform:translateY(-10px);
      box-shadow:0 0 30px rgba(196,155,61,.2);
    }

    .card h3{
      margin-top:15px;
    }

    /* SERVICES */

    .services{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(250px,1fr));
      gap:30px;
    }

    .service{
      padding:40px 30px;
      border-radius:30px;
      background:rgba(255,255,255,.05);
      backdrop-filter:blur(15px);
      border:1px solid rgba(255,255,255,.08);
      transition:.4s;
    }

    .service:hover{
      transform:translateY(-10px);
      border-color:#c49b3d;
      box-shadow:0 0 35px rgba(196,155,61,.25);
    }

    .service h3{
      margin:20px 0;
      font-size:1.4rem;
    }

    .service p{
      color:#d1d1d1;
    }

    /* PORTFÓLIO */

    .portfolio{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:25px;
    }

    .portfolio img{
      width:100%;
      border-radius:25px;
      transition:.5s;
      cursor:pointer;
    }

    .portfolio img:hover{
      transform:scale(1.04);
      box-shadow:0 0 30px rgba(196,155,61,.3);
    }

    /* TIMELINE */

    .timeline{
      display:flex;
      justify-content:center;
      gap:30px;
      flex-wrap:wrap;
      margin-top:60px;
    }

    .timeline-item{
      width:260px;
      padding:30px;
      text-align:center;
      border-radius:25px;
      background:rgba(255,255,255,.05);
      border:1px solid rgba(255,255,255,.08);
      transition:.4s;
    }

    .timeline-item:hover{
      transform:scale(1.05);
      box-shadow:0 0 30px rgba(196,155,61,.25);
    }

    .number{
      width:65px;
      height:65px;
      border-radius:50%;
      background:#c49b3d;
      display:flex;
      justify-content:center;
      align-items:center;
      margin:auto;
      margin-bottom:20px;
      font-weight:bold;
      font-size:1.5rem;
      color:#000;
    }

    /* TESTIMONIALS */

    .testimonials{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:25px;
    }

    .testimonial{
      background:rgba(255,255,255,.05);
      padding:35px;
      border-radius:25px;
      border:1px solid rgba(255,255,255,.08);
    }

    .testimonial p{
      color:#ddd;
      line-height:1.8;
    }

    /* COUNTER */

    .counter{
      display:flex;
      justify-content:center;
      gap:60px;
      flex-wrap:wrap;
    }

    .counter-box{
      text-align:center;
    }

    .counter-box h2{
      font-size:4rem;
      color:#c49b3d;
    }

    /* CONTACT */

    .contact{
      display:grid;
      grid-template-columns:repeat(auto-fit,minmax(300px,1fr));
      gap:40px;
    }

    form{
      display:flex;
      flex-direction:column;
      gap:20px;
    }

    input, textarea{
      padding:18px;
      border:none;
      border-radius:15px;
      background:rgba(255,255,255,.05);
      color:#fff;
      border:1px solid rgba(255,255,255,.08);
    }

    textarea{
      min-height:150px;
      resize:none;
    }

    iframe{
      width:100%;
      min-height:400px;
      border:none;
      border-radius:25px;
      filter:grayscale(1);
    }

    /* FOOTER */

    footer{
      padding:50px 8%;
      text-align:center;
      border-top:1px solid rgba(255,255,255,.08);
      color:#aaa;
    }

    /* WHATSAPP */

    .whatsapp{
      position:fixed;
      bottom:25px;
      right:25px;
      width:65px;
      height:65px;
      background:#25d366;
      border-radius:50%;
      display:flex;
      justify-content:center;
      align-items:center;
      text-decoration:none;
      font-size:2rem;
      z-index:1000;
      box-shadow:0 0 25px rgba(37,211,102,.5);
    }

    /* RESPONSIVO */

    @media(max-width:768px){

      .hero-content h1{
        font-size:2.6rem;
      }

      nav{
        display:none;
      }

      .title{
        font-size:2rem;
      }

    }

  </style>
</head>

<body>

  <!-- LOADING -->

  <div id="loader">
    <div class="loader-text">
      VICTOR & ANA FILMES
    </div>
  </div>

  <!-- HEADER -->

  <header>

    <div class="logo">
      Victor & Ana <span>Filmes</span>
    </div>

    <nav>
      <a href="#sobre">Sobre</a>
      <a href="#servicos">Serviços</a>
      <a href="#portfolio">Portfólio</a>
      <a href="#contato">Contato</a>
    </nav>

  </header>

  <!-- HERO -->

  <section class="hero">

    <video autoplay muted loop playsinline>
      <source src="https://cdn.coverr.co/videos/coverr-filming-with-a-drone-1561887255236?download=1080p.mp4" type="video/mp4">
    </video>

    <div class="hero-content">

      <h1>
        Transformamos momentos em
        <span>filmes inesquecíveis.</span>
      </h1>

      <p>
        Cobertura cinematográfica, conteúdo criativo e produções audiovisuais
        que conectam marcas e pessoas.
      </p>

      <div class="buttons">

        <a href="https://wa.me/556193413543" class="btn">
          Solicitar Orçamento
        </a>

        <a href="#portfolio" class="btn btn-outline">
          Ver Portfólio
        </a>

      </div>

    </div>

  </section>

  <!-- SOBRE -->

  <section id="sobre">

    <h2 class="title">
      Sobre a <span>Empresa</span>
    </h2>

    <div class="about">

      <img src="https://images.unsplash.com/photo-1516321318423-f06f85e504b3?q=80&w=1200&auto=format&fit=crop">

      <div class="about-text">

        <p>
          A Victor & Ana Filmes nasceu da paixão de um casal pela arte de contar histórias através das lentes.
          Com criatividade, sensibilidade e tecnologia audiovisual, entregamos experiências cinematográficas
          únicas para eventos, marcas e empresas.
        </p>

        <div class="cards">

          <div class="card">
            ❤️
            <h3>Atendimento Humanizado</h3>
          </div>

          <div class="card">
            🎬
            <h3>Qualidade Cinematográfica</h3>
          </div>

          <div class="card">
            🚁
            <h3>Filmagens com Drone</h3>
          </div>

          <div class="card">
            ⚡
            <h3>Entrega Rápida</h3>
          </div>

        </div>

      </div>

    </div>

  </section>

  <!-- SERVIÇOS -->

  <section id="servicos">

    <h2 class="title">
      Nossos <span>Serviços</span>
    </h2>

    <div class="services">

      <div class="service">
        <h3>Filmagem de Eventos</h3>
        <p>Cobertura cinematográfica premium.</p>
      </div>

      <div class="service">
        <h3>Videomaker</h3>
        <p>Produções profissionais de alto impacto.</p>
      </div>

      <div class="service">
        <h3>Storymaker</h3>
        <p>Stories criativos para redes sociais.</p>
      </div>

      <div class="service">
        <h3>Social Media</h3>
        <p>Conteúdo estratégico para empresas.</p>
      </div>

      <div class="service">
        <h3>Drone</h3>
        <p>Captação aérea cinematográfica.</p>
      </div>

      <div class="service">
        <h3>Reels</h3>
        <p>Vídeos modernos e envolventes.</p>
      </div>

    </div>

  </section>

  <!-- PORTFÓLIO -->

  <section id="portfolio">

    <h2 class="title">
      Nosso <span>Portfólio</span>
    </h2>

    <div class="portfolio">

      <img src="https://images.unsplash.com/photo-1492691527719-9d1e07e534b4?q=80&w=1200&auto=format&fit=crop">

      <img src="https://images.unsplash.com/photo-1516035069371-29a1b244cc32?q=80&w=1200&auto=format&fit=crop">

      <img src="https://images.unsplash.com/photo-1500530855697-b586d89ba3ee?q=80&w=1200&auto=format&fit=crop">

    </div>

  </section>

  <!-- DIFERENCIAL -->

  <section>

    <h2 class="title">
      Mais do que gravar vídeos.
      <span>Nós contamos histórias.</span>
    </h2>

    <div class="timeline">

      <div class="timeline-item">
        <div class="number">1</div>
        <h3>Planejamento Criativo</h3>
      </div>

      <div class="timeline-item">
        <div class="number">2</div>
        <h3>Captação Profissional</h3>
      </div>

      <div class="timeline-item">
        <div class="number">3</div>
        <h3>Edição Cinematográfica</h3>
      </div>

      <div class="timeline-item">
        <div class="number">4</div>
        <h3>Entrega Premium</h3>
      </div>

    </div>

  </section>

  <!-- DEPOIMENTOS -->

  <section>

    <h2 class="title">
      O que nossos <span>clientes dizem</span>
    </h2>

    <div class="testimonials">

      <div class="testimonial">
        <p>
          “Simplesmente perfeito. O vídeo ficou emocionante!”
        </p>
      </div>

      <div class="testimonial">
        <p>
          “Qualidade absurda e atendimento incrível.”
        </p>
      </div>

      <div class="testimonial">
        <p>
          “O drone deixou nosso evento cinematográfico.”
        </p>
      </div>

    </div>

  </section>

  <!-- CONTADOR -->

  <section>

    <h2 class="title">
      Resultados que <span>impressionam</span>
    </h2>

    <div class="counter">

      <div class="counter-box">
        <h2>+300</h2>
        <p>Vídeos Produzidos</p>
      </div>

      <div class="counter-box">
        <h2>+500</h2>
        <p>Clientes Atendidos</p>
      </div>

      <div class="counter-box">
        <h2>+50</h2>
        <p>Eventos Cobertos</p>
      </div>

      <div class="counter-box">
        <h2>+100</h2>
        <p>Reels Criados</p>
      </div>

    </div>

  </section>

  <!-- CONTATO -->

  <section id="contato">

    <h2 class="title">
      Entre em <span>Contato</span>
    </h2>

    <div class="contact">

      <form>

        <input type="text" placeholder="Seu nome">

        <input type="email" placeholder="Seu email">

        <textarea placeholder="Digite sua mensagem"></textarea>

        <button class="btn">
          Enviar Mensagem
        </button>

      </form>

      <iframe
      src="https://www.google.com/maps/embed?pb=!1m18!1m12!1m3!1d127438.48319806045!2d-47.9777!3d-15.7939"
      allowfullscreen=""
      loading="lazy">
      </iframe>

    </div>

  </section>

  <!-- FOOTER -->

  <footer>

    <div class="logo">
      Victor & Ana <span>Filmes</span>
    </div>

    <br>

    <p>
      Victor & Ana Filmes © 2026 — Transformando momentos em cinema.
    </p>

    <br>

    <p>
      Victor: (61) 9341-3543
    </p>

    <p>
      Ana: (61) 9529-4160
    </p>

  </footer>

  <!-- WHATSAPP -->

  <a
    href="https://wa.me/556193413543"
    class="whatsapp">
    🎥
  </a>

  <!-- SCRIPT -->

  <script>

    // LOADING

    window.addEventListener('load', ()=>{

      setTimeout(()=>{

        document.getElementById('loader').style.opacity='0';

        setTimeout(()=>{

          document.getElementById('loader').style.display='none';

        },1000);

      },2000);

    });

    // SCROLL REVEAL

    const observer = new IntersectionObserver((entries)=>{

      entries.forEach((entry)=>{

        if(entry.isIntersecting){

          entry.target.style.opacity='1';
          entry.target.style.transform='translateY(0)';

        }

      });

    });

    document.querySelectorAll('section').forEach((section)=>{

      section.style.opacity='0';
      section.style.transform='translateY(50px)';
      section.style.transition='1s';

      observer.observe(section);

    });

  </script>

</body>
</html>
