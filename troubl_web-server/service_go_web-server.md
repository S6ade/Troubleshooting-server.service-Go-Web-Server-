# 🛠️ Troubleshooting: восстановление работы службы `server.service` (Go Web Server)

## 📑 Содержание

- [🛠️ Troubleshooting: восстановление работы службы `server.service` (Go Web Server)](#️-troubleshooting-восстановление-работы-службы-serverservice-go-web-server)
  - [📑 Содержание](#-содержание)
  - [📋 Описание проблемы](#-описание-проблемы)
  - [✅ Критерии работы](#-критерии-работы)
  - [🔍 Причины неисправности](#-причины-неисправности)
  - [🔧 Пошаговое решение](#-пошаговое-решение)
    - [Шаг 1. Освобождаем порт 8080 от ручных/зависших процессов](#шаг-1-освобождаем-порт-8080-от-ручныхзависших-процессов)
    - [Шаг 2. Отключаем саботажный таймер `preventer`](#шаг-2-отключаем-саботажный-таймер-preventer)
    - [Шаг 3. Исправляем `/etc/systemd/system/server.service`](#шаг-3-исправляем-etcsystemdsystemserverservice)
    - [Шаг 4. Применяем конфигурацию и запускаем службу](#шаг-4-применяем-конфигурацию-и-запускаем-службу)
  - [🧪 Проверка (Verification)](#-проверка-verification)
  - [🧰 Полезные команды для диагностики в будущем](#-полезные-команды-для-диагностики-в-будущем)

---

## 📋 Описание проблемы

На виртуальной машине с **Ubuntu 24.04** расположен простой веб-сервер на Go (`/usr/bin/server`), который раздаёт статику из каталога `/opt/www` на порту `8080`. Управление сервером должно осуществляться через systemd-юнит `/etc/systemd/system/server.service`.

**Симптомы:**
* При загрузке ОС или запуске через `systemctl start server.service` служба не запускается либо падает с ошибкой (`Failed with result 'exit-code'`, `status=203/EXEC`, `status=1/FAILURE`).
* В некоторых случаях сервис успешно стартует, начинает слушать порт `8080`, но через 2–5 секунд внезапно переходит в состояние `inactive (dead)` с сообщением `Deactivated successfully` и `code=killed, signal=TERM`.

---

## ✅ Критерии работы

1. Не удалять и не переименовывать файл `/etc/systemd/system/server.service`.
2. Сервис должен работать от имени пользователя `server`.
3. Команда `systemctl is-active server.service` должна возвращать `active`.
4. Веб-сервер должен быть доступен на порту `8080` и отдавать файл `uuid.txt`:
   ```bash
   curl http://localhost:8080/uuid.txt
   ```

---

## 🔍 Причины неисправности

В ходе диагностики было выявлено **три независимых фактора**, ломающих работу сервиса:

1. **Избыточные ограничения и ошибки в unit-файле:**
   * `Type=forking` ( `Type=simple`) — Go-сервер не демонизируется и работает в foreground.
   * `InaccessiblePaths=/boot /usr /var /opt /home` — скрывал `/usr/bin/server` и каталог `/opt/www`, из-за чего бинарник и статика были недоступны процессу.
   * `MemoryMax=1M` / `MemoryLimit=1M` — лимит в 1 МБ вызывал немедленное убийство процесса OOM-killer'ом (бинарник весит ~8 МБ).
   * `TimeoutStartSec=1s` — слишком короткий таймаут запуска.
   * `WatchdogSec=off` — недопустимое значение (нужно `0`).

2. **Конфликт порта `8080`:**
   Ранее вручную запущенный экземпляр `/usr/bin/server` занимал порт, из-за чего systemd-экземпляр падал с ошибкой:
   ```text
   listen tcp :8080: bind: address already in use
   ```

3. **Скрытый «убийца» сервиса (`preventer.timer` → `preventer.service`):**
   Таймер каждые 5 секунд запускал `oneshot`-службу с командой:
   ```bash
   systemctl stop server.service
   ```
   Поскольку остановка выполнялась явной командой `stop`, systemd считал её плановой (`Result=success`) и игнорировал `Restart=always`.

---

## 🔧 Пошаговое решение

> **Примечание:** все команды ниже выполняются с правами `sudo` (или от пользователя `root`).

### Шаг 1. Освобождаем порт 8080 от ручных/зависших процессов

Проверяем, кто слушает порт `8080`:

```bash
sudo ss -tlnp | grep :8080
```

Если порт занят процессом `server`, останавливаем его (сначала через systemd, затем при необходимости принудительно):

```bash
# Останавливаем службу штатно, чтобы systemd не перезапускал её
sudo systemctl stop server.service

# Проверяем, свободен ли порт
sudo ss -tlnp | grep :8080

# Если порт всё ещё занят — завершаем процесс принудительно
sudo fuser -k 8080/tcp
```

> **Пояснение:** ручной запуск `/usr/bin/server` в обход systemd оставляет процесс висеть на порту. Пока он жив, systemd-служба будет падать с ошибкой `address already in use`.

---

### Шаг 2. Отключаем саботажный таймер `preventer`

Проверяем наличие посторонних юнитов, останавливающих сервис:

```bash
grep -R "server.service" /etc/cron* /etc/systemd/ 2>/dev/null
systemctl list-timers --all | grep -i preventer
```

Обнаруживаются `preventer.timer` и `preventer.service` с `ExecStart=/bin/sh -c 'systemctl stop server.service'`. Останавливаем, отключаем из автозагрузки и маскируем оба юнита:

```bash
sudo systemctl stop preventer.timer
sudo systemctl disable preventer.timer
sudo systemctl mask preventer.timer
sudo systemctl mask preventer.service
```

> **Пояснение:** `mask` создаёт символическую ссылку на `/dev/null`, поэтому таймер и служба больше не смогут быть запущены даже случайно или из другого юнита.

Проверяем, что таймер исчез из активных:

```bash
systemctl list-timers --all | grep -i preventer
```

---

### Шаг 3. Исправляем `/etc/systemd/system/server.service`

Открываем файл конфигурации юнита:

```bash
sudo nano /etc/systemd/system/server.service
```

Приводим его к следующему рабочему виду (файл не переименовываем и не удаляем):

```ini
[Unit]
Description=Go Web Server Application
After=network.target

[Service]
Type=simple
ExecStart=/usr/bin/server
User=server
Group=server
Restart=always
RestartSec=5s
RuntimeMaxSec=infinity
TimeoutStartSec=infinity
WatchdogSec=0
KillMode=process
# При необходимости можно добавить рабочий каталог:
# WorkingDirectory=/opt/www

[Install]
WantedBy=multi-user.target
```

> **Пояснения по директивам:**
> * `Type=simple` — корректный тип для Go-сервера, не уходящего в фон.
> * `User=server`, `Group=server` — требование критериев оценки.
> * `Restart=always`, `RestartSec=5s` — автоперезапуск при сбоях.
> * `TimeoutStartSec=infinity`, `RuntimeMaxSec=infinity` — снимаем ограничения по времени запуска и работы.
> * `WatchdogSec=0` — корректный способ отключить watchdog (значение `off` systemd не принимает и игнорирует строку с ошибкой парсинга).
> * Параметры `MemoryMax`, `CPUQuota`, `InaccessiblePaths`, `ProtectSystem` удалены, так как в исходных значениях (`1M`, скрытие `/usr` и `/opt`) они гарантированно ломали запуск.

---

### Шаг 4. Применяем конфигурацию и запускаем службу

```bash
sudo systemctl daemon-reload
sudo systemctl reset-failed server.service
sudo systemctl enable server.service
sudo systemctl restart server.service
```

> **Пояснение:** `daemon-reload` перечитывает изменённый unit-файл, `reset-failed` сбрасывает счётчики неудачных запусков, `enable` добавляет службу в автозагрузку.

---

## 🧪 Проверка (Verification)

1. **Проверяем статус службы:**
   ```bash
   systemctl status server.service --no-pager
   systemctl is-active server.service
   ```
   *Ожидаемый результат:* `Active: active (running)` и вывод `active`.

2. **Проверяем, что процесс запущен от пользователя `server`:**
   ```bash
   ps -o user,group,pid,cmd -p $(systemctl show server.service -p MainPID --value)
   ```
   *Ожидаемый результат:* пользователь и группа `server`.

3. **Проверяем, что порт `8080` слушается процессом `server`:**
   ```bash
   sudo ss -tlnp | grep :8080
   ```

4. **Проверяем доступность веб-сервера и отдачу `uuid.txt`:**
   ```bash
   curl http://localhost:8080/uuid.txt
   ```
   *Ожидаемый результат:* строка вида
   ```text
   39D3D677-221D-442F-865C-6EC97DDB6069
   ```

---

## 🧰 Полезные команды для диагностики в будущем

* **Просмотр последних логов службы:**
  ```bash
  journalctl -u server.service -n 50 --no-pager
  ```

* **Проверка эффективных параметров юнита:**
  ```bash
  systemctl show server.service -p Type -p Result -p ExecMainStatus -p OOMPolicy -p Restart
  ```

* **Проверка срабатывания OOM-killer:**
  ```bash
  sudo dmesg -T | grep -i -E 'killed process|oom'
  ```

* **Проверка процессов, занимающих порт `8080`:**
  ```bash
  sudo ss -tlnp | grep :8080
  ```
