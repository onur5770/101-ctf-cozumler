# Gölgevaşak

**Kategori:** OSINT · **Puan:** 300 · **Dosya:** [OKU_BENI.txt](dosyalar/OKU_BENI.txt)

> Dün gece Adli Bilişim Topluluğu'nun arşiv sunucusunda tek bir dosya kaldı: bir fidye notu. Saldırganlar kendilerine Gölgevaşak diyor ve paneli olan "profesyonel" bir ekip gibi davranıyor. Profesyoneller de hata yapar. Panele giriş anahtarını bul. Bayrak biçimi: CTF{anahtar}

## Çözüm

1. `OKU_BENI.txt`'te `Destek kanalı: golgevasak-ops` yazıyor. Platform adı verilmemiş; kullanıcı adı her yerde aranır (GitHub araması, sherlock, namechk vb.).
   GitHub'da **golgevasak-ops** organizasyonu ve `golgevasak-ops.github.io` deposu çıkar.
2. Deponun **commit geçmişine** bakılır. "config eklendi" commit'inde bir `.env` dosyası eklenmiş, sonraki "duzeltme" commit'inde silinmiş. Silinen dosyanın içeriği eski commit'te hâlâ duruyor:
   ```
   PANEL_TOKEN=Q7XK-29VR-L4
   # giris anahtari = <operator kod adi>_<PANEL_TOKEN>
   ```
   Yani anahtarın ikinci yarısı bulundu, ilk yarısı için operatörün kod adı gerekiyor.
3. Sitenin ana sayfasındaki `arsiv/brifing.pdf` açılır. "Hazırlayan" kısmı karartılmış.
4. Karartma sadece sayfanın üstünde; PDF'in **künyesinde (metadata)** isim duruyor. `exiftool brifing.pdf`, `pdfinfo brifing.pdf` ya da tarayıcıda Belge Özellikleri:
   ```
   Author: cinarkule
   ```
5. Biçime göre birleştirilir: `cinarkule_Q7XK-29VR-L4`

> Ders: Git'te silinen dosya geçmişte kalır. Bir sırrı commit'lediysen silmek yetmez, sırrı değiştirmek gerekir.

## Flag

```
CTF{cinarkule_Q7XK-29VR-L4}
```
