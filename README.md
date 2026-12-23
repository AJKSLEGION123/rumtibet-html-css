# РумТибет — главная страница туристического сайта

Экзаменационная работа по курсу HTML&CSS, IT STEP, группа 252/2P.
Выполнил: Тё Павел.

Десктопная главная страница по макету Figma. Только HTML и CSS: без JavaScript, шаблонов и фреймворков.

## Как открыть

1. Скачать репозиторий: **Code → Download ZIP** или `git clone https://github.com/AJKSLEGION123/rumtibet-html-css.git`.
2. Открыть `index.html` в браузере. Сервер и установка не нужны, все пути относительные.

Ширина макета — 1920px, контент — 1180px по центру.

## Структура

```
index.html          разметка страницы
css/style.css       все стили
fonts/              Nunito Sans и NEXT ART (woff2)
images/hero.jpg     фон первого экрана
images/about/       фото блока «О нашем походе»
images/program/     фото блока программ
images/tours/       фото направлений
images/blog/        фото статей
images/gallery/     фотоотчёт
images/icons/       логотип и иконки (SVG)
```

## Где что использовано

| Требование | Где в коде |
|---|---|
| Семантика | `header`, `nav`, `main`, `section`, `article`, `footer`, один `h1` на первом экране, у остальных секций — `h2` |
| Контейнер | `.container { max-width: 1220px; margin: 0 auto; padding: 0 20px; }` |
| Flexbox | шапка `.header__inner`, меню `.menu`, блоки `.about__inner` и `.program__inner`, карточки блога |
| Grid | `.tours__grid` (3 карточки в ряд), `.blog__grid`, `.gallery` (широкие фото — `grid-column: span 2`), `.search`, `.footer__grid` |
| Формы | `select`, `input type="date"`, `input type="email"`, у каждого поля есть `label` |
| `position: fixed` и `z-index` | `.header`: наверху страницы фон прозрачный, как в макете, при прокрутке становится тёмным (`animation-timeline: scroll()`). Если браузер этого не умеет, фон тёмный сразу |
| `position: relative` / `absolute` | `.tour-card` и `.tour-card__rating` в правом верхнем углу карточки |
| `:hover` и `transition` | ссылки, кнопки, карточки направлений и блога, фото галереи, поля форм |
| `:focus-visible` | жёлтая рамка при переходе по клавише Tab |

## Шрифты

- [Nunito Sans](https://github.com/Fonthausen/NunitoSans) — лицензия SIL OFL 1.1, текст в `fonts/NunitoSans-OFL.txt`.
- NEXT ART Bold — шрифт заголовка из макета, автор Alexander Pravdin. Используется в учебных целях.
