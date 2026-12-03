---
title: "Nmap ile Ağ Keşfi: İlk Adımlar"
description: "Yetkili olduğunuz ağlarda host keşfi, port taraması ve servis tespiti için pratik Nmap kullanımı."
pubDate: "Dec 02 2026"
tags: ["ağ", "keşif", "nmap"]
---

Nmap, bir ağda hangi makinelerin ayakta olduğunu ve hangi servisleri dinlediklerini anlamanın
en hızlı yollarından biri. Bu yazı, bir pentest veya CTF ortamında ilk beş dakikada
kullanabileceğiniz temel akışı özetliyor.

> Yalnızca yetkiniz olan ağlarda tarama yapın. İzinsiz tarama, birçok ülkede hukuki sonuç
> doğurur.

## 1. Host keşfi

Önce hangi IP'lerin canlı olduğunu bulun. `-sn`, port taraması yapmadan yalnızca ping/ARP
keşfi çalıştırır:

```bash
nmap -sn 192.168.1.0/24
```

Yerel ağda ARP üzerinden çalıştığı için hızlıdır. Uzak ağlarda ICMP engellenmiş olabilir; o
durumda `-Pn` ile host'un canlı varsayılmasını sağlayabilirsiniz.

## 2. Port ve servis taraması

Varsayılan ilk 1000 portu tarayıp servis sürümlerini tespit etmek için:

```bash
nmap -sV -sC -p- --min-rate 1000 10.10.10.5
```

- `-sV`: servis ve sürüm tespiti
- `-sC`: varsayılan NSE script'leri
- `-p-`: 1-65535 arası tüm portlar
- `--min-rate`: tarama hızını artırır, gürültüyü de artırır

CTF dışında canlı sistemlerde hızı düşürmek ve taramayı bölmek daha güvenli olabilir:

```bash
nmap -sS -sV -T3 --max-retries 2 -p 1-1000 10.10.10.5
```

## 3. Çıktıyı kaydetmek

Tarama sonucunu kaybetmemek için üç formatta birden yazdırın:

```bash
nmap -sV -sC -oA kesif-10.10.10.5 10.10.10.5
```

Bu komut `.nmap`, `.xml` ve `.gnmap` dosyaları üretir. Raporlarken XML çıktısı işinize yarar.

## 4. Servisleri doğrulamak

Nmap'in sürüm tespiti her zaman kesin değildir. Şüpheli bir port gördüğünüzde banner'ı elle
 kontrol edin:

```bash
nc -nv 10.10.10.5 22
curl -I http://10.10.10.5:8080
```

## Sık yapılan hatalar

- Tüm portları `-T5` ile tarayıp IDS'e yakalanmak
- `-sV` çıktısını kesin bilgi sanmak
- Tarama çıktısını kaydetmemek
- Kapsam dışı bir IP aralığını taramak

Bir sonraki adım genelde servis bazlı inceleme: HTTP başlıkları, SMB paylaşımları veya SSH
yapılandırması. Keşif bittiğinde notlarınızın düzenli olması, sömürü aşamasında saatler
kazandırır.
