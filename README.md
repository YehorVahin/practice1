# Simple site — адаптивна верстка

## Мета

Зробити готову сторінку-візитку адаптивною: без горизонтального скролу від 320px до 1440px, з медіазапитами, гнучкими розмірами, плавними переходами та мобільним меню без JavaScript.

## Технології

- HTML5: семантичні теги (`header`, `nav`, `main`, `section`, `footer`), `details`/`summary` для мобільного меню
- CSS3: BEM, Flexbox, Grid, `@media`, `clamp()` та `max()`, `transition`, `prefers-reduced-motion`, `:focus-visible`
- Локальний шрифт Roboto (WOFF2)
- GitHub Pages для публікації

## Звіт про адаптивність

Адаптивність інтерфейсу перевірено в браузері на ширинах від 320px до 1440px. Макет перебудовується за допомогою Media Queries, застосовано відносні одиниці та `max-width: 100%` для зображень, інтерактивні елементи мають плавні переходи `transition`, передбачено правило `prefers-reduced-motion`, небажаний горизонтальний скрол відсутній.

| Ширина | Що змінюється |
| --- | --- |
| 1200px+ | Меню в рядок, 6 лічильників проєктів в один ряд, відступи за макетом |
| 768px | Меню в рядок, лічильники проєктів у 3 колонки (Grid), відступи зменшуються через `clamp()` |
| 320px | Меню згортається в `details`/`summary`, лічильники в 1 колонку, кнопка на всю ширину |

Що застосовано:

- `<meta name="viewport" content="width=device-width, initial-scale=1.0">`
- Breakpoints: `1023px`, `767px`, `479px`
- `clamp()` для заголовків і відступів, `max()` для бічних відступів контейнера, `rem`, `vw` і `%`
- `img { max-width: 100%; height: auto; }`
- `transition` для кнопок, посилань меню та кнопки відтворення відео
- `@media (prefers-reduced-motion: reduce)` скорочує переходи майже до нуля
- Меню на `details`/`summary` відкривається клавішами Enter та Space, має помітний `:focus-visible`

## Як перевірити

1. Відкрийте DevTools, режим Device Mode, і по черзі виставте 320px, 768px та 1200px.
2. У консолі виконайте `document.documentElement.scrollWidth <= window.innerWidth`. Результат має бути `true`.
3. Увімкніть емуляцію `prefers-reduced-motion: reduce` (Rendering) і наведіть курсор на кнопку: перехід майже миттєвий.

## Публікація

GitHub Pages: https://github.com/YehorVahin/practice1
