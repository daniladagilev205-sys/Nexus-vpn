# NEXUS VPN

Android-клиент на Kotlin + Jetpack Compose (Material 3) с настоящим WireGuard-туннелем
(`com.wireguard.android:tunnel`, GoBackend + `VpnService`).

## Сборка APK
Требуется Android Studio Koala+ (JDK 17, Android SDK 34).
1. `File → Open` → папка `NexusVPN`. Studio сама создаст gradle wrapper и скачает зависимости.
2. Или в терминале (после генерации wrapper): `./gradlew assembleDebug`
3. APK: `app/build/outputs/apk/debug/app-debug.apk`
Release: настройте подпись (keystore) и `./gradlew assembleRelease`.

## Запуск и тест
1. Установите APK на устройство (Android 8.0+; эмулятор тоже подходит).
2. Пройдите онбординг → вкладка «Серверы» → «Импорт .conf» → выберите конфиг.
3. Главная → кнопка подключения → подтвердите системный диалог VPN.
4. «Подключено» появится только после рукопожатия WireGuard (до 20 с). Иначе — понятная ошибка.
5. Проверка: в статус-баре значок ключа, уведомление «NEXUS VPN активен»; счётчики Rx/Tx растут при трафике.

## Как добавить свой сервер
На VPS (Ubuntu): `apt install wireguard`, затем
```
wg genkey | tee server.key | wg pubkey > server.pub
wg genkey | tee client.key | wg pubkey > client.pub
```
`/etc/wireguard/wg0.conf` на сервере:
```
[Interface]
Address = 10.8.0.1/24
ListenPort = 51820
PrivateKey = <server.key>
PostUp = iptables -A FORWARD -i wg0 -j ACCEPT; iptables -t nat -A POSTROUTING -o eth0 -j MASQUERADE
PostDown = iptables -D FORWARD -i wg0 -j ACCEPT; iptables -t nat -D POSTROUTING -o eth0 -j MASQUERADE

[Peer]
PublicKey = <client.pub>
AllowedIPs = 10.8.0.2/32
```
Включите форвардинг (`net.ipv4.ip_forward=1`), откройте UDP 51820, `systemctl enable --now wg-quick@wg0`.

Файл `mynexus.conf` для приложения:
```
[Interface]
PrivateKey = <client.key>
Address = 10.8.0.2/32
DNS = 1.1.1.1

[Peer]
PublicKey = <server.pub>
Endpoint = ВАШ_IP:51820
AllowedIPs = 0.0.0.0/0, ::/0
PersistentKeepalive = 25
```
Передайте файл на телефон и импортируйте.

## Архитектура
`ui/{theme,screens,components,navigation}` · `vpn` (VpnController, NetworkMonitor, Notifier) ·
`wireguard` (обёртки над библиотекой) · `data` (зашифрованное хранилище серверов) ·
`settings` · `utils` (Keystore AES-GCM, форматирование). MVVM: `MainViewModel` ← `VpnController`.

## Честные ограничения
- «Ping»: WireGuard работает по UDP, без рукопожатия сервер «пингануть» нельзя. Показывается
  время реального рукопожатия последнего подключения и статус Доступен/Недоступен.
- Публичный IP не запрашивается (это было бы обращение к стороннему сервису). Показывается IP в туннеле и Endpoint.
- Автоподключение — при запуске приложения (не при загрузке системы). Для always-on используйте системные настройки VPN.
- Проект не компилировался в среде генерации (нет сети) — при первой сборке возможны мелкие правки.
