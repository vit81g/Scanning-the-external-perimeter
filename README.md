# Регулярное сканирование внешнего периметра

## 1. Назначение

Данный комплект предназначен для организации регулярного сканирования внешнего сетевого периметра компании с выделенной виртуальной машины на внешнем хостинге.

Решение выполняет следующие задачи:

- сканирование внешних IP-адресов и подсетей компании на наличие открытых TCP-портов;
- первичное обнаружение открытых портов с помощью `masscan`;
- уточнение сервисов и версий с помощью `nmap`;
- сравнение текущих результатов с предыдущим запуском;
- формирование отчётов в форматах `HTML`, `CSV`, `TXT`;
- отправка отчётов на email;
- запуск по расписанию через `cron`.

> Важно: сканирование должно выполняться только по IP-адресам, доменам и подсетям, по которым у компании есть право проводить проверку.

---

## 2. Общая схема работы

```text
Файл целей targets.txt
        |
        v
masscan: поиск открытых TCP-портов
        |
        v
current_open_ip_ports.txt
        |
        v
сравнение с предыдущим запуском
        |
        +--> added_ip_ports.txt
        +--> removed_ip_ports.txt
        +--> unchanged_ip_ports.txt
        |
        v
nmap: определение сервисов и версий
        |
        v
report.py: формирование отчётов
        |
        +--> report.html
        +--> report.csv
        +--> report.txt
        |
        v
отправка отчёта по email
```

---

## 3. Требования

Операционная система:

- Ubuntu Server.

Необходимые права:

- доступ `root` или `sudo`;
- право запускать `masscan` и `nmap`;
- право создавать файлы в `/opt/perimeter-scan`;
- право на настройку `/etc/msmtprc` для отправки почты.

Необходимые компоненты:

- `masscan`;
- `nmap`;
- `python3`;
- `python3-venv`;
- `pip`;
- `msmtp`;
- `mailutils`;
- `ca-certificates`.

---

## 4. Установка компонентов

```bash
sudo apt update
sudo apt upgrade -y

sudo apt install -y \
  masscan \
  nmap \
  python3 \
  python3-pip \
  python3-venv \
  msmtp \
  msmtp-mta \
  mailutils \
  ca-certificates \
  jq \
  git \
  curl
```

Проверка установки:

```bash
masscan --version
nmap --version
python3 --version
pip3 --version
msmtp --version
mail --version
```

---

## 5. Подготовка каталогов

```bash
sudo mkdir -p /opt/perimeter-scan/{results,logs,archive,scripts,config}
sudo chown -R root:root /opt/perimeter-scan
sudo chmod -R 750 /opt/perimeter-scan
```

Создание Python-окружения:

```bash
cd /opt/perimeter-scan
python3 -m venv venv
source /opt/perimeter-scan/venv/bin/activate
pip install --upgrade pip
pip install jinja2 pandas lxml pyyaml
deactivate
```

> В текущей версии `report.py` использует стандартные библиотеки Python. Дополнительные библиотеки установлены для дальнейшего расширения отчётности.

---

## 6. Назначение каталогов и файлов

```text
/opt/perimeter-scan/
├── archive/
├── config/
│   ├── targets.txt
│   └── email_to.txt
├── logs/
│   ├── scan_<date>.log
│   └── cron_scan.log
├── results/
│   ├── <date>/
│   │   ├── masscan.lst
│   │   ├── current_open_ip_ports.txt
│   │   ├── previous_open_ip_ports.txt
│   │   ├── added_ip_ports.txt
│   │   ├── removed_ip_ports.txt
│   │   ├── unchanged_ip_ports.txt
│   │   ├── nmap_targets.txt
│   │   ├── nmap_ports.txt
│   │   ├── nmap_services.nmap
│   │   ├── nmap_services.xml
│   │   ├── nmap_services.gnmap
│   │   ├── report.html
│   │   ├── report.csv
│   │   └── report.txt
│   └── latest -> <date>/
├── scripts/
│   ├── scan.sh
│   └── report.py
└── venv/
```

| Путь | Назначение |
|---|---|
| `/opt/perimeter-scan/config/targets.txt` | Список внешних IP, доменов и подсетей для сканирования |
| `/opt/perimeter-scan/config/email_to.txt` | Список получателей отчёта |
| `/opt/perimeter-scan/scripts/scan.sh` | Основной bash-скрипт сканирования |
| `/opt/perimeter-scan/scripts/report.py` | Python-скрипт формирования отчётов |
| `/opt/perimeter-scan/results/<date>/` | Каталог конкретного запуска |
| `/opt/perimeter-scan/results/latest` | Ссылка на последний успешный запуск |
| `/opt/perimeter-scan/logs/` | Логи выполнения |

---

## 7. Настройка целей сканирования

Открыть файл:

```bash
nano /opt/perimeter-scan/config/targets.txt
```

Пример:

```text
# Внешние IP-адреса и подсети компании, разрешённые к сканированию
# Один IP, домен или CIDR на строку

203.0.113.10
203.0.113.11
198.51.100.0/24
```

Допускается указывать подсети в формате CIDR, например `/24`.

---

## 8. Настройка получателей отчёта

Открыть файл:

```bash
nano /opt/perimeter-scan/config/email_to.txt
```

Пример:

```text
security-team@company.ru
admin-team@company.ru
```

Один адрес указывается на одной строке.

---

## 9. Настройка отправки почты через Gmail

Подробная инструкция вынесена в отдельный файл:

