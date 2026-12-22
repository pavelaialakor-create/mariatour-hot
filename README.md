# Мария Тур — лендинг «Горячие туры»

Один самодостаточный файл: index.html (стили, скрипты и данные туров внутри).
Живой сайт: https://pavelaialakor-create.github.io/mariatour-hot/

Как менять:
- Контакты — блок CONFIG в начале <script> (telegram, phone, webhook).
- Туры — массив TOURS там же: добавьте/уберите объект.
- webhook: если вписать URL (Formspree / Make / свой backend), заявки будут уходить POST-ом JSON.

Публикация: закоммитить index.html и запушить в main — GitHub Pages обновится за 1–2 минуты.
Локальный просмотр: открыть index.html в браузере (двойной клик).
