# awgctl

CLI-утилита для управления пирами AmneziaWG-сервера, работающего в Docker-контейнере (развёрнутом через AmneziaVPN-клиент).

Запускается на **хост-машине**, взаимодействует с контейнером через `docker exec` / `docker cp`. Полностью совместима с десктопным клиентом AmneziaVPN: обновляет и конфиг AWG, и JSON `clientsTable`, поэтому пиры видны в UI AmneziaVPN и наоборот.

## Требования

- Python 3.10+
- Docker
- Запущенный контейнер AmneziaWG (развёрнутый через AmneziaVPN)

## Установка

```bash
curl -o /usr/local/bin/awgctl https://raw.githubusercontent.com/kozian/awgctl/main/awgctl
chmod +x /usr/local/bin/awgctl
```

Или клонировать и создать симлинк:

```bash
git clone https://github.com/kozian/awgctl.git
ln -s "$(pwd)/awgctl/awgctl" /usr/local/bin/awgctl
```

Внешние зависимости не нужны (только stdlib).

## Использование

### Управление пирами

```bash
# Создать нового пира (конфиг выводится в stdout — сохраните его!)
awgctl peer add alice > alice.conf

# Список всех пиров с live-статусом (handshake, трафик)
awgctl peer list

# Удалить пира (по имени или публичному ключу)
awgctl peer remove alice

# Переименовать пира (oldname может быть именем или публичным ключом)
awgctl peer rename alice alice-phone
```

### Получение данных

```bash
# Показать статус интерфейса awg/wg
awgctl show

# Вывести серверный конфиг
awgctl awg.conf

# Вывести clientsTable JSON
awgctl clientTable
```

### Важно: клиентский конфиг выдаётся один раз

Приватный ключ клиента существует только в момент создания. Сервер хранит лишь публичный ключ. Если конфиг потерян — удалите пира и создайте заново:

```bash
awgctl peer remove alice
awgctl peer add alice > alice.conf
```

## Переменные окружения

| Переменная | Описание | По умолчанию |
|---|---|---|
| `AWGCTL_ENDPOINT` | `host:port` для клиентских конфигов | авто: `ip route get 8.8.8.8` src + `ListenPort` |
| `AWGCTL_DNS` | DNS для клиентов | `1.1.1.1, 1.0.0.1` |
| `AWGCTL_ALLOWED_IPS` | AllowedIPs в клиентском конфиге | `0.0.0.0/0, ::/0` |
| `AWGCTL_KEEPALIVE` | PersistentKeepalive (секунды) | `25` |
| `AWGCTL_CONFIG_PATH` | Путь к конфигу внутри контейнера | `/opt/amnezia/awg/awg0.conf` |
| `AWGCTL_CLIENTS_TABLE_PATH` | Путь к clientsTable внутри контейнера | рядом с конфигом |

Задаются в `.bashrc`, `.env` или systemd unit:

```bash
export AWGCTL_ENDPOINT="203.0.113.1:51820"
export AWGCTL_DNS="8.8.8.8, 8.8.4.4"
```

Для AmneziaWG версии 1.0–1.5 используй `/opt/amnezia/awg/wg0.conf` вместо `awg0.conf`.

```bash
export AWGCTL_CONFIG_PATH='/opt/amnezia/awg/wg0.conf'
```

## Совместимость с AmneziaVPN

Утилита полностью совместима с десктопным клиентом AmneziaVPN:

- При каждом add/remove/rename обновляются оба файла: конфиг AWG и `clientsTable`
- `clientId` в `clientsTable` — публичный ключ пира (base64), как принято в AmneziaVPN
- Изменения применяются через `awg syncconf` без перезапуска контейнера
- Параметры обфускации (`Jc`, `S1`, `H1` и т.д.) проходят as-is
