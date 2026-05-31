# jumpserver-pam-kurulum
JumpServer CE tabanlı kurumsal PAM altyapısı — LDAP, MFA, otomatik raporlama ve session bildirim sistemi
# 🔐 JumpServer CE — Kurumsal PAM Altyapısı

> İSKİ Bilgi İşlem Daire Başkanlığı bünyesinde 3 ay boyunca geliştirilen, açık kaynak kodlu **JumpServer CE** tabanlı kurumsal Privileged Access Management (PAM) altyapısının dokümantasyonu.

---

## 📋 İçindekiler

- [Proje Hakkında](#proje-hakkında)
- [Sistem Gereksinimleri](#sistem-gereksinimleri)
- [Kurulum](#kurulum)
- [Yapılandırmalar](#yapılandırmalar)
  - [LDAP/AD Entegrasyonu](#ldapad-entegrasyonu)
  - [MFA Kurulumu](#mfa-kurulumu)
  - [Sunucu Entegrasyonu](#sunucu-entegrasyonu)
  - [Güvenlik Politikaları](#güvenlik-politikaları)
  - [Session Timeout](#session-timeout)
- [Otomasyon Scriptleri](#otomasyon-scriptleri)
  - [Günlük Rapor](#günlük-rapor)
  - [Session Bildirim](#session-bildirim)
  - [Tema Kalıcılığı](#tema-kalıcılığı)
- [Cron Görevleri](#cron-görevleri)
- [Katkıda Bulunanlar](#katkıda-bulunanlar)

---

## 📌 Proje Hakkında

Bu proje, kurumsal altyapıda **"Kim, ne zaman, hangi sisteme, nasıl erişti?"** sorusunu yanıtlamak amacıyla kurulmuş merkezi erişim yönetim sistemidir.

### Özellikler

| Özellik | Açıklama |
|---|---|
| 🔗 LDAP/AD Entegrasyonu | Kurumsal AD üzerinden merkezi kimlik doğrulama |
| 🔑 MFA | OTP ve e-posta tabanlı çok faktörlü doğrulama |
| 🖥️ 20+ Sunucu | Linux (SSH/SFTP) ve Windows (RDP) sunucu entegrasyonu |
| 📊 Günlük Raporlama | Her gün 16:00'da otomatik session raporu |
| 🔔 Session Bildirimi | Sunucuya bağlantıda yetkili kullanıcılara anlık bildirim |
| 🛡️ Güvenlik Politikaları | Komut kara listesi, IP kısıtlama, login ACL |
| ⏱️ Session Timeout | 45 dakika hareketsizlikte otomatik oturum kapatma |
| 🎨 Kurumsal Tema | Restart/reboot sonrası kalıcı arayüz özelleştirmesi |

---

## 🖥️ Sistem Gereksinimleri

- Ubuntu 22.04 LTS
- Docker & Docker Compose
- Min. 8 CPU, 16GB RAM, 500GB Disk
- JumpServer CE v4.10.15+

---

## 🚀 Kurulum

```bash
# Installer indir
cd /opt
wget https://github.com/jumpserver/installer/releases/download/v4.10.16/jumpserver-installer-v4.10.16.tar.gz
tar -zxf jumpserver-installer-v4.10.16.tar.gz
cd jumpserver-installer-v4.10.16

# Kurulumu başlat
./jmsctl.sh install

# Servisleri başlat
./jmsctl.sh start
```

---

## ⚙️ Yapılandırmalar

### LDAP/AD Entegrasyonu

JumpServer web arayüzünden **System Settings → Authentication → LDAP** bölümünden yapılandırılır.

```
LDAP Server: ldap://AD_IP:389
Bind DN: sAMAccountName
Search OU: DC=domain,DC=local
Search Filter: (&(sAMAccountName=%(user)s)(memberOf=CN=PamLogin,...))
User attr map:
  name: cn
  email: mail
  username: sAMAccountName
```

### MFA Kurulumu

**System Settings → Security → Auth Security** bölümünden:

- Global MFA: `Only admin users` veya `All users`
- MFA via email: Aktif
- OTP issuer name: Kurumunuzun adı

### Sunucu Entegrasyonu

**Assets → Assets → Create** ile sunucu eklenir:

- **Linux:** Protocol: SSH (port 22)
- **Windows:** Protocol: RDP (port 3389)
- **Hesap:** jmsuser (sudo yetkili servis hesabı)

### Güvenlik Politikaları

**System Settings → Security** bölümünden:

```
Session timeout: 45 dakika (SESSION_COOKIE_AGE=2700)
Komut kara listesi: reboot, shutdown, rm -rf, passwd root...
Login deneme limiti: 5
IP kısıtlama: Aktif
```

### Session Timeout

```bash
# .env dosyasında
sed -i 's/^SESSION_COOKIE_AGE=.*/SESSION_COOKIE_AGE=2700/' /opt/jumpserver-installer-*/. env
./jmsctl.sh restart
```

---

## 🤖 Otomasyon Scriptleri

### Günlük Rapor

Her gün saat 16:00'da session ve komut loglarını HTML formatında mail olarak gönderir.

```python
# /opt/jumpserver_daily_report.py
JUMPSERVER_URL = "http://JUMPSERVER_IP"
JS_USERNAME    = "admin"
JS_PASSWORD    = "SIFRE"
SMTP_HOST      = "SMTP_IP"
ALICILAR       = ["admin@domain.com"]
```

**Örnek rapor içeriği:**
- Günlük toplam oturum sayısı
- Engellenen komut sayısı
- Aktif kullanıcı listesi
- Sunucu bazlı erişim özeti

### Session Bildirim

Bir kullanıcı sunucuya bağlandığında, o sunucuya yetkili diğer kullanıcılara anlık mail gönderir. Her 2 dakikada bir yeni session kontrolü yapar.

```python
# /opt/session_notify.py
BASE_URL   = "http://JUMPSERVER_IP"
JS_USERNAME = "admin"
JS_PASSWORD = "SIFRE"
SMTP_SERVER = "SMTP_IP"
```

**Bildirim içeriği:**
```
Sunucu    : sunucu-adi
Bağlanan  : kullanici-adi
Zaman     : 2026-05-17 13:00:00
```

> **Not:** Script, node tabanlı permission'ları da destekler. Direkt asset veya node üzerinden yetkilendirilmiş tüm kullanıcılar bildirim alır.

### Tema Kalıcılığı

Restart ve reboot sonrasında kurumsal temanın otomatik uygulanması için:

```bash
# /usr/local/bin/jms-theme.sh
# jms_web container ayağa kalkana kadar bekler
# index.html'e özel CSS enjekte eder
# nginx reload yapar
```

**Systemd servisi:**
```bash
# /etc/systemd/system/jms-theme.service
systemctl enable jms-theme.service
```

**jmsctl.sh wrapper** (`/opt/jumpserver-installer-*/jmsctl.sh`):
Orijinal script yedeklenir, restart/start komutlarından sonra otomatik tema uygulanır.

---

## ⏰ Cron Görevleri

```bash
# Günlük rapor — her gün 16:00
0 16 * * * /usr/bin/python3 /opt/jumpserver_daily_report.py >> /var/log/jumpserver_report.log 2>&1

# Session bildirimi — her 2 dakika
*/2 * * * * /usr/bin/python3 /opt/session_notify.py >> /var/log/session_notify.log 2>&1
```

---

## 🔄 Upgrade

```bash
# Yeni versiyonu indir
cd /opt
wget https://github.com/jumpserver/installer/releases/download/vX.X.X/jumpserver-installer-vX.X.X.tar.gz
tar -zxf jumpserver-installer-vX.X.X.tar.gz
cd jumpserver-installer-vX.X.X

# Önce backup al
cd /opt/jumpserver-installer-MEVCUT
./jmsctl.sh backup_db

# Upgrade
cd /opt/jumpserver-installer-YENİ
./jmsctl.sh upgrade
```

---

## 👤 Katkıda Bulunanlar

**Olcay ALP** — System & Linux Administrator, İSKİ Bilgi İşlem Daire Başkanlığı

---

## 📄 Lisans

Bu proje dokümantasyon amaçlıdır. JumpServer CE, [GNU General Public License v3.0](https://github.com/jumpserver/jumpserver/blob/master/LICENSE) ile lisanslanmıştır.
