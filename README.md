<!DOCTYPE html>
<html lang="ru">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1, viewport-fit=cover">
<title>История — учим через события</title>
<meta name="claude:search" content="Учебный сайт по истории: интерактивная хронология ключевых событий, тесты с объяснениями ответов, карточки терминов, поиск и отслеживание прогресса. Подходит для школьников и всех, кто повторяет историю.">
<style>
  :root {
    --bg: #f6f3ee;
    --surface: #ffffff;
    --surface-2: #f0ebe2;
    --text: #201d18;
    --muted: #716a5f;
    --line: #e2dccf;
    --accent: #8a5a2b;
    --accent-soft: #f3e7d6;
    --ok: #2e7d4f;
    --ok-soft: #e4f3ea;
    --bad: #b03a2e;
    --bad-soft: #f8e5e2;
    --shadow: 0 1px 2px rgba(32,29,24,.06), 0 8px 24px rgba(32,29,24,.08);
    --radius: 16px;
    --font-head: Georgia, "Times New Roman", serif;
    --font-body: system-ui, -apple-system, "Segoe UI", Roboto, sans-serif;
  }
  @media (prefers-color-scheme: dark) {
    :root:not([data-theme="light"]) {
      --bg: #16140f; --surface: #201d17; --surface-2: #2a251d; --text: #ece6da;
      --muted: #a39a89; --line: #3a342a; --accent: #d39a5c; --accent-soft: #3a2e20;
      --ok: #6cc08c; --ok-soft: #1f3327; --bad: #e07a6e; --bad-soft: #3a2220;
      --shadow: 0 1px 2px rgba(0,0,0,.4), 0 8px 24px rgba(0,0,0,.35);
    }
  }
  :root[data-theme="dark"] {
    --bg: #16140f; --surface: #201d17; --surface-2: #2a251d; --text: #ece6da;
    --muted: #a39a89; --line: #3a342a; --accent: #d39a5c; --accent-soft: #3a2e20;
    --ok: #6cc08c; --ok-soft: #1f3327; --bad: #e07a6e; --bad-soft: #3a2220;
  }

  * { box-sizing: border-box; }
  html { scroll-padding-top: env(safe-area-inset-top, 0px); }
  body {
    margin: 0; background: var(--bg); color: var(--text);
    font-family: var(--font-body); line-height: 1.5; min-height: 100vh;
    padding-top: env(safe-area-inset-top, 0px); padding-bottom: env(safe-area-inset-bottom, 0px);
  }
  h1, h2, h3 { font-family: var(--font-head); font-weight: 700; margin: 0 0 .4em; line-height: 1.2; }
  h1 { font-size: clamp(1.7rem, 4vw, 2.4rem); }
  h2 { font-size: clamp(1.3rem, 3vw, 1.7rem); }
  h3 { font-size: 1.15rem; }
  p { margin: 0 0 .8em; }
  button, input, select { font: inherit; }
  button { cursor: pointer; }
  :focus-visible { outline: 3px solid var(--accent); outline-offset: 2px; border-radius: 8px; }

  /* Шапка */
  .topbar {
    position: sticky; top: env(safe-area-inset-top, 0px); z-index: 20;
    background: color-mix(in srgb, var(--bg) 88%, transparent);
    backdrop-filter: blur(10px); -webkit-backdrop-filter: blur(10px);
    border-bottom: 1px solid var(--line);
  }
  .topbar-inner {
    max-width: 1100px; margin: 0 auto; padding: 12px 18px;
    display: flex; align-items: center; gap: 16px; flex-wrap: wrap;
  }
  .brand { font-family: var(--font-head); font-size: 1.25rem; font-weight: 700; margin-right: auto; color: var(--text); }
  .brand span { color: var(--accent); }
  .tabs { display: flex; gap: 4px; background: var(--surface-2); padding: 4px; border-radius: 999px; }
  .tab {
    border: none; background: transparent; color: var(--muted);
    padding: 8px 14px; border-radius: 999px; font-size: .95rem;
  }
  .tab[aria-selected="true"] { background: var(--surface); color: var(--text); box-shadow: var(--shadow); font-weight: 600; }
  .theme-btn {
    border: 1px solid var(--line); background: var(--surface); color: var(--text);
    border-radius: 999px; padding: 7px 12px; font-size: .9rem;
  }

  main { max-width: 1100px; margin: 0 auto; padding: 28px 18px 80px; }
  .panel { display: none; animation: fade .3s ease; }
  .panel.active { display: block; }
  @keyframes fade { from { opacity: 0; transform: translateY(6px); } to { opacity: 1; transform: none; } }

  /* Герой */
  .hero {
    background: linear-gradient(135deg, var(--accent-soft), var(--surface));
    border: 1px solid var(--line); border-radius: 24px; padding: 32px 28px; margin-bottom: 24px;
    box-shadow: var(--shadow);
  }
  .hero p { color: var(--muted); max-width: 640px; }
  .stats { display: grid; grid-template-columns: repeat(auto-fit, minmax(150px, 1fr)); gap: 12px; margin-top: 20px; }
  .stat {
    background: var(--surface); border: 1px solid var(--line); border-radius: 14px; padding: 14px 16px;
  }
  .stat b { display: block; font-size: 1.5rem; font-family: var(--font-head); color: var(--accent); }
  .stat span { font-size: .85rem; color: var(--muted); }

  .toolbar { display: flex; gap: 10px; flex-wrap: wrap; align-items: center; margin-bottom: 18px; }
  .search {
    flex: 1; min-width: 200px; padding: 11px 14px; border-radius: 12px;
    border: 1px solid var(--line); background: var(--surface); color: var(--text);
  }
  .chip {
    border: 1px solid var(--line); background: var(--surface); color: var(--text);
    padding: 8px 14px; border-radius: 999px; font-size: .9rem;
  }
  .chip[aria-pressed="true"] { background: var(--accent); color: #fff; border-color: var(--accent); }

  /* Хронология */
  .timeline { position: relative; display: grid; gap: 14px; padding-left: 26px; }
  .timeline::before {
    content: ""; position: absolute; left: 7px; top: 8px; bottom: 8px; width: 2px; background: var(--line);
  }
  .event {
    position: relative; background: var(--surface); border: 1px solid var(--line);
    border-radius: var(--radius); padding: 16px 18px; box-shadow: var(--shadow);
    transition: transform .2s ease, border-color .2s ease;
  }
  .event:hover { transform: translateY(-2px); border-color: var(--accent); }
  .event::before {
    content: ""; position: absolute; left: -24px; top: 22px; width: 14px; height: 14px; border-radius: 50%;
    background: var(--accent); border: 3px solid var(--bg);
  }
  .event-head { display: flex; gap: 10px; align-items: baseline; flex-wrap: wrap; margin-bottom: 4px; }
  .year { font-family: var(--font-head); font-weight: 700; color: var(--accent); font-size: 1.05rem; }
  .era-tag {
    font-size: .75rem; text-transform: uppercase; letter-spacing: .06em;
    background: var(--surface-2); color: var(--muted); padding: 2px 8px; border-radius: 6px;
  }
  .event p { color: var(--muted); margin: 6px 0 0; font-size: .95rem; }
  .event h3 { margin: 0; }
  .empty { text-align: center; color: var(--muted); padding: 40px 0; }

  /* Тест */
  .quiz-wrap { max-width: 680px; margin: 0 auto; }
  .card {
    background: var(--surface); border: 1px solid var(--line); border-radius: 20px;
    padding: 26px; box-shadow: var(--shadow);
  }
  .progress-bar { height: 8px; background: var(--surface-2); border-radius: 999px; overflow: hidden; margin: 10px 0 18px; }
  .progress-bar > div { height: 100%; background: var(--accent); width: 0; transition: width .4s ease; }
  .meta { display: flex; justify-content: space-between; color: var(--muted); font-size: .9rem; }
  .question { font-family: var(--font-head); font-size: 1.3rem; margin: 10px 0 18px; }
  .options { display: grid; gap: 10px; }
  .opt {
    text-align: left; padding: 14px 16px; border-radius: 14px; border: 1.5px solid var(--line);
    background: var(--surface); color: var(--text); font-size: 1rem; transition: border-color .15s, background .15s;
  }
  .opt:hover:not(:disabled) { border-color: var(--accent); }
  .opt.correct { border-color: var(--ok); background: var(--ok-soft); }
  .opt.wrong { border-color: var(--bad); background: var(--bad-soft); }
  .opt:disabled { cursor: default; }
  .explain {
    margin-top: 16px; padding: 14px 16px; border-radius: 14px; background: var(--surface-2);
    font-size: .95rem; display: none;
  }
  .explain.show { display: block; }
  .actions { display: flex; gap: 10px; justify-content: flex-end; margin-top: 16px; flex-wrap: wrap; }
  .btn {
    border: none; background: var(--accent); color: #fff; padding: 11px 20px; border-radius: 12px; font-size: 1rem;
  }
  .btn[disabled] { opacity: .45; cursor: not-allowed; }
  .btn.ghost { background: transparent; color: var(--text); border: 1px solid var(--line); }
  .result { text-align: center; padding: 10px 0; }
  .result .score { font-family: var(--font-head); font-size: 3rem; color: var(--accent); margin: 8px 0; }
  .review { text-align: left; margin-top: 18px; display: grid; gap: 10px; }
  .review-item { border-left: 4px solid var(--line); padding: 8px 12px; background: var(--surface-2); border-radius: 8px; font-size: .92rem; }
  .review-item.ok { border-color: var(--ok); }
  .review-item.bad { border-color: var(--bad); }

  /* Карточки */
  .cards-wrap { max-width: 620px; margin: 0 auto; }
  .flip-scene { perspective: 1200px; height: 300px; cursor: pointer; }
  .flip {
    position: relative; width: 100%; height: 100%; transform-style: preserve-3d;
    transition: transform .6s cubic-bezier(.2,.7,.2,1);
  }
  .flip.turned { transform: rotateY(180deg); }
  .face {
    position: absolute; inset: 0; backface-visibility: hidden; -webkit-backface-visibility: hidden;
    background: var(--surface); border: 1px solid var(--line); border-radius: 22px; box-shadow: var(--shadow);
    display: flex; flex-direction: column; align-items: center; justify-content: center; padding: 26px; text-align: center;
  }
  .face.back { transform: rotateY(180deg); background: var(--accent-soft); }
  .face .label { font-size: .8rem; text-transform: uppercase; letter-spacing: .08em; color: var(--muted); margin-bottom: 10px; }
  .face .term { font-family: var(--font-head); font-size: 2rem; }
  .face .def { font-size: 1.05rem; }
  .cards-controls { display: flex; justify-content: space-between; align-items: center; margin-top: 18px; gap: 10px; }
  .counter { color: var(--muted); font-size: .95rem; }

  /* Прогресс */
  .progress-grid { display: grid; gap: 14px; grid-template-columns: repeat(auto-fit, minmax(240px, 1fr)); }
  .era-row { display: flex; justify-content: space-between; font-size: .95rem; margin-bottom: 6px; }
  .era-bar { height: 10px; background: var(--surface-2); border-radius: 999px; overflow: hidden; }
  .era-bar > div { height: 100%; background: var(--ok); width: 0; transition: width .5s ease; }
  .reset { margin-top: 18px; }

  footer { text-align: center; color: var(--muted); font-size: .85rem; padding: 30px 0 0; }

  @media (max-width: 640px) {
    .topbar-inner { gap: 10px; }
    .brand { width: 100%; }
    .tabs { width: 100%; justify-content: space-between; }
    .tab { flex: 1; padding: 8px 6px; font-size: .88rem; }
    .hero { padding: 24px 20px; }
    .card { padding: 20px; }
    .flip-scene { height: 280px; }
  }
  @media (prefers-reduced-motion: reduce) {
    *, *::before, *::after { animation: none !important; transition: none !important; }
  }
</style>
</head>
<body>

<header class="topbar">
  <div class="topbar-inner">
    <div class="brand">История<span>.</span> учим через события</div>
    <div class="tabs" role="tablist" aria-label="Разделы">
      <button class="tab" role="tab" aria-selected="true" data-panel="timeline">Хронология</button>
      <button class="tab" role="tab" aria-selected="false" data-panel="quiz">Тест</button>
      <button class="tab" role="tab" aria-selected="false" data-panel="cards">Термины</button>
      <button class="tab" role="tab" aria-selected="false" data-panel="progress">Прогресс</button>
    </div>
    <button class="theme-btn" id="themeBtn" aria-label="Сменить тему">Тема</button>
  </div>
</header>

<main>

  <!-- ХРОНОЛОГИЯ -->
  <section class="panel active" id="panel-timeline" role="tabpanel">
    <div class="hero">
      <h1>Хронология ключевых событий</h1>
      <p>Выбирай эпоху, ищи по словам и открывай события. Даты приблизительные там, где источники расходятся, и помечены «около».</p>
      <div class="stats">
        <div class="stat"><b id="statEvents">0</b><span>событий в базе</span></div>
        <div class="stat"><b id="statEras">0</b><span>эпох</span></div>
        <div class="stat"><b id="statQuiz">0</b><span>вопросов в тесте</span></div>
      </div>
    </div>
    <div class="toolbar">
      <input class="search" id="search" type="search" placeholder="Поиск: событие, год, человек…" aria-label="Поиск по событиям">
      <div id="eraChips" style="display:flex;gap:8px;flex-wrap:wrap"></div>
    </div>
    <div class="timeline" id="timeline"></div>
    <div class="empty" id="emptyMsg" hidden>Ничего не найдено. Попробуй другой запрос.</div>
  </section>

  <!-- ТЕСТ -->
  <section class="panel" id="panel-quiz" role="tabpanel">
    <div class="quiz-wrap">
      <div class="card" id="quizCard"></div>
    </div>
  </section>

  <!-- ТЕРМИНЫ -->
  <section class="panel" id="panel-cards" role="tabpanel">
    <div class="cards-wrap">
      <h2 style="text-align:center">Карточки терминов</h2>
      <p style="text-align:center;color:var(--muted)">Нажми на карточку, чтобы перевернуть.</p>
      <div class="flip-scene" id="flipScene" tabindex="0" role="button" aria-label="Перевернуть карточку">
        <div class="flip" id="flip">
          <div class="face front"><div class="label">Термин</div><div class="term" id="termText"></div></div>
          <div class="face back"><div class="label">Определение</div><div class="def" id="defText"></div></div>
        </div>
      </div>
      <div class="cards-controls">
        <button class="btn ghost" id="prevCard">← Назад</button>
        <span class="counter" id="cardCounter"></span>
        <button class="btn" id="nextCard">Дальше →</button>
      </div>
    </div>
  </section>

  <!-- ПРОГРЕСС -->
  <section class="panel" id="panel-progress" role="tabpanel">
    <h2>Твой прогресс</h2>
    <p style="color:var(--muted)">Прогресс сохраняется, пока открыта вкладка браузера. При перезагрузке он сбросится.</p>
    <div class="card" style="margin-bottom:16px">
      <div class="era-row"><span>Общий результат тестов</span><span id="totalPct">0%</span></div>
      <div class="era-bar"><div id="totalBar"></div></div>
    </div>
    <div class="progress-grid" id="eraProgress"></div>
    <div class="reset"><button class="btn ghost" id="resetBtn">Сбросить прогресс</button></div>
  </section>

</main>

<footer>Учебный проект. Факты сверяйте с учебниками и научными источниками.</footer>

<script>
(() => {
  "use strict";

  /* ============ ДАННЫЕ: эпохи ============ */
  const ERAS = [
    { id: "ancient", name: "Древний мир" },
    { id: "medieval", name: "Средние века" },
    { id: "modern", name: "Новое время" },
    { id: "contemporary", name: "Новейшая история" },
    { id: "kazakh", name: "История Казахстана" }
  ];

  /* ============ ДАННЫЕ: события ============ */
  const EVENTS = [
    { year: "около 3200 до н. э.", sort: -3200, era: "ancient", title: "Возникновение клинописи", text: "Шумеры в Месопотамии начали использовать письмо на глиняных табличках." },
    { year: "около 2560 до н. э.", sort: -2560, era: "ancient", title: "Строительство пирамиды Хеопса", text: "Одна из трёх великих пирамид Гизы, построенная для фараона Хеопса в Древнем Египте." },
    { year: "490 до н. э.", sort: -490, era: "ancient", title: "Марафонская битва", text: "Афиняне победили персидское войско при Марафоне, что стало важным эпизодом греко-персидских войн." },
    { year: "331 до н. э.", sort: -331, era: "ancient", title: "Битва при Гавгамелах", text: "Александр Македонский разбил армию персидского царя Дария III." },
    { year: "27 до н. э.", sort: -27, era: "ancient", title: "Начало Римской империи", text: "Октавиан получил титул Август, положив начало принципату и эпохе Римской империи." },
    { year: "476", sort: 476, era: "ancient", title: "Падение Западной Римской империи", text: "Последний западноримский император был свергнут, что принято считать концом античности на Западе." },

    { year: "622", sort: 622, era: "medieval", title: "Хиджра", text: "Пророк Мухаммед переселился из Мекки в Ятриб (Медину). Этим годом начинается мусульманское летоисчисление." },
    { year: "800", sort: 800, era: "medieval", title: "Коронация Карла Великого", text: "Папа Лев III короновал франкского короля Карла императором Запада." },
    { year: "1066", sort: 1066, era: "medieval", title: "Битва при Гастингсе", text: "Вильгельм Завоеватель победил англосаксонского короля Гарольда и стал королём Англии." },
    { year: "1215", sort: 1215, era: "medieval", title: "Магна Карта", text: "Английский король Иоанн Безземельный подписал документ, ограничивший королевскую власть." },
    { year: "1348–1351", sort: 1348, era: "medieval", title: "Чёрная смерть в Европе", text: "Эпидемия чумы унесла жизни значительной части населения Европы." },
    { year: "1453", sort: 1453, era: "medieval", title: "Падение Константинополя", text: "Османские войска под командованием Мехмеда II взяли город, конец Византийской империи." },

    { year: "1492", sort: 1492, era: "modern", title: "Путешествие Колумба", text: "Христофор Колумб достиг Багамских островов, открыв Америку для европейцев." },
    { year: "1517", sort: 1517, era: "modern", title: "Начало Реформации", text: "Мартин Лютер опубликовал 95 тезисов, критикуя практику продажи индульгенций." },
    { year: "1543", sort: 1543, era: "modern", title: "Труд Коперника", text: "Николай Коперник изложил гелиоцентрическую модель Солнечной системы." },
    { year: "1648", sort: 1648, era: "modern", title: "Вестфальский мир", text: "Завершил Тридцатилетнюю войну и заложил основы современной системы суверенных государств." },
    { year: "1687", sort: 1687, era: "modern", title: "Начала Ньютона", text: "Исаак Ньютон опубликовал «Математические начала натуральной философии», изложив закон всемирного тяготения." },
    { year: "1789", sort: 1789, era: "modern", title: "Французская революция", text: "Начало революции: штурм Бастилии, Декларация прав человека и гражданина." },
    { year: "1812", sort: 1812, era: "modern", title: "Отечественная война 1812 года", text: "Нашествие наполеоновской армии на Россию и её изгнание." },

    { year: "1914–1918", sort: 1914, era: "contemporary", title: "Первая мировая война", text: "Крупнейший конфликт начала XX века, в котором участвовали великие державы Европы." },
    { year: "1917", sort: 1917, era: "contemporary", title: "Революции в России", text: "Февральская и Октябрьская революции привели к падению монархии и установлению советской власти." },
    { year: "1939–1945", sort: 1939, era: "contemporary", title: "Вторая мировая война", text: "Самый масштабный военный конфликт в истории; завершился капитуляцией Германии и Японии." },
    { year: "1945", sort: 1945, era: "contemporary", title: "Создание ООН", text: "Организация Объединённых Наций учреждена для поддержания мира и международного сотрудничества." },
    { year: "1961", sort: 1961, era: "contemporary", title: "Полёт Гагарина", text: "Юрий Гагарин первым в мире совершил полёт в космос." },
    { year: "1991", sort: 1991, era: "contemporary", title: "Распад СССР", text: "Прекращение существования Советского Союза и образование независимых государств." },

    { year: "около 1465", sort: 1465, era: "kazakh", title: "Образование Казахского ханства", text: "Керей и Жанибек, потомки Джучи, основали Казахское ханство." },
    { year: "1731", sort: 1731, era: "kazakh", title: "Присоединение Младшего жуза", text: "Хан Абулхаир принял решение о подданстве Российской империи, что вызвало споры среди казахской знати." },
    { year: "1845", sort: 1845, era: "kazakh", title: "Рождение Абая Кунанбаева", text: "Великий казахский поэт, просветитель и мыслитель, автор «Слов назидательных»." },
    { year: "1916", sort: 1916, era: "kazakh", title: "Восстание 1916 года", text: "Массовое выступление против мобилизации в трудовой тыл, охватившее значительную часть Казахстана." },
    { year: "1936", sort: 1936, era: "kazakh", title: "Казахская ССР", text: "Казахская АССР была преобразована в Казахскую Советскую Социалистическую Республику." },
    { year: "16 декабря 1991", sort: 1991.96, era: "kazakh", title: "Независимость Казахстана", text: "Республика Казахстан провозгласила государственную независимость. Этот день отмечается как День Независимости." },
    { year: "1997", sort: 1997, era: "kazakh", title: "Перенос столицы в Астану", text: "Столица переведена из Алматы в Астану." }
  ];

  /* ============ ДАННЫЕ: тест ============ */
  const QUIZ = [
    { era: "ancient", q: "Кто построил пирамиду Хеопса?", options: ["Рамзес II", "Хеопс", "Тутанхамон", "Аменхотеп III"], answer: 1, explain: "Пирамиду построили для фараона Хеопса примерно в XXVI веке до н. э." },
    { era: "ancient", q: "Кто одержал победу при Гавгамелах в 331 году до н. э.?", options: ["Дарий III", "Александр Македонский", "Кир II", "Ганнибал"], answer: 1, explain: "Александр Македонский разбил армию персидского царя Дария III. Это одно из решающих сражений в его завоеваниях." },
    { era: "ancient", q: "Какое событие традиционно считают концом античности в Западной Европе?", options: ["Падение Константинополя", "Падение Западной Римской империи (476)", "Хиджра", "Великое переселение народов"], answer: 1, explain: "В 476 году был свергнут последний западноримский император Ромул Август." },
    { era: "medieval", q: "С какого года ведётся мусульманское летоисчисление?", options: ["610", "622", "632", "570"], answer: 1, explain: "Год Хиджры, переселения Мухаммеда в Медину, 622 год нашей эры." },
    { era: "medieval", q: "Какой документ 1215 года ограничил власть английского короля?", options: ["Habeas Corpus", "Билль о правах", "Магна Карта", "Декларация независимости"], answer: 2, explain: "Магна Карта подписана Иоанном Безземельным и стала основой конституционных принципов." },
    { era: "medieval", q: "Какой город пал под ударами османских войск в 1453 году?", options: ["Багдад", "Константинополь", "Белград", "Вена"], answer: 1, explain: "Падение Константинополя положило конец Византийской империи." },
    { era: "modern", q: "Какой год связан с открытием Америки Колумбом?", options: ["1453", "1492", "1517", "1648"], answer: 1, explain: "В 1492 году Колумб достиг островов Карибского моря, считающихся первыми европейскими владениями в Америке." },
    { era: "modern", q: "С чего начинается Реформация?", options: ["Съезд в Вормсе", "95 тезисов Лютера", "Вестфальский мир", "Коронация Карла Великого"], answer: 1, explain: "Мартин Лютер опубликовал тезисы в 1517 году, что стало началом Реформации." },
    { era: "modern", q: "Какой мирный договор завершил Тридцатилетнюю войну?", options: ["Нанкинский", "Вестфальский", "Версальский", "Утрехтский"], answer: 1, explain: "Вестфальский мир 1648 года завершил Тридцатилетнюю войну." },
    { era: "contemporary", q: "В каком году началась Вторая мировая война?", options: ["1914", "1918", "1939", "1941"], answer: 2, explain: "Вторая мировая война началась 1 сентября 1939 года нападением Германии на Польшу." },
    { era: "contemporary", q: "Какая организация создана в 1945 году?", options: ["НАТО", "ООН", "ЕС", "ОБСЕ"], answer: 1, explain: "ООН основана в 1945 году после окончания Второй мировой войны." },
    { era: "contemporary", q: "Кто первым полетел в космос?", options: ["Нил Армстронг", "Юрий Гагарин", "Джон Гленн", "Герман Титов"], answer: 1, explain: "Юрий Гагарин совершил полёт 12 апреля 1961 года." },
    { era: "kazakh", q: "Кто основал Казахское ханство по традиционной версии?", options: ["Керей и Жанибек", "Абулхаир", "Тауке", "Есим"], answer: 0, explain: "Керей и Жанибек, потомки Джучи, считаются основателями ханства. Датировка около 1465 года принята в большинстве учебников." },
    { era: "kazakh", q: "Кто из казахских деятелей считается основоположником казахской письменной литературы?", options: ["Абай Кунанбаев", "Шокан Уалиханов", "Ибрай Алтынсарин", "Махамбет Утемисов"], answer: 0, explain: "Абай Кунанбаев считается основоположником казахской профессиональной письменной литературы и новой казахской поэзии." },
    { era: "kazakh", q: "Когда Казахстан провозгласил независимость?", options: ["16 декабря 1991", "25 октября 1990", "1 января 1992", "1 мая 1995"], answer: 0, explain: "16 декабря 1991 года, а 25 октября 1990 года была принята Декларация о государственном суверенитете." },
    { era: "kazakh", q: "В каком году столица Казахстана была перенесена в Астану?", options: ["1991", "1994", "1997", "2001"], answer: 2, explain: "Перенос столицы из Алматы в Астану был принят в 1997 году." }
  ];

  /* ============ ДАННЫЕ: термины ============ */
  const TERMS = [
    { term: "Феодализм", def: "Система общественных отношений, где земля предоставляется в условное держание в обмен на службу и повинности." },
    { term: "Ренессанс", def: "Эпоха в Европе XIV–XVI веков, для которой характерен интерес к античному наследию и гуманизму." },
    { term: "Гуманизм", def: "Мировоззрение, в центре которого человек, его ценность, разум и право на свободное развитие." },
    { term: "Реформация", def: "Религиозное движение XVI века, направленное против практик католической церкви и приведшее к появлению протестантизма." },
    { term: "Абсолютизм", def: "Форма правления, при которой монарх обладает неограниченной властью." },
    { term: "Просвещение", def: "Интеллектуальное движение XVIII века, пропагандировавшее разум, свободу и науку." },
    { term: "Индустриальная революция", def: "Переход от ручного труда к машинному производству, начавшийся в Великобритании во второй половине XVIII века." },
    { term: "Империализм", def: "Политика расширения влияния и захвата территорий, часто через колонии и экономическую зависимость." },
    { term: "Плюрализм", def: "Признание многообразия мнений, интересов и групп в обществе." },
    { term: "Ханство", def: "Государство, которое возглавлял хан. В казахской истории так называют Казахское ханство." },
    { term: "Жуз", def: "Крупное историко-территориальное объединение казахов: Старший, Средний и Младший жуз." },
    { term: "Хиджра", def: "Переселение Мухаммеда из Мекки в Медину в 622 году, с которого ведётся мусульманское летоисчисление." }
  ];

  /* ============ СОСТОЯНИЕ ============ */
  const state = {
    eraFilter: "all",
    query: "",
    quiz: { order: [], index: 0, correct: 0, answered: false, log: [] },
    seen: { quizTotal: 0, quizRight: 0, byEra: {} },
    cardIndex: 0
  };

  const $ = (sel, root = document) => root.querySelector(sel);
  const esc = (s) => String(s).replace(/[&<>"']/g, c => ({ "&": "&amp;", "<": "&lt;", ">": "&gt;", '"': "&quot;", "'": "&#39;" }[c]));
  const eraName = (id) => (ERAS.find(e => e.id === id) || {}).name || "";
  const shuffle = (arr) => {
    const a = arr.slice();
    for (let i = a.length - 1; i > 0; i--) {
      const j = Math.floor(Math.random() * (i + 1));
      [a[i], a[j]] = [a[j], a[i]];
    }
    return a;
  };

  /* ============ ВКЛАДКИ ============ */
  const tabs = document.querySelectorAll(".tab");
  function showPanel(name) {
    tabs.forEach(t => t.setAttribute("aria-selected", String(t.dataset.panel === name)));
    document.querySelectorAll(".panel").forEach(p => p.classList.toggle("active", p.id === "panel-" + name));
    if (name === "quiz" && state.quiz.order.length === 0) startQuiz();
    if (name === "progress") renderProgress();
    window.scrollTo({ top: 0, behavior: "smooth" });
  }
  tabs.forEach(t => t.addEventListener("click", () => showPanel(t.dataset.panel)));

  /* ============ ТЕМА ============ */
  $("#themeBtn").addEventListener("click", () => {
    const root = document.documentElement;
    const isDark = root.getAttribute("data-theme") === "dark" ||
      (!root.getAttribute("data-theme") && window.matchMedia("(prefers-color-scheme: dark)").matches);
    root.setAttribute("data-theme", isDark ? "light" : "dark");
  });

  /* ============ ХРОНОЛОГИЯ ============ */
  function renderEraChips() {
    const wrap = $("#eraChips");
    const all = [{ id: "all", name: "Все эпохи" }, ...ERAS];
    wrap.innerHTML = all.map(e =>
      `<button class="chip" data-era="${e.id}" aria-pressed="${state.eraFilter === e.id}">${esc(e.name)}</button>`
    ).join("");
    wrap.querySelectorAll(".chip").forEach(b => b.addEventListener("click", () => {
      state.eraFilter = b.dataset.era;
      renderEraChips();
      renderTimeline();
    }));
  }

  function renderTimeline() {
    const q = state.query.trim().toLowerCase();
    const list = EVENTS
      .filter(e => state.eraFilter === "all" || e.era === state.eraFilter)
      .filter(e => !q || (e.title + " " + e.text + " " + e.year).toLowerCase().includes(q))
      .sort((a, b) => a.sort - b.sort);

    $("#timeline").innerHTML = list.map(e => `
      <article class="event">
        <div class="event-head">
          <span class="year">${esc(e.year)}</span>
          <span class="era-tag">${esc(eraName(e.era))}</span>
        </div>
        <h3>${esc(e.title)}</h3>
        <p>${esc(e.text)}</p>
      </article>`).join("");
    $("#emptyMsg").hidden = list.length > 0;
  }

  $("#search").addEventListener("input", (ev) => {
    state.query = ev.target.value;
    renderTimeline();
  });

  /* ============ ТЕСТ ============ */
  function startQuiz() {
    state.quiz = { order: shuffle(QUIZ.map((_, i) => i)), index: 0, correct: 0, answered: false, log: [] };
    renderQuiz();
  }

  function renderQuiz() {
    const box = $("#quizCard");
    const { order, index, correct, log } = state.quiz;
    const total = order.length;

    if (index >= total) {
      const pct = Math.round((correct / total) * 100);
      const verdict = pct >= 90 ? "Отличный результат!" : pct >= 70 ? "Хорошо, почти всё знаешь." : pct >= 50 ? "Неплохо, стоит повторить." : "Повтори хронологию и попробуй снова.";
      box.innerHTML = `
        <div class="result">
          <h2>Результат</h2>
          <div class="score">${correct} / ${total}</div>
          <p style="color:var(--muted)">${verdict}</p>
          <div class="review">
            ${log.map(l => `<div class="review-item ${l.ok ? "ok" : "bad"}"><b>${esc(l.q)}</b><br>${l.ok ? "Верно" : "Неверно"}. ${esc(l.explain)}</div>`).join("")}
          </div>
          <div class="actions"><button class="btn" id="restartQuiz">Пройти заново</button></div>
        </div>`;
      $("#restartQuiz").addEventListener("click", startQuiz);
      return;
    }

    const item = QUIZ[order[index]];
    const opts = item.options.map((text, i) => ({ text, i }));
    const shuffled = shuffle(opts);
    const pct = Math.round((index / total) * 100);

    box.innerHTML = `
      <div class="meta"><span>Вопрос ${index + 1} из ${total}</span><span>${esc(eraName(item.era))}</span></div>
      <div class="progress-bar"><div style="width:${pct}%"></div></div>
      <div class="question">${esc(item.q)}</div>
      <div class="options" role="group" aria-label="Варианты ответа">
        ${shuffled.map((o, k) => `<button class="opt" data-orig="${o.i}" data-k="${k}">${esc(o.text)}</button>`).join("")}
      </div>
      <div class="explain" id="explain">${esc(item.explain)}</div>
      <div class="actions">
        <button class="btn" id="nextQ" disabled>${index + 1 === total ? "Показать результат" : "Дальше"}</button>
      </div>`;

    const buttons = box.querySelectorAll(".opt");
    buttons.forEach(btn => btn.addEventListener("click", () => {
      if (state.quiz.answered) return;
      state.quiz.answered = true;
      const picked = Number(btn.dataset.orig);
      const ok = picked === item.answer;
      if (ok) state.quiz.correct++;
      state.quiz.log.push({ q: item.q, ok, explain: item.explain });

      state.seen.quizTotal++;
      if (ok) state.seen.quizRight++;
      const e = item.era;
      state.seen.byEra[e] = state.seen.byEra[e] || { total: 0, right: 0 };
      state.seen.byEra[e].total++;
      if (ok) state.seen.byEra[e].right++;

      buttons.forEach(b => {
        b.disabled = true;
        const orig = Number(b.dataset.orig);
        if (orig === item.answer) b.classList.add("correct");
        else if (b === btn) b.classList.add("wrong");
      });
      $("#explain").classList.add("show");
      $("#nextQ").disabled = false;
      $("#nextQ").focus();
    }));

    $("#nextQ").addEventListener("click", () => {
      if (!state.quiz.answered) return;
      state.quiz.index++;
      state.quiz.answered = false;
      renderQuiz();
    });
  }

  /* ============ КАРТОЧКИ ============ */
  const flip = $("#flip");
  let turned = false;

  function renderCard() {
    const t = TERMS[state.cardIndex];
    turned = false;
    flip.classList.remove("turned");
    $("#termText").textContent = t.term;
    $("#defText").textContent = t.def;
    $("#cardCounter").textContent = `${state.cardIndex + 1} / ${TERMS.length}`;
  }
  function toggleFlip() {
    turned = !turned;
    flip.classList.toggle("turned", turned);
  }
  $("#flipScene").addEventListener("click", toggleFlip);
  $("#flipScene").addEventListener("keydown", (e) => {
    if (e.key === "Enter" || e.key === " ") { e.preventDefault(); toggleFlip(); }
  });
  $("#nextCard").addEventListener("click", () => {
    state.cardIndex = (state.cardIndex + 1) % TERMS.length;
    renderCard();
  });
  $("#prevCard").addEventListener("click", () => {
    state.cardIndex = (state.cardIndex - 1 + TERMS.length) % TERMS.length;
    renderCard();
  });
  document.addEventListener("keydown", (e) => {
    if (!$("#panel-cards").classList.contains("active")) return;
    if (e.key === "ArrowRight") $("#nextCard").click();
    if (e.key === "ArrowLeft") $("#prevCard").click();
  });

  /* ============ ПРОГРЕСС ============ */
  function renderProgress() {
    const total = state.seen.quizTotal;
    const right = state.seen.quizRight;
    const pct = total ? Math.round((right / total) * 100) : 0;
    $("#totalPct").textContent = `${pct}%`;
    $("#totalBar").style.width = pct + "%";

    $("#eraProgress").innerHTML = ERAS.map(e => {
      const s = state.seen.byEra[e.id] || { total: 0, right: 0 };
      const p = s.total ? Math.round((s.right / s.total) * 100) : 0;
      return `
        <div class="card">
          <div class="era-row"><b>${esc(e.name)}</b><span>${s.right} / ${s.total}</span></div>
          <div class="era-bar"><div style="width:${p}%"></div></div>
        </div>`;
    }).join("");
  }
  $("#resetBtn").addEventListener("click", () => {
    state.seen = { quizTotal: 0, quizRight: 0, byEra: {} };
    renderProgress();
  });

  /* ============ СТАРТ ============ */
  $("#statEvents").textContent = EVENTS.length;
  $("#statEras").textContent = ERAS.length;
  $("#statQuiz").textContent = QUIZ.length;
  renderEraChips();
  renderTimeline();
  renderCard();
})();
</script>
</body>
</html>
