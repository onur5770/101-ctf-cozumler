# Islak Islak

**Kategori:** Stego · **Puan:** 200 · **Dosya:** [amasra.png](dosyalar/amasra.png)

> Bulutlar her şeyi griye boyamış, bir tek mavi direniyor.

## Çözüm

`amasra.png` sıradan bir fotoğraf gibi görünüyor. Açıklamadaki "bir tek mavi direniyor" ipucu **mavi kanala** işaret ediyor.

Flag, mavi kanalın **en düşük bitine (LSB)** yazı olarak çizilmiş. Her pikselin mavi değerinin son biti alınınca siyah-beyaz bir resim oluşur, flag bu katmanda okunur.

- **Aperi'Solve** ([aperisolve.com](https://www.aperisolve.com)): resim yüklenir, "Blue" bölümünde bit 0 katmanında flag görünür.
- **StegOnline / StegSolve:** "Blue plane 0" katmanına bakılır.

Notlar:
- Flag metin olarak değil, **resim** olarak saklandığı için `zsteg` ya da `strings` ile aramak işe yaramaz; katmana bakmak gerekir.
- Dosya PNG. JPG olsaydı sıkıştırma bu gizli bitleri bozardı.

## Flag

```
CTF{b4t1_k4r4d3n1z1n_1nc1s1}
```
