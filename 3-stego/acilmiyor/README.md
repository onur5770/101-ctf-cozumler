# Açılmıyor

**Kategori:** Stego · **Puan:** 300 · **Dosya:** [ses_kaydi.mp3](dosyalar/ses_kaydi.mp3)

> Arkadaşım bir ses kaydı gönderdi ama hiçbir programda açılmıyor. Bozuk mu acaba?

## Çözüm

1. `ses_kaydi.mp3` hiçbir oynatıcıda çalmıyor. `file ses_kaydi.mp3` bile "Audio file with ID3" diyor (bu bir tuzak).
2. Dosya bir hex editörde açılır ([HexEd.it](https://hexed.it), HxD ya da `xxd`):
   ```
   00000000: 49 44 33 03 00 00 00 00 00 00 00 0d 49 48 44 52  ID3.........IHDR
   ```
   İlk baytlar ID3 (mp3) gibi duruyor ama hemen arkasından `IHDR` geliyor, dosyanın sonunda da `IEND` var.
   `IHDR` / `IDAT` / `IEND` **PNG**'nin parça adlarıdır, yani dosya aslında bir resim.
3. PNG imzası (magic bytes) 8 bayttır: `89 50 4E 47 0D 0A 1A 0A`.
   İlk 8 bayt (`49 44 33 03 00 00 00 00`) bununla değiştirilir ve dosya `.png` olarak kaydedilir.
4. Resim açılır, üzerinde flag yazıyor.

**Python ile:**
```python
veri = open("ses_kaydi.mp3", "rb").read()
open("duzeltilmis.png", "wb").write(b"\x89PNG\r\n\x1a\n" + veri[8:])
```

> Ders: Dosya uzantısı yalan söyleyebilir. Bir dosyanın gerçek türünü ilk baytları (imzası) belirler.

## Flag

```
CTF{m4g1c_byt3s}
```
