# Sezar'ın Hakkı Sezar'a

**Kategori:** Kripto · **Puan:** 200 · **Dosya:** [mesaj.txt](dosyalar/mesaj.txt)

> Forumdaki hacker yeni bir mesaj bıraktı.

## Çözüm

Başlık Sezar şifresine işaret ediyor. `mesaj.txt`:

```
LCO{enwr_ermr_mnlahycr}
```

Her harf alfabede **9 harf ileri** kaydırılmış. Süslü parantez ve alt çizgi değişmez.

Kaydırma miktarı verilmediği için iki yol var:

1. Flag'in `CTF{` ile başladığı biliniyor. `L → C` için 9 harf geri gitmek gerekiyor, `C → T` ve `O → F` de aynı şekilde 9. Tüm metin 9 harf geri kaydırılır.
2. CyberChef'te "ROT13" işlemi seçilir ve **Amount** değeri 1'den 25'e kadar denenir (9 geri = 17 ileri). dcode.fr'deki Caesar aracı da tüm kaydırmaları tek seferde listeler.

## Flag

```
CTF{veni_vidi_decrypti}
```
