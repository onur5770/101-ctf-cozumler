# Cızırtı

**Kategori:** Stego · **Puan:** 100 · **Dosya:** [cizirti.wav](dosyalar/cizirti.wav)

> O ne öyle, uzaylılar mı geliyor?

## Çözüm

`cizirti.wav` dosyasındaki cızırtı bir **SSTV** (Slow Scan Television, Robot 36 modu) sinyali: bir resim sese çevrilmiş. Amatör telsizciler ve uzay istasyonu (ISS) resimleri bu yolla gönderir.

Sesin türü tanınınca bir SSTV çözücüyle resim geri elde edilir:

- **Telefon:** Android'de *Robot36* uygulaması açılır, ses dosyası bilgisayardan yüksek sesle çalınır. Resim telefonda satır satır oluşur.
- **Bilgisayar:** RX-SSTV (Windows) veya QSSTV (Linux) ile ses dosyası çözülür.

Ortaya çıkan resimde flag yazıyor.

## Flag

```
CTF{s3s1_g0rdum}
```
