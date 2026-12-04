
---
title: "WEB Nedir?"
description: "Web nedir nasıl çalısır bileşenleri,teknolojiler,"
pubDate: "Dec 4 2026"
tags: ["web", "temeller"]
---
# Web (World Wide Web) Nedir?

Web, internete bağlı cihazlar üzerinden **birbirine bağlı web sayfalarına ve içeriklere** erişmemizi sağlayan sistemdir.

Web ve internet aynı şey değildir:

- **İnternet:** Kablolar, sunucular ve ağlardan oluşan fiziksel ve mantıksal altyapıdır.
- **Web (WWW):** İnternet altyapısı üzerinde çalışan servislerden biridir.

> **Not:** E-posta ve dosya transferi de internet üzerinde çalışan diğer servislerdir.

---

## 1. Web Nasıl Çalışır?

Web'in çalışma mantığını `www.google.com` adresini tarayıcıya yazdığımızı düşünerek inceleyelim.

### Web'in Çalışma Süreci

```text
┌──────────────────────────────┐
│       CLIENT (İSTEMCİ)       │
│                              │
│  Bilgisayar + Web Tarayıcısı │
│  www.google.com adresi girilir│
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          DNS SERVER          │
│                              │
│  Alan adını IP adresine      │
│  çevirir.                    │
│                              │
│  google.com → IP adresi      │
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│         WEB SERVER           │
│                              │
│  HTTP / HTTPS isteğini alır. │
│  İsteği işler ve yanıt verir.│
└──────────────┬───────────────┘
               │
               ▼
┌──────────────────────────────┐
│          BROWSER             │
│                              │
│  HTML, CSS ve JavaScript'i   │
│  işler ve sayfayı görüntüler.│
└──────────────────────────────┘
```

### Temel Bileşenler

| Bileşen | Görevi |
|---|---|
| **Client (İstemci)** | Kullanıcının bilgisayarı ve tarayıcısıdır. |
| **DNS Server** | Alan adını IP adresine çevirir. |
| **Web Server** | HTTP/HTTPS isteklerini işler ve yanıt üretir. |
| **Browser (Tarayıcı)** | HTML, CSS ve JavaScript'i işleyerek web sayfasını görüntüler. |

---

## 2. Web'in Temel Teknolojileri

Web sitelerinin çalışmasını sağlayan temel teknolojiler şunlardır:

| Teknoloji | Görevi |
|---|---|
| **HTML** | Web sayfasının iskeletini oluşturur. |
| **CSS** | Web sayfasının görünümünü ve tasarımını düzenler. |
| **JavaScript** | Etkileşim ve dinamik işlemleri sağlar. |
| **HTTP/HTTPS** | İstemci ve sunucu arasındaki iletişimi sağlar. |
| **DNS** | Alan adlarını IP adreslerine çevirir. |
| **TCP/IP** | Ağ iletişiminin temelini oluşturur. |

### Kısa Açıklamalar

- **HTML:** İçerik ve sayfa yapısı.
- **CSS:** Renk, boyut, düzen ve tasarım.
- **JavaScript:** Butonlar, formlar ve dinamik işlemler.
- **HTTP:** Web üzerinden veri iletişimi.
- **HTTPS:** TLS ile güvence altına alınmış HTTP iletişimi.
- **DNS:** Alan adı çözümleme.
- **TCP/IP:** Ağ üzerinden veri aktarımı ve iletişim.

---

## 3. Web'in Mimarisi

Web uygulamaları genellikle üç temel katmandan oluşur:

```text
┌─────────────────────────────────────────┐
│                FRONTEND                 │
│                                         │
│  Kullanıcının gördüğü arayüz            │
│                                         │
│  HTML | CSS | JavaScript | React        │
└────────────────────┬────────────────────┘
                     │
                     │ API / HTTP İletişimi
                     ▼
┌─────────────────────────────────────────┐
│                 BACKEND                 │
│                                         │
│  İş mantığının çalıştığı sunucu tarafı  │
│                                         │
│  Python | Node.js | PHP | Java          │
└────────────────────┬────────────────────┘
                     │
                     │ Veri Sorguları
                     ▼
┌─────────────────────────────────────────┐
│                DATABASE                 │
│                                         │
│  Kullanıcı, parola özeti, sipariş ve    │
│  diğer verilerin saklandığı katman      │
│                                         │
│  MySQL | PostgreSQL | MongoDB           │
└─────────────────────────────────────────┘
```

### Katmanların Görevleri

| Katman | Açıklama | Örnek Teknolojiler |
|---|---|---|
| **Frontend** | Kullanıcının gördüğü arayüzdür. | HTML, CSS, JavaScript, React |
| **Backend** | Uygulamanın iş mantığının çalıştığı sunucu tarafıdır. | Python, Node.js, PHP, Java |
| **Database** | Uygulamaya ait verilerin saklandığı sistemdir. | MySQL, PostgreSQL, MongoDB |

---

## 4. Web Güvenliği Açısından Önemi

Siber güvenlik açısından web mimarisini anlamak oldukça önemlidir.

Her katman farklı güvenlik riskleri barındırabilir:

| Katman | Örnek Güvenlik Riskleri |
|---|---|
| **Frontend** | XSS, istemci taraflı doğrulama atlatma |
| **Backend** | SQL Injection, SSRF, yetkilendirme hataları |
| **Database** | Yetkisiz erişim, veri sızıntısı, zayıf erişim kontrolleri |
| **Network** | MITM, DNS Spoofing, trafik dinleme |

> **Önemli:** İstemci tarafındaki doğrulamalar tek başına güvenlik sağlamaz. Kritik kontroller sunucu tarafında da yapılmalıdır.

---

## 5. Özet

- **Web (WWW):** İnternet üzerinde çalışan web sayfaları ve uygulamalar sistemidir.
- **İnternet:** Web'in üzerinde çalıştığı altyapıdır.
- **Çalışma döngüsü:** Client → DNS → Web Server → Browser.
- **Temel teknolojiler:** HTML, CSS, JavaScript, HTTP/HTTPS, DNS, TCP/IP.
- **Web mimarisi:** Frontend → Backend → Database.
- **Güvenlik:** Her katmanın kendine özgü güvenlik riskleri vardır.

### Akılda Kalması Gerekenler

| Kavram | Hatırlanması Gereken |
|---|---|
| WWW | Web sistemi |
| DNS | Domain → IP |
| HTTP/HTTPS | İstemci-sunucu iletişimi |
| HTML | Yapı |
| CSS | Tasarım |
| JavaScript | Etkileşim |
| Frontend | Kullanıcı arayüzü |
| Backend | Sunucu tarafı |
| Database | Veri saklama |