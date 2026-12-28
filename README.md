Вот обновленный **полный `README.md`** со всеми блоками:
* Добавлены готовые **Inbounds (Входящие подключения)** в формате JSON и в виде параметров для кнопок в UI.
* Описана связка: **Inbound → Routing Rule → Outbound (домашний роутер)**.
* Сохранены все универсальные скрипты под любые VPS и роутеры.

---

### Как обновить README на GitHub:
1. Зайдите в ваш репозиторий: [github.com/maccartercurlee-dotcom/router-server-side](https://github.com/maccartercurlee-dotcom/router-server-side)
2. Нажмите на файл **`README.md`**, затем на значок **карандаша ✏️ (Edit)**.
3. Сотрите всё и вставьте текст ниже:

---

```markdown
# 🌐 Домашний прокси через связку FRP (STCP) + PassWall2 + 3X-UI

Универсальное решение для выхода в интернет через домашний роутер (домашний IP-адрес) из любой точки мира. Не требует наличия «белого» публичного IP-адреса дома (работает за любым NAT/CGNAT).

---

## 🚀 Быстрый запуск в 2 команды

### 1. На ЛЮБОМ VPS сервере
Подключитесь по SSH и выполните (скрипт сам определит IP и настроит FRP):
```bash
curl -sSL https://raw.githubusercontent.com/maccartercurlee-dotcom/router-server-side/main/vps | bash
```

### 2. На роутере (OpenWrt)
Подключитесь по SSH к роутеру и выполните:
```sh
wget -qO- https://raw.githubusercontent.com/maccartercurlee-dotcom/router-server-side/main/router | sh
```
*(Скрипт интерактивно запросит IP вашего VPS, либо можно передать его сразу: `... | sh -s ВАШ_IP_VPS`)*

---

## 🔑 Постоянные ключи конфигурации (зашиты в скрипты)

| Параметр | Значение | Описание |
| :--- | :--- | :--- |
| **FRP Port** | `7000` | Порт связи между роутером и VPS |
| **FRP Token** | `QyjwCSHSax8lgss1Otgd` | Токен авторизации клиента на сервере |
| **STCP VLESS Key** | `JPXex8MMvA2dSbeigQoqcIWt` | Секретный ключ шифрования VLESS-туннеля |
| **STCP SOCKS Key** | `3wlORO7rWC8xI6CTvJpVbfrw` | Секретный ключ шифрования SOCKS-туннеля |
| **VLESS UUID** | `b8f1d7a3-4c2e-4b6a-9f8d-1e2c3a4b5c6d` | Единый UUID для PassWall2 и 3X-UI |
| **SOCKS5 Auth** | `homeuser` / `HomeRouterPass2025` | Логин и пароль SOCKS5 |

---

## ⚙️ Настройка панели 3X-UI на VPS

Чтобы трафик от вашего телефона/ноутбука шел через домашний роутер, в 3X-UI настраиваются 3 вещи: **Outbounds (куда слать)**, **Inbounds (откуда принимать)** и **Routing (правило связки)**.

---

### Шаг 1. Outbounds (Исходящие туннели к роутеру)
В панели 3X-UI перейдите в **Xray Settings** → **Outbounds** → **Add Outbound**:

#### Блок 1: Основной VLESS-туннель к дому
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
            "id": "b8f1d7a3-4c2e-4b6a-9f8d-1e2c3a4b5c6d",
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

#### Блок 2: Резервный SOCKS5-туннель к дому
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
            "pass": "HomeRouterPass2025"
          }
        ]
      }
    ]
  }
}
```

---

### Шаг 2. Inbounds (Входящие подключения для ваших устройств)
Перейдите в меню **Inbounds** → нажмите **Add Inbound**. Выберите любой удобный для вас протокол (или оба):

#### Вариант А: Shadowsocks Inbound (самый простой, порт 8388)
*Подходит для быстрого подключения через Outline, Shadowrocket, V2rayN, Sing-box.*

```json
{
  "tag": "inbound-home-ss",
  "port": 8388,
  "protocol": "shadowsocks",
  "settings": {
    "method": "chacha20-ietf-poly1305",
    "password": "HomeRouterPass2025",
    "network": "tcp,udp"
  }
}
```

#### Вариант Б: VLESS-TCP Inbound (порт 2085)
*Легковесный прямой VLESS-вход.*

```json
{
  "tag": "inbound-home-vless",
  "port": 2085,
  "protocol": "vless",
  "settings": {
    "clients": [
      {
        "id": "b8f1d7a3-4c2e-4b6a-9f8d-1e2c3a4b5c6d",
        "email": "home-exit"
      }
    ],
    "decryption": "none"
  },
  "streamSettings": {
    "network": "tcp"
  }
}
```

---

### Шаг 3. Routing (Маршрутизация на домашний роутер)

Перейдите в **Xray Settings** → **Routing Rules** → нажмите **Add Rule**:

* **Rule Tag / Remark:** `Route-to-Home`
* **Inbound Tag:** `inbound-home-ss, inbound-home-vless` *(или email: `home-exit`)*
* **Outbound Tag:** `home-stcp-vless`

*(В формате JSON это выглядит так:)*
```json
{
  "type": "field",
  "inboundTag": [
    "inbound-home-ss",
    "inbound-home-vless"
  ],
  "outboundTag": "home-stcp-vless"
}
```

> **Важно:** После сохранения настроек нажмите кнопку **Restart Xray Service** в панели 3X-UI.

---

## 🔍 Проверка работы

### 1. Проверка регистрации туннелей на VPS
Выполните на VPS:
```bash
sudo journalctl -u frps -n 20 --no-pager | grep -E "login|register proxy"
```
*В выводе должны быть строки:* `register proxy [vless-stcp-tunnel] success`

### 2. Тест сквозного выхода через домашний интернет
Выполните на VPS:
```bash
curl -s4 -m 5 --socks5-hostname homeuser:HomeRouterPass2025@127.0.0.1:1080 https://api.ipify.org
```
*Команда должна мгновенно вернуть IP-адрес вашего домашнего провайдера.*

---

## 🛡 Watchdog (Автоподъем на роутере)
Чтобы роутер автоматически восстанавливал связь при перезагрузках или смене динамического IP, добавьте в OpenWrt (**Система → Расписание / Scheduled Tasks**):
```sh
*/5 * * * * if ! pgrep -x frpc > /dev/null; then /etc/init.d/frpc restart; fi
```
```

---

4. Нажмите зеленую кнопку **«Commit changes...»** в правом верхнем углу. Теперь в репозитории есть готовые конфигурации для всей цепочки от смартфона до домашней сети!
