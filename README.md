Вот обновленный, красивый и структурированный **`README.md`**. 

В него добавлено всё, к чему мы пришли:
1. **Поддержка Multi-VPS** (как подключить 2, 3 и больше серверов одновременно).
2. Пояснение, что скрипт на VPS **сам прописывает Outbounds в базу 3X-UI**.
3. Полная безопасность: никаких ключей в коде (мастер-пароль).
4. Простые команды для копирования.

---

### Как обновить на GitHub (3 клика):
1. Откройте файл `README.md` в репозитории: [github.com/maccartercurlee-dotcom/router-server-side/blob/main/README.md](https://github.com/maccartercurlee-dotcom/router-server-side/blob/main/README.md)
2. Нажмите иконку **карандаша ✏️ (Edit this file)**.
3. Выделите весь текст (**Ctrl + A**), удалите и вставьте текст из блока ниже.
4. Нажмите зеленую кнопку **«Commit changes...»** вверху справа.

---

### Текст для `README.md`:

```markdown
# 🌐 Домашний прокси через связку FRP (STCP) + PassWall2 + 3X-UI (Multi-VPS)

Профессиональное решение для выхода в интернет через домашний роутер (домашний IP-адрес) из любой точки мира.

### 🌟 Ключевые возможности:
* **Работает за любым NAT / CGNAT:** роутеру не нужен «белый» статический IP-адрес.
* **Поддержка Multi-VPS (Отказоустойчивость):** к одному роутеру можно подключить 2, 3 и более серверов одновременно. Если один VPS заблокируют — вы мгновенно переключаетесь на другой.
* **Zero Secrets (Безопасность):** в репозитории нет паролей. Все токены, UUID и ключи шифрования STCP генерируются на лету математически (SHA-256) из одного вашего мастер-пароля.
* **Полный автопилот:** скрипт на VPS сам внедряет исходящие подключения (Outbounds) в базу данных 3X-UI, а скрипт на роутере сам создает серверы и клиентов в PassWall 2.

---

## 🚀 Быстрый запуск

### Шаг 1. Настройка серверов (VPS)

Подключитесь по SSH к вашему серверу (от root) и выполните:

```bash
curl -sSL https://raw.githubusercontent.com/maccartercurlee-dotcom/router-server-side/main/vps | bash
```

1. Скрипт попросит: `Придумайте секретный мастер-пароль (любое слово): ` — введите ваше кодовое слово.
2. Скрипт установит FRP, настроит службы, **сам добавит Outbounds в 3X-UI** и выдаст готовую команду для роутера.

> 💡 *Если у вас несколько VPS — просто запустите эту же команду на каждом сервере и введите **один и тот же мастер-пароль**.*

---

### Шаг 2. Настройка домашнего роутера (OpenWrt)

Подключитесь по SSH к домашнему роутеру (через терминал или веб-терминал ttyd).

#### Подключение первого VPS:
Выполните команду, которую выдал первый сервер (или укажите тег `vps1`):
```sh
wget -qO- https://raw.githubusercontent.com/maccartercurlee-dotcom/router-server-side/main/router | sh -s IP_ПЕРВОГО_VPS ВАШ_МАСТЕР_ПАРОЛЬ vps1
```

#### Подключение второго VPS (Резервного):
Чтобы добавить второй сервер параллельно первому, выполните ту же команду с IP второго сервера и тегом `vps2`:
```sh
wget -qO- https://raw.githubusercontent.com/maccartercurlee-dotcom/router-server-side/main/router | sh -s IP_ВТОРОГО_VPS ВАШ_МАСТЕР_ПАРОЛЬ vps2
```

*Скрипт создаст независимые службы для каждого сервера. Они будут работать параллельно, не мешая друг другу.*

---

## ⚙️ Настройка панели 3X-UI на VPS

Скрипт на VPS **уже автоматически добавил** исходящие туннели (`home-stcp-vless` и `home-stcp-socks`) в панель! 

Вам остается только создать точку входа для смартфона/ПК и настроить правило:

### 1. Inbound (Вход для ваших устройств)
В панели 3X-UI перейдите в **Inbounds** → **Add Inbound**:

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

### 2. Routing Rule (Направление трафика домой)
Перейдите в **Xray Settings** → **Routing Rules** → **Add Rule**:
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
*Нажмите **Save** и затем **Restart Xray Service**.*

---

## 🔍 Диагностика и проверка

### 1. Проверка активных серверов на роутере:
Выполните на роутере:
```sh
ps | grep frpc
```
*Если подключено 2 сервера, вы увидите два активных процесса:*
* `frpc -c /etc/frp/frpc_vps1.toml`
* `frpc -c /etc/frp/frpc_vps2.toml`

### 2. Проверка регистрации на VPS:
Выполните на любом из ваших VPS:
```bash
sudo journalctl -u frps -n 10 --no-pager | grep -E "login|register proxy"
```
*Успешный статус: `register proxy [vless-stcp-tunnel] success`.*

### 3. Проверка реального домашнего IP с VPS:
```bash
curl -s4 -m 5 --socks5-hostname homeuser:ВАШ_SOCKS_ПАРОЛЬ@127.0.0.1:1080 https://api.ipify.org
```

---

## 🛡 Watchdog (Автоперезапуск при сбоях сети)
Чтобы роутер автоматически восстанавливал связь при перезагрузках или смене динамического IP, добавьте в OpenWrt (**Система → Расписание / Scheduled Tasks**):
```sh
*/5 * * * * if ! pgrep -x frpc > /dev/null; then /etc/init.d/frpc_vps1 restart; /etc/init.d/frpc_vps2 restart 2>/dev/null; fi
```
```
