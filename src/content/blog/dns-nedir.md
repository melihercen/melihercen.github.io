---
title: "DNS Nedir?"
description: "Dns nedir? Nasıl çalışır? zafiyetleri nelerdir. "
pubDate: "Dec 5 2026"
tags: [ "dns","dns-zafiyetleri", "temeller"]
---
# DNS Nedir, Nasıl Çalışır ve Güvenlik Açıkları

DNS (Domain Name System), alan adlarını IP adreslerine ve bazı diğer DNS
kayıtlarını ilgili bilgilere eşleyen dağıtık bir isimlendirme
sistemidir. En basit benzetmeyle internetin telefon rehberi gibi
düşünülebilir.

İnsanlar `google.com` veya `youtube.com` gibi alan adlarını hatırlamakta
zorlanmaz. Ancak ağ üzerindeki iletişim IP adresleri üzerinden
gerçekleşir. DNS, bir alan adı için gerekli kayıtları bulmaya yardımcı
olur ve istemcinin doğru sunucuya bağlanmasını sağlar.

> **Önemli:** DNS yalnızca alan adını IPv4 adresine çevirmekten ibaret
> değildir. IPv6 adresleri, e-posta sunucuları ve alan adı doğrulama
> bilgileri gibi farklı kayıt türlerini de tutar.

------------------------------------------------------------------------

## 1. DNS Nasıl Çalışır?

Tarayıcıya bir alan adı yazıldığında, cihazın yapılandırmasına bağlı
olarak genel olarak şu süreç işler:

1.  **Yerel önbellek kontrol edilir:** İşletim sistemi ve tarayıcı, alan
    adına ait daha önce öğrenilmiş bir DNS kaydı olup olmadığını kontrol
    eder. Geçerli bir kayıt varsa yeniden sorgu yapılması
    gerekmeyebilir.
