# Настройка отправки отчётов через Gmail SMTP

## 1. Назначение

Этот раздел описывает настройку `msmtp` для отправки отчётов через Gmail SMTP.

В результате команда `mail` сможет отправлять отчёты, сформированные скриптом `scan.sh`.

---

## 2. Что потребуется

Потребуется:

- Gmail-аккаунт или Google Workspace-аккаунт;
- включённая двухфакторная аутентификация;
- пароль приложения Gmail;
- установленный пакет `msmtp`;
- установленный пакет `mailutils`.

> Не рекомендуется использовать основной пароль от Google-аккаунта. Используйте пароль приложения.

---

## 3. Параметры Gmail SMTP

```text
SMTP server: smtp.gmail.com
Port: 587
TLS: STARTTLS
Authentication: yes
Username: полный Gmail-адрес
Password: пароль приложения
```

---

## 4. Создать лог-файл msmtp

```bash
touch /var/log/msmtp.log
chmod 666 /var/log/msmtp.log
```

---

## 5. Настроить `/etc/msmtprc`

Открыть файл:

```bash
nano /etc/msmtprc
```

Пример конфигурации:

```text
defaults
auth           on
tls            on
tls_starttls   on
tls_trust_file /etc/ssl/certs/ca-certificates.crt
logfile        /var/log/msmtp.log

account        gmail
host           smtp.gmail.com
port           587
from           your-gmail@gmail.com
user           your-gmail@gmail.com
password       YOUR_GMAIL_APP_PASSWORD

account default : gmail
```

Заменить:

| Значение | На что заменить |
|---|---|
| `your-gmail@gmail.com` | Gmail-адрес отправителя |
| `YOUR_GMAIL_APP_PASSWORD` | Пароль приложения Gmail без пробелов |

Установить права:

```bash
chmod 600 /etc/msmtprc
```

Проверить:

```bash
ls -la /etc/msmtprc /var/log/msmtp.log
```

---

## 6. Проверить отправку через msmtp

```bash
echo -e "Subject: Test Gmail SMTP\n\nTest message from perimeter scanner" | msmtp -v recipient@company.ru
```

Заменить `recipient@company.ru` на адрес получателя.

Проверить лог:

```bash
tail -n 50 /var/log/msmtp.log
```

---

## 7. Проверить связку `mail` и `msmtp`

Проверить `sendmail`:

```bash
ls -l /usr/sbin/sendmail
```

Если ссылка не указывает на `msmtp`, создать её:

```bash
ln -sf /usr/bin/msmtp /usr/sbin/sendmail
```

Проверить отправку через `mail`:

```bash
echo "Test mail body" | mail -s "Test mail via Gmail SMTP" recipient@company.ru
```

---

## 8. Проверить отправку отчёта скриптом

Убедиться, что получатели указаны в файле:

```bash
cat /opt/perimeter-scan/config/email_to.txt
```

Запустить скрипт:

```bash
/opt/perimeter-scan/scripts/scan.sh
```

---

## 9. Важные замечания по безопасности

1. Не публикуйте `/etc/msmtprc` в репозитории.
2. Не передавайте пароль приложения в чатах и письмах.
3. Используйте отдельный Gmail/Workspace-аккаунт для технической рассылки.
4. При компрометации сервера немедленно отзовите пароль приложения.
5. Файл `/etc/msmtprc` должен иметь права `600`.
