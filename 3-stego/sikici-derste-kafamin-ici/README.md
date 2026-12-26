# Sıkıcı Derste Kafamın İçi

**Kategori:** Stego · **Puan:** 200 · **Dosya:** [sinif.gif](dosyalar/sinif.gif)

> *(Açıklama yok)*

## Çözüm

1. `sinif.gif` açılır: 106 kare, saniyede 13 kare (~8 saniye). Her karenin altında farklı bir yazı var ve hiçbir yazı birden fazla karede durmuyor. Birkaç karede hayal cümleleri, birinde flag, kalanlarda rastgele harfler var.
2. Flag tek bir karede (**52. kare**) ve yalnızca 0,08 saniye görünüyor; normal oynatınca okunmuyor.
3. GIF kare kare açılır:
   - [ezgif.com/split](https://ezgif.com/split) (GIF'i karelere ayırır), veya
   - Terminal: `ffmpeg -i sinif.gif kare_%03d.png` ya da `convert sinif.gif kare_%03d.png`
4. 52. karenin altındaki yazı flag.

> Not: Yazı piksellerde, dosyada metin olarak yok; `strings` ile bulunmaz.

## Flag

```
CTF{k4r3_k4r3_b4k}
```
