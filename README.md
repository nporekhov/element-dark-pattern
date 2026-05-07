# Dark Pattern – тёмная тема для Element с фоновым паттерном

Тёмная тема с ненавязчивым точечным узором на фоне и фиолетовыми акцентами.

## Файлы

- `element-dark-pattern.css` – CSS с паттерном и стилизацией
- `element-config.json` – JSON-тема с цветовой палитрой

---

## Способ 1. Element Desktop (рекомендуется)

### Шаг 1. Положи CSS-файл в удобное место

Например:

- Linux: `~/.config/Element/custom-theme.css`
- macOS: `~/Library/Application Support/Element/custom-theme.css`
- Windows: `%APPDATA%\Element\custom-theme.css`

### Шаг 2. Отредактируй config.json

Открой пользовательский конфиг Element Desktop:

- Linux: `~/.config/Element/config.json`
- macOS: `~/Library/Application Support/Element/config.json`
- Windows: `%APPDATA%\Element\config.json`

Если файла нет – создай его. Скопируй содержимое `element-config.json` в этот файл.

### Шаг 3. Подключи CSS

Для десктопного клиента нужно захостить CSS-файл, потому что `file://` может не сработать.
Варианты:

**Вариант A** – локальный веб-сервер:

```bash
# Из папки, где лежит CSS
python3 -m http.server 8123
```

Затем в `config.json` добавь:

```json
{
    "settingDefaults": { ... },
    "branding": {
        "custom_css_urls": ["http://localhost:8123/element-dark-pattern.css"]
    }
}
```

Минус: сервер нужно держать запущенным.

**Вариант B** – положи файл на свой хостинг / GitHub Pages / pastebin и укажи URL.

### Шаг 4. Перезапусти Element

После перезапуска зайди в Settings → Appearance → Theme и выбери «Dark Pattern».

---

## Способ 2. Element Web (в браузере через Stylus)

Этот способ проще – не нужен config.json, весь CSS подгружается расширением.

### Шаг 1. Установи Stylus

- Firefox: https://addons.mozilla.org/en-US/firefox/addon/styl-us/
- Chrome: https://chrome.google.com/webstore/detail/stylus/clngdbkpkpeebahjckkjfobafhncgmne

### Шаг 2. Создай новый стиль

1. Открой Stylus → «Создать стиль»
2. Вставь содержимое `element-dark-pattern.css`
3. В поле «Applies to» укажи домен, например `app.element.io`
   (или адрес своего инстанса)
4. Сохрани

Стиль применится сразу, перезагрузка страницы достаточна.

---

## Способ 3. Selfhosted Element Web

Если ты хостишь Element Web сам:

1. Положи `element-dark-pattern.css` рядом с `index.html`
2. В `config.json` сервера добавь:

```json
{
    "settingDefaults": {
        "custom_themes": [ ... ]
    },
    "branding": {
        "custom_css_urls": ["/element-dark-pattern.css"]
    }
}
```

3. Перезагрузи страницу.

---

## Кастомизация паттерна

В CSS-файле за паттерн отвечает `background-image` с `radial-gradient`.
Параметры, которые можно менять:

```css
background-image:
    radial-gradient(circle, rgba(255,255,255,0.025) 1px, transparent 1px);
/*                          ^^^^^^^^^^^^^^^^ ^^^^^ ^^^                   */
/*                          цвет точки    прозрачность  размер точки     */

background-size: 20px 20px;
/*               ^^^^^^^^^^ расстояние между точками */
```

### Другие паттерны

**Диагональные линии:**
```css
background-image: repeating-linear-gradient(
    45deg,
    transparent,
    transparent 10px,
    rgba(255,255,255,0.02) 10px,
    rgba(255,255,255,0.02) 11px
) !important;
```

**Сетка:**
```css
background-image:
    linear-gradient(rgba(255,255,255,0.03) 1px, transparent 1px),
    linear-gradient(90deg, rgba(255,255,255,0.03) 1px, transparent 1px) !important;
background-size: 30px 30px !important;
```
