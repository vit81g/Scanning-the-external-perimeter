# Python-скрипт формирования отчётов `report.py`

## 1. Назначение

`report.py` формирует человекочитаемые отчёты по результатам сканирования.

Скрипт получает на вход:

- XML-вывод `nmap`;
- список новых открытых `IP:PORT`;
- список закрытых / исчезнувших `IP:PORT`;
- список неизменившихся `IP:PORT`;
- дату сканирования;
- каталог для сохранения отчётов.

На выходе формируются:

- `report.html`;
- `report.csv`;
- `report.txt`.

---

## 2. Размещение файла

```bash
/opt/perimeter-scan/scripts/report.py
```

Создание файла:

```bash
nano /opt/perimeter-scan/scripts/report.py
```

Права:

```bash
chmod +x /opt/perimeter-scan/scripts/report.py
```

Проверка синтаксиса:

```bash
python3 -m py_compile /opt/perimeter-scan/scripts/report.py
```

---

## 3. Полный код `report.py`

```python
#!/usr/bin/env python3
import argparse
import csv
import html
import os
import xml.etree.ElementTree as ET
from datetime import datetime


DANGEROUS_PORTS = {
    "20": "FTP data",
    "21": "FTP",
    "22": "SSH",
    "23": "Telnet",
    "25": "SMTP",
    "53": "DNS",
    "80": "HTTP",
    "110": "POP3",
    "111": "RPCBind",
    "135": "MS RPC",
    "139": "NetBIOS",
    "143": "IMAP",
    "389": "LDAP",
    "443": "HTTPS",
    "445": "SMB",
    "465": "SMTPS",
    "587": "SMTP Submission",
    "636": "LDAPS",
    "993": "IMAPS",
    "995": "POP3S",
    "1433": "MS SQL",
    "1521": "Oracle DB",
    "2049": "NFS",
    "2375": "Docker API without TLS",
    "2376": "Docker API TLS",
    "3306": "MySQL/MariaDB",
    "3389": "RDP",
    "5432": "PostgreSQL",
    "5601": "Kibana",
    "5900": "VNC",
    "5985": "WinRM HTTP",
    "5986": "WinRM HTTPS",
    "6379": "Redis",
    "8080": "HTTP alternate",
    "8443": "HTTPS alternate",
    "9000": "Admin/Web console",
    "9200": "Elasticsearch",
    "9300": "Elasticsearch transport",
    "10000": "Webmin",
    "11211": "Memcached",
    "27017": "MongoDB",
}


def read_lines(path):
    if not path or not os.path.exists(path):
        return set()

    with open(path, "r", encoding="utf-8", errors="ignore") as f:
        return {line.strip() for line in f if line.strip()}


def parse_nmap_xml(path):
    rows = []

    if not path or not os.path.exists(path) or os.path.getsize(path) == 0:
        return rows

    tree = ET.parse(path)
    root = tree.getroot()

    for host in root.findall("host"):
        address_el = host.find("address")
        if address_el is None:
            continue

        ip = address_el.attrib.get("addr", "")

        hostname = ""
        hostnames_el = host.find("hostnames")
        if hostnames_el is not None:
            hostname_el = hostnames_el.find("hostname")
            if hostname_el is not None:
                hostname = hostname_el.attrib.get("name", "")

        ports_el = host.find("ports")
        if ports_el is None:
            continue

        for port_el in ports_el.findall("port"):
            proto = port_el.attrib.get("protocol", "")
            port = port_el.attrib.get("portid", "")

            state_el = port_el.find("state")
            state = state_el.attrib.get("state", "") if state_el is not None else ""

            service_el = port_el.find("service")
            service = ""
            product = ""
            version = ""
            extrainfo = ""
            cpe = ""

            if service_el is not None:
                service = service_el.attrib.get("name", "")
                product = service_el.attrib.get("product", "")
                version = service_el.attrib.get("version", "")
                extrainfo = service_el.attrib.get("extrainfo", "")

                cpe_el = service_el.find("cpe")
                if cpe_el is not None and cpe_el.text:
                    cpe = cpe_el.text

            ip_port = f"{ip}:{port}"
            risk_note = DANGEROUS_PORTS.get(port, "")

            rows.append({
                "ip": ip,
                "hostname": hostname,
                "port": port,
                "protocol": proto,
                "state": state,
                "service": service,
                "product": product,
                "version": version,
                "extra_info": extrainfo,
                "cpe": cpe,
                "ip_port": ip_port,
                "risk_note": risk_note,
            })

    return rows


def enrich_changes(rows, added, removed, unchanged):
    for row in rows:
        ip_port = row["ip_port"]

        if ip_port in added:
            row["change_status"] = "NEW"
            row["change_status_ru"] = "Новый открытый порт"
        elif ip_port in unchanged:
            row["change_status"] = "UNCHANGED"
            row["change_status_ru"] = "Без изменений"
        else:
            row["change_status"] = "CURRENT"
            row["change_status_ru"] = "Текущий открытый порт"

    removed_rows = []
    for item in sorted(removed):
        if ":" not in item:
            continue
        ip, port = item.rsplit(":", 1)
        removed_rows.append({
            "ip": ip,
            "hostname": "",
            "port": port,
            "protocol": "tcp",
            "state": "closed_or_filtered",
            "service": "",
            "product": "",
            "version": "",
            "extra_info": "",
            "cpe": "",
            "ip_port": item,
            "risk_note": DANGEROUS_PORTS.get(port, ""),
            "change_status": "REMOVED",
            "change_status_ru": "Закрыт / не обнаружен",
        })

    return rows, removed_rows


def write_csv(path, rows):
    fieldnames = [
        "change_status_ru",
        "ip",
        "hostname",
        "port",
        "protocol",
        "state",
        "service",
        "product",
        "version",
        "extra_info",
        "cpe",
        "risk_note",
    ]

    with open(path, "w", encoding="utf-8-sig", newline="") as f:
        writer = csv.DictWriter(f, fieldnames=fieldnames, delimiter=";")
        writer.writeheader()
        for row in rows:
            writer.writerow({field: row.get(field, "") for field in fieldnames})


def html_table(rows, title):
    if not rows:
        return f"<h2>{html.escape(title)}</h2><p>Нет данных.</p>"

    parts = []
    parts.append(f"<h2>{html.escape(title)}</h2>")
    parts.append("<table>")
    parts.append(
        "<tr>"
        "<th>Статус</th>"
        "<th>IP</th>"
        "<th>Hostname</th>"
        "<th>Порт</th>"
        "<th>Протокол</th>"
        "<th>Состояние</th>"
        "<th>Сервис</th>"
        "<th>Продукт</th>"
        "<th>Версия</th>"
        "<th>CPE</th>"
        "<th>Комментарий</th>"
        "</tr>"
    )

    for row in rows:
        status = row.get("change_status", "")
        css_class = ""

        if status == "NEW":
            css_class = "new"
        elif status == "REMOVED":
            css_class = "removed"
        elif row.get("risk_note"):
            css_class = "risk"

        parts.append(f"<tr class='{css_class}'>")
        parts.append(f"<td>{html.escape(row.get('change_status_ru', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('ip', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('hostname', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('port', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('protocol', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('state', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('service', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('product', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('version', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('cpe', ''))}</td>")
        parts.append(f"<td>{html.escape(row.get('risk_note', ''))}</td>")
        parts.append("</tr>")

    parts.append("</table>")
    return "\n".join(parts)


def write_html(path, scan_date, previous_scan, current_rows, removed_rows, added_count, removed_count, unchanged_count):
    current_count = len(current_rows)
    risky_count = sum(1 for row in current_rows if row.get("risk_note"))

    new_rows = [row for row in current_rows if row.get("change_status") == "NEW"]
    risk_rows = [row for row in current_rows if row.get("risk_note")]
    unchanged_rows = [row for row in current_rows if row.get("change_status") == "UNCHANGED"]

    generated_at = datetime.now().strftime("%Y-%m-%d %H:%M:%S")

    doc = f"""<!doctype html>
<html lang="ru">
<head>
  <meta charset="utf-8">
  <title>Отчёт по внешнему периметру</title>
  <style>
    body {{
      font-family: Arial, sans-serif;
      margin: 24px;
      color: #222;
      background: #fff;
    }}
    h1 {{
      margin-bottom: 4px;
    }}
    h2 {{
      margin-top: 32px;
      border-bottom: 1px solid #ddd;
      padding-bottom: 6px;
    }}
    .meta {{
      color: #555;
      margin-bottom: 24px;
    }}
    .summary {{
      display: grid;
      grid-template-columns: repeat(5, minmax(140px, 1fr));
      gap: 12px;
      margin: 20px 0;
    }}
    .card {{
      border: 1px solid #ddd;
      border-radius: 8px;
      padding: 14px;
      background: #fafafa;
    }}
    .card .num {{
      font-size: 28px;
      font-weight: bold;
      margin-bottom: 4px;
    }}
    table {{
      border-collapse: collapse;
      width: 100%;
      font-size: 13px;
    }}
    th, td {{
      border: 1px solid #ddd;
      padding: 6px 8px;
      vertical-align: top;
    }}
    th {{
      background: #f2f2f2;
      text-align: left;
    }}
    tr.new {{
      background: #fff4cc;
    }}
    tr.removed {{
      background: #e8f5e9;
    }}
    tr.risk {{
      background: #ffecec;
    }}
    .note {{
      background: #f7f7f7;
      border-left: 4px solid #999;
      padding: 10px 12px;
      margin-top: 20px;
    }}
  </style>
</head>
<body>
  <h1>Отчёт по сканированию внешнего периметра</h1>
  <div class="meta">
    Дата сканирования: {html.escape(scan_date)}<br>
    Предыдущее сканирование: {html.escape(previous_scan or "отсутствует")}<br>
    Отчёт сформирован: {html.escape(generated_at)}
  </div>

  <div class="summary">
    <div class="card">
      <div class="num">{current_count}</div>
      <div>Текущих открытых IP:PORT</div>
    </div>
    <div class="card">
      <div class="num">{added_count}</div>
      <div>Новых открытых IP:PORT</div>
    </div>
    <div class="card">
      <div class="num">{removed_count}</div>
      <div>Закрытых / исчезнувших IP:PORT</div>
    </div>
    <div class="card">
      <div class="num">{unchanged_count}</div>
      <div>Без изменений</div>
    </div>
    <div class="card">
      <div class="num">{risky_count}</div>
      <div>Потенциально чувствительных сервисов</div>
    </div>
  </div>

  <div class="note">
    Потенциально чувствительные сервисы определяются по номеру порта и требуют ручной проверки.
    Наличие записи в отчёте не означает подтверждённую уязвимость.
  </div>

  {html_table(new_rows, "Новые открытые IP:PORT")}
  {html_table(removed_rows, "Закрытые / не обнаруженные IP:PORT")}
  {html_table(risk_rows, "Потенциально чувствительные сервисы")}
  {html_table(unchanged_rows, "Открытые IP:PORT без изменений")}
  {html_table(current_rows, "Полный текущий результат")}
</body>
</html>
"""

    with open(path, "w", encoding="utf-8") as f:
        f.write(doc)


def write_txt(path, scan_date, previous_scan, current_rows, removed_rows, added_count, removed_count, unchanged_count):
    risky_count = sum(1 for row in current_rows if row.get("risk_note"))

    with open(path, "w", encoding="utf-8") as f:
        f.write("Отчёт по сканированию внешнего периметра\n")
        f.write("==================================================\n")
        f.write(f"Дата сканирования: {scan_date}\n")
        f.write(f"Предыдущее сканирование: {previous_scan or 'отсутствует'}\n")
        f.write("\n")
        f.write("Сводка\n")
        f.write("--------------------------------------------------\n")
        f.write(f"Текущих открытых IP:PORT: {len(current_rows)}\n")
        f.write(f"Новых открытых IP:PORT: {added_count}\n")
        f.write(f"Закрытых / исчезнувших IP:PORT: {removed_count}\n")
        f.write(f"Без изменений: {unchanged_count}\n")
        f.write(f"Потенциально чувствительных сервисов: {risky_count}\n")
        f.write("\n")

        f.write("Новые открытые IP:PORT\n")
        f.write("--------------------------------------------------\n")
        new_rows = [row for row in current_rows if row.get("change_status") == "NEW"]
        if new_rows:
            for row in new_rows:
                f.write(f"{row['ip']}:{row['port']} {row.get('service', '')} {row.get('product', '')} {row.get('version', '')}\n")
        else:
            f.write("Нет изменений.\n")

        f.write("\nЗакрытые / не обнаруженные IP:PORT\n")
        f.write("--------------------------------------------------\n")
        if removed_rows:
            for row in removed_rows:
                f.write(f"{row['ip']}:{row['port']}\n")
        else:
            f.write("Нет изменений.\n")

        f.write("\nПотенциально чувствительные сервисы\n")
        f.write("--------------------------------------------------\n")
        risk_rows = [row for row in current_rows if row.get("risk_note")]
        if risk_rows:
            for row in risk_rows:
                f.write(
                    f"{row['ip']}:{row['port']} "
                    f"{row.get('service', '')} "
                    f"{row.get('product', '')} "
                    f"{row.get('version', '')} "
                    f"[{row.get('risk_note', '')}]\n"
                )
        else:
            f.write("Не обнаружены по заданному справочнику портов.\n")


def main():
    parser = argparse.ArgumentParser(description="Generate perimeter scan reports from nmap XML and diff files.")
    parser.add_argument("--scan-date", required=True)
    parser.add_argument("--previous-scan", default="")
    parser.add_argument("--nmap-xml", required=True)
    parser.add_argument("--added", required=True)
    parser.add_argument("--removed", required=True)
    parser.add_argument("--unchanged", required=True)
    parser.add_argument("--out-dir", required=True)

    args = parser.parse_args()

    os.makedirs(args.out_dir, exist_ok=True)

    added = read_lines(args.added)
    removed = read_lines(args.removed)
    unchanged = read_lines(args.unchanged)

    rows = parse_nmap_xml(args.nmap_xml)
    rows, removed_rows = enrich_changes(rows, added, removed, unchanged)

    all_rows_for_csv = rows + removed_rows

    html_path = os.path.join(args.out_dir, "report.html")
    csv_path = os.path.join(args.out_dir, "report.csv")
    txt_path = os.path.join(args.out_dir, "report.txt")

    write_html(
        html_path,
        args.scan_date,
        args.previous_scan,
        rows,
        removed_rows,
        len(added),
        len(removed),
        len(unchanged),
    )

    write_csv(csv_path, all_rows_for_csv)

    write_txt(
        txt_path,
        args.scan_date,
        args.previous_scan,
        rows,
        removed_rows,
        len(added),
        len(removed),
        len(unchanged),
    )

    print(f"[INFO] HTML report created: {html_path}")
    print(f"[INFO] CSV report created: {csv_path}")
    print(f"[INFO] TXT report created: {txt_path}")


if __name__ == "__main__":
    main()
```

---

## 4. Проверка ручного запуска

Пример ручного запуска из каталога конкретного сканирования:

```bash
/opt/perimeter-scan/venv/bin/python /opt/perimeter-scan/scripts/report.py \
  --scan-date "2026-05-20_15-01-05" \
  --previous-scan "/opt/perimeter-scan/results/previous" \
  --nmap-xml "/opt/perimeter-scan/results/2026-05-20_15-01-05/nmap_services.xml" \
  --added "/opt/perimeter-scan/results/2026-05-20_15-01-05/added_ip_ports.txt" \
  --removed "/opt/perimeter-scan/results/2026-05-20_15-01-05/removed_ip_ports.txt" \
  --unchanged "/opt/perimeter-scan/results/2026-05-20_15-01-05/unchanged_ip_ports.txt" \
  --out-dir "/opt/perimeter-scan/results/2026-05-20_15-01-05"
```
