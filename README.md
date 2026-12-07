# Simple site — адаптивна верстка

## Мета

Зробити готову сторінку-візитку адаптивною: без горизонтального скролу від 320px до 1440px, з медіазапитами, гнучкими розмірами, плавними переходами та мобільним меню без JavaScript.

## Технології

- HTML5: семантичні теги (`header`, `nav`, `main`, `section`, `footer`), `details`/`summary` для мобільного меню
- CSS3: BEM, Flexbox, Grid, `@media`, `clamp()` та `max()`, `transition`, `prefers-reduced-motion`, `:focus-visible`
- SCSS (Dart Sass): секції шапки та hero
- Локальний шрифт Roboto (WOFF2)
- GitHub Pages для публікації

## Звіт про адаптивність

Адаптивність інтерфейсу перевірено в браузері на ширинах від 320px до 1440px. Макет перебудовується за допомогою Media Queries, застосовано відносні одиниці та `max-width: 100%` для зображень, інтерактивні елементи мають плавні переходи `transition`, передбачено правило `prefers-reduced-motion`, небажаний горизонтальний скрол відсутній.

| Ширина  | Що змінюється                                                                              |
| ------- | ------------------------------------------------------------------------------------------ |
| 1200px+ | Меню в рядок, 6 лічильників проєктів в один ряд, відступи за макетом                       |
| 768px   | Меню в рядок, лічильники проєктів у 3 колонки (Grid), відступи зменшуються через `clamp()` |
| 320px   | Меню згортається в `details`/`summary`, лічильники в 1 колонку, кнопка на всю ширину       |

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

## SCSS

На SCSS переписано дві секції: шапку з навігацією (`.header`) і блок `.hero`. Решта стилів лишається у `css/style.css`, там само залишилися CSS Custom Properties з `:root`, а в SCSS вони використовуються як `var(--accent-color)` тощо.

```text
scss/
├── main.scss              # вхідний файл: @use секцій
├── abstracts/
│   ├── _index.scss        # фасад: @forward "tokens", @forward "mixins"
│   ├── _tokens.scss       # SCSS-змінні ($letter-spacing, $nav-gap, $bp-mobile-max ...)
│   └── _mixins.scss       # @mixin focus-ring($color, $offset, $width)
└── sections/
    ├── _header.scss
    └── _hero.scss
css/
├── style.css              # решта сторінки, :root з CSS-змінними
└── main.css               # результат компіляції scss/main.scss
```

- Партіали підключають токени й міксин через `@use "../abstracts";` і викликають їх із простором імен: `abstracts.$letter-spacing`, `@include abstracts.focus-ring;`.
- Міксин `focus-ring($color, $offset, $width)` має три параметри зі значеннями за замовчуванням (`var(--accent-color)`, `4px`, `3px`). Його викликано у двох правилах: `.header__link:focus-visible` і `.header__toggle:focus-visible`. Параметри можна перевизначати за іменем, наприклад `@include abstracts.focus-ring($offset: 2px, $width: 2px);`.
- Вкладеність і `&`: `&__list`, `&__link`, `&:hover`, `&:focus-visible`, `&--active`. Селектор `.header__link.header__link--active` став `.header__link--active`, тобто специфічність стала меншою, а вигляд не змінився.
- У `index.html` `css/main.css` підключено після `css/style.css`: `.header` задає `padding-top` і має перекривати скорочений `padding` з `.container`.

### Компіляція

Потрібен Node.js, компілятор Sass ставиться через npm:

```bash
npm install           # один раз, ставить sass з package.json
npm run sass          # scss/main.scss -> css/main.css
npm run sass:watch    # перекомпілювати при змінах
```

`css/main.css` редагувати вручну не треба: його перезаписує компілятор. У `index.html` він підключений після `css/style.css`.

### Перевірка

1. Компіляція: `npm run sass` завершується без помилок і попереджень, `css/main.css` оновлюється.
2. Структура: у `css/main.css` кожне правило `.header` і `.hero` є один раз, дублювання немає.
3. CSS-змінні: у `css/main.css` лишилися `var(--accent-color)`, `var(--text-color)` та інші, а `:root` з ними є в `css/style.css`.
4. SCSS-токен: у `scss/abstracts/_tokens.scss` змініть `$letter-spacing: 1.6px;` на `3px;` і виконайте `npm run sass`. `letter-spacing` зміниться в `.header__link` та `.header__toggle`. Поверніть `1.6px` і скомпілюйте ще раз.
5. Вкладеність і `&`: у `css/main.css` є селектори `.header__link:hover`, `.header__link:focus-visible`, `.header__link--active`, жоден не довший за клас плюс псевдоклас.
6. Міксин: `outline` та `outline-offset` згенеровані в `.header__link:focus-visible` і `.header__toggle:focus-visible`. Змініть значення параметра в одному з викликів і переконайтеся, що змінилося лише це правило.
7. Вигляд: відкрийте сторінку на 320px, 768px і 1200px, пройдіть меню клавішею Tab. Шапка й hero мають виглядати так само, як до переходу на SCSS.

## Публікація

GitHub Pages: https://yehorvahin.github.io/practice1/
