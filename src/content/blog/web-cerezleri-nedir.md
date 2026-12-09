---
title: "WEB ÇEREZLERİ Nedir?"
description: "Web çerezleri(cookie) nedir? ne işimize yarar?."
pubDate: "Dec 9 2026"
tags: ["web", "cookie", "temeller","httponly","samsite"]
---

# Web Sitelerinde Çerezler (Cookies) Nedir? Nasıl Çalışır ve Güvenlik Açısından Neden Önemlidir?

## 1. Çerez (Cookie) Nedir?

Çerezler (Cookies), web sitelerinin kullanıcıların tarayıcılarına kaydettiği küçük veri parçalarıdır. Bir web sitesini ziyaret ettiğimizde sunucu, tarayıcıya bir çerez gönderebilir; tarayıcı bu bilgiyi saklar ve sonraki isteklerde ilgili web sitesine geri gönderir. Doğrudan çalıştırılabilir birer program olmayan bu veri parçalarının temel amacı, kullanıcıya ait bazı bilgileri hatırlayarak web deneyimini kolaylaştırmaktır.

**Başlıca kullanım alanları şunlardır:**

* Bir web sitesinde oturum açtığınızda giriş bilgilerinizin hatırlanması.
* Alışveriş sepetinizdeki ürünlerin korunması.
* Dil ve tema tercihlerinizin saklanması.
* Web sitesi kullanım alışkanlıklarının analiz edilmesi.

---

## 2. Çerezler Nasıl Çalışır?

Çerezlerin çalışma mantığı HTTP istekleri ve HTTP yanıtları üzerinden gerçekleşir. Bir kullanıcı web sitesini ilk kez ziyaret ettiğinde sunucu, tarayıcıya `Set-Cookie` başlığıyla bir çerez gönderir. Tarayıcı bu çerezi saklar ve kullanıcı aynı siteye tekrar istek gönderdiğinde uygun çerezleri `Cookie` başlığıyla sunucuya iletir.

### Adım Adım Çalışma Süreci

1. Kullanıcı web sitesine giriş yapar.
2. Sunucu kullanıcı için benzersiz bir oturum kimliği oluşturur.
3. Sunucu, tarayıcıya `Set-Cookie` başlığıyla oturum çerezini gönderir.
4. Tarayıcı çerezi yerel olarak saklar.
5. Kullanıcı başka bir sayfaya geçtiğinde tarayıcı uygun çerezi sunucuya gönderir.
6. Sunucu oturum kimliğini kontrol ederek kullanıcının oturumunu tanır.

### HTTP Örneği

Sunucunun tarayıcıya gönderdiği yanıt:

```http
HTTP/1.1 200 OK
Set-Cookie: session_id=abc123; HttpOnly; Secure; SameSite=Lax
```

Tarayıcının sonraki isteği:

```http
GET /dashboard HTTP/1.1
Host: example.com
Cookie: session_id=abc123
```

Burada `session_id`, kullanıcının oturumunu tanımak için kullanılan oturum kimliği değeridir.

---

## 3. Çerez Türleri

Çerezler kullanım amaçlarına ve çalışma sürelerine göre farklı kategorilere ayrılır.

### 3.1. Session Cookies (Oturum Çerezleri)

Oturum çerezleri, genellikle tarayıcı oturumu boyunca bellekte saklanır ve tarayıcı kapatıldığında silinmeleri amaçlanır.

* Kullanıcı oturumlarının yönetilmesi.
* Alışveriş sepetinin geçici olarak saklanması.
* Sayfalar arasında kullanıcı durumunun korunması.

### 3.2. Persistent Cookies (Kalıcı Çerezler)

Belirli bir sona erme tarihine (`Expires`) kadar veya tanımlanan süre (`Max-Age`) boyunca cihazda saklanırlar. Tarayıcı kapatılsa bile geçerlilik süreleri dolmadıkça aktif kalırlar.

* Dil ve tema tercihlerinin hatırlanması.
* Kullanıcı ayarlarının saklanması.
* "Beni Hatırla" özelliğiyle oturumun belirli süre açık tutulması.

### 3.3. First-Party Cookies (Birinci Taraf Çerezleri)

Kullanıcının doğrudan ziyaret ettiği web sitesi tarafından oluşturulan çerezlerdir. Örneğin, `example.com` adresini ziyaret ettiğinizde bu alan adı tarafından oluşturulan çerezler birinci taraf çerezleridir.

### 3.4. Third-Party Cookies (Üçüncü Taraf Çerezleri)

Ziyaret edilen web sitesinden farklı bir alan adına ait dış hizmetler tarafından oluşturulan çerezlerdir.

* Reklam ağları ve pazarlama sistemleri.
* Harici trafik analiz hizmetleri.
* Gömülü (embed) içerik ve takip sistemleri.

> **Not:** Kullanıcı gizliliğini korumak amacıyla modern tarayıcıların büyük bir kısmı üçüncü taraf çerezlerini varsayılan olarak kısıtlamakta veya tamamen engellemektedir.

---

## 4. Çerezlerin Güvenlik Özellikleri

