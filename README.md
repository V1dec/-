<!doctype html>
<html lang="ru">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Стул у окна — специальный проект</title>
    <meta
      name="description"
      content="Премьера мини-фильма «Стул у окна» и старт социальной инициативы по поддержке детей, находящихся на лечении, и их семей."
    />
    <style>
      :root {
        --bg: #f6f8fb;
        --surface: rgba(255, 255, 255, 0.82);
        --surface-strong: #ffffff;
        --text: #18212b;
        --muted: #5d6a79;
        --soft: #8895a5;
        --line: rgba(24, 33, 43, 0.1);
        --line-strong: rgba(24, 33, 43, 0.16);
        --accent: #8da4bb;
        --accent-deep: #647a91;
        --graphite: #2e3946;
        --shadow: 0 20px 60px rgba(19, 28, 36, 0.08);
        --radius-xl: 32px;
        --radius-lg: 24px;
        --radius-md: 18px;
        --radius-sm: 14px;
        --container: 1240px;
      }

      * { box-sizing: border-box; }
      html { scroll-behavior: smooth; }
      body {
        margin: 0;
        font-family: Inter, ui-sans-serif, system-ui, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
        color: var(--text);
        background:
          radial-gradient(circle at top left, rgba(173, 190, 207, 0.22), transparent 34%),
          radial-gradient(circle at right 20%, rgba(132, 153, 176, 0.12), transparent 22%),
          linear-gradient(180deg, #f9fbfd 0%, #f4f7fa 100%);
        line-height: 1.6;
      }

      img { max-width: 100%; display: block; }
      a { color: inherit; text-decoration: none; }
      button, input, textarea { font: inherit; }

      .container {
        width: min(calc(100% - 40px), var(--container));
        margin: 0 auto;
      }

      .site-header {
        position: sticky;
        top: 0;
        z-index: 40;
        backdrop-filter: blur(18px);
        background: rgba(248, 251, 253, 0.76);
        border-bottom: 1px solid rgba(24, 33, 43, 0.06);
      }

      .header-row {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 24px;
        min-height: 82px;
      }

      .brand {
        display: flex;
        align-items: center;
        gap: 16px;
      }

      .brand-mark {
        width: 46px;
        height: 46px;
        border-radius: 16px;
        background: linear-gradient(135deg, #72879d 0%, #b2c0cf 100%);
        color: white;
        display: grid;
        place-items: center;
        font-weight: 700;
        letter-spacing: 0.08em;
        box-shadow: inset 0 1px 0 rgba(255,255,255,0.3), 0 10px 30px rgba(88, 112, 136, 0.18);
      }

      .brand-copy strong {
        display: block;
        font-size: 14px;
        font-weight: 700;
        letter-spacing: 0.04em;
        text-transform: uppercase;
      }

      .brand-copy span {
        display: block;
        color: var(--muted);
        font-size: 13px;
        margin-top: 2px;
      }

      .nav {
        display: flex;
        align-items: center;
        gap: 18px;
        flex-wrap: wrap;
        justify-content: flex-end;
      }

      .nav a {
        font-size: 14px;
        color: var(--muted);
        transition: color .2s ease, opacity .2s ease;
      }

      .nav a:hover { color: var(--text); }

      .hero {
        padding: 42px 0 28px;
      }

      .hero-card {
        display: grid;
        grid-template-columns: 1.05fr 0.95fr;
        gap: 26px;
        align-items: stretch;
        padding: 26px;
        border: 1px solid rgba(24, 33, 43, 0.08);
        background: linear-gradient(180deg, rgba(255,255,255,0.85), rgba(255,255,255,0.72));
        border-radius: 36px;
        box-shadow: var(--shadow);
      }

      .hero-copy {
        padding: 26px;
        display: flex;
        flex-direction: column;
        justify-content: space-between;
        min-height: 620px;
      }

      .eyebrow {
        display: inline-flex;
        align-items: center;
        gap: 10px;
        padding: 10px 14px;
        border-radius: 999px;
        color: var(--graphite);
        border: 1px solid rgba(24, 33, 43, 0.08);
        background: rgba(255,255,255,0.64);
        width: fit-content;
        font-size: 13px;
      }

      .eyebrow::before {
        content: "";
        width: 8px;
        height: 8px;
        border-radius: 50%;
        background: var(--accent-deep);
        box-shadow: 0 0 0 5px rgba(141,164,187,0.14);
      }

      h1 {
        font-family: Georgia, "Times New Roman", serif;
        font-size: clamp(48px, 7vw, 94px);
        line-height: 0.95;
        letter-spacing: -0.04em;
        margin: 18px 0 18px;
        font-weight: 500;
      }

      .hero-subtitle {
        max-width: 680px;
        font-size: clamp(18px, 2vw, 22px);
        color: var(--graphite);
        line-height: 1.5;
        margin: 0 0 28px;
      }

      .hero-meta {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 14px;
        margin-top: 34px;
      }

      .meta-card {
        padding: 18px;
        border-radius: 20px;
        background: rgba(248, 251, 253, 0.72);
        border: 1px solid rgba(24, 33, 43, 0.08);
      }

      .meta-card small {
        display: block;
        color: var(--soft);
        text-transform: uppercase;
        letter-spacing: 0.08em;
        font-size: 11px;
        margin-bottom: 8px;
      }

      .meta-card strong {
        display: block;
        font-size: 16px;
        font-weight: 600;
        line-height: 1.4;
      }

      .hero-visual {
        position: relative;
        overflow: hidden;
        border-radius: 28px;
        min-height: 620px;
        background:
          linear-gradient(180deg, rgba(228,236,244,0.78), rgba(208,218,228,0.92)),
          linear-gradient(120deg, #dbe4ec 0%, #eef2f6 100%);
        border: 1px solid rgba(24, 33, 43, 0.08);
      }

      .hero-visual::after {
        content: "";
        position: absolute;
        inset: 0;
        background: linear-gradient(180deg, rgba(255,255,255,0) 0%, rgba(23,34,44,0.08) 100%);
        pointer-events: none;
      }

      .hero-visual svg {
        width: 100%;
        height: 100%;
        display: block;
      }

      main { padding-bottom: 70px; }

      .section {
        padding: 28px 0;
      }

      .section-header {
        display: grid;
        grid-template-columns: 280px 1fr;
        gap: 24px;
        margin-bottom: 22px;
        align-items: end;
      }

      .section-tag {
        color: var(--soft);
        text-transform: uppercase;
        letter-spacing: 0.12em;
        font-size: 12px;
      }

      h2 {
        font-family: Georgia, "Times New Roman", serif;
        font-size: clamp(34px, 4vw, 54px);
        line-height: 1.05;
        letter-spacing: -0.04em;
        margin: 0;
        font-weight: 500;
      }

      .section-lead {
        font-size: 18px;
        color: var(--muted);
        max-width: 760px;
      }

      .grid-two {
        display: grid;
        grid-template-columns: 0.88fr 1.12fr;
        gap: 24px;
      }

      .card {
        background: var(--surface);
        border: 1px solid rgba(24, 33, 43, 0.08);
        border-radius: var(--radius-xl);
        box-shadow: var(--shadow);
      }

      .card-inner { padding: 30px; }

      .film-facts {
        display: grid;
        gap: 16px;
      }

      .fact {
        padding: 18px 0;
        border-bottom: 1px solid var(--line);
      }

      .fact:last-child { border-bottom: 0; padding-bottom: 0; }
      .fact small {
        display: block;
        color: var(--soft);
        text-transform: uppercase;
        letter-spacing: 0.08em;
        font-size: 11px;
        margin-bottom: 8px;
      }

      .fact p { margin: 0; font-size: 16px; color: var(--graphite); }

      .about-text {
        color: var(--graphite);
        font-size: 17px;
      }

      .about-text p:first-child { margin-top: 0; }
      .about-text p:last-child { margin-bottom: 0; }

      .press {
        padding: 34px;
      }

      .press-head {
        display: flex;
        align-items: center;
        justify-content: space-between;
        gap: 18px;
        padding-bottom: 22px;
        border-bottom: 1px solid var(--line);
        margin-bottom: 26px;
      }

      .press-title {
        font-size: 13px;
        letter-spacing: 0.12em;
        text-transform: uppercase;
        color: var(--soft);
      }

      .press-date {
        color: var(--muted);
        font-size: 14px;
      }

      .press h3 {
        font-family: Georgia, "Times New Roman", serif;
        font-size: clamp(30px, 3vw, 42px);
        line-height: 1.12;
        letter-spacing: -0.03em;
        font-weight: 500;
        margin: 0 0 22px;
      }

      .press p {
        margin: 0 0 18px;
        font-size: 17px;
        color: var(--graphite);
      }

      .press strong.inline-label { font-weight: 600; }

      .quote {
        margin-top: 30px;
        padding: 32px;
        border-radius: 28px;
        background: linear-gradient(180deg, rgba(140,160,180,0.12), rgba(255,255,255,0.6));
        border: 1px solid rgba(24, 33, 43, 0.08);
      }

      .quote blockquote {
        margin: 0;
        font-family: Georgia, "Times New Roman", serif;
        font-size: clamp(26px, 3vw, 38px);
        line-height: 1.25;
        letter-spacing: -0.03em;
        color: var(--text);
      }

      .quote figcaption {
        margin-top: 18px;
        color: var(--muted);
        font-size: 15px;
      }

      .player {
        padding: 0;
        overflow: hidden;
      }

      .player-shell {
        position: relative;
        aspect-ratio: 16 / 9;
        background:
          radial-gradient(circle at 50% 40%, rgba(181,196,211,0.26), transparent 28%),
          linear-gradient(135deg, #202a34 0%, #425261 100%);
        display: grid;
        place-items: center;
      }

      .player-shell::before {
        content: "Будущий медиаплеер · после публикации здесь будет размещена короткометражка";
        position: absolute;
        top: 20px;
        left: 20px;
        font-size: 12px;
        letter-spacing: 0.08em;
        text-transform: uppercase;
        color: rgba(255,255,255,0.7);
      }

      .play-button {
        width: 108px;
        height: 108px;
        border-radius: 50%;
        border: 1px solid rgba(255,255,255,0.28);
        background: rgba(255,255,255,0.12);
        backdrop-filter: blur(12px);
        display: grid;
        place-items: center;
        box-shadow: 0 30px 80px rgba(0,0,0,0.26);
      }

      .play-button::before {
        content: "";
        width: 0;
        height: 0;
        border-top: 16px solid transparent;
        border-bottom: 16px solid transparent;
        border-left: 24px solid white;
        margin-left: 6px;
      }

      .player-meta {
        display: flex;
        justify-content: space-between;
        gap: 16px;
        padding: 22px 26px;
        background: #fff;
        border-top: 1px solid rgba(24, 33, 43, 0.08);
      }

      .player-meta strong { display: block; font-size: 18px; }
      .player-meta span { color: var(--muted); font-size: 14px; }

      .initiative-grid,
      .materials-grid,
      .contacts-grid,
      .press-team-grid {
        display: grid;
        grid-template-columns: repeat(2, minmax(0, 1fr));
        gap: 24px;
      }

      .three-up {
        display: grid;
        grid-template-columns: repeat(3, minmax(0, 1fr));
        gap: 24px;
      }

      .bullet-list {
        display: grid;
        gap: 14px;
        margin-top: 22px;
      }

      .bullet {
        display: grid;
        grid-template-columns: 28px 1fr;
        gap: 14px;
        align-items: start;
      }

      .bullet i {
        display: inline-grid;
        place-items: center;
        width: 28px;
        height: 28px;
        border-radius: 50%;
        background: rgba(141,164,187,0.18);
        color: var(--accent-deep);
        font-style: normal;
        font-size: 14px;
        margin-top: 2px;
      }

      .bullet span { color: var(--graphite); }

      .partner-list,
      .team-list,
      .material-list { display: grid; gap: 14px; }

      .entity {
        padding: 18px 20px;
        border-radius: 18px;
        background: rgba(248, 251, 253, 0.78);
        border: 1px solid rgba(24, 33, 43, 0.08);
      }

      .entity strong {
        display: block;
        font-size: 16px;
        margin-bottom: 6px;
      }

      .entity span,
      .entity p {
        display: block;
        margin: 0;
        font-size: 14px;
        color: var(--muted);
      }

      .telegram-card {
        position: relative;
        overflow: hidden;
        background: linear-gradient(180deg, rgba(255,255,255,0.96), rgba(233,239,245,0.92));
      }

      .telegram-card::after {
        content: "";
        position: absolute;
        right: -50px;
        top: -50px;
        width: 180px;
        height: 180px;
        border-radius: 50%;
        background: radial-gradient(circle, rgba(141,164,187,0.25), rgba(141,164,187,0));
      }

      .telegram-link {
        display: inline-flex;
        align-items: center;
        gap: 10px;
        padding: 12px 18px;
        margin-top: 20px;
        border-radius: 999px;
        background: var(--graphite);
        color: white;
      }

      .mini-label {
        display: inline-block;
        margin-bottom: 14px;
        padding: 8px 12px;
        border-radius: 999px;
        border: 1px solid rgba(24, 33, 43, 0.08);
        color: var(--muted);
        font-size: 12px;
        text-transform: uppercase;
        letter-spacing: 0.08em;
        background: rgba(255,255,255,0.8);
      }

      .contacts-list {
        display: grid;
        gap: 18px;
      }

      .contact-line {
        padding-bottom: 16px;
        border-bottom: 1px solid var(--line);
      }

      .contact-line:last-child {
        padding-bottom: 0;
        border-bottom: 0;
      }

      .contact-line small {
        display: block;
        color: var(--soft);
        text-transform: uppercase;
        letter-spacing: 0.08em;
        font-size: 11px;
        margin-bottom: 8px;
      }

      .contact-line strong,
      .contact-line a {
        font-size: 17px;
        color: var(--graphite);
      }

      .footer {
        padding: 30px 0 42px;
      }

      .footer-card {
        display: flex;
        justify-content: space-between;
        gap: 20px;
        flex-wrap: wrap;
        padding: 24px 28px;
        border-radius: 28px;
        border: 1px solid rgba(24, 33, 43, 0.08);
        background: rgba(255,255,255,0.84);
      }

      .footer-copy {
        color: var(--muted);
        font-size: 14px;
        max-width: 780px;
      }

      .footer-nav {
        display: flex;
        gap: 16px;
        flex-wrap: wrap;
        color: var(--muted);
        font-size: 14px;
      }

      @media (max-width: 1120px) {
        .hero-card,
        .grid-two,
        .section-header,
        .initiative-grid,
        .materials-grid,
        .contacts-grid,
        .press-team-grid,
        .three-up {
          grid-template-columns: 1fr;
        }

        .hero-copy,
        .hero-visual { min-height: auto; }
      }

      @media (max-width: 760px) {
        .container { width: min(calc(100% - 24px), var(--container)); }
        .header-row { min-height: 72px; align-items: flex-start; padding: 14px 0; }
        .nav { display: none; }
        .hero { padding-top: 20px; }
        .hero-card { padding: 14px; border-radius: 28px; }
        .hero-copy { padding: 14px; }
        .hero-meta { grid-template-columns: 1fr; }
        .card-inner, .press { padding: 22px; }
        .quote { padding: 24px; }
        .player-meta, .footer-card { padding: 18px; }
      }
    </style>
  </head>
  <body>
    <header class="site-header">
      <div class="container header-row">
        <a class="brand" href="#top" aria-label="Главная">
          <div class="brand-mark">PH</div>
          <div class="brand-copy">
            <strong>[Название компании]</strong>
            <span>Региональное подразделение в Татарстане</span>
          </div>
        </a>

        <nav class="nav" aria-label="Навигация по странице">
          <a href="#about">О фильме</a>
          <a href="#release">Пресс-релиз</a>
          <a href="#initiative">Инициатива</a>
          <a href="#partners">Партнёры</a>
          <a href="#contacts">Контакты</a>
        </nav>
      </div>
    </header>

    <main id="top">
      <section class="hero">
        <div class="container">
          <div class="hero-card">
            <div class="hero-copy">
              <div>
                <div class="eyebrow">Премьера мини-фильма и старт социальной инициативы</div>
                <h1>Стул у окна</h1>
                <p class="hero-subtitle">
                  Репутационный спецпроект о памяти, уязвимости и человеческом присутствии — первой истории нового социального направления компании по поддержке детей, находящихся на лечении, и их семей.
                </p>
              </div>

              <div class="hero-meta">
                <div class="meta-card">
                  <small>Формат</small>
                  <strong>Камерный игровой мини-фильм на основе реальной истории</strong>
                </div>
                <div class="meta-card">
                  <small>Повод</small>
                  <strong>Публичный запуск социального направления компании</strong>
                </div>
                <div class="meta-card">
                  <small>Регион</small>
                  <strong>Республика Татарстан</strong>
                </div>
              </div>
            </div>

            <div class="hero-visual" aria-label="Атмосферное изображение больничного коридора со стулом у окна">
              <svg viewBox="0 0 900 900" role="img" aria-hidden="true" xmlns="http://www.w3.org/2000/svg">
                <defs>
                  <linearGradient id="wall" x1="0" x2="1">
                    <stop offset="0%" stop-color="#d5dee7"/>
                    <stop offset="100%" stop-color="#edf2f6"/>
                  </linearGradient>
                  <linearGradient id="floor" x1="0" x2="1">
                    <stop offset="0%" stop-color="#9aa9b8"/>
                    <stop offset="100%" stop-color="#c8d2dc"/>
                  </linearGradient>
                  <linearGradient id="windowGlow" x1="0" x2="0" y1="0" y2="1">
                    <stop offset="0%" stop-color="#ffffff" stop-opacity="0.95"/>
                    <stop offset="100%" stop-color="#dce7f2" stop-opacity="0.9"/>
                  </linearGradient>
                  <filter id="blurShadow" x="-50%" y="-50%" width="200%" height="200%">
                    <feGaussianBlur stdDeviation="12"/>
                  </filter>
                </defs>
                <rect width="900" height="900" fill="url(#wall)"/>
                <polygon points="0,520 650,410 900,900 0,900" fill="#e7edf3"/>
                <polygon points="650,410 900,390 900,900" fill="#dde5ed"/>
                <polygon points="0,520 650,410 900,390 900,900 0,900" fill="url(#floor)" opacity="0.68"/>
                <rect x="92" y="80" width="216" height="540" rx="4" fill="#eff4f8"/>
                <rect x="106" y="94" width="188" height="512" rx="2" fill="url(#windowGlow)"/>
                <line x1="200" y1="94" x2="200" y2="606" stroke="#b1bfcd" stroke-width="6"/>
                <line x1="106" y1="348" x2="294" y2="348" stroke="#b1bfcd" stroke-width="6"/>
                <rect x="68" y="62" width="264" height="576" rx="8" fill="none" stroke="#9cafc2" stroke-width="12" opacity="0.9"/>
                <rect x="382" y="176" width="364" height="16" rx="8" fill="#c1ccd7" opacity="0.75"/>
                <rect x="382" y="266" width="322" height="16" rx="8" fill="#c1ccd7" opacity="0.58"/>
                <rect x="382" y="356" width="286" height="16" rx="8" fill="#c1ccd7" opacity="0.46"/>
                <ellipse cx="222" cy="734" rx="112" ry="36" fill="#4d5d6d" opacity="0.18" filter="url(#blurShadow)"/>
                <ellipse cx="224" cy="672" rx="58" ry="20" fill="#516273" opacity="0.72"/>
                <rect x="176" y="546" width="96" height="120" rx="24" fill="#526375"/>
                <rect x="190" y="564" width="68" height="68" rx="18" fill="#d8e1ea" opacity="0.9"/>
                <rect x="186" y="666" width="8" height="98" rx="4" fill="#526375"/>
                <rect x="254" y="666" width="8" height="98" rx="4" fill="#526375"/>
                <rect x="166" y="686" width="8" height="92" rx="4" fill="#526375"/>
                <rect x="274" y="686" width="8" height="92" rx="4" fill="#526375"/>
                <polygon points="0,430 92,380 92,620 0,650" fill="#d7e0e8" opacity="0.9"/>
                <polygon points="308,84 900,0 900,392 308,620" fill="#f3f7fa" opacity="0.55"/>
              </svg>
            </div>
          </div>
        </div>
      </section>

      <section class="section" id="about">
        <div class="container">
          <div class="section-header">
            <div class="section-tag">О фильме</div>
            <div class="section-lead">
              Мини-фильм открывает новое социальное направление компании и говорит о сложной теме спокойно, бережно и точно — без декларативности и без эмоционального нажима.
            </div>
          </div>

          <div class="grid-two">
            <article class="card">
              <div class="card-inner">
                <h2>История, рассказанная тихо и честно</h2>
                <div class="about-text">
                  <p>«Стул у окна» — камерный игровой фильм, основанный на реальном опыте сотрудника компании в Татарстане, который пережил тяжёлый период лечения ребёнка и спустя время вернулся к этой истории уже как инициатор системной помощи другим семьям.</p>
                  <p>Проект соединяет корпоративную ответственность, личную оптику и экспертную работу партнёров в медицинской и социальной сфере. Его задача — не драматизировать, а показать, как поддержка может выглядеть на практике: без громких слов, но с реальным участием.</p>
                </div>
              </div>
            </article>

            <aside class="card">
              <div class="card-inner film-facts">
                <div class="fact">
                  <small>Название</small>
                  <p>Мини-фильм «Стул у окна»</p>
                </div>
                <div class="fact">
                  <small>Тема</small>
                  <p>Поддержка детей, находящихся на лечении, и их семей</p>
                </div>
                <div class="fact">
                  <small>Контекст</small>
                  <p>Старт нового социального направления [Название компании]</p>
                </div>
                <div class="fact">
                  <small>География проекта</small>
                  <p>Республика Татарстан</p>
                </div>
                <div class="fact">
                  <small>Тональность</small>
                  <p>Сдержанно, деликатно, уважительно к теме детского лечения и семейного опыта</p>
                </div>
              </div>
            </aside>
          </div>
        </div>
      </section>

      <section class="section" id="release">
        <div class="container">
          <div class="section-header">
            <div class="section-tag">Редакционный блок</div>
            <div class="section-lead">
              Полноценный пресс-релиз подготовлен для публикации на официальных цифровых площадках, в корпоративных медиа и в коммуникации с партнёрами и журналистами.
            </div>
          </div>

          <article class="card press">
            <div class="press-head">
              <div class="press-title">Пресс-релиз</div>
              <div class="press-date">Республика Татарстан · для официальной публикации</div>
            </div>

            <h3>[Название компании] представляет мини-фильм «Стул у окна»</h3>

            <p>[Название компании] представляет мини-фильм «Стул у окна» — первую историю нового социального направления компании, посвящённого поддержке детей, находящихся на лечении, и их семей.</p>

            <p>«Стул у окна» — это камерный игровой фильм, основанный на реальной истории человека, для которого больничный коридор когда-то стал личной точкой невозврата. В центре сюжета — сотрудник офиса компании в Татарстане, переживший тяжёлый период болезни ребёнка. Тогда рядом с его семьёй оказались близкие, коллеги и компания: кто-то помог взять на себя рабочие задачи, кто-то просто был на связи, кто-то поддержал в самый сложный момент не словами, а присутствием.</p>

            <p>Со временем этот личный опыт превратился в нечто большее. Герой фильма возвращается в похожий детский стационар уже не только как отец, который хорошо помнит те дни, но и как человек, с которого началась внутренняя инициатива помощи детям в больницах.</p>

            <p>Мини-фильм не рассказывает о подвиге и не стремится к громким эмоциональным формулам. Это история о памяти, уязвимости и очень простом, но важном человеческом действии — быть рядом тогда, когда это нужно.</p>

            <p>Фильм создан при участии медицинских и социальных фондов Республики Татарстан, чья экспертиза помогла сделать эту историю бережной, точной и уважительной к теме детского лечения, семейного опыта и социальной поддержки.</p>

            <p><strong class="inline-label">[Имя Фамилия героя], руководитель социальной программы и социального блока [Название компании]:</strong></p>

            <figure class="quote">
              <blockquote>
                «Для меня это очень личная история. Когда мой ребёнок оказался в больнице, мир резко сузился до палаты, коридора и этого самого стула у окна. В те дни я очень остро понял, как много значат даже самые простые вещи: сообщение от коллег, возможность не думать о работе, пакет с необходимыми вещами, человек, который не задаёт лишних вопросов, а просто рядом. Со временем я начал замечать, что не у всех детей и родителей рядом есть такая поддержка. Из этого чувства и выросло желание сделать что-то большее — не разово. Этот фильм для меня не про прошлое. Он про то, почему мы начали действовать».
              </blockquote>
              <figcaption>Выделенная цитата героя для редакционного акцента и вторичного цитирования</figcaption>
            </figure>

            <p>Публикация фильма на официальных площадках компании станет первым публичным шагом более широкой социальной инициативы, о развитии которой компания расскажет отдельно.</p>

            <p>Мини-фильм «Стул у окна» будет опубликован на официальных цифровых платформах [Название компании].</p>
          </article>
        </div>
      </section>

      <section class="section" id="player">
        <div class="container">
          <div class="card player">
            <div class="player-shell">
              <div class="play-button" aria-hidden="true"></div>
            </div>
            <div class="player-meta">
              <div>
                <strong>Премьерный показ</strong>
                <span>Здесь может быть встроен YouTube, Vimeo или корпоративный видеохостинг</span>
              </div>
              <div>
                <span>Формат блока рассчитан на замену заглушки реальным плеером без переработки макета</span>
              </div>
            </div>
          </div>
        </div>
      </section>

      <section class="section" id="initiative">
        <div class="container">
          <div class="section-header">
            <div class="section-tag">Социальная инициатива</div>
            <div class="section-lead">
              Фильм становится первым публичным шагом программы, которая вырастает из личного опыта в устойчивую практику поддержки семей, сталкивающихся с длительным лечением ребёнка.
            </div>
          </div>

          <div class="initiative-grid">
            <article class="card">
              <div class="card-inner">
                <span class="mini-label">О направлении</span>
                <h2>Поддержка как системное действие</h2>
                <p class="about-text">Социальное направление объединяет внутренние ресурсы компании, экспертное участие фондов и взаимодействие с медицинским сообществом, чтобы поддержка детей и родителей не оставалась разовой инициативой.</p>
                <div class="bullet-list">
                  <div class="bullet"><i>1</i><span>Помощь семьям в период лечения ребёнка через практические и человеческие формы участия.</span></div>
                  <div class="bullet"><i>2</i><span>Партнёрство с профильными фондами и специалистами в Татарстане для точной и этичной реализации проектов.</span></div>
                  <div class="bullet"><i>3</i><span>Развитие корпоративного волонтёрства и культуры присутствия рядом в сложной жизненной ситуации.</span></div>
                </div>
              </div>
            </article>

            <article class="card">
              <div class="card-inner">
                <span class="mini-label">Ближайшие шаги</span>
                <div class="bullet-list" style="margin-top:0;">
                  <div class="bullet"><i>•</i><span>Пилотные форматы адресной помощи семьям, находящимся в детских стационарах.</span></div>
                  <div class="bullet"><i>•</i><span>Совместные проекты с медицинскими и социальными фондами Республики Татарстан.</span></div>
                  <div class="bullet"><i>•</i><span>Информационные материалы о том, как бережно поддерживать родителей и детей в период лечения.</span></div>
                  <div class="bullet"><i>•</i><span>Публичная отчётность о развитии инициативы на официальных цифровых площадках компании.</span></div>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section class="section" id="partners">
        <div class="container">
          <div class="section-header">
            <div class="section-tag">Партнёры</div>
            <div class="section-lead">
              Блок подготовлен для размещения медицинских и социальных организаций Татарстана, участвующих в проекте, консультировании и развитии инициативы.
            </div>
          </div>

          <div class="three-up">
            <article class="card">
              <div class="card-inner partner-list">
                <div class="entity">
                  <strong>Медицинский фонд Татарстана №1</strong>
                  <span>Экспертная консультация по теме детского лечения и пациентского опыта</span>
                </div>
                <div class="entity">
                  <strong>Социальный фонд Татарстана №2</strong>
                  <span>Партнёр по сопровождению семей и развитию социальных форматов помощи</span>
                </div>
              </div>
            </article>
            <article class="card">
              <div class="card-inner partner-list">
                <div class="entity">
                  <strong>Партнёрская медицинская организация №3</strong>
                  <span>Участие в верификации сценарного и фактологического контекста проекта</span>
                </div>
                <div class="entity">
                  <strong>Профильный общественный фонд №4</strong>
                  <span>Консультации по этике коммуникации и поддержке родителей</span>
                </div>
              </div>
            </article>
            <article class="card">
              <div class="card-inner partner-list">
                <div class="entity">
                  <strong>Ресурсный центр №5</strong>
                  <span>Методическая и информационная поддержка общественной инициативы</span>
                </div>
                <div class="entity">
                  <strong>Открытый слот для логотипов партнёров</strong>
                  <span>Сетка и карточки легко дополняются реальными названиями и айдентикой</span>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section class="section" id="media-team">
        <div class="container">
          <div class="section-header">
            <div class="section-tag">Пресс-служба и команда</div>
            <div class="section-lead">
              Контактный блок организован так, чтобы сайт одновременно работал как репутационный спецпроект и как официальный корпоративный лендинг для прессы, партнёров и профессионального сообщества.
            </div>
          </div>

          <div class="press-team-grid">
            <article class="card">
              <div class="card-inner">
                <span class="mini-label">Пресс-служба</span>
                <div class="contacts-list">
                  <div class="contact-line">
                    <small>Контакт для СМИ</small>
                    <strong>[Имя Фамилия]</strong>
                  </div>
                  <div class="contact-line">
                    <small>Должность</small>
                    <strong>Руководитель по корпоративным коммуникациям</strong>
                  </div>
                  <div class="contact-line">
                    <small>Email</small>
                    <a href="mailto:press@company.ru">press@company.ru</a>
                  </div>
                  <div class="contact-line">
                    <small>Телефон</small>
                    <a href="tel:+78430000000">+7 (843) 000-00-00</a>
                  </div>
                </div>
              </div>
            </article>

            <article class="card">
              <div class="card-inner">
                <span class="mini-label">Команда проекта</span>
                <div class="team-list">
                  <div class="entity">
                    <strong>[Имя Фамилия]</strong>
                    <span>Руководитель социальной программы</span>
                  </div>
                  <div class="entity">
                    <strong>[Имя Фамилия]</strong>
                    <span>Региональный директор, Татарстан</span>
                  </div>
                  <div class="entity">
                    <strong>[Имя Фамилия]</strong>
                    <span>Куратор партнёрских программ</span>
                  </div>
                  <div class="entity">
                    <strong>[Имя Фамилия]</strong>
                    <span>Пресс-служба и редакционное сопровождение</span>
                  </div>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section class="section" id="telegram-materials">
        <div class="container">
          <div class="materials-grid">
            <article class="card telegram-card">
              <div class="card-inner">
                <span class="mini-label">Telegram компании</span>
                <h2>Официальный канал</h2>
                <p class="about-text">Блок предназначен для анонсов премьеры, публикации материалов проекта, обновлений по социальной инициативе и дальнейшей коммуникации с профессиональным и общественным сообществом.</p>
                <a class="telegram-link" href="#">Перейти в Telegram</a>
              </div>
            </article>

            <article class="card">
              <div class="card-inner material-list">
                <span class="mini-label">Другие материалы</span>
                <div class="entity">
                  <strong>Фотографии со съёмок и производственные материалы</strong>
                  <span>Подборка для СМИ, сайта и корпоративных публикаций</span>
                </div>
                <div class="entity">
                  <strong>Интервью с командой и партнёрами</strong>
                  <span>Материалы о том, как формировалась инициатива и почему проект появился именно сейчас</span>
                </div>
                <div class="entity">
                  <strong>Развитие социальной программы</strong>
                  <span>Будущие публикации о следующих шагах и новых форматах поддержки</span>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>

      <section class="section" id="contacts">
        <div class="container">
          <div class="section-header">
            <div class="section-tag">Контакты</div>
            <div class="section-lead">
              Официальные контактные данные регионального подразделения в Татарстане и точки входа для партнёров, журналистов и представителей профильных организаций.
            </div>
          </div>

          <div class="contacts-grid">
            <article class="card">
              <div class="card-inner contacts-list">
                <div class="contact-line">
                  <small>Офис</small>
                  <strong>Региональное подразделение [Название компании] в Татарстане</strong>
                </div>
                <div class="contact-line">
                  <small>Адрес</small>
                  <strong>г. Казань, [улица, дом]</strong>
                </div>
                <div class="contact-line">
                  <small>Основной телефон</small>
                  <a href="tel:+78430000000">+7 (843) 000-00-00</a>
                </div>
                <div class="contact-line">
                  <small>Электронная почта</small>
                  <a href="mailto:info@company.ru">info@company.ru</a>
                </div>
              </div>
            </article>

            <article class="card">
              <div class="card-inner contacts-list">
                <div class="contact-line">
                  <small>Партнёрские запросы</small>
                  <a href="mailto:partners@company.ru">partners@company.ru</a>
                </div>
                <div class="contact-line">
                  <small>Социальные инициативы</small>
                  <a href="mailto:social@company.ru">social@company.ru</a>
                </div>
                <div class="contact-line">
                  <small>Пресс-служба</small>
                  <a href="mailto:press@company.ru">press@company.ru</a>
                </div>
                <div class="contact-line">
                  <small>Режим работы</small>
                  <strong>Пн–Пт, 09:00–18:00</strong>
                </div>
              </div>
            </article>
          </div>
        </div>
      </section>
    </main>

    <footer class="footer">
      <div class="container">
        <div class="footer-card">
          <div class="footer-copy">
            <strong>[Название компании]</strong><br />
            Региональное подразделение в Татарстане. Официальный специальный проект к премьере мини-фильма «Стул у окна» и запуску социальной инициативы по поддержке детей, находящихся на лечении, и их семей.
          </div>
          <div class="footer-nav">
            <a href="#about">О фильме</a>
            <a href="#release">Пресс-релиз</a>
            <a href="#initiative">Инициатива</a>
            <a href="#partners">Партнёры</a>
            <a href="#contacts">Контакты</a>
          </div>
        </div>
      </div>
    </footer>
  </body>
</html>
