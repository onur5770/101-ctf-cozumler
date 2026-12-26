# Tatlı Mola

**Kategori:** OSINT · **Puan:** 200 · **Dosya:** [mobese.jpg](dosyalar/mobese.jpg)

> Mobeseden de foto çekmedik demeyiz ama yakındaki o tatlıcı da iyiydi ya, çayı falan. Ha bir de iz bıraktık sizin için. Flag biçimi: CTF{kelime_kelime_kelime_kelime}

## Çözüm

1. `mobese.jpg` bir belediye canlı kamera (mobese) görüntüsü. Sol üstte **Bursa Büyükşehir Belediyesi** logosu, altta `www.bursabuyuksehir.tv` yazıyor → şehir Bursa.
2. Yer bulunur: **Bursa Kent Meydanı** (Santral Garaj, Osmangazi). "bursa kent meydanı" görsel araması, Google Lens ya da Street View ile meydan, merdivenler ve AVM girişi eşleşir.
3. "Yakındaki tatlıcı": Kent Meydanı'nın yanındaki Kıbrıs Şehitleri Caddesi'nde **Prusa Muhallebicisi** (Kıbrıs Şehitleri Cd. 78/A). Bursa'da başka Prusa şubeleri de var; doğrusu Kent Meydanı'na yakın olan.
4. "İz bıraktık": Google Maps'te bu şubenin yorumları açılır, **En yeni** sıralanır (ya da yorumlarda arama yapılır). Bir yorumda şu not var:
   ```
   Arkadaşlara not: c4y1 d4 1y1yd1 h4
   ```
5. Açıklamadaki biçime göre kelimeler alt çizgiyle birleştirilip `CTF{...}` içine yazılır.

> Not: Google Maps yorumlarının tamamını görmek için Google hesabıyla giriş yapmak gerekebilir.

## Flag

```
CTF{c4y1_d4_1y1yd1_h4}
```
