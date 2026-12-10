# Alex Poe

Личный сайт на GitHub Pages. Jekyll собирается GitHub, отдельный сервер или Node не нужны.

## Новая статья

Скопируйте `_drafts/example.md` в `_posts/YYYY-MM-DD-slug.md`, замените заголовок, описание и текст. После коммита в main статья появится в архиве, на главной и в Atom. Пока текст лежит в `_drafts`, публичная сборка не включает его. Для английской статьи поменяйте `lang: ru` на `lang: en`.

## Фото и выход из черновика

Добавьте выбранные файлы в `assets/photos/`, затем запись в `_data/photos.yml`, например:
```yaml
- src: /assets/photos/wall.jpg
  alt: Фактура старой кирпичной стены
  caption: Подпись к фотографии
```
Уберите EXIF с координатами перед публикацией. Для разрешения индексации поменяйте `draft_site` в `_config.yml` на false. Пока сайт публичен по ссылке; noindex не является ограничением доступа.

## Домен

Источник Pages: main, корень. Когда появится домен, добавьте его через Settings → Pages → Custom domain, настройте DNS по инструкции GitHub, включите Enforce HTTPS и обновите `url` в `_config.yml`. [Инструкция GitHub](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).
