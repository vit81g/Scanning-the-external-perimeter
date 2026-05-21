# Bash-скрипт сканирования `scan.sh`

## 1. Назначение

`scan.sh` — основной управляющий bash-скрипт.

Он выполняет:

1. запуск `masscan` по списку целей;
2. формирование текущего списка открытых `IP:PORT`;
3. сравнение текущего результата с предыдущим запуском;
4. запуск `nmap` для определения сервисов и версий;
5. запуск `report.py` для формирования отчётов;
6. отправку отчётов на email;
7. обновление ссылки `results/latest` на последний успешный запуск.

---

## 2. Размещение файла

```bash
/opt/perimeter-scan/scripts/scan.sh
```

Создание файла:

```bash
nano /opt/perimeter-scan/scripts/scan.sh
```

Выдача прав:

```bash
chmod +x /opt/perimeter-scan/scripts/scan.sh
```

Проверка синтаксиса:

```bash
bash -n /opt/perimeter-scan/scripts/scan.sh
```

---

## 3. Основные переменные

| Переменная | Назначение |
|---|---|
| `BASE_DIR` | Основной каталог проекта |
| `CONFIG_DIR` | Каталог конфигурации |
| `RESULTS_DIR` | Каталог результатов |
| `LOGS_DIR` | Каталог логов |
| `TARGETS_FILE` | Файл целей сканирования |
| `EMAIL_TO_FILE` | Файл получателей отчёта |
| `RUN_DIR` | Каталог текущего запуска |
| `MASSCAN_OUT` | Сырой результат masscan |
| `CURRENT_OPEN` | Текущий список открытых IP:PORT |
| `PREVIOUS_OPEN` | Список IP:PORT из предыдущего запуска |
| `ADDED` | Новые открытые IP:PORT |
| `REMOVED` | Закрытые / исчезнувшие IP:PORT |
| `UNCHANGED` | IP:PORT без изменений |
| `NMAP_OUT` | Базовое имя файлов nmap |
| `REPORT_HTML` | HTML-отчёт |
| `REPORT_CSV` | CSV-отчёт |
| `REPORT_TXT` | Текстовый отчёт |
| `PORTS` | Диапазон TCP-портов |
| `RATE` | Скорость masscan |
| `WAIT_SECONDS` | Ожидание ответов masscan |

---

## 4. Полный код `scan.sh`

