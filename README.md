<div align="center">

# ▶ Одна кнопка · One Button

**Плагин для [Lampa](https://github.com/yumata/lampa): фильм начинается с одного нажатия.**<br>
Сделан для бабушек и дедушек, которым не нужны раздачи, трекеры и форматы. Им нужно просто кино.

![Lampa](https://img.shields.io/badge/Lampa-plugin-e6b450?style=flat-square) ![TorrServer](https://img.shields.io/badge/TorrServer-required-2b2b36?style=flat-square) ![Smart TV](https://img.shields.io/badge/Android%20TV%20%C2%B7%20webOS-ES5-2b2b36?style=flat-square) ![License MIT](https://img.shields.io/badge/license-MIT-2b2b36?style=flat-square)

[Русский](#-русский) · [English](#-english)

<img src="docs/preview.svg" width="720" alt="Экран выбора озвучки">

</div>

---

```
https://lampa-one-button.vercel.app/one-button.js
```

> [!IMPORTANT]
> Нужен рабочий **TorrServer** (TorrServe / MatriX), подключённый в настройках Lampa.
> Requires a working **TorrServer** connected in Lampa settings.

---

## 🇷🇺 Русский

### Что делает
В карточке фильма или сериала появляется большая кнопка **«▶ Смотреть»**. Одно нажатие, и через полминуты идёт кино:

- **Сам выбирает раздачу:** Full HD (или 4K, если включить), русская озвучка, без экранок (CAM/TS), разумный размер, живые сиды.
- **Официальный дубляж первым.** Любительские озвучки идут ниже, а озвучки известных студий (LostFilm, HDRezka, Кубик в Кубе и др.) выше безымянных.
- **Сериалы:** включает следующую непросмотренную серию. Кнопка так и пишет: «Смотреть: 4 сезон, 7 серия».
- **Защита от «не того фильма»:** сверяет название и год, отсекает сиквелы и тёзки.
- **Если раздача не грузится,** тихо пробует следующую (до трёх вариантов).
- **Помнит выбор** для каждого фильма и сериала.
- **Таймер на экране** показывает, сколько осталось ждать. Он идёт только вниз.
- **Кнопка «Назад»** отменяет загрузку. Никаких технических надписей на экране.

### Для детей и внуков: настройки
`Настройки → Одна кнопка`

| Настройка | Что делает |
|---|---|
| Автовыбор озвучки и качества | Включено: одно нажатие, и кино идёт. Выключено: красивое полноэкранное меню от лучших вариантов к худшим |
| Предпочитать 4K | Берёт 4K, если есть живая раздача. В меню сначала спросит качество, потом озвучку |
| Озвучки по порядку | Свой порядок любимых студий |
| Макс. размер фильма | Ограничение для Full HD. Для 4K допускается примерно в 2,5 раза больше |

Долгое нажатие ОК на кнопке сериала открывает выбор сезона и серии.

### Установка
1. Lampa → **Настройки → Расширения → Добавить плагин**.
2. Вставьте адрес `https://lampa-one-button.vercel.app/one-button.js` и перезапустите Lampa.
3. Проверьте, что в **Настройки → TorrServer** указан рабочий адрес (на приставке с TorrServe это обычно `http://127.0.0.1:8090`).

**Совет:** если войти в один аккаунт CUB на своём телевизоре и на телевизоре родителей, плагины синхронизируются. Тогда всё можно настроить у себя, а у них оно появится само.

---

## 🇺🇸 English

### What it does
Adds a big **“▶ Смотреть” (Watch)** button to every movie and series card in Lampa. One press, and about 30 seconds later the movie is playing:

- **Auto-picks the torrent:** 1080p (or 4K), Russian audio, no CAM/TS, sane size, healthy seeders.
- **Official dub first,** fan dubs below, well-known studios above no-name ones.
- **Series:** plays the next unwatched episode automatically.
- **Wrong-movie guard:** checks title and year, rejects sequels and look-alikes.
- **Silent fallback:** tries up to 3 releases if one doesn't start.
- **Remembers** the chosen release per title.
- **Countdown** that only goes down. **BACK** cancels. No technical text on screen.

**Settings** (`Settings → Одна кнопка`):
- auto-pick on/off (off shows a full-screen menu ranked best → worst);
- prefer 4K (asks quality first, then voice-over);
- voice-over priority list;
- max file size.

Long-press OK on a series opens the season/episode picker.

### Install
1. Lampa → **Settings → Extensions → Add plugin**.
2. Paste `https://lampa-one-button.vercel.app/one-button.js`, then restart Lampa.
3. Make sure **Settings → TorrServer** points to a working TorrServer (on an Android TV box with TorrServe it's usually `http://127.0.0.1:8090`).

The UI is in Russian, because the plugin is for Russian-speaking viewers.

---

<div align="center">

Проверено на LG webOS с Lampa и TorrServer MatriX.<br>
Код на ES5, чтобы работать на старых телевизорах и приставках.

Лицензия [MIT](LICENSE) · Сделано с заботой о родителях ❤

</div>
