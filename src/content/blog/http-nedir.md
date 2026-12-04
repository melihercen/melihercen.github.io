---
title: "HTTP Nedir?"
description: "HTTP (Hypertext Transfer Protocol), internet üzerinde iletişim için kullanılan bir protokoldür. İstek ve yanıt yapısı, metotlar, durum kodları ve sürümler."
pubDate: "Dec 29 2024"
tags: ["web", "http", "temeller"]
---

HTTP (Hypertext Transfer Protocol), internet üzerinde iletişim için kullanılan bir protokoldür.
İstemcilerin (örneğin tarayıcılar) sunuculara veri göndermesini ve veri almasını sağlar. Örneğin,
web sayfalarının görselleri veya videoları gibi içerikler sunucudan istemciye HTTP üzerinden
iletilir.

## HTTP İstek (Request) Yapısı

![Örnek bir request yapısı](../../assets/http-nedir/request.png)

### İstek Satırı (Request Line)

Gerçekleştirilmek istenen işlem türünü, gitmek istenilen konumu ve HTTP sürümünü gösterir.

Örnek:

```http
GET /index.html HTTP/1.1
```

- `GET`: İstek türü.
- `/index.html`: Kaynak konumu (örneğin ana sayfa).
- `HTTP/1.1`: HTTP sürümü.

### Başlıklar (Headers)

Sunucuya iletilmek istenen ek bilgileri içerir.

Örnek:

```http
Host: www.example.com       // Hangi sunucuya bağlanılacağını belirtir.
User-Agent: Mozilla/5.0     // İstemci hakkındaki bilgiler (tarayıcı türü ve sürümü).
Accept: text/html           // İstemcinin kabul edebileceği içerik türü.
```

### Gövde (Body)

Sadece `POST` ve `PUT` yöntemlerinde kullanılır. Sunucuya gönderilen verileri içerir.

Örnek: Bir formda isim ve yaş doldurduğunuzda gönderilen veriler:

```text
ad=melih&yas=20
```

## HTTP Yanıt (Response) Yapısı

![Örnek bir response yapısı](../../assets/http-nedir/response.png)

### Durum Satırı (Status Line)

HTTP sürümünü, durum kodunu ve durum mesajını içerir.

Örnek:

```http
HTTP/1.1 200 OK
```

- `HTTP/1.1`: HTTP sürümü.
- `200`: Durum kodu.
- `OK`: Durum mesajı.

### Başlıklar (Headers)

Sunucudan istemciye gönderilen ek bilgileri içerir.

Örnek:

```http
Content-Type: text/html    // Yanıtın türü.
Content-Length: 123        // Yanıtın boyutu.
```

### Gövde (Body)

İstenen kaynağı içerir (örneğin bir HTML sayfası).

Örnek:

```html
<html>
  <body>
    <h1>Merhaba Dünya!</h1>
  </body>
</html>
```

## HTTP Nasıl Çalışır?

![Örnek bir HTTP çalışma mantığı](../../assets/http-nedir/akis.jpeg)

HTTP, istemci-sunucu modeli ile çalışır. Bir siteye girmek için tıkladığımızda sunucuya istek
atılır. Atılan istek sunucuda işlenir ve ona uygun bir cevap gönderilerek web sitesinin
görüntülenmesi sağlanır. İşlem şu şekilde gerçekleşir:

1. **İstek (Request):** İstemci, sunucuya bir istek gönderir (örneğin `GET`, `POST`).
2. **İşleme (Process):** Sunucu, isteği işler.
3. **Yanıt (Response):** Sunucu, işlenen isteğe uygun bir durum kodu ve ilgili kaynak ile
   istemciye yanıt döner.

## HTTP'nin Temel Fonksiyonları ve Özellikleri

### İstemci-Sunucu Modeli

İstemci, sunucuya istek gönderir. Sunucu bu isteği işler ve bir yanıt döner.

### Veri Transferi

HTTP; ses, video, görsel ve metin gibi çeşitli türde verilerin transferini sağlar.

### Stateless (Durumsuz) Yapı

Her istek birbirinden bağımsızdır. Sunucu, istemciyi yalnızca mevcut istek sırasında tanır.

### Durum Kodları (Status Codes)

![Örnek bir durum kodu](../../assets/http-nedir/durum-kodu.png)

HTTP yanıtlarında sunucunun durumunu belirtir:

- **1xx:** Bilgilendirici.
- **2xx:** Başarılı.
- **3xx:** Yönlendirme.
- **4xx:** İstemci hatası.
- **5xx:** Sunucu hatası.

## HTTP Metotları

Kullanılan bazı HTTP metotları:

- **GET:** Sunucudan veri almak için kullanılır.
- **POST:** Sunucuya veri göndermek için kullanılır.
- **PUT:** Sunucuda veri günceller veya oluşturur.
- **DELETE:** Sunucudan veri siler.
- **HEAD:** GET yöntemine benzer, ancak yalnızca başlık bilgilerini döner.
- **PATCH:** Sunucudaki verinin bir kısmını değiştirir.
- **OPTIONS:** Sunucunun desteklediği yöntemleri sorgular.
- **TRACE:** İsteğin yolunu test etmek için kullanılır (genellikle hata ayıklama amacıyla).

## HTTP Sürümleri

### HTTP/0.9

- Sadece GET metodu desteklenir.
- Başlık bilgileri ve durum kodları bulunmaz.

### HTTP/1.0

- Başlık bilgileri ve durum kodları eklendi.
- Her istek için ayrı bir bağlantı açılır.

### HTTP/1.1

- Kalıcı bağlantılar sayesinde tek bağlantı üzerinden birden fazla istek yapılabilir.
- Yeni metotlar ve gelişmiş başlıklar eklendi.

### HTTP/2

- Paralel istekler (multiplexing) ve başlık sıkıştırması ile daha hızlı iletişim sağlanır.

### HTTP/3

- TCP yerine UDP tabanlı QUIC protokolünü kullanır, daha düşük gecikme sağlar.
- Birden fazla akış çalışır. Her akış için bir paket kaybı ve yeniden iletim uygulanır. Bu sayede
  bir akışta sorun çıkarsa diğer akışları engellemez.

## HTTP'nin Gündelik İnternet Kullanımındaki Yeri

HTTP, web sitelerine erişim, video izleme, dosya indirme gibi günlük kullandığımız birçok basit
internet aktivitesinin temelini oluşturur.

Örnekler:

- Bir URL girdiğinizde web sitesine erişim HTTP üzerinden sağlanır.
- YouTube veya Spotify gibi platformlarda ses ve video HTTP ile iletilir.
- Dosya indirme işlemleri HTTP protokolüyle gerçekleştirilir.

---

Bu yazı ilk olarak [Medium](https://medium.com/@ercenmelih/http-nedir-81d08367f459) üzerinde
yayımlandı.
