---
title: "CTF'e Yeni Başlayanlar İçin Yol Haritası"
description: "Hangi kategoriden başlamalı, hangi platformlar kullanılmalı ve ilk haftalarda ne öğrenilmeli?"
pubDate: "Nov 28 2026"
tags: ["ctf", "başlangıç"]
---

CTF (Capture The Flag), güvenlik becerilerini yarışma formatında denemenin en erişilebilir
yolu. Ancak yeni başlayanların çoğu yanlış yerden başlıyor: ileri seviye bir web sorusuyla
karşılaşıp motivasyonunu kaybediyor. Bu yazı, ilk birkaç hafta için sade bir sıra öneriyor.

## 1. Temelleri tamamlayın

CTF'ten önce şunların rahat olması gerekir:

- Linux komut satırı: `grep`, `find`, `awk`, `sed`, dosya izinleri
- Ağ temelleri: TCP/UDP, HTTP, DNS
- Python ile küçük script yazmak
- Git kullanımı

Bu liste uzun görünse de çoğu bir hafta içinde günlük pratikle oturur.

## 2. Kategori seçin

Yeni başlayanlar için en anlaşılır kategoriler:

| Kategori | Neden uygun? |
| --- | --- |
| Web | Karmaşık araç gerektirmez, tarayıcı yeterli |
| Forensics | Dosya ve log inceleme, düşük giriş bariyeri |
| Crypto | Matematik temeli varsa keyifli, yoksa zorlayabilir |
| Pwn | Önce C ve bellek modeli gerektirir |
| Reversing | Araç bilgisi ister, sonraya bırakılabilir |

Web ve forensics ile başlamak, ilk bayrakları görmenizi ve formatı anlamanızı sağlar.

## 3. Platformlar

- **PicoCTF:** Eğitim odaklı, yeni başlayanlar için en iyi başlangıç
- **TryHackMe:** Rehberli odalar, temel kavramları sırayla öğretir
- **Hack The Box:** Daha zorlu; biraz deneyim sonrası
- **CTFtime:** Yarışma takvimi ve eski challenge arşivleri

## 4. Write-up okuma alışkanlığı

Çözemediğiniz sorunun write-up'ını okumak ayıp değil; asıl hata, okuduktan sonra aynı soruyu
kendiniz çözmeye çalışmamaktır. Şu döngü işe yarar:

1. 30 dakika kendi başınıza deneyin
2. Takıldığınız noktayı not edin
3. Write-up'ı okuyun, yalnızca takıldığınız kısmı öğrenin
4. Ortamı sıfırlayıp baştan çözün
5. Kısa bir not çıkarın

## 5. Not tutun

Her soru için şu şablonu kullanabilirsiniz:

```markdown
## [Kategori] Soru adı
- Ne verildi:
- İlk hipotez:
- Denenenler:
- Çözüm:
- Öğrendiğim tek şey:
```

Son madde en önemlisi. Bir sorudan tek bir kalıcı ders çıkarmak, on soruyu ezberlemekten
daha değerlidir.

## İlk hedef

İlk hafta için hedefiniz yarışma kazanmak değil, **beş kolay soruyu uçtan uca çözmek** olsun.
Hız ve zorluk zamanla gelir.
