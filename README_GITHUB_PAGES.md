# Деплой на GitHub Pages (repo: liza-birthday-gift)

Этот архив — **готовая статическая версия** сайта (ничего собирать не нужно).

## Как залить

1. Откройте репозиторий **liza-birthday-gift** на GitHub.
2. Распакуйте архив и загрузите **все файлы и папки из архива** в **корень репозитория** (рядом должен лежать `index.html`, папки `assets/` и `media/`).
3. В репозитории зайдите: **Settings → Pages**
   - **Build and deployment → Source:** *Deploy from a branch*
   - **Branch:** `main` (или ваша дефолтная)
   - **Folder:** `/ (root)`
   - **Save**

Сайт будет доступен по адресу:
`https://rayman13-ux.github.io/liza-birthday-gift/`

## Что исправлено

- Все ссылки на медиа (видео/фото) теперь корректно работают на GitHub Pages в подпапке `/liza-birthday-gift/`.
- Удалён неинициализированный блок аналитики с переменными `%VITE_ANALYTICS_*%` (чтобы не было лишних запросов/ошибок).