Çerezler yalnızca kullanıcı tercihlerini saklamak için kullanılmaz; kimlik doğrulama ve oturum yönetimi gibi kritik işlemlerde de merkezi rol oynarlar. Bu nedenle çerezlerin doğru güvenlik bayraklarıyla (flags) yapılandırılması gerekir.

### 4.1. `HttpOnly`

`HttpOnly` özelliği, istemci tarafında çalışan JavaScript kodlarının çereze erişmesini engeller.

```http
Set-Cookie: session_id=abc123; HttpOnly
```

Bu bayrak tanımlandığında, tarayıcı konsolunda veya sayfa içindeki bir betikte çalıştırılan `document.cookie` komutu ilgili çerezi okuyamaz.

* **Güvenlik Açısından Önemi:** XSS (Cross-Site Scripting) saldırılarında saldırganın JavaScript üzerinden oturum çerezini çalmasını zorlaştırır; ancak XSS zafiyetinin kendisini doğrudan engellemez.

### 4.2. `Secure`

`Secure` özelliği, çerezin yalnızca şifreli **HTTPS** bağlantıları üzerinden iletilmesini zorunlu kılar.

```http
Set-Cookie: session_id=abc123; Secure
```

Bu özellik, güvensiz HTTP bağlantıları üzerinden ağ dinleme (sniffing) yoluyla çerezin ele geçirilmesini önlemeye yardımcı olur.

### 4.3. `SameSite`

`SameSite`, çerezin farklı siteler arasındaki (cross-site) isteklerde tarayıcı tarafından gönderilip gönderilmeyeceğini kontrol eder.

| Değer | Açıklama |
| :--- | :--- |
| **`Strict`** | Çerez yalnızca aynı site bağlamındaki isteklerde gönderilir. Dış bir bağlantıdan tıklandığında dahi ilk istekte çerez iletilmez. |
| **`Lax`** | Güvenli üst düzey gezinme isteklerinde (örneğin bir bağlantıya tıklanarak sayfaya gidildiğinde) gönderilebilir, ancak arka plan isteklerinde (`POST`, `iframe`, `AJAX`) gönderilmez. |
| **`None`** | Çerezler tüm çapraz site isteklerinde gönderilebilir. Kullanılabilmesi için `Secure` bayrağının eklenmesi zorunludur. |

> **Güncel Tarayıcı Varsayılanı:** Geliştirici tarafından herhangi bir `SameSite` değeri belirtilmediğinde modern tarayıcılar çerezi varsayılan olarak **`SameSite=Lax`** kabul eder. Bu özellik özellikle CSRF (Cross-Site Request Forgery) saldırılarına karşı güçlü bir savunma katmanı sağlar.

```http
Set-Cookie: session_id=abc123; Secure; HttpOnly; SameSite=Strict
```

### 4.4. Çerez İsimlendirme Önekleri (`__Host-` ve `__Secure-`)

Modern tarayıcılar, çerezlerin alt alan adları (subdomain) veya güvensiz bağlantılar üzerinden ezilmesini (*cookie tossing*) önlemek için özel isimlendirme öneklerini destekler:

* **`__Secure-` Öneki:** Çerezin yalnızca `Secure` bayrağıyla ve HTTPS üzerinden oluşturulmasını zorunlu kılar.
* **`__Host-` Öneki:** En katı koruma kuralıdır. Çerezin `Secure` bayrağına sahip olmasını, `Path=/` olarak ayarlanmasını ve `Domain` niteliği içermemesini (yalnızca ilgili tam alan adına kilitlenmesini) şart koşar.

```http
Set-Cookie: __Host-session_id=abc123; Secure; HttpOnly; Path=/; SameSite=Strict
```

---

## 5. Çerezlerle İlgili Güvenlik Açıkları

Çerezler yanlış yapılandırıldığında veya oturum yaşam döngüsü güvenli yönetilmediğinde ciddi saldırılara zemin hazırlayabilir.

### 5.1. XSS (Cross-Site Scripting)

XSS, saldırganın hedef web sayfasında kötü amaçlı JavaScript kodu çalıştırabilmesine olanak tanıyan bir güvenlik açığıdır. Eğer oturum çerezi `HttpOnly` özelliğine sahip değilse saldırgan, `document.cookie` üzerinden oturum kimliğini okuyarak kendi sunucusuna aktarabilir.

### 5.2. CSRF (Cross-Site Request Forgery)

CSRF, kullanıcının kimliğinin doğrulandığı bir web sitesine, kullanıcının haberi ve isteği olmadan işlem talebi gönderilmesine dayanan saldırıdır. Örneğin kullanıcı bir bankacılık uygulamasında oturum açmışken zararlı bir siteyi ziyaret ettiğinde, tarayıcı hedef bankacılık sitesine ait çerezleri isteğe otomatik ekleyebilir.

**Korunma Yöntemleri:**

* Tahmin edilemez **CSRF Token** mekanizmalarının kullanılması.
* `SameSite` çerez özelliğinin (`Strict` veya `Lax`) doğru yapılandırılması.
* Para transferi veya şifre değişikliği gibi kritik işlemlerde ek doğrulama (2FA, mevcut parola) istenmesi.

