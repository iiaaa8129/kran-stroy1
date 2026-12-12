<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<meta name="description" content="Обзор стреловых кранов: виды, характеристики, применение, фотогалерея грузоподъёмных машин.">
<title>Кран Строй — обзор</title>
<link rel="icon" href="data:,">
<style>
  :root{
    --blue:#1e5bb8;
    --blue-dark:#0d3a7a;
    --blue-deep:#092a5c;
    --blue-light:#e8f1ff;
    --white:#ffffff;
    --gray:#5a6b82;
    --border:#c9dcf5;
    --yellow:#f7b500;
    --yellow-dark:#c98f00;
    --orange:#c2510a;
    --red:#c13a26;
    --teal:#0a7a6a;
    --violet:#6a3ab8;
  }
  *{margin:0;padding:0;box-sizing:border-box;}
  html{scroll-behavior:smooth;}
  body{
    font-family:'Segoe UI',Arial,sans-serif;
    background:var(--blue-light);
    color:var(--blue-dark);
    line-height:1.6;
    position:relative;
  }
  body::before{
    content:"";
    position:fixed;
    inset:0;
    z-index:-1;
    background-color:var(--blue-light);
    background-image:
      linear-gradient(rgba(30,91,184,.05) 1px, transparent 1px),
      linear-gradient(90deg, rgba(30,91,184,.05) 1px, transparent 1px),
      url("https://commons.wikimedia.org/wiki/Special:FilePath/Tower_crane_aerial_01.jpg?width=1600");
    background-size:32px 32px, 32px 32px, cover;
    background-position:0 0, 0 0, center;
    background-repeat:repeat, repeat, no-repeat;
    opacity:.14;
  }
  header{
    background-color:var(--blue-deep);
    background-image:
      linear-gradient(135deg, rgba(9,42,92,.88), rgba(30,91,184,.72)),
      url("https://commons.wikimedia.org/wiki/Special:FilePath/Tower_cranes_on_the_construction.jpg?width=1920");
    background-size:cover;
    background-position:center;
    background-repeat:no-repeat;
    color:var(--white);
    padding:90px 20px;
    text-align:center;
    border-bottom:6px solid var(--yellow);
  }
  header h1{
    font-size:2.6rem;
    margin-bottom:10px;
    text-shadow:0 3px 10px rgba(0,0,0,.4);
    letter-spacing:1px;
  }
  header p{
    font-size:1.15rem;
    opacity:.95;
    text-shadow:0 2px 6px rgba(0,0,0,.4);
  }
  .hazard{
    height:12px;
    background:repeating-linear-gradient(
      -45deg,
      var(--yellow) 0 18px,
      var(--blue-deep) 18px 36px
    );
  }
  nav{
    background:var(--white);
    box-shadow:0 2px 8px rgba(13,58,122,.1);
    position:sticky;top:0;z-index:10;
  }
  nav ul{
    display:flex;justify-content:center;gap:8px 30px;
    list-style:none;padding:15px;
    flex-wrap:wrap;
  }
  nav a{
    color:var(--blue);text-decoration:none;font-weight:600;
    padding:6px 12px;border-radius:6px;transition:.2s;
  }
  nav a:hover{background:var(--blue-light);color:var(--blue-deep);}
  a:focus-visible,
  button:focus-visible{
    outline:3px solid var(--blue);
    outline-offset:2px;
  }
  footer a:focus-visible{outline-color:var(--yellow);}
  main{max-width:960px;margin:0 auto;padding:40px 20px;}
  section{
    background:rgba(255,255,255,.96);
    border-radius:14px;
    padding:30px;
    margin-bottom:30px;
    box-shadow:0 4px 16px rgba(13,58,122,.08);
    scroll-margin-top:80px;
    border-top:4px solid var(--blue);
  }
  /* Цветные полосы секций — добавляют красок и различают блоки */
  #about{border-top-color:var(--blue);}
  #types{border-top-color:var(--orange);}
  #gallery{border-top-color:var(--teal);}
  #specs{border-top-color:var(--red);}

  h2{
    color:var(--blue);
    font-size:1.5rem;
    margin-bottom:15px;
    border-left:6px solid var(--yellow);
    padding-left:12px;
  }
  #types h2{border-left-color:var(--orange);}
  #gallery h2{border-left-color:var(--teal);}
  #specs h2{border-left-color:var(--red);}

  .lead{
    font-size:1.05rem;
    color:var(--gray);
  }
  .cards{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(230px,1fr));
    gap:20px;
    margin-top:20px;
  }
  .card{
    background:var(--blue-light);
    border:1px solid var(--border);
    border-left:6px solid var(--blue);
    border-radius:12px;
    padding:20px;
    transition:.25s;
  }
  .card:hover{
    transform:translateY(-4px);
    box-shadow:0 6px 18px rgba(30,91,184,.15);
    border-left-color:var(--yellow-dark);
  }
  .card img{
    width:100%;
    height:150px;
    object-fit:cover;
    border-radius:8px;
    margin-bottom:12px;
    background:var(--border);
    display:block;
  }
  .card h3{color:var(--blue-dark);margin-bottom:8px;font-size:1.1rem;}
  .card p{color:var(--gray);font-size:.95rem;}
  .tag{
    display:inline-block;
    font-size:.75rem;
    font-weight:700;
    letter-spacing:.5px;
    text-transform:uppercase;
    color:var(--white);
    background:var(--blue);
    border-radius:20px;
    padding:2px 10px;
    margin-bottom:10px;
  }
  .card--mobile{border-left-color:var(--blue);}
  .card--mobile .tag{background:var(--blue);}
  .card--tower{border-left-color:var(--orange);}
  .card--tower .tag{background:var(--orange);}
  .card--gantry{border-left-color:var(--teal);}
  .card--gantry .tag{background:var(--teal);}
  .card--crawler{border-left-color:var(--red);}
  .card--crawler .tag{background:var(--red);}
  .card.card--mobile:hover,
  .card.card--tower:hover,
  .card.card--gantry:hover,
  .card.card--crawler:hover{border-left-color:var(--yellow-dark);}
  .gallery{
    display:grid;
    grid-template-columns:repeat(auto-fit,minmax(240px,1fr));
    gap:16px;
    margin-top:20px;
  }
  .gallery figure{
    margin:0;
    border-radius:12px;
    overflow:hidden;
    box-shadow:0 4px 14px rgba(13,58,122,.12);
    position:relative;
    transition:box-shadow .3s;
  }
  .gallery figure:hover{
    box-shadow:0 8px 24px rgba(10,122,106,.3);
  }
  .gallery img{
    width:100%;
    height:200px;
    object-fit:cover;
    display:block;
    transition:transform .35s;
    background:var(--border);
  }
  .gallery figure:hover img{transform:scale(1.06);}
  .gallery figcaption{
    position:absolute;
    left:0;right:0;bottom:0;
    padding:8px 12px;
    font-size:.8rem;
    color:var(--white);
    background:linear-gradient(transparent, rgba(9,42,92,.85));
  }
  .specs{margin-top:10px;}
  .specs div{
    padding:8px 0;
    border-bottom:1px dashed var(--border);
    display:flex;justify-content:space-between;gap:20px;
  }
  .specs div:last-child{border-bottom:none;}
  .specs dt{color:var(--gray);}
  .specs dd{font-weight:600;color:var(--red);text-align:right;}
  footer{
    background:var(--blue-deep);
    color:var(--white);
    text-align:center;
    padding:25px 20px;
    font-size:.85rem;
    border-top:6px solid var(--yellow);
  }
  footer a{color:var(--yellow);}
  footer .credits{
    margin-top:10px;
    font-size:.75rem;
    opacity:.85;
    line-height:1.8;
  }
  @media(max-width:600px){
    header h1{font-size:1.8rem;}
    header{padding:60px 16px;}
    section{padding:20px;scroll-margin-top:120px;}
    .gallery img{height:160px;}
  }
  @media (prefers-reduced-motion: reduce){
    *,*::before,*::after{
      scroll-behavior:auto !important;
      transition:none !important;
    }
    .card:hover,
    .gallery figure:hover img{transform:none;}
  }
