---
title: "HTTP Güvenlik Başlıkları: Kısa Bir Kontrol Listesi"
description: "CSP, HSTS, X-Content-Type-Options ve diğer başlıklar ne işe yarar, nasıl yapılandırılır?"
pubDate: "Nov 20 2026"
tags: ["web", "savunma"]
---

Bir web uygulamasını incelerken ilk baktığım şeylerden biri yanıt başlıkları. Tek satırlık bir
başlık, tarayıcının davranışını değiştirerek bütün bir zafiyet sınıfını engelleyebilir. Aşağıda
pratikte en çok işe yarayan başlıklar var.

## Kontrol listesi

| Başlık | Ne yapar? |
| --- | --- |
| `Strict-Transport-Security` | Tarayıcıyı yalnızca HTTPS kullanmaya zorlar |
| `Content-Security-Policy` | Hangi kaynaklardan script/stil yükleneceğini kısıtlar |
| `X-Content-Type-Options` | MIME sniffing'i kapatır |
| `Referrer-Policy` | Dış sitelere giden referrer bilgisini sınırlar |
| `Permissions-Policy` | Kamera, mikrofon gibi API'leri kapatır |
| `X-Frame-Options` | Clickjacking'e karşı iframe gömmeyi engeller |

`X-Frame-Options` yerine modern yaklaşım, CSP içinde `frame-ancestors` kullanmaktır.

## Örnek yapılandırma

Nginx için temel bir set:

```nginx
add_header Strict-Transport-Security "max-age=31536000; includeSubDomains" always;
add_header X-Content-Type-Options "nosniff" always;
add_header Referrer-Policy "strict-origin-when-cross-origin" always;
add_header Permissions-Policy "camera=(), microphone=(), geolocation=()" always;
add_header Content-Security-Policy "default-src 'self'; img-src 'self' data:; style-src 'self' 'unsafe-inline'; frame-ancestors 'none'" always;
```

CSP'yi doğrudan `'unsafe-inline'` ile gevşetmek yaygın bir hata. Mümkünse nonce veya hash
tabanlı yaklaşımı tercih edin.

## Doğrulama

Başlıkları elle kontrol etmek için:

```bash
curl -sI https://example.com | grep -iE 'strict-transport|content-security|x-content-type|referrer|permissions'
```

Toplu kontrol için `securityheaders.com` veya `Mozilla Observatory` kullanılabilir.

## Notlar

- HSTS'yi `preload` ile eklemeden önce alt alan adlarının tamamının HTTPS desteklediğinden emin
  olun; geri dönüşü zordur.
- CSP'yi kademeli uygulayın: önce `Content-Security-Policy-Report-Only` ile izleyin.
- Başlıklar tek başına yeterli değildir; giriş doğrulama ve çıktı kodlama hâlâ temel savunmadır.

Savunma tarafında küçük ama etkili bir adım: yeni bir projeye başlarken bu başlıkları
varsayılan hâle getirmek.
