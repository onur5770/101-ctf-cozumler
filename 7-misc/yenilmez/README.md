# Yenilmez

**Kategori:** MISC · **Puan:** 200 · **Link:** [yenilmez.onurocal.com](https://yenilmez.onurocal.com)

> Kulübün yeni robotu taş kâğıt makasta kimseye yenilmiyormuş. 10 kere üst üste yenen olursa bir şey verecekmiş.

## Çözüm

Site bir taş-kâğıt-makas oyunu. **10 kere üst üste** kazanınca flag çıkıyor. Beraberlik ya da kayıp seriyi sıfırlıyor.

1. Rastgele oynayan kazanamaz. Ama sayfadaki **geçmiş tablosuna** bakılınca bir desen görülür: robot, ilk tur hariç, hep oyuncunun **bir önceki hamlesini yenen** hamleyi oynuyor. (Önceki hamlen taş ise robot kâğıt atar.)
2. Robotun hamlesi önceden bilindiği için onu yenen hamle oynanır:

   | Önceki hamlen | Robot oynar | Sen oyna |
   |---|---|---|
   | Taş | Kâğıt | Makas |
   | Makas | Taş | Kâğıt |
   | Kâğıt | Makas | Taş |

   Kısaca: **Taş → Makas → Kâğıt → Taş → …** döngüsüyle oynanır. (İlk turda robot rastgele oynar. İlk tur kaybedilse bile döngüye devam edilir, sonraki turların hepsi kazanılır.)
3. 10 tur üst üste kazanınca flag çıkar.

> Not: Konsoldan seri sayacını 10 yapmak işe yaramaz. Flag şifreli duruyor ve ancak kazanan hamle dizisiyle çözülüyor.

## Flag

```
CTF{d3s3n1_g0rdun}
```
