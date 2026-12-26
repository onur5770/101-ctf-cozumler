# Sisli Gece

**Kategori:** OSINT · **Puan:** 100 · **Dosya:** [sisli_gece.jpg](dosyalar/sisli_gece.jpg)

> Gece yürüyüşünde bu fotoğrafı çekmişim ama hangi şehirdeydim, hatırlamıyorum. Flag biçimi: CTF{il_adi} (küçük harf, Türkçe karakter yok)

## Çözüm

1. `sisli_gece.jpg`'nin metadata'sı okunur: `exiftool sisli_gece.jpg` (ya da Aperi'Solve, jimpl.com, Windows Özellikler → Ayrıntılar).
2. GPS bilgisi: `41°33'17.22" K, 32°17'27.34" D` (41.5547826, 32.2909281)
3. Koordinat Google Maps'e girilir: [41.5547826, 32.2909281](https://www.google.com/maps?q=41.5547826,32.2909281). Konum **Bartın**.
4. Biçime göre küçük harf ve Türkçe karaktersiz yazılır.

> Ders: Telefonla çekilen fotoğraflar çoğu zaman konum bilgisini içinde taşır. Paylaşmadan önce metadata temizlenmeli.

## Flag

```
CTF{bartin}
```