</style>
</head>
<body>

<header>
  <h1>Кран Строй</h1>
  <p>Обзор, характеристики и применение</p>
</header>

<div class="hazard" aria-hidden="true"></div>

<nav aria-label="Основная навигация">
  <ul>
    <li><a href="#about">О кранах</a></li>
    <li><a href="#types">Виды</a></li>
    <li><a href="#gallery">Галерея</a></li>
    <li><a href="#specs">Характеристики</a></li>
  </ul>
</nav>

<main>

  <section id="about" aria-labelledby="about-title">
    <h2 id="about-title">Что такое стреловой кран?</h2>
    <p>Стреловой кран — это грузоподъёмная машина с поворотной стрелой, предназначенная для подъёма и перемещения грузов. Такие краны широко применяются на строительных площадках, в портах, на складах и в промышленности. Основное отличие — наличие стрелы, которая может менять вылет и угол наклона.</p>
  </section>

  <section id="types" aria-labelledby="types-title">
    <h2 id="types-title">Основные виды</h2>
    <div class="cards">
      <article class="card card--mobile">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/A_130t_mobile_crane.jpg?width=800" alt="Автомобильный кран на шасси грузовика" loading="lazy">
        <span class="tag">на колёсах</span>
        <h3>Автомобильный кран</h3>
        <p>Монтируется на шасси грузовика. Быстро перемещается между объектами, подходит для монтажных и аварийных работ.</p>
      </article>
      <article class="card card--tower">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Tower_crane.jpg?width=800" alt="Башенный кран на фоне неба" loading="lazy">
        <span class="tag">высотный</span>
        <h3>Башенный кран</h3>
        <p>Стационарная или рельсовая конструкция с большой высотой подъёма. Основной инструмент при возведении высотных зданий.</p>
      </article>
      <article class="card card--gantry">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Container_crane,_(1).JPG?width=800" alt="Портальный контейнерный кран" loading="lazy">
        <span class="tag">портовый</span>
        <h3>Портальный кран</h3>
        <p>Работает на рельсах в портах и на складах. Отличается высокой грузоподъёмностью и большим вылетом стрелы.</p>
      </article>
      <article class="card card--crawler">
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Crawler_crane_2.jpg?width=800" alt="Гусеничный кран на гусеничном ходу" loading="lazy">
        <span class="tag">вездеход</span>
        <h3>Гусеничный кран</h3>
        <p>Обладает высокой проходимостью и устойчивостью. Используется на неровных площадках и при тяжёлых грузах.</p>
      </article>
    </div>
  </section>

  <section id="gallery" aria-labelledby="gallery-title">
    <h2 id="gallery-title">Краны в деле</h2>
    <p class="lead">Галерея рабочих машин — от портов Роттердама до строек Дрездена.</p>
    <div class="gallery">
      <figure>
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Portainer_(gantry_crane).jpg?width=1200" alt="Портальный кран-перегружатель в порту" loading="lazy">
        <figcaption>Порт Роттердам, Нидерланды</figcaption>
      </figure>
      <figure>
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Crawler_crane,_dresden.JPG?width=1200" alt="Гусеничный кран на строительстве моста" loading="lazy">
        <figcaption>Стройка моста, Дрезден</figcaption>
      </figure>
      <figure>
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Liebherr_crane_assembled.jpg?width=1200" alt="Сборка портального крана Liebherr в порту" loading="lazy">
        <figcaption>Порт Белфаст, Великобритания</figcaption>
      </figure>
      <figure>
        <img src="https://commons.wikimedia.org/wiki/Special:FilePath/Tower_crane_aerial_01.jpg?width=1200" alt="Вид с воздуха на башенный кран на строительной площадке" loading="lazy">
        <figcaption>Вид с высоты птичьего полёта</figcaption>
      </figure>
    </div>
  </section>

  <section id="specs" aria-labelledby="specs-title">
    <h2 id="specs-title">Типовые характеристики</h2>
    <dl class="specs">
      <div><dt>Грузоподъёмность</dt><dd>до 130 т и более</dd></div>
      <div><dt>Вылет стрелы</dt><dd>до 60 м</dd></div>
      <div><dt>Высота подъёма</dt><dd>до 80 м</dd></div>
      <div><dt>Скорость подъёма</dt><dd>до 60 м/мин</dd></div>
      <div><dt>Привод</dt><dd>электрический / гидравлический</dd></div>
    </dl>
  </section>