```bash
#!/bin/bash

set -euo pipefail

# =========================
# Perimeter Scan Script
# masscan -> compare -> nmap -> python report -> email
# =========================

BASE_DIR="/opt/perimeter-scan"
CONFIG_DIR="$BASE_DIR/config"
RESULTS_DIR="$BASE_DIR/results"
LOGS_DIR="$BASE_DIR/logs"
SCRIPTS_DIR="$BASE_DIR/scripts"

TARGETS_FILE="$CONFIG_DIR/targets.txt"
EMAIL_TO_FILE="$CONFIG_DIR/email_to.txt"

SCAN_DATE=$(date +"%Y-%m-%d_%H-%M-%S")
RUN_DIR="$RESULTS_DIR/$SCAN_DATE"

MASSCAN_OUT="$RUN_DIR/masscan.lst"
CURRENT_OPEN="$RUN_DIR/current_open_ip_ports.txt"
PREVIOUS_OPEN="$RUN_DIR/previous_open_ip_ports.txt"

ADDED="$RUN_DIR/added_ip_ports.txt"
REMOVED="$RUN_DIR/removed_ip_ports.txt"
UNCHANGED="$RUN_DIR/unchanged_ip_ports.txt"

NMAP_TARGETS="$RUN_DIR/nmap_targets.txt"
NMAP_PORTS="$RUN_DIR/nmap_ports.txt"
NMAP_OUT="$RUN_DIR/nmap_services"

REPORT_HTML="$RUN_DIR/report.html"
REPORT_CSV="$RUN_DIR/report.csv"
REPORT_TXT="$RUN_DIR/report.txt"

LOG_FILE="$LOGS_DIR/scan_$SCAN_DATE.log"

LATEST_LINK="$RESULTS_DIR/latest"

PYTHON_BIN="$BASE_DIR/venv/bin/python"
REPORT_SCRIPT="$SCRIPTS_DIR/report.py"

PORTS="1-65535"
RATE="5000"
WAIT_SECONDS="10"

mkdir -p "$RUN_DIR"
mkdir -p "$LOGS_DIR"

exec > >(tee -a "$LOG_FILE") 2>&1

echo "=================================================="
echo "[INFO] Perimeter scan started: $SCAN_DATE"
echo "[INFO] Results directory: $RUN_DIR"
echo "[INFO] Targets file: $TARGETS_FILE"
echo "[INFO] Ports: $PORTS"
echo "[INFO] Masscan rate: $RATE"
echo "=================================================="

if [ ! -f "$TARGETS_FILE" ]; then
    echo "[ERROR] Targets file not found: $TARGETS_FILE"
    exit 1
fi

if [ ! -s "$TARGETS_FILE" ]; then
    echo "[ERROR] Targets file is empty: $TARGETS_FILE"
    exit 1
fi

if [ ! -x "$PYTHON_BIN" ]; then
    echo "[ERROR] Python venv not found or not executable: $PYTHON_BIN"
    exit 1
fi

if [ ! -f "$REPORT_SCRIPT" ]; then
    echo "[ERROR] Report script not found: $REPORT_SCRIPT"
    exit 1
fi

if [ ! -f "$EMAIL_TO_FILE" ]; then
    echo "[WARN] Email recipients file not found: $EMAIL_TO_FILE"
    echo "[WARN] Email will not be sent."
fi

echo "[INFO] Starting masscan..."

sudo masscan -iL "$TARGETS_FILE" \
  -p"$PORTS" \
  --rate "$RATE" \
  --wait "$WAIT_SECONDS" \
  -oL "$MASSCAN_OUT"

echo "[INFO] Masscan completed."
echo "[INFO] Masscan result file: $MASSCAN_OUT"

awk '/^open/ {print $4 ":" $3}' "$MASSCAN_OUT" \
  | sort -u \
  > "$CURRENT_OPEN"

CURRENT_COUNT=$(wc -l < "$CURRENT_OPEN" | tr -d ' ')

echo "[INFO] Current open IP:PORT count: $CURRENT_COUNT"

PREVIOUS_SCAN_FOUND="no"
PREVIOUS_SCAN_DIR=""

if [ -L "$LATEST_LINK" ] && [ -f "$LATEST_LINK/current_open_ip_ports.txt" ]; then
    PREVIOUS_SCAN_FOUND="yes"
    PREVIOUS_SCAN_DIR=$(readlink -f "$LATEST_LINK")
    cp "$LATEST_LINK/current_open_ip_ports.txt" "$PREVIOUS_OPEN"
else
    : > "$PREVIOUS_OPEN"
fi

echo "[INFO] Previous scan found: $PREVIOUS_SCAN_FOUND"

if [ "$PREVIOUS_SCAN_FOUND" = "yes" ]; then
    echo "[INFO] Previous scan directory: $PREVIOUS_SCAN_DIR"
else
    echo "[INFO] Previous scan is absent. This scan will be used as baseline."
fi

sort -u "$CURRENT_OPEN" -o "$CURRENT_OPEN"
sort -u "$PREVIOUS_OPEN" -o "$PREVIOUS_OPEN"

comm -23 "$CURRENT_OPEN" "$PREVIOUS_OPEN" > "$ADDED"
comm -13 "$CURRENT_OPEN" "$PREVIOUS_OPEN" > "$REMOVED"
comm -12 "$CURRENT_OPEN" "$PREVIOUS_OPEN" > "$UNCHANGED"

ADDED_COUNT=$(wc -l < "$ADDED" | tr -d ' ')
REMOVED_COUNT=$(wc -l < "$REMOVED" | tr -d ' ')
UNCHANGED_COUNT=$(wc -l < "$UNCHANGED" | tr -d ' ')

echo "[INFO] Added IP:PORT count: $ADDED_COUNT"
echo "[INFO] Removed IP:PORT count: $REMOVED_COUNT"
echo "[INFO] Unchanged IP:PORT count: $UNCHANGED_COUNT"

if [ "$CURRENT_COUNT" -gt 0 ]; then
    cut -d':' -f1 "$CURRENT_OPEN" \
      | sort -u \
      > "$NMAP_TARGETS"

    cut -d':' -f2 "$CURRENT_OPEN" \
      | sort -n -u \
      | paste -sd, - \
      > "$NMAP_PORTS"

    NMAP_PORT_LIST=$(cat "$NMAP_PORTS")

    echo "[INFO] Starting nmap service/version detection..."
    echo "[INFO] Nmap ports: $NMAP_PORT_LIST"

    sudo nmap -sV -Pn \
      --version-light \
      --max-retries 2 \
      --host-timeout 10m \
      -p "$NMAP_PORT_LIST" \
      -iL "$NMAP_TARGETS" \
      -oA "$NMAP_OUT"

    echo "[INFO] Nmap completed."
else
    echo "[INFO] No open ports found. Nmap will be skipped."
    : > "$NMAP_TARGETS"
    : > "$NMAP_PORTS"
    cat > "${NMAP_OUT}.xml" <<XML
<?xml version="1.0" encoding="UTF-8"?>
<nmaprun></nmaprun>
XML
    : > "${NMAP_OUT}.nmap"
    : > "${NMAP_OUT}.gnmap"
fi

echo "[INFO] Generating HTML/CSV/TXT reports..."

"$PYTHON_BIN" "$REPORT_SCRIPT" \
  --scan-date "$SCAN_DATE" \
  --previous-scan "$PREVIOUS_SCAN_DIR" \
  --nmap-xml "${NMAP_OUT}.xml" \
  --added "$ADDED" \
  --removed "$REMOVED" \
  --unchanged "$UNCHANGED" \
  --out-dir "$RUN_DIR"

echo "[INFO] Reports generated:"
echo "[INFO] HTML: $REPORT_HTML"
echo "[INFO] CSV: $REPORT_CSV"
echo "[INFO] TXT: $REPORT_TXT"

if [ -f "$EMAIL_TO_FILE" ] && [ -s "$EMAIL_TO_FILE" ]; then
    mapfile -t EMAIL_RECIPIENTS < <(grep -v '^\s*#' "$EMAIL_TO_FILE" | grep -v '^\s*$')

    if [ "${#EMAIL_RECIPIENTS[@]}" -gt 0 ]; then
        MAIL_SUBJECT="[Perimeter Scan] External perimeter report $SCAN_DATE"

        echo "[INFO] Sending email report..."

        if mail \
          -s "$MAIL_SUBJECT" \
          -A "$REPORT_HTML" \
          -A "$REPORT_CSV" \
          -A "$REPORT_TXT" \
          "${EMAIL_RECIPIENTS[@]}" < "$REPORT_TXT"; then

            echo "[INFO] Email sent."
        else
            echo "[ERROR] Email sending failed."
            echo "[ERROR] Reports were generated successfully and saved to: $RUN_DIR"
            echo "[ERROR] Check msmtp/mail configuration and /var/log/msmtp.log"
        fi
    else
        echo "[WARN] No valid email recipients found in $EMAIL_TO_FILE"
    fi
else
    echo "[WARN] Email was not sent because recipients file is absent or empty."
fi

ln -sfn "$RUN_DIR" "$LATEST_LINK"

echo "=================================================="
echo "[INFO] Scan finished successfully."
echo "[INFO] Results saved to: $RUN_DIR"
echo "[INFO] Latest link updated: $LATEST_LINK -> $RUN_DIR"
echo "=================================================="
```

---

## 5. Ручной запуск

```bash
/opt/perimeter-scan/scripts/scan.sh
```

---

## 6. Проверка результатов

```bash
LAST_DIR=$(readlink -f /opt/perimeter-scan/results/latest)
echo "$LAST_DIR"
ls -la "$LAST_DIR"
cat "$LAST_DIR/report.txt"
```
