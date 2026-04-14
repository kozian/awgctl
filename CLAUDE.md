# CLAUDE.md

## Project overview

`awgctl` — CLI-утилита для управления пирами AmneziaWG-сервера, развёрнутого через AmneziaVPN-клиент (Docker-контейнер). Один файл на Python 3, stdlib only, без внешних зависимостей. Запускается на хосте, взаимодействует с контейнером через `docker exec` / `docker cp`.

## Ключевое ограничение: совместимость с AmneziaVPN

Утилита должна быть полностью совместима с десктопным клиентом AmneziaVPN. Это значит:

- При добавлении/удалении пира обновляются **два файла**: конфиг AWG (`awg0.conf` / `wg0.conf`) и JSON-файл `clientsTable` (лежит рядом с конфигом).
- `clientId` в `clientsTable` — это **публичный ключ** пира (base64). Именно по нему AmneziaVPN сопоставляет записи.
- После изменения конфига выполняется `awg syncconf` (или `wg syncconf`) для применения без перезапуска.
- Формат `clientsTable`: JSON-массив объектов `{"clientId": "<pubkey>", "userData": {"clientName": "<name>", "creationDate": "<iso>"}}`.

Исходники AmneziaVPN-клиента: https://github.com/amnezia-vpn/amnezia-client
- Управление пирами: `client/ui/models/clientManagementModel.cpp`
- Создание конфигов WG/AWG: `client/configurators/wireguard_configurator.cpp`
- Пути к конфигам: `client/protocols/protocols_defs.h`

## Архитектурные решения

### Запуск на хосте, не в контейнере
Контейнер может пересоздаться (обновление через AmneziaVPN, `docker rm`), утилита потеряется. На хосте она независима от жизненного цикла контейнера.

### Конфигурация только через переменные окружения
Никаких конфиг-файлов. Значения не меняются между вызовами для одного сервера, задаются в `.bashrc` / `.env` / systemd unit.

| Переменная | Описание | Дефолт |
|---|---|---|
| `AWGCTL_ENDPOINT` | `host:port` для клиентских конфигов | auto: `ip route get 8.8.8.8` src + `ListenPort` |
| `AWGCTL_DNS` | DNS для клиентов | `1.1.1.1, 1.0.0.1` |
| `AWGCTL_ALLOWED_IPS` | AllowedIPs клиента | `0.0.0.0/0, ::/0` |
| `AWGCTL_KEEPALIVE` | PersistentKeepalive (сек) | `25` |
| `AWGCTL_CONFIG_PATHS` | Пути к конфигу внутри контейнера (через запятую) | см. код |

### Клиентский конфиг — только в stdout
Приватный ключ клиента существует только в момент создания. Сервер хранит лишь публичный ключ. Восстановить конфиг невозможно. Поэтому: конфиг выводится в stdout один раз, не сохраняется. Потерял — `peer remove` + `peer add`.

### Серверный [Interface] берётся целиком
Клиентский `[Interface]` строится из серверного: убираются серверные ключи (`PrivateKey`, `Address`, `ListenPort`, `PostUp/Down`...), подставляются клиентские (`PrivateKey`, `Address`, `DNS`), **всё остальное идёт as-is**. Параметры обфускации (`Jc`, `S1`, `H1` и т.д.) не перечислены в коде — они проходят насквозь. Если AmneziaWG добавит новые параметры, код не потребует правок.

### Генерация ключей — внутри контейнера
Ключи генерирует `awg genkey` / `awg pubkey` / `awg genpsk` внутри контейнера (где эти утилиты гарантированно есть). На хосте wireguard-tools не требуются.

## CLI синтаксис

noun-verb стиль (как kubectl):

```
awgctl peer add <name>      # stdout: клиентский конфиг, stderr: мета
awgctl peer list             # таблица пиров с handshake/traffic
awgctl peer remove <name>   # удаление из конфига + clientsTable
```

Имя пира (`name`) используется и как имя в UI AmneziaVPN (`clientName`), и как комментарий `# name` перед `[Peer]` блоком в серверном конфиге. Допустимые символы: `[a-zA-Z0-9_.-]`.

## Структура кода

Один файл `awgctl`, разделён на секции комментариями `# ---`:

- **Config defaults** — константы из env vars
- **Helpers** — `die()`, `run()`, `docker_exec()`, `write_to_container()`
- **Container discovery** — поиск контейнера, конфига, бинарника `awg`/`wg`
- **Server config parsing** — `split_config_sections()` → `(interface_lines, peer_blocks)`
- **Build client config** — `build_client_interface()`, `build_client_peer()`
- **clientsTable CRUD** — чтение/запись JSON, поиск по имени/pubkey
- **Key generation** — через `docker exec` внутри контейнера
- **IP allocation** — следующий свободный в подсети
- **Endpoint resolution** — env var или auto-detect
- **Commands** — `cmd_peer_add`, `cmd_peer_list`, `cmd_peer_remove`
- **CLI entry point** — argparse

## Контекст: AmneziaWG в Docker

AmneziaVPN устанавливает AWG-сервер как Docker-контейнер. Особенности:

- Конфиг обычно в `/opt/amnezia/awg/awg0.conf` (legacy: `wg0.conf`)
- `clientsTable` лежит рядом: `/opt/amnezia/awg/clientsTable`
- Бинарник внутри контейнера: `awg` (не `wg`). Для legacy-контейнеров может быть `wg`.
- AWG v2 использует интерфейс `awg0` и команду `awg`. Legacy — `wg0` и `wg`.
- Директория `/opt/amnezia/awg/` **не смонтирована** на хост по умолчанию. `docker restart` сохраняет данные, `docker rm` — нет. Это известное ограничение стандартной установки AmneziaVPN.

## Стиль кода

- Python 3.10+ (type hints с `X | None`, `list[str]` без `from __future__`)
- Только stdlib, никаких pip-зависимостей
- Функции, не классы (проект маленький, классы — overengineering)
- `die()` для фатальных ошибок, не exceptions
- Мета-вывод (статус, предупреждения) в stderr, данные (конфиг) в stdout
- Конфиг AWG не парсится в dict/dataclass — работаем с сырыми строками и блоками текста, чтобы не терять форматирование и неизвестные параметры
