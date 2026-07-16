<div align="center">

[English](README.md) · **Русский**

<br>

<h1>ЧИСТЫЙ РЕЙС</h1>

### Лендинг круглосуточной грузовой автомойки и шиномонтажа в Мытищах

Статический сайт · HTML + CSS + ванильный JS · без сборки

[![HTML5](https://img.shields.io/badge/HTML5-semantic-E34F26?style=flat-square&logo=html5&logoColor=white)](index.html)
[![CSS3](https://img.shields.io/badge/CSS3-custom_properties-1572B6?style=flat-square&logo=css3&logoColor=white)](styles.css)
[![License](https://img.shields.io/badge/License-MIT-green?style=flat-square)](LICENSE)
[![Pages](https://img.shields.io/badge/Live-GitHub_Pages-222222?style=flat-square&logo=github&logoColor=white)](https://shakke66.github.io/chisty-reis/)

[**Живая версия**](https://shakke66.github.io/chisty-reis/) · [**Быстрый старт**](#быстрый-старт) · [**Issues**](https://github.com/shakke66/chisty-reis/issues)

</div>

<br>

## Почему этот сайт

- **Индустриальная дизайн-система, а не шаблон** — caution-yellow на «полуночной стали» (визуальный язык Caterpillar), плоские поверхности без единой тени, иерархия из полноширинных цветовых актов: тёмное фото → жёлтый statement → белый контент.
- **Типографика дорожных указателей** — Oswald 300 в верхнем регистре для заголовков, Inter для текста, табличные цифры во всех таблицах цен.
- **Сигнатурный элемент** — жёлтые statement-ленты с чёрно-жёлтой аварийной разметкой и гигантским ghost-текстом («ОТ ГАЗЕЛИ ДО АВТОПОЕЗДА»).
- **Прайс-табло вместо аккордеонов в аккордеонах** — шесть категорий техники на нативных `<details>` с чистыми таблицами: работает без JavaScript, доступно с клавиатуры из коробки.
- **Всё ради звонка** — телефон как главный CTA в хиро, плавающая кнопка звонка на мобильных, отдельная B2B-секция для договоров с автопарками.
- **Планка качества** — адаптив до 360 px, видимый фокус с клавиатуры, уважение `prefers-reduced-motion`, контент не скрывается при выключенном JS (reveal-анимация включается только классом `html.js`).
- **Ноль зависимостей** — один HTML-файл, один стилевой файл, ~70 строк JS. Нечему ломаться и нечего устанавливать.

## Скриншоты

<div align="center">
<img src="assets/shot-desktop.png" alt="Десктопный хиро: лендинг грузовой мойки" width="720">
</div>

<div align="center">
<sub>Десктопный хиро — реальный рендер живой страницы</sub>
</div>

<br>

<div align="center">
<img src="assets/shot-mobile.png" alt="Мобильный хиро" width="300">
</div>

<div align="center">
<sub>Мобильная вёрстка, вьюпорт 390 px</sub>
</div>

## Быстрый старт

Подойдёт любой статический сервер; сборка не нужна.

```bash
git clone https://github.com/shakke66/chisty-reis.git
cd chisty-reis
python -m http.server 8080
# открыть http://127.0.0.1:8080
```

## Сообщество и поддержка

- [Issues](https://github.com/shakke66/chisty-reis/issues) — баги и предложения

---

<div align="center">
<sub>Лицензия MIT. Автор — <a href="https://github.com/shakke66">shakke66</a>.</sub>
</div>
