Что загрузить в репозиторий GitHub (ветка main):
  news-rp.json   — новости. Каждая новость: id, date, title, description, image (ссылка на фото).
  download.json  — обновление. fromVersion — с какой версии, toVersion — до какой,
                   downloadUrl — прямая ссылка на APK (например, файл из GitHub Releases).
  images/        — фото для новостей (ссылки в поле image).

В AppConfig.kt замени YOUR_GITHUB и YOUR_REPO на свои.
Окно обновления показывается, если текущая версия >= fromVersion и < toVersion.
Чтобы выпустить версию 1.1: собери APK с versionName "1.1", загрузи его в Release
и поставь ссылку в downloadUrl. Пользователи на 1.0 увидят окно «Скачать».
