# 🌐 Домашний прокси через связку FRP (STCP) + PassWall2 + 3X-UI

Универсальное решение для выхода в интернет через домашний роутер (с домашним IP-адресом) из любой точки мира.
* **Работает без «белого» IP:** обходит любой NAT и блокировки провайдера благодаря обратным STCP-туннелям.
* **Безопасность (Zero Secrets):** в репозитории нет паролей. Все ключи, токены и UUID генерируются криптографически на лету из одного вашего мастер-пароля.

---

## 🚀 Быстрый запуск

### Шаг 1. На сервере (VPS)

Подключитесь к VPS по SSH (от root) и выполните:

```bash
curl -sSL https://raw.githubusercontent.com/maccartercurlee-dotcom/router-server-side/main/vps | bash
```

1. Скрипт попросит: `Придумайте секретный мастер-пароль (любое слово): ` — введите любое кодовое слово (например: `MySecretHome2025`).
2. В конце скрипт выведет:
   * **UUID и пароли для 3X-UI**.
   * **Готовую команду для роутера** (с уже подставленным IP вашего сервера и этим словом).

---

### Шаг 2. На домашнем роутере (OpenWrt)

Подключитесь к роутеру по SSH (например, через PowerShell/CMD: `ssh root@192.168.1.1`):
Просто **скопируйте и выполните команду**, которую вам выдал скрипт на VPS на Шаге 1:

```sh
wget -qO- https://raw.githubusercontent.com/maccartercurlee-dotcom/router-server-side/main/router | sh -s IP_СЕРВЕРА ВАШ_МАСТЕР_ПАРОЛЬ
```

*Скрипт сам рассчитает идентичные ключи, пропишет их в `/etc/config/frpc` и запустит серверную часть PassWall2.*

---

## ⚙️ Настройка панели 3X-UI на VPS

В веб-панели 3X-UI настраивается связка: **Inbound (вход)** ➔ **Routing (правило)** ➔ **Outbound (выход через дом)**.

### 1. Outbounds (Исходящие туннели к дому)
Перейдите в **Xray Settings** → **Outbounds** → **Add Outbound**:

#### Блок VLESS (Основной):
> *Вместо `ВСТАВЬТЕ_UUID_ИЗ_СКРИПТА` укажите UUID, который вывел скрипт на VPS.*
```json
{
  "tag": "home-stcp-vless",
  "protocol": "vless",
  "settings": {
    "vnext": [
      {
        "address": "127.0.0.1",
        "port": 1085,
        "users": [
          {
            "id": "ВСТАВЬТЕ_UUID_ИЗ_СКРИПТА",
            "encryption": "none"
          }
        ]
      }
    ]
  },
  "streamSettings": {
    "network": "tcp",
    "security": "none"
  }
}
```

#### Блок SOCKS5 (Резервный):
> *Вместо `ВСТАВЬТЕ_ПАРОЛЬ_ИЗ_СКРИПТА` укажите пароль из вывода скрипта VPS.*
```json
{
  "tag": "home-stcp-socks",
  "protocol": "socks",
  "settings": {
    "servers": [
      {
        "address": "127.0.0.1",
        "port": 1080,
        "users": [
          {
            "user": "homeuser",
            "pass": "ВСТАВЬТЕ_ПАРОЛЬ_ИЗ_СКРИПТА"
          }
        ]
      }
    ]
  }
}
```

---

### 2. Inbounds (Вход для ваших устройств)
Перейдите в **Inbounds** → **Add Inbound**:

#### Вариант Shadowsocks (порт 8388):
```json
{
  "tag": "inbound-home-ss",
  "port": 8388,
  "protocol": "shadowsocks",
  "settings": {
    "method": "chacha20-ietf-poly1305",
    "password": "ПридумайтеПарольДляПодключения",
    "network": "tcp,udp"
  }
}
```

---

### 3. Routing (Маршрутизация на домашний выход)
В **Xray Settings** → **Routing Rules** → **Add Rule**:
* **Rule Tag:** `Route-to-Home`
* **Inbound Tag:** `inbound-home-ss`
* **Outbound Tag:** `home-stcp-vless`

*(В формате JSON:)*
```json
{
  "type": "field",
  "inboundTag": [
    "inbound-home-ss"
  ],
  "outboundTag": "home-stcp-vless"
}
```
*После добавления нажмите **Restart Xray Service**.*

---

## 🔍 Диагностика

### 1. Проверка регистрации роутера на VPS:
```bash
sudo journalctl -u frps -n 20 --no-pager | grep -E "login|register proxy"
```
*(Успешно: `register proxy [vless-stcp-tunnel] success`)*

### 2. Проверка реального домашнего IP через SOCKS-туннель с VPS:
```bash
curl -s4 -m 5 --socks5-hostname homeuser:ВАШ_SOCKS_ПАРОЛЬ@127.0.0.1:1080 https://api.ipify.org
```

---

## 🛡 Watchdog (Автоперезапуск на роутере)
Чтобы роутер сам поднимал связь при падении кабеля провайдера или смене динамического IP, добавьте в OpenWrt (**Система → Расписание / Scheduled Tasks**):
```sh
*/5 * * * * if ! pgrep -x frpc > /dev/null; then /etc/init.d/frpc restart; fi
```
```

---

4. Нажмите зеленую кнопку **«Commit changes...»** вверху справа. 

Теперь репозиторий полностью обезличен, выглядит профессионально, а ключи генерируются на лету при каждом развертывании.
