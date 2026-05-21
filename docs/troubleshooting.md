# Диагностика и типовые ошибки

## 1. Ошибка: `Targets file not found`

Пример:

```text
[ERROR] Targets file not found: /opt/perimeter-scan/config/targets.txt
```

Проверить наличие файла:

```bash
ls -la /opt/perimeter-scan/config/targets.txt
```

Создать файл:

```bash
nano /opt/perimeter-scan/config/targets.txt
```

---

## 2. Ошибка: `Targets file is empty`

Файл целей существует, но пустой.

Проверить:

```bash
cat /opt/perimeter-scan/config/targets.txt
```

Добавить разрешённые внешние IP-адреса, домены или подсети.

---

## 3. Ошибка: сканирование идёт слишком долго

Проверить параметры в `scan.sh`:

```bash
grep -E 'PORTS=|RATE=|WAIT_SECONDS=' /opt/perimeter-scan/scripts/scan.sh
```

Пример:

```bash
PORTS="1-65535"
RATE="5000"
WAIT_SECONDS="10"
```

Если `RATE="100"`, полный скан большого количества подсетей может занять очень много времени.

Рекомендуется:

```bash
RATE="5000"
```

После проверки стабильности можно повысить до:

```bash
RATE="10000"
```

---

## 4. Ошибка: `mail: cannot send message`

Пример:

```text
mail: cannot send message: Process exited with a non-zero status
```

Проверить лог msmtp:

```bash
tail -n 100 /var/log/msmtp.log
```

Если файла нет:

```bash
touch /var/log/msmtp.log
chmod 666 /var/log/msmtp.log
```

Проверить конфигурацию:

```bash
cat /etc/msmtprc
```

Проверить прямую отправку:

```bash
echo -e "Subject: Test msmtp\n\nTest message" | msmtp -v recipient@company.ru
```

Проверить отправку через `mail`:

```bash
echo "Test mail body" | mail -s "Test mail subject" recipient@company.ru
```

---

## 5. Ошибка: не указан получатель отчёта

Проверить файл:

```bash
cat /opt/perimeter-scan/config/email_to.txt
```

Пример содержимого:

```text
security-team@company.ru
admin-team@company.ru
```

---

## 6. Ошибка: `Python venv not found`

Пример:

```text
[ERROR] Python venv not found or not executable: /opt/perimeter-scan/venv/bin/python
```

Создать окружение:

```bash
cd /opt/perimeter-scan
python3 -m venv venv
source /opt/perimeter-scan/venv/bin/activate
pip install --upgrade pip
pip install jinja2 pandas lxml pyyaml
deactivate
```

---

## 7. Ошибка: `Report script not found`

Проверить наличие файла:

```bash
ls -la /opt/perimeter-scan/scripts/report.py
```

Проверить синтаксис:

```bash
python3 -m py_compile /opt/perimeter-scan/scripts/report.py
```

---

## 8. Проверить последний результат

```bash
LAST_DIR=$(readlink -f /opt/perimeter-scan/results/latest)
echo "$LAST_DIR"
ls -la "$LAST_DIR"
```

Открыть текстовый отчёт:

```bash
cat "$LAST_DIR/report.txt"
```

---

## 9. Проверить сырые результаты

```bash
cat "$LAST_DIR/masscan.lst"
cat "$LAST_DIR/nmap_services.nmap"
```

---

## 10. Проверить логи скрипта

```bash
ls -la /opt/perimeter-scan/logs/
tail -n 100 /opt/perimeter-scan/logs/scan_*.log
```
