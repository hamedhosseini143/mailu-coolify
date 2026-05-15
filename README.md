# Mailu Mail Server on Coolify

راه‌اندازی سرور ایمیل [Mailu](https://mailu.io) نسخه `2024.06` روی [Coolify](https://coolify.io) با Docker Compose.

## امکانات

- **SMTP / IMAP / POP3** — ارسال و دریافت ایمیل
- **Roundcube** — وب‌میل
- **Rspamd** — فیلتر اسپم
- **Oletools** — اسکن ماکروهای مخرب در پیوست‌ها
- **Let's Encrypt** — TLS خودکار
- **پنل ادمین** — مدیریت دامنه‌ها، کاربران، DKIM
- **چند دامنه** — می‌توان دامنه‌های بیشتری از پنل ادمین اضافه کرد

## ساختار فایل‌ها

```
.
├── docker-compose.yml   # تعریف سرویس‌ها + تمام متغیرها
└── README.md
```

> تمام متغیرها در بلوک `x-mailu-env` داخل `docker-compose.yml` قرار دارند.
> برای شخصی‌سازی فقط همان بلوک را ویرایش کنید.

---

## حداقل سیستم مورد نیاز

| منبع                | حداقل        | توصیه‌شده         |
| ------------------- | ------------ | ----------------- |
| **CPU**             | 1 هسته       | 2 هسته            |
| **RAM**             | 1 GB         | 2 GB              |
| **RAM (با ClamAV)** | 2 GB         | 3 GB              |
| **فضای دیسک**       | 10 GB        | 50 GB+            |
| **سیستم‌عامل**      | Linux 64-bit | Ubuntu 22.04 LTS  |
| **Docker**          | 20.10+       | آخرین نسخه stable |
| **Docker Compose**  | v2.0+        | آخرین نسخه        |

> **توجه:** فضای دیسک مورد نیاز به تعداد کاربران و حجم ایمیل‌ها بستگی دارد.
> برای یک سرور کوچک با چند کاربر، ۲۰ گیگابایت کافی است.

---

## پیش‌نیازها

- یک VPS با سیستم‌عامل Linux (Ubuntu 22.04+ توصیه می‌شود)
- Coolify نصب‌شده روی سرور
- دامنه‌ای که DNS آن در اختیار شماست
- پورت‌های زیر در فایروال باز باشند:

| پورت | پروتکل | کاربرد                         |
| ---- | ------ | ------------------------------ |
| 25   | TCP    | SMTP (دریافت ایمیل از اینترنت) |
| 80   | TCP    | HTTP / ACME challenge          |
| 443  | TCP    | HTTPS (پنل ادمین + وب‌میل)     |
| 465  | TCP    | SMTPS                          |
| 587  | TCP    | Submission (ارسال با STARTTLS) |
| 143  | TCP    | IMAP                           |
| 993  | TCP    | IMAPS                          |
| 110  | TCP    | POP3                           |
| 995  | TCP    | POP3S                          |
| 4190 | TCP    | Sieve (فیلتر ایمیل)            |

---

## راه‌اندازی

### ۱. تنظیم DNS

برای دامنه اصلی (مثلاً `example.com`) رکوردهای زیر را بسازید:

```
mail.example.com.   A       <IP سرور>
example.com.        MX  10  mail.example.com.
example.com.        TXT     "v=spf1 mx ~all"
```

رکورد DKIM بعد از اولین اجرا از پنل ادمین دریافت می‌شود.

### ۲. ساخت دایرکتوری‌های داده

روی سرور اجرا کنید:

```bash
mkdir -p /mailu/{certs,data,dkim,mail,mailqueue,filter,redis,webmail,overrides/{nginx,dovecot,postfix,rspamd,roundcube}}
```

### ۳. ویرایش متغیرها

فایل `docker-compose.yml` را باز کنید و بلوک `x-mailu-env` را پیدا کنید.
حداقل مقادیر زیر را تغییر دهید:

```yaml
SECRET_KEY: 'CHANGE_ME_16_BYTES_HEX' # openssl rand -hex 16
DOMAIN: 'example.com' # دامنه اصلی
HOSTNAMES: 'mail.example.com' # hostname سرور
INITIAL_ADMIN_PW: 'CHANGE_ME_STRONG_PASSWORD'
```

**مهم:** hostname سرویس `front` در labels هم باید با همین مقدار تطابق داشته باشد:

```yaml
labels:
  - 'traefik.http.routers.mailu-http.rule=Host(`mail.example.com`)'
  - 'traefik.tcp.routers.mailu-https.rule=HostSNI(`mail.example.com`)'
```

برای تولید `SECRET_KEY`:

```bash
openssl rand -hex 16
```

### ۴. نحوه کار Traefik و Mailu در Coolify

پورت‌های ۸۰ و ۴۴۳ **مستقیم bind نمی‌شوند** — Coolify's Traefik آن‌ها را مدیریت می‌کند:

```
اینترنت
  │
  ├── :80  → Traefik → front:80  (HTTP + ACME challenge برای Let's Encrypt)
  │
  ├── :443 → Traefik (TCP passthrough) → front:443  (HTTPS — Mailu خودش TLS دارد)
  │
  ├── :25/:465/:587  → مستقیم به front (SMTP)
  └── :143/:993/:110/:995/:4190 → مستقیم به front (IMAP/POP3/Sieve)
```

سرویس `front` به شبکه `coolify` (شبکه Traefik) متصل است تا Traefik بتواند ترافیک را به آن برساند.

### ۵. دیپلوی در Coolify

1. در Coolify یک پروژه جدید بسازید
2. منبع را **Docker Compose** و مخزن GitHub را انتخاب کنید
3. Branch: `main`
4. Docker Compose Location: `docker-compose.yml`
5. Deploy کنید

یا مستقیم روی سرور:

```bash
docker compose up -d
```

---

## بعد از اولین اجرا

### تنظیم DKIM

1. وارد پنل ادمین شوید: `https://mail.example.com/admin`
2. به بخش **Mail Domains** بروید
3. کنار دامنه، روی **Details** کلیک کنید
4. کلید DKIM را Generate کنید
5. رکورد TXT نمایش‌داده‌شده را در DNS دامنه‌تان اضافه کنید

### اضافه کردن دامنه جدید

Mailu از چند دامنه پشتیبانی می‌کند. برای هر دامنه جدید:

1. پنل ادمین → **Mail Domains** → **Add Domain**
2. رکوردهای MX، SPF، DKIM آن دامنه را در DNS تنظیم کنید

### ساخت کاربر

پنل ادمین → **Users** → **Add User**

---

## سرویس‌های اختیاری

### فعال‌سازی ClamAV (آنتی‌ویروس)

نیاز به حداقل **۱ گیگابایت RAM اضافه** دارد.

در `x-mailu-env`:

```yaml
ANTIVIRUS: 'clamav'
```

سپس بلوک `antivirus` را در `docker-compose.yml` از حالت کامنت دربیاورید.

### فعال‌سازی Fetchmail

برای دریافت ایمیل از حساب‌های خارجی (Gmail، Outlook و غیره):

در `x-mailu-env`:

```yaml
FETCHMAIL_ENABLED: 'True'
```

سپس بلوک `fetchmail` را از حالت کامنت دربیاورید.

---

## دستورات مفید

```bash
# مشاهده وضعیت سرویس‌ها
docker compose ps

# مشاهده لاگ‌ها
docker compose logs -f front
docker compose logs -f smtp
docker compose logs -f antispam

# ری‌استارت یک سرویس
docker compose restart smtp

# ساخت ادمین به صورت دستی
docker compose exec admin flask mailu admin me example.com 'password'

# بروزرسانی به نسخه جدید
docker compose pull
docker compose up -d
```

---

## لینک‌های مفید

- [مستندات Mailu](https://mailu.io/2024.06/)
- [تنظیمات DNS](https://mailu.io/2024.06/dns.html)
- [راهنمای Coolify](https://coolify.io/docs)
- [تست ایمیل](https://mail-tester.com)
