# Pek Yakında

**Kategori:** Web · **Puan:** 100 · **Link:** [bayat-simit.onurocal.com](https://bayat-simit.onurocal.com)

> Pek bir şey görünmüyor sanki.

## Çözüm

Sayfada flag görünmüyor. Sayfanın **kaynak kodu** açılır (Ctrl+U ya da sağ tık → "Sayfa kaynağını görüntüle").

Kaynakta oyalayıcı yorumlar var:
```html
<!-- tasarım: v0.3 -->
<!-- flag burada değil :) -->
...
<!-- TODO: menü ve fiyat sayfaları eklenecek -->
```

Asıl flag, footer içindeki iç içe `div`'lerin en içinde, yüzlerce boş satırın altındaki bir HTML yorumunda saklı:
```html
<footer>© 2026 SGT Kantin
  <div class="alt"><div><div><div>
    <!-- TODO: yayına almadan önce bunu sil! -->

    ... (yüzlerce boş satır) ...

    <!-- CTF{4c1l1s4_4z_k4ld1} -->
  </div></div></div></div>
</footer>
```

- **En hızlı yol:** kaynak kodda Ctrl+F ile `CTF` aratmak.
- İncele (F12) panelinde `footer > div > div > div > div` açılarak da bulunur.

> Ders: HTML yorumları sayfada görünmez ama kaynağı açan herkes okur.

## Flag

```
CTF{4c1l1s4_4z_k4ld1}
```
