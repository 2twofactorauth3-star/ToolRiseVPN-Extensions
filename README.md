# ToolRiseVPN — Fast & Secure Proxy

Расширение для HTTPS-сайтов в браузере. Выберите страну вручную или включите автовыбор. В разделе «Сайты» можно добавить исключения.

## Скачать 1.0.3

| Браузер | Архив |
| --- | --- |
| **Microsoft Edge** | [Edge.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0.3/Edge.zip) |
| Chrome, Яндекс Браузер, Brave, Opera, Opera GX, Vivaldi, Chromium, Thorium, Ungoogled Chromium, Naver Whale, Comet и Cent Browser | [Chromium.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0.3/Chromium.zip) |
| Firefox, Zen Browser, Waterfox, Floorp и LibreWolf | [Firefox.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0.3/Firefox.zip) |
| Vivaldi для Android · тестовая версия | [Vivaldi-Android.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0.3/Vivaldi-Android.zip) |
| Vivaldi для Android · помощник для установленного Happ | [Android-Happ.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0.3/Android-Happ.zip) |

Выберите ZIP в таблице. В автоматических архивах GitHub «Source code» только документация.

## Microsoft Edge

1. Нажмите правой кнопкой на **Edge.zip** → **Извлечь всё** → **Извлечь**. Windows создаст папку **Edge**. В ней сразу виден `manifest.json`.
2. В адресной строке откройте `edge://extensions` и включите **Режим разработчика**.
3. Нажмите **Загрузить распакованное расширение** и выберите распакованную папку **Edge**. Оставьте папку на месте.

Для обновления распакуйте ZIP в прежнюю папку с `manifest.json`, подтвердите замену файлов и нажмите **Обновить** на карточке расширения. Сохраните прежний путь, чтобы остались настройки и подписка.

## Chrome и другие браузеры Chromium

Извлеките всё из **Chromium.zip**. В разделе расширений включите режим разработчика и загрузите созданную папку **Chromium** с `manifest.json`. В Chrome раздел открывается по адресу `chrome://extensions`, в Яндекс Браузере — `browser://extensions`, в Opera — `opera://extensions`.

## Firefox и браузеры на Gecko 142+

Откройте `about:debugging#/runtime/this-firefox`, нажмите **Загрузить временное дополнение** и выберите **Firefox.zip** без распаковки. После перезапуска браузера повторите установку. Для постоянной установки нужна подпись Mozilla.

## Vivaldi для Android

Распакуйте архив в отдельную папку. В управлении расширениями включите режим разработчика и выберите **Загрузить распакованное расширение**. Выберите созданную папку с `manifest.json`. Если браузер не разрешает управление прокси, используйте помощник из Android-Happ.zip с установленным Happ.

## Подключить подписку

В [@toolrisevpn_bot](https://t.me/toolrisevpn_bot) откройте «Мои подписки», скопируйте ссылку устройства и вставьте её в расширение. Включите прокси и обновите открытые страницы.

На компьютере проверены Chromium, Opera, Vivaldi, Thorium, Ungoogled Chromium, Naver Whale, Firefox, Zen Browser, Waterfox и Floorp. Остальные перечислены по совместимости движка. Для Safari готовой сборки пока нет.

## Если браузер спрашивает пароль

Нажмите «Отмена». Расширение само использует ключ подписки. Проверьте доступ ToolRiseVPN ко всем сайтам в настройках расширения, обновите подписку и повторите подключение. Пароль сервера не требуется.

## Что проходит через прокси

Расширение обслуживает HTTPS на порту 443. Другие приложения и WebRTC/UDP остаются за его пределами. Помощник Android передаёт подключение приложению Happ.

Ссылка и ключ хранятся локально в профиле браузера. Не передавайте их посторонним. Для отзыва доступа замените ключ в боте. Прокси получает адрес назначения, ключ и IP для учёта. Проверка страны выхода обращается к Cloudflare.

Шрифт Unbounded распространяется по SIL Open Font License 1.1. Текст лицензии находится в каждом архиве в файле OFL.txt.
