# Üçgen

**Kategori:** Kripto · **Puan:** 200 · **Dosya:** [sifre.png](dosyalar/sifre.png)

> Bulduğun değeri CTF{...} formatının içine koy.

## Çözüm

`sifre.png` içinde 14 sembol var. Bunlar **Gravity Falls** dizisindeki **Bill Cipher** sembol alfabesi (başlıktaki üçgen de Bill'in kendisi).

- Sembolleri tanımak için Google Görseller'de resimle arama yapılabilir ya da dcode.fr'deki sembol şifreleri listesine bakılabilir ("Gravity Falls Bill Cipher").
- Her sembol bir harfe karşılık gelir. Tekrar eden semboller ipucu verir: `△` üç kez geçiyor (I), `⊡` iki kez (L).

Çözülen metin: `BILLISWATCHING` ("Bill is watching"). Açıklamada istendiği gibi `CTF{...}` içine konur. Büyük/küçük harf fark etmez.

## Flag

```
CTF{BILLISWATCHING}
```
