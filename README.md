# Арсеній Богун — веб-розробник

Сайт-портфоліо у форматі презентації: чорно-білий стиль, анімована сцена на фоні (canvas), слайди, що їдуть убік під час прокрутки, перемикач мов UA / EN.

## Файли

| Файл | Що це |
|---|---|
| `index.html` | Увесь сайт: розмітка, стилі й скрипти в одному файлі |
| `favicon.svg` | Іконка вкладки |
| `.nojekyll` | Каже GitHub Pages віддавати файли як є |

Сторонніх бібліотек немає. Ззовні підвантажується лише шрифт Inter Tight з Google Fonts.

## Як опублікувати на GitHub Pages

1. Створи новий репозиторій на GitHub (наприклад, `portfolio`), публічний.
2. Завантаж у нього всі файли з цієї папки (Add file → Upload files), разом з `.nojekyll`.
3. Settings → Pages → Source: **Deploy from a branch**, Branch: **main**, папка **/ (root)** → Save.
4. За 1–2 хвилини сайт буде доступний за адресою `https://<твій-нік>.github.io/portfolio/`.

Щоб сайт відкривався за адресою `https://<твій-нік>.github.io/`, назви репозиторій `<твій-нік>.github.io`.

## Як редагувати тексти

Усі тексти обома мовами зібрані в об'єкті `const T = { uk: {...}, en: {...} }` у кінці `index.html`.
Контакти (телефон, Telegram, Instagram, email) — у розмітці слайда `id="s5"`.

## Контакти

- Телефон: +380 96 089 86 36
- Telegram: [@AWDBerd](https://t.me/AWDBerd)
- Instagram: [@bohun5215](https://instagram.com/bohun5215)
- Email: arsenbogun9835@gmail.com
