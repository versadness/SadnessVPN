# Заметки о выпусках

## Что нового в 3.5.8

- **Обновлены номера сборок:** Windows/Linux **`3.5.8`**, Android **`1.5.8`** (`versionCode 16`).
- **Исправлено ложное переключение с рабочего сервера:** убран глобальный `observatory`-опрос всех серверов каждые 30 секунд. Новый `FailoverSupervisor` подавляет переключение при активном входящем трафике (≥ 1 КБ), требует 3 подтверждённых отказа по двум URL (`gstatic` + `cloudflare`), не переключает при полном отсутствии сети и требует 2 подтверждения для возврата на выбранный сервер.
- **Фиксация выбора до `core.start()`** и корректные ответы `/proxies/backup` и `/proxies/manual` (включая `autoBest`).
- **XHTTP / TLS:** полная передача kebab-case параметров `xhttp-opts` и `reuse-settings → xmux`; SHA-256 `fingerprint` больше не утекает в uTLS `client-fingerprint`.
- **PC ping loop:** успешный `tunnel_ping` сбрасывает ложный статус блокировки и не вызывает `_recheck_route()`.
- **Android `1.5.8`:** ручные редиректы `http ↔ https` при обновлении подписок, Clash YAML перед share-ссылками, верхний регистр схем, выравнивание `TUN_ADDRESS 198.18.0.2` / `TUN_DNS 198.18.0.1`, `ACTION_RELOAD` для фонового обновления подписок (Android 12+), Wi-Fi раздача (отдельный hotspot listener без пароля на IP шлюза), `autoBest`, защита `isNull()` в `Updates`/`RustCore`, `reloadFromStore()` в `onResume()`, фикс `AppsMode.ALL`, закрытие клиентского сокета `TgWsProxy`, сохранение `default-nameserver` Smart DNS при `geminiDns`, подсветка активного сервера по `routeServerId`, PBKDF2 / `.conf` на `Dispatchers.IO`, keep-правила ProGuard для `RustCore`.
- **Автообновление Windows `3.5.7 → 3.5.8`:** проверено локально по подписи Ed25519 (`upgrade_rc=0`, `DisplayVersion=3.5.8`).

