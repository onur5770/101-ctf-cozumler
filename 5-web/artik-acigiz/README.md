# Artık Açığız

**Kategori:** Web · **Puan:** 100 · **Link:** [kayip-catal.onurocal.com](https://kayip-catal.onurocal.com)

> Kantin açıldı. Menü güzel, ama asıl lezzet başka yerde.

## Çözüm

Ana sayfada flag yok. Sitelerin arama motorlarına "buraya bakma" dediği dosya **robots.txt**'ye bakılır (adres çubuğuna `/robots.txt` eklenir):

```
User-agent: *
Disallow: /gizli-tarifler/
Disallow: /mutfak/
```

Arama motorlarından saklanan iki sayfa var:

- `/gizli-tarifler/` bir **tuzak**: "Flag'i gör" düğmesi fareden kaçıyor, tıklanınca "Burada flag yok" diyor.
- `/mutfak/` sayfasında "Günün yemeği" tabağının **kapağı kaldırılınca** flag çıkıyor.

Flag `/mutfak/` sayfasının kaynağında da açıkça duruyor, kapak sadece üstünü örten bir SVG:
```html
<div class="yemek">CTF{gunun_y3m3g1}</div>
<svg class="kapak" viewBox="0 0 340 190" aria-hidden="true">
  ...
```

> Ders: robots.txt bir güvenlik önlemi değil. Tam tersine, saklanmak istenen yerlerin listesini herkese verir.

## Flag

```
CTF{gunun_y3m3g1}
```
