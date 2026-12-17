# Simple site

## Структура
- `scss/main.scss` - вхідний файл
- `scss/parts/` - стилі секцій
- `scss/media/` - адаптивні стилі
- `scss/mixins/` - міксини
- `css/style.css` - скомпільований CSS

## Компіляція
Потрібен Sass.

```
sass scss/main.scss css/style.css --style=compressed --watch
```

Редагувати потрібно лише файли в папці `scss`.

## Перевірка
SCSS компілюється без помилок, вигляд сторінки в браузері збережено.