### 5.3. Session Hijacking (Oturum Ele Geçirme)

Session Hijacking, saldırganın başka bir kullanıcının geçerli oturum kimliğini ele geçirerek sistemde o kullanıcı gibi işlem yapmasıdır.

**Korunma Yöntemleri:**

* Tüm trafikte zorunlu HTTPS kullanılması.
* `Secure`, `HttpOnly` ve `__Host-` öneklerinin etkinleştirilmesi.
* Oturum kimliklerinin kriptografik olarak rastgele ve tahmin edilemez üretilmesi.
* **Session Fixation** saldırılarını önlemek için oturum kimliklerinin giriş ve yetki değişimlerinde mutlaka yenilenmesi.
* Oturumların belirli bir hareketsizlik (idle timeout) veya toplam süre sonunda sunucu tarafında sonlandırılması.

---

## 6. Tarayıcıda Çerezler Nasıl Görüntülenir?

Bir web sitesinin tarayıcınıza kaydettiği çerezleri geliştirici araçları üzerinden doğrudan inceleyebilirsiniz.

**Google Chrome Üzerinden Adımlar:**

1. İncelemek istediğiniz web sitesini açın.
2. `F12` tuşuna (veya sağ tık > *İncele*) basarak Geliştirici Araçları'nı açın.
3. Üst menüden **Application** (Uygulama) sekmesine girin.
4. Sol menüdeki **Storage** (Depolama) başlığı altından **Cookies** seçeneğine tıklayın.
5. İncelemek istediğiniz alan adını seçin.

Açılan tabloda her bir çerez için şu detayları görebilirsiniz:

* **Name / Value:** Çerezin adı ve tuttuğu veri değeri.
* **Domain / Path:** Çerezin geçerli olduğu alan adı ve dizin yolu.
* **Expires / Max-Age:** Çerezin ne zaman sona ereceği (`Session` veya tarih bilgisi).
* **HttpOnly / Secure / SameSite:** Aktif güvenlik bayrakları ve siteler arası gönderim politikası.

---

## 7. Çerezler ve KVKK

Çerezler yalnızca teknik bir konu değil, aynı zamanda kullanıcı gizliliği ve kişisel verilerin korunmasıyla da doğrudan ilişkilidir. Türkiye'de **6698 sayılı Kişisel Verilerin Korunması Kanunu (KVKK)**, çerezler aracılığıyla işlenen kişisel verilerin hukuki çerçevesini belirler.

Hukuki değerlendirme yapılırken çerezin türü ve kullanım amacı belirleyicidir:

* **Zorunlu (Kesinlikle Gerekli) Çerezler:** Web sitesinin temel işlevlerinin çalışması ve oturum güvenliği için zorunlu olan bu çerezler için açık rıza şartı aranmaz; ancak kullanıcıya aydınlatma yapılması gerekir.
* **Analitik, İşlevsel ve Reklam Çerezleri:** Kullanıcının davranışlarını izleyen veya tercihlerini profilleyen zorunlu olmayan çerezlerin çalıştırılabilmesi için kullanıcıdan önceden **açık rıza (opt-in)** alınması zorunludur.

**Web Sitelerinin Temel Yükümlülükleri:**

* Kullanılan çerezlerin türlerini, amaçlarını ve saklama sürelerini şeffaf bir **Çerez Aydınlatma Metni** ile açıklamak.
* Zorunlu olmayan çerezler için kullanıcıya granüler (kategori bazlı) onay ve reddetme seçenekleri sunmak.
* Kullanıcının verdiği rızayı dilediği zaman geri çekebilmesini kolaylaştırmak.

---

## 8. Sonuç

Çerezler, modern web uygulamalarının kullanıcı deneyimini kişiselleştirmesini ve durum bilgisini (state) korumasını sağlayan temel yapı taşlarından biridir. Ancak özellikle oturum yönetiminde kullanılan çerezlerin yanlış yapılandırılması, kullanıcı hesaplarının ele geçirilmesine kadar varan ciddi güvenlik ihlallerine yol açabilir.

Güvenli bir web uygulaması geliştirmek yalnızca güçlü parola politikaları uygulamakla sınırlı değildir; çerezlerin çalışma mantığını kavramak, modern güvenlik bayraklarını eksiksiz uygulamak ve yasal gizlilik standartlarına uyum sağlamak bütüncül web güvenliğinin ayrılmaz bir parçasıdır.

---

## Kaynaklar

* [MDN Web Docs – Using HTTP Cookies](https://developer.mozilla.org/en-US/docs/Web/HTTP/Cookies)
* [OWASP – Session Management Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Session_Management_Cheat_Sheet.html)
* [OWASP – Cross-Site Request Forgery Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross-Site_Request_Forgery_Prevention_Cheat_Sheet.html)
* [OWASP – Cross-Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
* [KVKK – Çerez Uygulamaları Hakkında Rehber](https://www.kvkk.gov.tr/)