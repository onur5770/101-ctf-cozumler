# Sümbüllü

**Kategori:** Stego · **Puan:** 100 · **Dosya:** [img1.jpg](dosyalar/img1.jpg)

> Buradan güzel mekân zor bulunur.

## Çözüm

Fotoğrafın kendisinde flag yok. Flag, dosyanın **JPEG yorum (Comment)** alanına yazılmış.

Bu alanı Windows Özellikler penceresi ya da telefon galerisi göstermez, metadata aracı gerekir:

- **Terminal:** `exiftool img1.jpg`
- **Aperi'Solve** ([aperisolve.com](https://www.aperisolve.com)): dosya yüklenir, exiftool çıktısına bakılır.

Çıktıdaki `Comment` satırında flag görünür.

## Flag

```
CTF{sumbullu_b4hc3_k0n4g1}
```