[Установщики Windows и Linux](https://github.com/versadness/SadnessVPN/releases/tag/v3.5.8-beta) · [Android 1.5.8 Beta](https://github.com/versadness/SadnessVPN/releases/tag/android-v1.5.8-beta).

---

## Что нового в 3.5.7

- **Обновлены номера сборок:** Windows/Linux **`3.5.7`**, Android **`1.5.7`** (`versionCode 15`).
- **Исправлен сбой запуска Xray-Rust на VLESS/Trojan без TLS:** жёсткий отказ заменён на предупреждение (как в официальном Xray-core v26), а битые второстепенные серверы пула изолируются и отбрасываются с предупреждением, не роняя подключение к выбранному серверу.
- **Нативная поддержка TLS 1.3 ECH в Xray-Rust для Hysteria 2 (`ech-opts`):** возвращены все серверы HY2 ECH из подписок (например, `Remnawave`) на Windows, Linux и Android.
- **Штатное автообновление `3.5.6 → 3.5.7`:** проверено локально по подписи Ed25519 без переустановки.

[Установщики Windows и Linux](https://github.com/versadness/SadnessVPN/releases/tag/v3.5.7-beta) · [Android 1.5.7 Beta](https://github.com/versadness/SadnessVPN/releases/tag/android-v1.5.7-beta).

---

## Что нового в 3.5.6

- **Исправлен сбой запуска Xray-Rust на VLESS/Trojan без TLS:** жёсткий отказ заменён на предупреждение (как в официальном Xray-core v26), а битые второстепенные серверы пула изолируются и отбрасываются с предупреждением, не роняя подключение к выбранному серверу.
- **Нативная поддержка TLS 1.3 ECH в Xray-Rust для Hysteria 2 (`ech-opts`):** возвращены все серверы HY2 ECH из подписок (например, `Remnawave`) на Windows, Linux и Android.
- **Ядро Xray-Rust 0.11.0 (Xray-core v26.11.9):** переход с Mihomo на чистое Rust-ядро на Windows, Linux и Android с поддержкой VLESS, Reality, XHTTP, Hysteria 2, VMess, Shadowsocks, Trojan и WireGuard. Ускорено подключение, добавлено кэширование и параллельный DNS.
- **Android 1.5.6 (`libsadness_rust.so`):** замена C-лаунчера на общую Rust-библиотеку `sadness-android-core` (разбор подписок, share-ссылок, WireGuard, AI-SNI и AI-конфига), AI-DNS (Gemini / AI Studio через VPN + Google DoH) и переключатель `AI SNI Proxy (84.38.189.217)` без root.
- **Zapret 2.0.0 (`winws2.exe`):** обновлены движок, Lua-скрипты и списки до Flowseal `2.0.0`. Доступны **24 профиля**, включая `ALT 14` и `Fake TLS Auto ALT 4`, и селектор `YouTube WS`.
- **Работа с отдельно запущенным Zapret:** фильтр DPI-фейков на приёме Wintun в ядре, автоматическая приостановка и восстановление внешнего Zapret (`ExternalZapretGuard`) и исключения в `ipset-exclude-user.txt`.
- **Telegram WS Proxy v1.12.0:** обновлены все модули `engine/tgws/`, включён HTTP/2 Cloudflare media fallback (`httpx`/`h2`).
- **AI-DNS и `ai-sni-proxy`:** переключатель одной кнопкой прямо в настройках DNS (управление `hosts` с бэкапом и встроенным списком доменов).
- **Интерфейс:** исправлена битая иконка флага при переключении VPN, убрано окно подтверждения на кнопке «Добавить набор».
- **Автообновление:** восстановлено с новыми ключами подписи Windows (Ed25519) и Android (APK v2); после разовой ручной установки `3.5.6` / `1.5.5+` следующие версии обновляются автоматически.

[Установщики Windows и Linux](https://github.com/versadness/SadnessVPN/releases/tag/v3.5.6-beta) · [Android 1.5.6 Beta (Xray-Rust + ECH)](https://github.com/versadness/SadnessVPN/releases/tag/android-v1.5.6-beta) · [Android 1.5.5 Beta](https://github.com/versadness/SadnessVPN/releases/tag/android-v1.5.5-beta).

---

## Что нового в 3.5.5

- **AI-DNS:** Gemini и его DNS-запросы идут через выбранный VPN-сервер с Google DNS-over-HTTPS. Режим включается перед подключением.
- **Маршрутизация:** правила удаляются без всплывающего подтверждения.
- **Живой фон:** свечение при подключении приглушено. Ползунок задаёт тонировку окна независимо от яркости анимации.
- **Windows и Linux:** в сборках для x64 используются Mihomo и Rust-модуль импорта подписок и сборки конфигураций.

[Установщики и контрольные суммы](https://github.com/versadness/SadnessVPN/releases/tag/v3.5.5-beta).

---

# Sadness VPN 2.0.18 Beta

## Hysteria 2

- `hy2://` и `hysteria2://`, обычные и Base64-подписки, Clash YAML.
- Исправлен стандартный URI с `/` после адреса, IPv6 без явного порта, user:password и percent-encoding.
- TLS/SNI, ALPN и Salamander. Проверка сертификата по умолчанию включена.
- Port hopping, pinSHA256 и расширенные YAML-параметры направляются на Mihomo в режиме «Авто»; sing-box 1.10.7 не получает неподдерживаемые параметры.
- HY2 использует свой мультиплексор, не общий smux. В маршрутизации отображается QUIC.
- Gecko, ECH и Realm пока не поддерживаются этой сборкой; явная ошибка вместо молчаливого игнорирования.

## Обновление без переустановки

Если установлена **MSI-версия 2.0.17**, отключите VPN, закройте клиент и откройте
`SadnessVPN-2.0.17-to-2.0.18-Beta-Update-x64.msp` (около **8,4 МиБ**).
Нажмите **Update**, подтвердите права администратора. Удалять приложение не нужно.
Подписки, настройки, HWID и ярлыки сохраняются. Python, WebView2 и ядра повторно не включаются в патч.
Это локальное обновление по двойному нажатию, не автоматическая загрузка обновлений внутри клиента.

Для нового компьютера используйте полный `SadnessVPN-2.0.18-Beta-Setup-x64.msi` (около 434 МиБ).
MSP не устанавливает приложение с нуля и не обновляет старую portable-версию.
Если ранее использовалась portable, закройте её и установите MSI; не запускайте обе версии одновременно.
Полный MSI предназначен для новой установки, для уже установленной 2.0.17 используйте именно MSP.
Windows 10 2004+/11 x64 и .NET Framework 4.8+. Python, WebView2 и VPN-ядра включены в полный установщик.

## Проверки

- 169 модульных тестов, 9 регрессий подписок.
- Реальные локальные HY2-соединения через встроенные sing-box и Mihomo: без obfs, Salamander, сертификатный pin; неверные пароль и pin отвергаются.
- UI-регрессия на трёх размерах окна: без JavaScript-ошибок.
- Патч применён к установленной 2.0.17: Windows Installer показывает 2.0.18, 1033 файла проверены по SHA-256; пять файлов профиля сохранены.
- Неизменённые большие зависимости сохранили содержимое и идентификаторы файлов.
- Повторное применение, штатное удаление MSP и повторное обновление прошли успешно.
- Запуск установленной 2.0.18 подтверждён состоянием приложения и журналом готовности окна.

Внешний HY2-сервер пользователя не проверялся; доступность зависит от сети и разрешённого UDP.
TCP-пинг в списке серверов не является проверкой HY2/QUIC; отсутствие ответа на него не доказывает недоступность HY2.
Это **Beta**, не стабильный релиз. Доверенной подписи пока нет, предупреждение SmartScreen возможно.
Защиту Windows не отключайте. При ошибке: Пуск → Sadness VPN → Diagnostics.
В публичных Issues не публикуйте ссылки подписки, пароли, ключи, HWID и полные неочищенные журналы.

## SHA-256

- MSP: `1a765246991acdd5a9377e96af5eee6ad01fd0818d11e9ecdd11a3361833db47`
- MSI: `8f493e0a7d1f2a447fa5370531026c3f1a81c833327af5aae4daeb1ddd5e990d`

## Технические источники

- [Hysteria 2 URI](https://v2.hysteria.network/docs/developers/URI-Scheme/)
- [Mihomo Hysteria 2](https://wiki.metacubex.one/en/config/proxies/hysteria2/)
- [Microsoft Patchwiz](https://learn.microsoft.com/en-us/windows/win32/msi/patchwiz-dll)
