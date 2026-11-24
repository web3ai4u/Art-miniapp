# Алгоритмическая живопись — Telegram Mini App

Telegram Mini App для интерактивной генеративной живописи на **p5.js**. Основано на навыке [algorithmic-art](https://github.com/anthropics/skills/tree/main/skills/algorithmic-art) от Anthropic.

Бот присылает кнопку «🎨 Открыть Mini App», в которой открывается интерфейс со слайдерами, управлением сидом, пресетами и кнопками «Скачать PNG» / «Поделиться в Telegram».

## Что нового

**v2.1** — добавлены 4 современных алгоритма (DLA, Metaballs/marching squares, Moiré, Fractal Flames), 3 «3D-агрегатора» (3D Flow Field, Torus Knot, 3D DLA), режим меток «Буквы+цифры» для flowfield/particles, улучшен Truchet (заливка клеток — без одноцветного фона), убран статичный пресет «Витраж». Итог: **17 алгоритмов, 22 пресета**.

**v2.0** — репозиторий взят в развитие: ветка `feature/particle-art-mode` (алгоритм частиц) влита в основную линию, добавлены 7 современных алгоритмов генеративного искусства, 8 именованных палитр и галерея пресетов. Все пресеты отрендерены headless-Chromium в PNG 1000×1000 (см. `download/presets/` и `gallery.html`).

- **Алгоритмы (17):** Flow Field, Quantum Harmonics, Particles (tadpoles/sand/letters) — исходные; Turing RD (Gray–Scott), Voronoi (Worley), L-system, Curl Noise, Circle Packing, Harmonograph, Truchet — v2.0; **DLA, Metaballs, Moiré, Fractal Flames, 3D Flow, Torus Knot, 3D DLA** — v2.1.
- **Палитры (8):** Anthropic, Закат, Море, Лес, Тундра, Мрак, Сакура, Сталь — свотчами в один клик, плюс три color-picker.
- **Пресеты (22):** готовые кураторские комбинации «алгоритм + параметры + палитра + сид». 4 пресета (Шторм над тундрой, Туман в долине, Морской шторм, Песчаный шёлк) используют буквы+цифры вместо точек. Полный каталог — в [`PRESETS.md`](./PRESETS.md).
- **Метки (flowfield/particles):** переключатель «Точки/линии» ↔ «Буквы+цифры» (A–Z, 0–9).
- **Сиды:** prev/next/random/прямой ввод. Одинаковый сид = одинаковая картина (`randomSeed` + `noiseSeed`).
- **URL-пресеты:** `index.html?preset=Кристалл DLA` или `?algo=flames&seed=303`.
- **Действия:** Сбросить параметры, Скачать PNG, Поделиться в Telegram (`navigator.share` с файлом / fallback).
- **Бот-команды:** `/start`, `/help`, `/open`, `/seed`.

## Стек

- **Node.js ≥ 18**, **Express** (раздаёт `public/`), **node-telegram-bot-api** (polling)
- **p5.js 1.7.0** (CDN) — генеративный движок
- **Telegram WebApp SDK** — интеграция с клиентом Telegram
- Никаких сборщиков. Mini App — один самодостаточный `public/index.html`.

## Быстрый старт

### 1. Установите зависимости
```bash
npm install
```

### 2. Создайте бота в [@BotFather](https://t.me/BotFather)
`/newbot` → скопируйте **Bot Token**.

### 3. Локальный сервер + HTTPS-туннель (Telegram требует HTTPS)
```bash
cp .env.example .env      # впишите BOT_TOKEN; WEBAPP_URL заполним после ngrok
npm start                 # http://localhost:3000
# во втором терминале:
npm run ngrok             # скопируйте https-URL
```

### 4. Впишите HTTPS URL в `.env` и перезапустите сервер
```env
BOT_TOKEN=123456:ABC-DEF...
WEBAPP_URL=https://a1b2-203-0-113-42.ngrok-free.app
PORT=3000
```

### 5. (Опционально) Кнопка Mini App в меню бота
@BotFather → `/mybots` → **Bot Settings** → **Menu Button** → **Configure** → текст `🎨 Открыть генератор` + ваш HTTPS URL.

### 6. Откройте бота в Telegram
`/start` → нажмите «🎨 Открыть Mini App».

## Локальный просмотр без бота

Mini App можно открыть напрямую в браузере (без Telegram):
```bash
# раздаём public/ любым стат-сервером, или просто:
cd public && python3 -m http.server 8080
# http://localhost:8080/index.html
```

## Headless-рендер пресетов

Все 16 пресетов отрендерены через Playwright + p5.js (скрипт `scripts/render_presets.js`):
```bash
node scripts/render_presets.js                 # все пресеты
node scripts/render_presets.js "Витраж"        # один пресет
```
PNG пишутся в `download/presets/`, манифест — `manifest.json`. Mini App открывает режим рендера по `?preset=<имя>&render=1` (фиксированный бюджет кадров, сигнал `window.__artDone`).

## Структура проекта

```
.
├── Server.js              # Express + Telegram bot (polling)
├── package.json
├── .env.example
├── .gitignore
├── README.md              # этот файл
├── PRESETS.md             # каталог 16 пресетов и 10 алгоритмов
└── public/
    └── index.html         # Mini App: HTML + CSS + p5.js inline (10 алгоритмов, 8 палитр, 16 пресетов)
```

## Деплой

- **Vercel / Netlify / Cloudflare Pages** — статический `public/` деплоится как сайт; бот остаётся на сервере (или переписывается на serverless).
- **Render / Railway / Fly.io** — Express-сервер целиком, HTTPS из коробки.
- **Свой VPS** — `node Server.js` + Caddy/Nginx + Let's Encrypt.

После деплоя обновите `WEBAPP_URL` в `.env` на боевой HTTPS-адрес.

## Лицензия

Apache License 2.0 (как оригинальный навык `algorithmic-art`). p5.js — LGPL.
