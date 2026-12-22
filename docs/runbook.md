# Runbook: сервіси shop на VM devops

<!-- Скопіюйте цей файл у docs/runbook.md і заповніть усі розділи реальними даними з вашої VM. -->

## Сервіси

| Сервіс | Юніт | Користувач / група | Де логи | Примітки |
|---|---|---|---|---|
| `nginx` | `/usr/lib/systemd/system/nginx.service` | Master: `root`, worker: `www-data` | `/var/log/nginx/access.log`, `/var/log/nginx/error.log`, `journalctl -u nginx` | Конфігурація сайту: `/etc/nginx/sites-available/shop` |
| `shop-status` | `/etc/systemd/system/shop-status.service` | `shop:shopdev` | `journalctl -u shop-status` | Скрипт: `/usr/local/bin/shop-status`; джерело конфігурації: `lessons/04-linux-systemd/shop-status.service` |

## Алгоритм діагностики, коли сервіс не працює

1. **Перевірити стан сервісу.** Виконати `systemctl status shop-status`. Звернути увагу на Active, Main PID, код завершення процесу та повідомлення про помилки.

2. **Переглянути журнал.** Виконати `journalctl -u shop-status -n 30 --no-pager`. Знайти повідомлення про причину збою, час виникнення проблеми та спроби автоматичного перезапуску.

3. **Перевірити конфігурацію systemd.** Виконати `systemctl cat shop-status` і порівняти її з файлом у репозиторії. Перевірити синтаксис через `systemd-analyze verify`.

4. **Перевірити користувача та права доступу.** Використати `id shop`, `ls -ld /srv/shop/www`, `namei -l /srv/shop/www` і `sudo -u shop test -w /srv/shop/www`. Переконатися, що сервіс має доступ до необхідних каталогів.

5. **Перевірити виконуваний файл і ресурси.** Переконатися, що `/usr/local/bin/shop-status` існує та має право виконання. Перевірити `ExecStart`, `MemoryMax`, доступність диска через `df -h` та стан процесів.

6. **Виправити причину та перевірити результат.** Після зміни юніта виконати `sudo systemctl daemon-reload`, потім `sudo systemctl restart shop-status`. Перевірити `systemctl status`, `journalctl` і оновлення `/srv/shop/www/status.json`.

## Інциденти

### Інцидент 1: процес убито (SIGKILL)

- **Симптом:** TODO
- **Діагностика (реальний вивід `systemctl status` / `journalctl`):**
  ```text
  TODO
  ```
- **Причина (хто підняв сервіс і чому):** TODO
- **Виправлення:** TODO

### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** TODO
- **Діагностика (реальний вивід `systemctl status` / `journalctl` з `203/EXEC`):**
  ```text
  TODO
  ```
- **Причина:** TODO
- **Виправлення:** TODO

### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом (що бачить користувач сайту і `systemctl status`):** TODO
- **Діагностика (реальний вивід `journalctl`, `namei -l`, `sudo -u shop test -w`):**
  ```text
  TODO
  ```
- **Причина:** TODO
- **Виправлення та як не допустити знову:** TODO

<!-- Завдання з зірочкою (опційно): додайте нижче розділ ## Hardening shop-status
     із порівнянням systemd-analyze security shop-status до і після додаткових обмежень. -->
