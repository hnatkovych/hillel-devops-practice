# Моя VM для Linux-ДЗ

## Характеристики

| Що | Значення |
|---|---|
| Ім'я VM (hostname) | devops |
| Мій комп'ютер (ОС і процесор) | Windows 11 Business, Intel Core i5-13420H |
| Гіпервізор і версія | Multipass 1.17.2 |
| Драйвер / бекенд гіпервізора | hcs (Windows Hypervisor Platform / Hyper-V) |
| Гостьова ОС | Ubuntu 26.04.1 LTS |
| Ядро (`uname -r`) | 7.0.0-48-generic |
| Архітектура (`uname -m`) | x86_64 |
| `systemd-detect-virt` | microsoft |
| vCPU / RAM / диск | 2 vCPU / 4 ГБ / 20 ГБ |
| Адреса VM | 10.97.0.56 (DHCP, може змінюватися) |

## Як підключитися

З Windows PowerShell використовую SSH із власним ключем Ed25519:

ssh -i "$env:USERPROFILE\.ssh\devops_ed25519" ubuntu@10.97.0.56

Після перезапуску VM IP-адреса може змінитися. Актуальну адресу перевіряю командою `multipass list` у Windows PowerShell.

## Чому цей гіпервізор

Обрав Multipass із драйвером hcs, оскільки він дозволяє швидко створювати Ubuntu VM на Windows 11 без встановлення додаткового гіпервізора. VM працює ізольовано від основної системи та WSL2, а cloud-init автоматично налаштовує пакети, часовий пояс і SSH-доступ.

## Що побачив зсередини VM

Команда `lsblk -d -o NAME,SIZE,MODEL,TRAN` показала два пристрої:

- `sda` — Virtual Disk, 20G, основний диск Ubuntu.
- `sr0` — Virtual DVD-ROM, 54K, віртуальний оптичний пристрій.

Команда `lspci | grep -i virtio` не повернула результатів. Це очікувано для VM на Hyper-V, де використовуються віртуальні пристрої Microsoft, а не обов'язково VirtIO.

Команда `systemd-detect-virt` повернула `microsoft`, що підтверджує запуск Ubuntu всередині віртуальної машини.
## Завдання із зірочкою: Snapshot і відкат VM

Для перевірки можливості відновлення віртуальної машини `devops` використано механізм snapshots у Multipass 1.17.2.

**Послідовність виконання:**

1. Зупинив VM командою `multipass stop devops`.
2. Створив snapshot `devops.clean` командою `multipass snapshot devops --name clean`.
3. Запустив VM та створив тестовий файл `/home/ubuntu/snapshot-test.txt`.
4. Перевірив наявність тестового файла.
5. Зупинив VM та виконав `multipass restore devops.clean`.
6. Multipass автоматично створив додатковий snapshot `devops.snapshot2` перед відновленням.
7. Повторно запустив VM і перевірив відсутність тестового файла.

**Результат перевірки:**

`SUCCESS: Snapshot rollback completed`

Тестовий файл, створений після snapshot, зник після відновлення. Це підтверджує, що VM повернулася до стану на момент створення `devops.clean`.

**Висновок:** snapshots дозволяють швидко відновити попередній стан VM після невдалих змін. Водночас snapshot не замінює повноцінне резервне копіювання, оскільки зберігається на тому самому хості.