2.  **Recursive resolver'a sorgu gönderilir:** Yerel önbellekte sonuç
    yoksa sorgu, cihazın yapılandırılmış DNS çözümleyicisine (örneğin
    internet servis sağlayıcısının veya herkese açık bir DNS hizmetinin
    resolver'ına) iletilir.
3.  **DNS hiyerarşisi takip edilir:** Resolver gerekli kaydı
    önbelleğinde bulamazsa Root DNS, TLD DNS ve yetkili DNS sunucularına
    başvurarak yanıtı bulur.
4.  **Yanıt istemciye döner:** Resolver bulduğu kaydı istemciye iletir
    ve uygun süre boyunca önbelleğinde tutabilir. Tarayıcı daha sonra
    ilgili IP adresine bağlantı kurar.

Bu işlemler çoğu durumda çok kısa sürede tamamlanır.

### DNS sorgu zincirindeki temel bileşenler

  -----------------------------------------------------------------------
  Bileşen                             Görevi
  ----------------------------------- -----------------------------------
  **Stub Resolver**                   Kullanıcının cihazında çalışan ve
                                      DNS sorgusunu yapılandırılmış
                                      çözümleyiciye ileten bileşendir.

  **Recursive Resolver**              İstemci adına DNS sorgusunu takip
                                      eder, yanıtı bulur ve önbelleğe
                                      alabilir.

  **Root DNS Server**                 DNS hiyerarşisinin en üst
                                      seviyesindedir; ilgili üst düzey
                                      alan adı (TLD) sunucusuna
                                      yönlendirme bilgisi verir.

  **TLD DNS Server**                  `.com`, `.org`, `.net` veya `.tr`
                                      gibi üst düzey alan adlarından
                                      sorumludur; yetkili sunucuya
                                      ilişkin bilgi sağlar.

  **Authoritative DNS Server**        Alan adı bölgesi (zone) için
                                      yetkili DNS kayıtlarını barındırır
                                      ve yanıtlar.
  -----------------------------------------------------------------------

------------------------------------------------------------------------

## 2. Önemli DNS Kayıt Türleri

  ---------------------------------------------------------------------------------
  Kayıt                   Açıklama                Örnek kullanım
  ----------------------- ----------------------- ---------------------------------
  **A**                   Alan adını IPv4         `example.com → 192.0.2.10`
                          adresine eşler.         

  **AAAA**                Alan adını IPv6         IPv6 adresi döndürür.
                          adresine eşler.         

  **CNAME**               Bir alan adını başka    `www.example.com → example.com`
                          bir alan adına takma ad 
                          olarak yönlendirir.     

  **MX**                  Alan adının e-posta     Gelen e-postaların hangi sunucuya
                          sunucularını belirtir.  gideceğini gösterir.

  **NS**                  Bir DNS bölgesinden     Yetkili DNS sunucularını
                          sorumlu ad sunucularını gösterir.
                          belirtir.               

  **TXT**                 Alan adıyla ilişkili    SPF, doğrulama ve benzeri
                          metin bilgilerini       bilgiler.
                          tutar.                  

  **PTR**                 IP adresinden alan      Reverse DNS sorgularında
                          adına yönelik ters DNS  kullanılır.
                          kaydıdır.               

  **SOA**                 Bölgenin temel yönetim  Seri numarası ve yenileme
                          ve zamanlama            zamanları.
                          bilgilerini içerir.     

  **SRV**                 Belirli servislerin     Servis keşfi.
                          sunucu ve port          
                          bilgilerini belirtir.   

  **CAA**                 Alan adı için hangi     Sertifika yetkilendirmesini
                          sertifika               sınırlar.
                          otoritelerinin          
                          sertifika               
                          düzenleyebileceğini     
                          belirtir.               
  ---------------------------------------------------------------------------------

------------------------------------------------------------------------

## 3. DNS Sorgulama ve Keşif Komutları

Aşağıdaki örneklerde `example.com` ve `ns1.example.com` dokümantasyon
amaçlı örnek adlardır. Testleri yalnızca sahibi olduğunuz veya test
etmek için açıkça yetkilendirildiğiniz alan adlarında yapın.

### 3.1. Temel sorgular

``` bash
# A kaydını sorgular (IPv4)
dig example.com A

# AAAA kaydını sorgular (IPv6)
dig example.com AAAA

# MX kayıtlarını sorgular
dig example.com MX

# NS kayıtlarını sorgular
dig example.com NS

# TXT kayıtlarını sorgular
dig example.com TXT

# SOA kaydını sorgular
dig example.com SOA

# Kısa yanıt gösterir
dig +short example.com
```

### 3.2. Belirli DNS sunucusuna sorgu gönderme

``` bash
# Sorguyu belirtilen DNS sunucusuna gönderir
dig @1.1.1.1 example.com

# TCP üzerinden DNS sorgusu gönderir
dig +tcp @1.1.1.1 example.com
```

### 3.3. İz sürme

``` bash
# DNS hiyerarşisini takip ederek sorgu yapar
dig +trace example.com
```

`+trace` çıktısı, sorgunun Root DNS'ten başlayarak ilgili TLD ve yetkili
DNS sunucularına nasıl ilerlediğini anlamaya yardımcı olur.

### 3.4. Windows komutları

``` powershell
# DNS çözümlemesi yapar
nslookup example.com

# Belirli kayıt türünü sorgular
nslookup -type=MX example.com

# Yerel DNS önbelleğini görüntüler
ipconfig /displaydns

# Yerel DNS önbelleğini temizler
ipconfig /flushdns
```

------------------------------------------------------------------------

## 4. Başlıca DNS Güvenlik Açıkları

DNS altyapısındaki hatalı yapılandırmalar, zayıf erişim kontrolleri veya
alan adı yönetimindeki eksiklikler güvenlik riski oluşturabilir.

### 4.1. DNS Zone Transfer (AXFR) Yanlış Yapılandırması

**Nedir?**

Zone transfer, bir DNS bölgesindeki kayıtların yetkili DNS sunucuları
arasında aktarılması için kullanılır. Yetkisiz istemcilere AXFR izni
verilmesi, bölgedeki DNS kayıtlarının açığa çıkmasına neden olabilir.

**Kontrol:**

``` bash
dig AXFR example.com @ns1.example.com
```

**Nasıl yorumlanır?**

-   Sunucu bölge kayıtlarını döndürüyorsa AXFR erişimi sağlanmış
    demektir.
-   `Transfer failed` veya benzeri bir yanıt, bu sorguyla transferin
    gerçekleşmediğini gösterir.
-   Testin sonucu tek başına tüm DNS sunucularının güvenli olduğunu
    kanıtlamaz; yetkili tüm sunucular kontrol edilmelidir.

**Olası etkileri:**

-   Alt alan adlarının ve DNS kayıtlarının açığa çıkması
-   Test, geliştirme veya yönetim sistemlerinin keşfedilmesinin
    kolaylaşması
-   Kurumun internet üzerindeki varlık haritasının çıkarılabilmesi

**Savunma:**

-   Zone transferi yalnızca gerekli ikincil DNS sunucularına izin
    verecek şekilde sınırlandırın.
-   Mümkünse TSIG gibi mekanizmalarla transferleri doğrulayın.
-   Yetkisiz AXFR denemelerini izleyin.

### 4.2. Subdomain Takeover (Alt Alan Adı Ele Geçirme)

**Nedir?**

Bir alt alan adının CNAME kaydı, artık kullanılmayan veya kurumun
kontrolünde olmayan bir harici hizmete yönlendirilmiş olabilir. İlgili
hizmette kaynak hâlâ başka biri tarafından alınabiliyorsa saldırgan alt
alan adını kötüye kullanabilir.

**Kontrol:**

``` bash
# CNAME kaydını kontrol et
dig CNAME sub.example.com

# Alan adının DNS yanıtını incele
dig sub.example.com
```

**Nasıl yorumlanır?**

-   CNAME kaydının bir bulut hizmetine yönelmesi tek başına açık olduğu
    anlamına gelmez.
-   Hedef hizmette kaynağın gerçekten sahipsiz olup olmadığı ve yeniden
    tahsis edilip edilemeyeceği ayrıca doğrulanmalıdır.
-   `404`, `NoSuchBucket` veya benzeri hata mesajları tek başına ele
    geçirilebilirlik kanıtı değildir.

**Olası etkileri:**

-   Kurumun alt alan adında yetkisiz içerik yayımlanması
-   Kullanıcıların güveninin kötüye kullanılması
-   Oltalama ve marka itibarının zarar görmesi

**Savunma:**

-   Kullanılmayan bulut kaynaklarını ve DNS kayıtlarını birlikte
    kaldırın.
-   Harici hizmetlere yönlenen CNAME kayıtlarını düzenli olarak
    denetleyin.
-   Alan adı ve bulut kaynaklarının sahipliğini takip edin.

### 4.3. DNS Cache Poisoning (Önbellek Zehirleme)

**Nedir?**

Saldırganın recursive resolver önbelleğine sahte DNS yanıtı
yerleştirmeye çalışmasıdır. Başarılı olması durumunda kullanıcılar doğru
alan adını sorguladıklarında yanlış IP adresine yönlendirilebilir.

**Kontrol ve inceleme:**

``` bash
# DNS yanıtını ayrıntılı gösterir
dig example.com

# DNSSEC ile ilgili bilgileri sorgular
dig example.com +dnssec
```

**Nasıl yorumlanır?**

-   `+dnssec`, DNSSEC kayıtlarını istemek için kullanılır.
-   Yanıtta RRSIG görülmemesi veya `ad` bayrağının bulunmaması tek
    başına cache poisoning açığı olduğunu göstermez.
-   DNSSEC doğrulaması, kullanılan resolver'ın yapılandırmasına ve
    sorgulanan alan adının imzalı olmasına bağlıdır.
-   `AD` (Authenticated Data) bayrağı, doğrulama yapan resolver'ın
    yanıtı doğruladığını belirtir.

**Olası etkileri:**

-   Kullanıcıların sahte sunuculara yönlendirilmesi
-   Oltalama saldırılarının kolaylaşması
-   Kullanıcıların güvenlik ve gizlilik bilgilerinin tehlikeye girmesi

**Savunma:**

-   DNSSEC'i doğru şekilde yapılandırın ve imza sürekliliğini takip
    edin.
-   Güncel ve güvenilir recursive resolver kullanın.
-   DNS yazılımlarını güncel tutun.
-   DNS yanıtlarının beklenmedik şekilde değişmesini izleyin.

### 4.4. SPF / DKIM / DMARC Eksiklikleri

**Nedir?**

E-posta gönderen alan adının doğrulanması ve sahte e-postaların
yönetilmesi için kullanılan mekanizmaların eksik veya hatalı
yapılandırılmasıdır.

-   **SPF:** Hangi sunucuların alan adı adına e-posta gönderebileceğini
    tanımlar.
-   **DKIM:** E-postaya kriptografik imza ekleyerek imzanın
    doğrulanmasını sağlar.
-   **DMARC:** SPF ve DKIM sonuçlarına göre alan adının nasıl ele
    alınacağını belirler ve raporlama sağlar.

**Kontrol:**

``` bash
# SPF ve diğer TXT kayıtlarını görüntüler
dig example.com TXT

# DMARC kaydını sorgular
dig _dmarc.example.com TXT

# DKIM kaydı için selector biliniyorsa sorgular
dig selector._domainkey.example.com TXT
```

**Nasıl yorumlanır?**

-   SPF kaydının bulunmaması veya hatalı olması e-posta doğrulamasını
    zayıflatabilir.
-   DMARC kaydının bulunmaması, alan adının DMARC politikası
    uygulamadığı anlamına gelir.
-   `p=none` izleme politikasıdır; tek başına sahte e-postaları
    engellemez.
-   `~all` SPF'de softfail anlamına gelir; otomatik olarak kesin bir
    güvenlik açığı olarak değerlendirilmemelidir.
-   DKIM selector bilgisi bilinmeden doğru DKIM kaydını bulmak mümkün
    olmayabilir.

**Olası etkileri:**

-   Alan adı taklit edilerek oltalama e-postaları gönderilmesi
-   Kurum çalışanlarının veya müşterilerinin kandırılması
-   Kurumsal e-posta itibarının zarar görmesi

**Savunma:**

-   SPF kaydını doğru ve güncel tutun.
-   Giden e-postalarda DKIM imzalaması kullanın.
-   DMARC'ı raporları izleyerek aşamalı biçimde `quarantine` veya
    `reject` politikasına taşıyın.
-   Meşru e-posta servislerinin kayıtlarını düzenli kontrol edin.

### 4.5. DNS Amplification / Open Resolver Kötüye Kullanımı

**Nedir?**

DNS amplification, saldırganın küçük sorgularla daha büyük yanıtlar
oluşturan DNS sunucularını kullanarak bir hedefe yönelik yansıtma ve
büyütme tipi DDoS saldırısı gerçekleştirmesidir.

**Güvenli yapılandırma kontrolü:**

``` bash
# Kendi DNS sunucunuzda recursion ayarlarını ve erişim
# kontrollerini yönetici yapılandırmasından inceleyin.
```

**Nasıl yorumlanır?**

-   Herkese açık bir DNS resolver bulunması tek başına yanlış
    yapılandırma değildir; bazı servisler bilinçli olarak genel resolver
    hizmeti sunar.
-   Kurum içi resolver'lar yalnızca yetkili ağlara recursion hizmeti
    vermelidir.
-   Sunucunun dış ağlardan gelen sorgulara nasıl yanıt verdiği, yetkili
    test kapsamında kontrollü biçimde incelenmelidir.
-   DDoS oluşturabilecek yüksek hacimli testleri izinsiz veya üretim
    ortamında gerçekleştirmeyin.

**Olası etkileri:**

-   DNS sunucusunun DDoS saldırılarında kötüye kullanılması
-   Hedef sistemlerde hizmet kesintisi
-   Kurumun ağ kaynaklarının gereksiz tüketilmesi

**Savunma:**

-   Recursive sorguları güvenilir istemci ağlarıyla sınırlandırın.
-   Gereksiz açık recursion özelliğini kapatın.
-   Rate limiting ve uygun ağ filtreleme mekanizmaları kullanın.
-   DNS sunucusu trafiğini izleyin.

### 4.6. DNS Hijacking (DNS Yönlendirmesinin Ele Geçirilmesi)

**Nedir?**

DNS ayarlarının veya alan adının yetkili yönetim bilgilerinin izinsiz
değiştirilmesiyle kullanıcıların farklı sunuculara yönlendirilmesidir.
Bu durum registrar hesabının ele geçirilmesi, DNS sağlayıcısındaki
yetkisiz değişiklik veya istemci/router ayarlarının değiştirilmesiyle
ortaya çıkabilir.

**Kontrol:**

``` bash
# Yetkili NS kayıtlarını görüntüle
dig example.com NS

# Alan adının kayıt bilgilerini incele
whois example.com
```

**Nasıl yorumlanır?**

-   NS kayıtlarının değişmesi her zaman saldırı anlamına gelmez; planlı
    DNS sağlayıcısı değişiklikleri de buna neden olabilir.
-   Değişiklikler, kurumun onaylı değişiklik kayıtlarıyla
    karşılaştırılmalıdır.
-   Registrar ve DNS sağlayıcısı hesaplarındaki işlem geçmişi ayrıca
    incelenmelidir.

**Olası etkileri:**

-   Web trafiğinin saldırganın kontrolündeki sunuculara yönlendirilmesi
-   E-posta trafiğinin yanlış sunuculara gönderilmesi
-   Oltalama ve hizmet kesintisi

**Savunma:**

-   Registrar ve DNS sağlayıcısı hesaplarında çok faktörlü kimlik
    doğrulama kullanın.
-   Domain lock ve uygun kayıt defteri güvenlik özelliklerini
    etkinleştirin.
-   NS ve kritik DNS kayıtlarındaki değişiklikleri izleyin.
-   Hesap erişimlerini en az ayrıcalık ilkesiyle sınırlandırın.

------------------------------------------------------------------------

## 5. DNS Güvenliği İçin Kontrol Listesi

-   [ ] Yetkili DNS sunucularında AXFR yalnızca gerekli sunuculara açık.
-   [ ] Kullanılmayan alt alan adları ve CNAME kayıtları temizlenmiş.
-   [ ] DNS kayıtlarında beklenmeyen değişiklikler izleniyor.
-   [ ] Recursive resolver erişimi güvenilir ağlarla sınırlandırılmış.
-   [ ] DNSSEC ihtiyacı değerlendirilmiş ve kullanılıyorsa doğru
    yapılandırılmış.
-   [ ] SPF, DKIM ve DMARC kayıtları kontrol edilmiş.
-   [ ] Registrar ve DNS sağlayıcısı hesaplarında MFA etkin.
-   [ ] DNS sunucuları güncel ve erişim kontrolleri uygulanmış.
-   [ ] DNS sorgu ve yönetim kayıtları düzenli inceleniyor.

------------------------------------------------------------------------

## 6. Kullanışlı Araçlar

  Araç            Kullanım amacı
  --------------- -----------------------------------------------------------
  **dig**         DNS kayıtlarını sorgulama ve yanıtları ayrıntılı inceleme
  **nslookup**    Windows ve diğer sistemlerde temel DNS sorguları
  **host**        Hızlı DNS sorguları
  **whois**       Alan adı kayıt bilgilerini inceleme
  **dnsrecon**    Yetkili kapsamda DNS keşfi ve denetimi
  **dnsenum**     DNS bilgilerini toplama ve keşif
  **Amass**       Alan adı ve alt alan adı keşfi
  **Wireshark**   DNS trafiğini paket seviyesinde analiz etme

> Araçları yalnızca size ait olan veya test için açıkça izin verilen
> sistemlerde kullanın. Keşif araçlarının ürettiği her bulgu
> doğrulanmalıdır.

------------------------------------------------------------------------

## 7. Örnek DNS Analiz Akışı

Yetkili olduğunuz bir alan adı için temel incelemeyi şu sırayla
yapabilirsiniz:

``` bash
# 1. Temel IP kayıtlarını kontrol et
dig example.com A
dig example.com AAAA

# 2. DNS altyapısını incele
dig example.com NS
dig example.com SOA

# 3. E-posta yapılandırmasını incele
dig example.com MX
dig example.com TXT
dig _dmarc.example.com TXT

# 4. DNSSEC bilgilerini talep et
dig example.com +dnssec

# 5. DNS çözümleme zincirini izle
dig +trace example.com

# 6. Yetkili DNS sunucusunda AXFR yapılandırmasını
# yalnızca izinli test kapsamında kontrol et
dig AXFR example.com @ns1.example.com
```

Bu akış başlangıç seviyesinde bir DNS yapılandırma incelemesi sağlar.
Tek başına kapsamlı güvenlik testi veya güvenlik sertifikasyonu
değildir.

------------------------------------------------------------------------

## 8. Özet

DNS, alan adlarının ağ üzerindeki karşılıklarını bulmamızı sağlayan
kritik bir internet altyapısıdır. Hatalı DNS yapılandırmaları bilgi
ifşasına, alan adı ele geçirilmesine, e-posta taklidine, trafiğin yanlış
yönlendirilmesine ve hizmet kesintilerine yol açabilir.

Bir güvenlik uzmanı DNS incelemesinde yalnızca kayıtları sorgulamakla
yetinmemeli; kayıtların amacını, yetkili sunucuları, erişim
politikalarını, DNSSEC durumunu, e-posta doğrulama mekanizmalarını ve
alan adı yönetim güvenliğini birlikte değerlendirmelidir.

**Temel prensip:** DNS kayıtlarını düzenli denetle, gereksiz erişimleri
sınırla, değişiklikleri izle ve bulguları mutlaka doğrula.


