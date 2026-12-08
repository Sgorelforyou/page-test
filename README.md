
<div id="flower-room">
  <style>
    #flower-room {
      --bg: #f8f6f1;
      --ink: #292820;
      --muted: #7a766a;
      --accent: #78816a;
      --line: #e6e2d9;
      background: var(--bg);
      color: var(--ink);
      font-family: Arial, sans-serif;
      width: 100%;
      overflow-x: clip;
      scroll-behavior: smooth;
    }
    #flower-room * { box-sizing: border-box; }
    #flower-room a { color: inherit; text-decoration: none; }
    #flower-room button { font: inherit; cursor: pointer; }
    #flower-room [id^="fr-"] { scroll-margin-top: 90px; }
    #flower-room .container { width: min(1160px, 90%); margin: auto; }

    #flower-room .topbar-wrap {
      position: sticky; top: 0; z-index: 10;
      background: rgba(248,246,241,.94);
      backdrop-filter: blur(8px);
      border-bottom: 1px solid var(--line);
    }
    #flower-room .topbar {
      height: 76px; display: flex; align-items: center; justify-content: space-between;
    }
    #flower-room .logo { font-family: Georgia, serif; font-size: 25px; letter-spacing: 3px; }
    #flower-room .nav { display: flex; gap: 30px; font-size: 12px; letter-spacing: 1px; text-transform: uppercase; }
    #flower-room .nav a:hover { color: var(--accent); }
    #flower-room .header-order {
      padding: 12px 20px; border: 1px solid var(--ink);
      font-size: 11px; letter-spacing: 1px; text-transform: uppercase; transition: .2s;
    }
    #flower-room .header-order:hover { background: var(--ink); color: #fff; }

    #flower-room .hero {
      padding: 55px 0 75px; display: grid; grid-template-columns: 1fr 1fr; gap: 55px; align-items: center;
    }
    #flower-room .eyebrow { font-size: 10px; letter-spacing: 3px; text-transform: uppercase; color: var(--muted); }
    #flower-room h1 {
      font-family: Georgia, serif; font-size: clamp(43px, 6vw, 76px);
      font-weight: normal; line-height: 1.08; margin: 25px 0;
    }
    #flower-room .hero-copy { color: var(--muted); line-height: 1.9; font-size: 14px; max-width: 400px; }
    #flower-room .main-btn {
      display: inline-flex; align-items: center; justify-content: center;
      margin-top: 28px; padding: 17px 28px; background: var(--ink); color: #fff;
      border: 1px solid var(--ink); font-size: 11px; letter-spacing: 1.5px;
      text-transform: uppercase; transition: .25s;
    }
    #flower-room .main-btn:hover { background: transparent; color: var(--ink); }
    #flower-room .hero-image {
      width: 100%; height: 530px; object-fit: cover; display: block; background: var(--line);
    }

    #flower-room .section { padding: 85px 0; border-top: 1px solid var(--line); }
    #flower-room .section-heading { text-align: center; margin-bottom: 45px; }
    #flower-room h2 {
      font-family: Georgia, serif; font-weight: normal; font-size: clamp(32px, 4vw, 46px); margin: 15px 0;
    }
    #flower-room .section-subtitle { font-size: 13px; color: var(--muted); }

    #flower-room .products { display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; }
    #flower-room .product { overflow: hidden; }
    #flower-room .product img {
      width: 100%; height: 350px; object-fit: cover; display: block;
      background: var(--line); transition: transform .4s;
    }
    #flower-room .product:hover img { transform: scale(1.035); }
    #flower-room .product-info { padding: 17px 0; }
    #flower-room .product-name { font-family: Georgia, serif; font-size: 21px; }
    #flower-room .product-bottom { display: flex; align-items: center; justify-content: space-between; margin-top: 12px; }
    #flower-room .price { font-size: 14px; color: var(--muted); }
    #flower-room .buy-btn {
      border: 1px solid var(--ink); padding: 10px 15px; font-size: 10px;
      letter-spacing: 1px; text-transform: uppercase; transition: .2s;
    }
    #flower-room .buy-btn:hover { background: var(--ink); color: #fff; }

    #flower-room .steps { display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; text-align: center; }
    #flower-room .step-num { font-family: Georgia, serif; font-size: 44px; color: var(--accent); }
    #flower-room .step strong { display: block; font-family: Georgia, serif; font-size: 21px; font-weight: normal; margin: 8px 0; }
    #flower-room .step span { color: var(--muted); font-size: 13px; line-height: 1.7; }

    #flower-room .about { display: grid; grid-template-columns: 1fr 1fr; gap: 65px; align-items: center; }
    #flower-room .about img { width: 100%; height: 430px; object-fit: cover; background: var(--line); }
    #flower-room .about-text p { font-size: 14px; color: var(--muted); line-height: 2; }
    #flower-room .features { display: grid; grid-template-columns: repeat(3, 1fr); gap: 30px; text-align: center; margin-top: 55px; }
    #flower-room .feature { padding: 25px 15px; border: 1px solid var(--line); }
    #flower-room .feature strong { display: block; font-family: Georgia, serif; font-size: 21px; font-weight: normal; margin-bottom: 10px; }
    #flower-room .feature span { color: var(--muted); font-size: 12px; }

    #flower-room .contact { text-align: center; background: #eae9e0; padding: 85px 20px; }
    #flower-room .contact p { color: #6b6a61; font-size: 14px; line-height: 1.9; }
    #flower-room .footer {
      padding: 30px 0; display: flex; align-items: center; justify-content: space-between;
      gap: 20px; font-size: 11px; color: var(--muted);
    }
    #flower-room .footer .logo { color: var(--ink); font-size: 20px; }

    #flower-room a:focus-visible, #flower-room button:focus-visible { outline: 2px solid var(--accent); outline-offset: 4px; }

    #flower-room .reveal { opacity: 0; transform: translateY(18px); transition: opacity .7s, transform .7s; }
    #flower-room .reveal.visible { opacity: 1; transform: none; }
    @media (prefers-reduced-motion: reduce) {
      #flower-room { scroll-behavior: auto; }
      #flower-room .reveal { opacity: 1; transform: none; transition: none; }
    }

    @media (max-width: 760px) {
      #flower-room .topbar { height: auto; min-height: 70px; flex-wrap: wrap; gap: 12px; padding: 14px 0; }
      #flower-room .logo { font-size: 21px; }
      #flower-room .nav { order: 3; width: 100%; justify-content: space-between; gap: 10px; font-size: 10px; }
      #flower-room .header-order { padding: 10px 12px; font-size: 9px; }
      #flower-room [id^="fr-"] { scroll-margin-top: 120px; }
      #flower-room .hero { padding: 45px 0; grid-template-columns: 1fr; gap: 30px; }
      #flower-room h1 { font-size: 48px; }
      #flower-room .hero-image { height: 380px; }
      #flower-room .section { padding: 60px 0; }
      #flower-room .products { grid-template-columns: repeat(2, minmax(0, 1fr)); gap: 20px 12px; }
      #flower-room .product img { height: 230px; }
      #flower-room .product-name { font-size: 17px; }
      #flower-room .product-bottom { align-items: flex-start; flex-direction: column; gap: 12px; }
      #flower-room .buy-btn { width: 100%; text-align: center; }
      #flower-room .steps, #flower-room .features { grid-template-columns: 1fr; gap: 18px; }
      #flower-room .about { grid-template-columns: 1fr; gap: 30px; }
      #flower-room .about img { height: 330px; }
      #flower-room .footer { flex-direction: column; text-align: center; }
    }
    @media (max-width: 370px) {
      #flower-room .products { grid-template-columns: 1fr; }
      #flower-room .product img { height: 300px; }
      #flower-room h1 { font-size: 40px; }
    }
  </style>

  <div class="topbar-wrap">
    <div class="container">
      <header class="topbar">
        <a href="#fr-home" class="logo">FLOWER ROOM</a>
        <nav class="nav" aria-label="Основное меню">
          <a href="#fr-home">Главная</a>
          <a href="#fr-catalog">Букеты</a>
          <a href="#fr-how">Как заказать</a>
          <a href="#fr-about">О нас</a>
          <a href="#fr-contact">Контакты</a>
        </nav>
        <a class="header-order tg-link" href="https://t.me/sgorelforyou" target="_blank" rel="noopener">Заказать</a>
      </header>
    </div>
  </div>

  <div class="container">
    <main>
      <section class="hero" id="fr-home">
        <div>
          <div class="eyebrow">Цветочная мастерская · Николаев</div>
          <h1>Цветы,<br>которые говорят<br>за вас.</h1>
          <p class="hero-copy">
            Создаём авторские букеты с любовью к каждой детали.
            Помогаем сделать ваши особенные моменты ещё красивее.
          </p>
          <a href="#fr-catalog" class="main-btn">Выбрать букет →</a>
        </div>
        <img class="hero-image"
          src="https://images.unsplash.com/photo-1490750967868-88aa4486c946?auto=format&fit=crop&w=1000&q=85"
          alt="Красивый цветочный букет">
      </section>

      <section class="section" id="fr-catalog">
        <div class="section-heading reveal">
          <div class="eyebrow">Наша коллекция</div>
          <h2>Популярные букеты</h2>
          <p class="section-subtitle">Цветочные композиции для ваших особенных событий</p>
        </div>

        <div class="products">
          <article class="product reveal">
            <img src="https://images.unsplash.com/photo-1520763185298-1b434c919102?auto=format&fit=crop&w=700&q=85" alt="Букет «Нежность»" loading="lazy">
            <div class="product-info">
              <div class="product-name">Нежность</div>
              <div class="product-bottom">
                <span class="price">1 200 грн</span>
                <a class="buy-btn tg-order" data-product="Нежность" href="https://t.me/sgorelforyou" target="_blank" rel="noopener">Заказать</a>
              </div>
            </div>
          </article>

          <article class="product reveal">
            <img src="https://images.unsplash.com/photo-1561181286-d3fee7d55364?auto=format&fit=crop&w=700&q=85" alt="Букет «Розовая мечта»" loading="lazy">
            <div class="product-info">
              <div class="product-name">Розовая мечта</div>
              <div class="product-bottom">
                <span class="price">1 500 грн</span>
                <a class="buy-btn tg-order" data-product="Розовая мечта" href="https://t.me/sgorelforyou" target="_blank" rel="noopener">Заказать</a>
              </div>
            </div>
          </article>

          <article class="product reveal">
            <img src="https://images.unsplash.com/photo-1494972308805-463bc619d34e?auto=format&fit=crop&w=700&q=85" alt="Букет «Эстетика»" loading="lazy">
            <div class="product-info">
              <div class="product-name">Эстетика</div>
              <div class="product-bottom">
                <span class="price">1 800 грн</span>
                <a class="buy-btn tg-order" data-product="Эстетика" href="https://t.me/sgorelforyou" target="_blank" rel="noopener">Заказать</a>
              </div>
            </div>
          </article>

          <article class="product reveal">
            <img src="https://images.unsplash.com/photo-1508610048659-a06b669e3321?auto=format&fit=crop&w=700&q=85" alt="Букет «Весеннее утро»" loading="lazy">
            <div class="product-info">
              <div class="product-name">Весеннее утро</div>
              <div class="product-bottom">
                <span class="price">950 грн</span>
                <a class="buy-btn tg-order" data-product="Весеннее утро" href="https://t.me/sgorelforyou" target="_blank" rel="noopener">Заказать</a>
              </div>
            </div>
          </article>

          <article class="product reveal">
            <img src="https://images.unsplash.com/photo-1487530811176-3780de880c2d?auto=format&fit=crop&w=700&q=85" alt="Букет «Летняя история»" loading="lazy">
            <div class="product-info">
              <div class="product-name">Летняя история</div>
              <div class="product-bottom">
                <span class="price">1 350 грн</span>
                <a class="buy-btn tg-order" data-product="Летняя история" href="https://t.me/sgorelforyou" target="_blank" rel="noopener">Заказать</a>
              </div>
            </div>
          </article>

          <article class="product reveal">
            <img src="https://images.unsplash.com/photo-1526047932273-341f2a7631f9?auto=format&fit=crop&w=700&q=85" alt="Букет «Для тебя»" loading="lazy">
            <div class="product-info">
              <div class="product-name">Для тебя</div>
              <div class="product-bottom">
                <span class="price">1 600 грн</span>
                <a class="buy-btn tg-order" data-product="Для тебя" href="https://t.me/sgorelforyou" target="_blank" rel="noopener">Заказать</a>
              </div>
            </div>
          </article>
        </div>
      </section>

      <section class="section" id="fr-how">
        <div class="section-heading reveal">
          <div class="eyebrow">Всё просто</div>
          <h2>Как заказать</h2>
        </div>
        <div class="steps">
          <div class="step reveal">
            <div class="step-num">01</div>
            <strong>Выберите букет</strong>
            <span>Нажмите «Заказать» под понравившимся букетом или напишите нам свою идею.</span>
          </div>
          <div class="step reveal">
            <div class="step-num">02</div>
            <strong>Напишите в Telegram</strong>
            <span>Сообщение с названием букета откроется автоматически. Уточним дату и адрес.</span>
          </div>
          <div class="step reveal">
            <div class="step-num">03</div>
            <strong>Получите цветы</strong>
            <span>Соберём букет и привезём по Николаеву или подготовим к самовывозу.</span>
          </div>
        </div>
      </section>

      <section class="section" id="fr-about">
        <div class="about">
          <img src="https://images.unsplash.com/photo-1457089328109-e5d9bd499191?auto=format&fit=crop&w=900&q=85" alt="Цветочная мастерская" loading="lazy">
          <div class="about-text reveal">
            <div class="eyebrow">Наша философия</div>
            <h2>Красота в каждой детали.</h2>
            <p>FLOWER ROOM — пространство, где цветы становятся способом выразить чувства. Мы создаём композиции, уделяя внимание каждой детали.</p>
            <p>Подберём букет для дня рождения, свидания, праздника или просто хорошего настроения.</p>
            <a href="#fr-contact" class="main-btn">Связаться с нами</a>
          </div>
        </div>

        <div class="features">
          <div class="feature reveal">
            <strong>Свежие цветы</strong>
            <span>Внимательно выбираем каждую композицию</span>
          </div>
          <div class="feature reveal">
            <strong>Авторский дизайн</strong>
            <span>Индивидуальный подход к каждому букету</span>
          </div>
          <div class="feature reveal">
            <strong>Доставка</strong>
            <span>По Николаеву по предварительному согласованию</span>
          </div>
        </div>
      </section>

      <section class="contact reveal" id="fr-contact">
        <div class="eyebrow">Будем рады вашему заказу</div>
        <h2>Подарите немного красоты.</h2>
        <p>Николаев, Украина<br>Работаем по предварительным заказам</p>
        <a href="https://t.me/sgorelforyou" target="_blank" rel="noopener" class="main-btn tg-link">Написать в Telegram →</a>
        <p style="margin-top:25px">Telegram: <a href="https://t.me/sgorelforyou" target="_blank" rel="noopener">@sgorelforyou</a></p>
      </section>
    </main>

    <footer class="footer">
      <a href="#fr-home" class="logo">FLOWER ROOM</a>
      <span>© 2026 FLOWER ROOM. Все права защищены.</span>
      <a href="#fr-contact">Контакты</a>
    </footer>
  </div>

  <script>
    (function () {
      var root = document.getElementById('flower-room');
      if (!root) return;

      // Меняйте имя пользователя только здесь (без @)
      var telegramUsername = 'sgorelforyou';
      var base = 'https://t.me/' + telegramUsername;

      root.querySelectorAll('.tg-link').forEach(function (a) { a.href = base; });

      // Кнопка «Заказать» открывает чат с готовым сообщением
      root.querySelectorAll('.tg-order').forEach(function (a) {
        var msg = 'Здравствуйте! Хочу заказать букет: ' + a.getAttribute('data-product');
        a.href = base + '?text=' + encodeURIComponent(msg);
      });

      // Плавное появление блоков при прокрутке
      var items = root.querySelectorAll('.reveal');
      if ('IntersectionObserver' in window) {
        var io = new IntersectionObserver(function (entries) {
          entries.forEach(function (e) {
            if (e.isIntersecting) { e.target.classList.add('visible'); io.unobserve(e.target); }
          });
        }, { threshold: 0.12 });
        items.forEach(function (el) { io.observe(el); });
      } else {
        items.forEach(function (el) { el.classList.add('visible'); });
      }
    })();
  </script>
</div>
