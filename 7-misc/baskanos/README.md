# BaşkanOS

**Kategori:** MISC · **Puan:** 100 · **Link:** [baskanos.onurocal.com](https://baskanos.onurocal.com)

> Kulüp başkanı toplantıdan önce bilgisayarındaki kasaya bir şey kilitledi, sonra şifreyi unuttu. Bilgisayarına bir göz at bakalım.

## Çözüm

Site, başkanın eski bilgisayarının masaüstü (BaşkanOS). Masaüstündeki `kasa.exe` 4 soru soruyor, her soruda 8 şık var: **Renk → Sayı → Şekil → Kelime**. Her cevap bilgisayarın farklı bir köşesinde, farklı bir CTF tekniğiyle saklı:

1. **Renk (Kripto, Base64):** `not.txt` içinde `cmVuazogbW9y` yazıyor. Base64'ten çözülünce: `renk: mor`
2. **Sayı (Stego, metadata):** `tablo.jpg` "Farklı kaydet…" ile indirilir, Aperi'Solve ya da `exiftool` ile bakılır:
   ```
   ImageDescription: sayı: 1903
   ```
3. **Şekil (bulmaca):** Geri Dönüşüm Kutusu'ndaki `tarama_001.png` açılır. 4 yırtık kâğıt parçası sürüklenip birleştirilir (ikisi ters duruyor), kâğıtta elle çizilmiş bir **altıgen** çıkar.
4. **Kelime (Kripto, ROT13):** Komut İstemi'nde `xryvzr: gnihx` yazıyor. ROT13 ile çözülünce: `kelime: tavuk`
5. `kasa.exe` açılır ve sırayla **Mor → 1903 → Altıgen → Tavuk** seçilir. Kasa açılır ve flag görünür.

Notlar:
- Bilgisayardaki diğer uygulamalar (Mayın Tarlası, Hesap Makinesi, Müzik Çalar, Paint, Yılan vb.) ve çöpteki diğer dosyalar bulmacayla ilgisiz, oyalamak için.
- Yanlış cevapta kasa hangi sorunun yanlış olduğunu söylemez, baştan başlatır.
- Flag kaynak kodda açık yazmıyor; doğru cevaplarla tarayıcıda çözülüyor.

## Flag

```
CTF{k4c1s_y0lu_bulundu}
```
