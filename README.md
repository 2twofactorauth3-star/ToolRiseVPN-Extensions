# ToolRiseVPN — Fast & Secure Proxy

Расширение для HTTPS-сайтов в браузере. Выберите страну вручную или включите автовыбор. В разделе «Сайты» можно добавить исключения.

## Скачать 1.0

| Браузер | Архив |
| --- | --- |
| Chrome, Edge, Яндекс Браузер, Brave, Opera, Opera GX, Vivaldi, Chromium, Thorium, Ungoogled Chromium, Naver Whale, Comet и Cent Browser | [Chromium.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0/Chromium.zip) |
| Firefox, Zen Browser, Waterfox, Floorp и LibreWolf | [Firefox.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0/Firefox.zip) |
| Vivaldi для Android · тестовая версия | [Vivaldi-Android.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0/Vivaldi-Android.zip) |
| Vivaldi для Android · помощник для установленного Happ | [Android-Happ.zip](https://github.com/2twofactorauth3-star/ToolRiseVPN-Extensions/releases/download/v1.0/Android-Happ.zip) |

Выберите ZIP в таблице. В автоматических архивах GitHub «Source code» только документация.

## Подключить

1. Распакуйте ZIP в постоянную папку.
2. **Chromium 108+** — откройте управление расширениями, включите режим разработчика и загрузите распакованную папку с `manifest.json`. В Vivaldi на Android нужен доступ к управлению прокси. Если он недоступен, используйте помощник для Happ.
3. **Для Firefox и других браузеров на Gecko 142+** вместо шага 2 откройте `about:debugging#/runtime/this-firefox`, нажмите «Загрузить временное дополнение» и выберите `manifest.json`. До подписания Mozilla после перезапуска нужно повторить установку.
4. В [@toolrisevpn_bot](https://t.me/toolrisevpn_bot) откройте «Мои подписки», скопируйте ссылку устройства и вставьте её в расширение. Включите прокси и обновите открытые страницы.

На компьютере проверены Chromium, Opera, Vivaldi, Thorium, Ungoogled Chromium, Naver Whale, Firefox, Zen Browser, Waterfox и Floorp. Остальные перечислены по совместимости движка. Для Safari готовой сборки пока нет.

## Что проходит через прокси

Расширение обслуживает HTTPS на порту 443. Другие приложения и WebRTC/UDP остаются за его пределами. Помощник Android передаёт подключение приложению Happ.

Ссылка и ключ хранятся локально в профиле браузера. Не передавайте их посторонним. Для отзыва доступа замените ключ в боте. Прокси получает адрес назначения, ключ и IP для учёта. Проверка страны выхода обращается к Cloudflare.

Шрифт Unbounded распространяется по SIL Open Font License 1.1. Текст лицензии находится в каждом архиве в файле OFL.txt.