</main>

<div class="hazard" aria-hidden="true"></div>

<footer>
  <p>&copy; 2025 Кран Строй — учебный проект. Все данные приблизительные.</p>
  <p class="credits">Фото:
    <a href="https://commons.wikimedia.org/wiki/File:Tower_cranes_on_the_construction.jpg" target="_blank" rel="noopener noreferrer">Anaxibia</a> (CC BY 4.0) ·
    <a href="https://commons.wikimedia.org/wiki/File:Tower_crane_aerial_01.jpg" target="_blank" rel="noopener noreferrer">Wikideas1</a> (CC0) ·
    <a href="https://commons.wikimedia.org/wiki/File:A_130t_mobile_crane.jpg" target="_blank" rel="noopener noreferrer">MikeTask</a> (CC BY-SA 4.0) ·
    <a href="https://commons.wikimedia.org/wiki/File:Tower_crane.jpg" target="_blank" rel="noopener noreferrer">Nebrot</a> (CC BY-SA) ·
    <a href="https://commons.wikimedia.org/wiki/File:Container_crane,_(1).JPG" target="_blank" rel="noopener noreferrer">Boatbuilder</a> (CC BY-SA) ·
    <a href="https://commons.wikimedia.org/wiki/File:Crawler_crane_2.jpg" target="_blank" rel="noopener noreferrer">Wikideas1</a> (CC0) ·
    <a href="https://commons.wikimedia.org/wiki/File:Portainer_(gantry_crane).jpg" target="_blank" rel="noopener noreferrer">M.Minderhoud</a> (CC BY-SA) ·
    <a href="https://commons.wikimedia.org/wiki/File:Crawler_crane,_dresden.JPG" target="_blank" rel="noopener noreferrer">Asmodai</a> (CC BY-SA) ·
    <a href="https://commons.wikimedia.org/wiki/File:Liebherr_crane_assembled.jpg" target="_blank" rel="noopener noreferrer">Belfast Dissenter</a> (CC BY-SA 4.0) — Wikimedia Commons
  </p>
</footer>

</body>
</html>
