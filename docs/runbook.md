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

- **Симптом:** Після примусового завершення процесу `shop-status` сигналом SIGKILL сервіс короткочасно перейшов у стан помилки, але автоматично відновився. PID змінився з `3409` на `4477`.

- **Діагностика (реальний вивід `journalctl`):**

  ```text
  Dec 22 13:54:54 devops systemd[1]: shop-status.service: Sent signal SIGKILL to main process 3409 (bash) on client request.
  Dec 22 13:54:54 devops systemd[1]: shop-status.service: Main process exited, code=killed, status=9/KILL
  Dec 22 13:54:54 devops systemd[1]: shop-status.service: Failed with result 'signal'.
  Dec 22 13:54:56 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 1.
  Dec 22 13:54:56 devops systemd[1]: Started shop-status.service - shop status writer.
  Dec 22 13:54:56 devops shop-status[4477]: shop-status: старт (user=shop, pid=4477, root=/srv/shop/www, interval=30s)


### Інцидент 2: опечатка в ExecStart (203/EXEC)

- **Симптом:** Після зміни шляху `ExecStart` у системному юніті сервіс `shop-status` перестав запускатися. `systemctl status` показав стан `activating (auto-restart)` та код завершення `203/EXEC`.

- **Діагностика (реальний вивід `journalctl`):**

  ```
  Dec 22 14:10:43 devops (shop-statuss)[5228]: shop-status.service: Unable to locate executable '/usr/local/bin/shop-statuss': No such file or directory
  Dec 22 14:10:43 devops (shop-statuss)[5228]: shop-status.service: Failed at step EXEC spawning /usr/local/bin/shop-statuss: No such file or directory
  Dec 22 14:10:43 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=203/EXEC
  Dec 22 14:10:43 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.
  Dec 22 14:10:46 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 10.
  ```

- **Причина:** У файлі `/etc/systemd/system/shop-status.service` навмисно змінено `ExecStart=/usr/local/bin/shop-status` на `ExecStart=/usr/local/bin/shop-statuss`. Виконуваний файл із такою назвою не існує. Systemd не зміг запустити програму та повернув `203/EXEC`. Через `Restart=on-failure` сервіс повторював невдалі спроби запуску.

- **Виправлення:** Відновив правильний юніт із `lessons/04-linux-systemd/shop-status.service`, виконав `sudo systemctl daemon-reload`, `sudo systemctl reset-failed shop-status` і `sudo systemctl restart shop-status`. Після виправлення `systemctl is-active shop-status` повернув `active`.

- **Як запобігти:** Перед застосуванням змін перевіряти шлях `ExecStart`, виконувати `systemd-analyze verify` і після кожного редагування юніта запускати `daemon-reload`. Джерелом правильної конфігурації залишається файл у Git-репозиторії.

### Інцидент 3: втрата права запису в /srv/shop/www

- **Симптом:** Після зміни прав каталогу `/srv/shop/www` сервіс `shop-status` перестав оновлювати `status.json`. У `systemctl status` з'явився стан `activating (auto-restart)` і код завершення `1/FAILURE`. Вебсервер nginx продовжував віддавати останню збережену версію JSON, але дані більше не оновлювалися.

- **Діагностика (реальний вивід `journalctl`):**

  ```
  Dec 22 14:17:00 devops shop-status[5788]: shop-status: старт (user=shop, pid=5788, root=/srv/shop/www, interval=30s)
  Dec 22 14:17:00 devops shop-status[5788]: shop-status: немає права запису в /srv/shop/www для користувача shop
  Dec 22 14:17:00 devops systemd[1]: shop-status.service: Main process exited, code=exited, status=1/FAILURE
  Dec 22 14:17:00 devops systemd[1]: shop-status.service: Failed with result 'exit-code'.
  Dec 22 14:17:02 devops systemd[1]: shop-status.service: Scheduled restart job, restart counter is at 41.
  ```

- **Перевірка прав:**

  ```
  $ stat -c '%U:%G %a' /srv/shop/www
  shop:shopdev 2555

  $ namei -l /srv/shop/www
  f: /srv/shop/www
  drwxr-xr-x root root /
  drwxr-xr-x root root srv
  drwxr-xr-x root root shop
  dr-xr-sr-x shop shopdev www

  $ sudo -u shop test -w /srv/shop/www || echo "shop не може записувати"
  shop не може записувати
  ```

- **Причина:** Навмисно змінено права каталогу командою `sudo chmod 555 /srv/shop/www`. Після зміни фактичні права становили `2555`, оскільки зберігся біт setgid. Користувач `shop` втратив право запису. Скрипт перевіряв доступність каталогу, завершувався з кодом `1`, а systemd повторно запускав його через `Restart=on-failure`.

- **Виправлення:** Повернув права командою `sudo chmod 2775 /srv/shop/www`. Після цього сервіс автоматично відновив роботу. Команда `systemctl is-active shop-status` повернула `active`, а HTTP-запит до `/status.json` показав актуальні дані з PID `6218`.

- **Як запобігти:** Контролювати власника та права каталогу через `stat`, `namei` і `sudo -u shop test -w`. Не застосовувати рекурсивний `chmod` без перевірки наслідків. Для сервісних каталогів документувати необхідні права та періодично перевіряти їх.

## Hardening shop-status

Для додаткового завдання перевірив рівень ізоляції systemd-сервісу `shop-status` за допомогою `systemd-analyze security`.

### Початковий стан

До внесення змін команда показала:

`Overall exposure level for shop-status.service: 8.3 EXPOSED`

### Додаткові обмеження

До секції `[Service]` файлу `lessons/04-linux-systemd/shop-status.service` додано:

- `PrivateDevices=yes` — обмежує доступ процесу до пристроїв у `/dev`.
- `ProtectKernelTunables=yes` — забороняє змінювати параметри ядра через системні інтерфейси.

Після редагування юніт перевірено через `systemd-analyze verify`, скопійовано до `/etc/systemd/system/`, виконано `systemctl daemon-reload` і перезапущено сервіс.

### Результат

Після застосування обмежень команда показала:

`Overall exposure level for shop-status.service: 7.5 EXPOSED`

Оцінка знизилася з **8.3 до 7.5**, тобто на **0.8 бала** (приблизно **9,6%**).

Сервіс залишився у стані `active`, а HTTP-запит до `/status.json` повернув коректний JSON із `"user": "shop"`.

### Висновок

Додаткові обмеження зменшили потенційну поверхню атаки без порушення роботи сервісу. Водночас оцінка `EXPOSED` показує, що можливості подальшого hardening залишаються.
