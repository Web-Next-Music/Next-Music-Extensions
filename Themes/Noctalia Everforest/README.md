# Noctalia Everforest

Тёмная тема Everforest для Next Music / Яндекс Музыки, оформленная в стиле
панелей Noctalia: полупрозрачный сайдбар и плеер, мягкие скругления, аккуратные
рамки, зелёный акцент и спокойный тёмный фон.

![Полноэкранный плеер](image.png)

### Коллекция

![Коллекция](screenshots/collection.png)

### Поиск

![Поиск](screenshots/search.png)

### Главная

![Главная](screenshots/main.png)

### Моя волна

![Моя волна](screenshots/vibe.png)

## Что меняется

- Полная палитра Everforest Dark Medium (`#232a2e`, `#2d353b`, `#a7c080`, `#d3c6aa`).
- Навигация и нижний плеер — «стеклянные» панели с blur.
- Полноэкранный плеер на фоне поверхности с лёгким зелёным свечением.
- Контекстные меню, тултипы, слайдеры, скроллбары и фокус — в едином стиле.
- Скрыты промо-бейдж в углу и кнопка `dev`.
- Перекрашен анимированный фон «Моей волны» под палитру Everforest.

## Установка

1. Скачайте папку темы и положите её в `~/.config/next-music/Addons/`.
   Должно получиться: `~/.config/next-music/Addons/Noctalia Everforest/style.css`.
2. Перезапустите Next Music.
3. Включите тему в настройках аддонов.

Тема не требует установленного Noctalia и работает как обычный CSS-аддон
Next Music. Если вы используете Noctalia, цвета можно автоматически
синхронизировать с активной палитрой (см. раздел «Для пользователей Noctalia»).

## Совместимость

Проверено на Next Music 3.21.2 (Linux, Wayland). Тема рассчитана на тёмный
вариант Яндекс Музыки.

## Для пользователей Noctalia

Эта тема изначально сделана как шаблон Noctalia: при смене палитры CSS
пересобирается автоматически. Чтобы подключить синхронизацию, добавьте в
`~/.config/noctalia/templates.toml`:

```toml
[theme.templates.user.next-music]
input_path  = "$XDG_CONFIG_HOME/noctalia/templates/next-music.css"
output_path = "$XDG_CONFIG_HOME/next-music/Addons/Noctalia Everforest/style.css"
```

И положите исходный шаблон в `~/.config/noctalia/templates/next-music.css`.

## Благодарности

Основано на теме Everforest для Next Music от Кривокос (Diramix).