- [Настройка Gmail SMTP](docs/smtp-gmail.md)

Кратко: для отправки через Gmail необходимо настроить `/etc/msmtprc` и использовать пароль приложения Gmail.

---

## 10. Настройка расписания

Для запуска по субботам в 08:00 используется `cron`.

Открыть crontab root-пользователя:

```bash
sudo crontab -e
```

Добавить строку:

```bash
0 8 * * 6 /opt/perimeter-scan/scripts/scan.sh >> /opt/perimeter-scan/logs/cron_scan.log 2>&1
```

Проверить:

```bash
sudo crontab -l
```

Дополнительные пояснения приведены в файле:

- [Настройка cron](docs/cron.md)

---

## 11. Ручной запуск

```bash
/opt/perimeter-scan/scripts/scan.sh
```

Проверить последний результат:

```bash
LAST_DIR=$(readlink -f /opt/perimeter-scan/results/latest)
echo "$LAST_DIR"
ls -la "$LAST_DIR"
```

Открыть текстовый отчёт:

```bash
cat "$LAST_DIR/report.txt"
```

Проверить CSV:

```bash
head -n 10 "$LAST_DIR/report.csv"
```

Проверить HTML:

```bash
ls -lh "$LAST_DIR/report.html"
```

---

## 12. Описание отчётов

В письме отправляются:

| Файл | Назначение |
|---|---|
| `report.html` | Основной человекочитаемый отчёт |
| `report.csv` | Табличная выгрузка для анализа |
| `report.txt` | Краткий текстовый отчёт и тело письма |

На сервере остаются сырые результаты:

| Файл | Назначение |
|---|---|
| `masscan.lst` | Сырой результат masscan |
| `nmap_services.nmap` | Текстовый вывод nmap |
| `nmap_services.xml` | XML-вывод nmap для обработки |
| `nmap_services.gnmap` | Grepable-вывод nmap |
| `scan_<date>.log` | Лог выполнения скрипта |

Сырые результаты не отправляются получателям по умолчанию, чтобы не перегружать письмо и не рассылать технические данные без необходимости.

---

## 13. Пример вывода

Пример консольного вывода:

```text
[INFO] Perimeter scan started: 2026-05-20_15-01-05
[INFO] Results directory: /opt/perimeter-scan/results/2026-05-20_15-01-05
[INFO] Ports: 1-65535
[INFO] Masscan rate: 5000
[INFO] Starting masscan...
[INFO] Masscan completed.
[INFO] Current open IP:PORT count: 33
[INFO] Previous scan found: yes
[INFO] Added IP:PORT count: 1
[INFO] Removed IP:PORT count: 0
[INFO] Unchanged IP:PORT count: 32
[INFO] Starting nmap service/version detection...
Nmap done: 3 IP addresses (3 hosts up) scanned in 15.19 seconds
[INFO] Nmap completed.
[INFO] Generating HTML/CSV/TXT reports...
[INFO] HTML report created: /opt/perimeter-scan/results/2026-05-20_15-01-05/report.html
[INFO] CSV report created: /opt/perimeter-scan/results/2026-05-20_15-01-05/report.csv
[INFO] TXT report created: /opt/perimeter-scan/results/2026-05-20_15-01-05/report.txt
[INFO] Sending email report...
[INFO] Email sent.
[INFO] Scan finished successfully.
```

Скриншот отчёта можно добавить ниже:

```markdown
![Пример HTML-отчёта](images/report-example.png)
```

---

## 14. Параметры производительности

В `scan.sh` используются параметры:

```bash
PORTS="1-65535"
RATE="5000"
WAIT_SECONDS="10"
```

| Параметр | Назначение |
|---|---|
| `PORTS` | Диапазон TCP-портов для сканирования |
| `RATE` | Скорость отправки пакетов masscan |
| `WAIT_SECONDS` | Время ожидания ответов после завершения отправки пакетов |

Для первичного запуска можно использовать `RATE="1000"`. После проверки стабильности допускается увеличение до `5000` или `10000`.

---

## 15. Логирование и диагностика

Лог конкретного запуска:

```bash
ls -la /opt/perimeter-scan/logs/
```

Лог cron:

```bash
tail -n 100 /opt/perimeter-scan/logs/cron_scan.log
```

Лог msmtp:

```bash
tail -n 100 /var/log/msmtp.log
```

Типовые ошибки и способы диагностики приведены в файле:

- [Диагностика и типовые ошибки](docs/troubleshooting.md)

---

## 16. Требования безопасности

1. Сканировать только адреса, принадлежащие компании или разрешённые к проверке.
2. Не размещать в открытых репозиториях реальные IP-адреса, пароли, SMTP-учётные данные и результаты сканирования.
3. Хранить `/etc/msmtprc` с правами `600`.
4. Использовать отдельную почтовую учётную запись для отправки отчётов.
5. Ограничивать скорость `masscan`, чтобы не создать нежелательную нагрузку.
6. Не считать найденный порт подтверждённой уязвимостью без ручной проверки.
7. По результатам отчёта создавать заявки на закрытие лишних публикаций или ограничение доступа.

---

## 17. Ссылки на код

- [Bash-скрипт scan.sh](docs/scan-script.md)
- [Python-скрипт report.py](docs/report-script.md)
- [Настройка Gmail SMTP](docs/smtp-gmail.md)
- [Настройка cron](docs/cron.md)
- [Диагностика и типовые ошибки](docs/troubleshooting.md)
