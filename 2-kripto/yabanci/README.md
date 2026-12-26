# Yabancı

**Kategori:** Kripto · **Puan:** 300 · **Dosya:** [mail.txt](dosyalar/mail.txt)

> Şöyle bir mail gelmiş, bir bak.

## Çözüm

`mail.txt` dosyasında maili gönderenin adı **kayitsiz**, konu satırında ise şifreli bir metin var:

```
MTD{ohfldbel_pxj_adii_qwrdmq}
```

Metin **Vigenère** şifresiyle şifrelenmiş. Anahtar, maili gönderen kullanıcının adı: `KAYITSIZ`.
Şifre yalnızca harfleri değiştirir; süslü parantez ve alt çizgi olduğu gibi kalır.

CyberChef'te "Vigenère Decode" seçilir, **Key** alanına `kayitsiz` yazılır. dcode.fr'deki Vigenère aracı da aynı şekilde kullanılabilir.

**Neden anahtarsız çözülmüyor?**
- `MTD` kısmının `CTF` olması gerektiğinden yola çıkan biri anahtarın sadece ilk 3 harfini (`KAY`) bulabilir. Bu da flag'in yalnızca bir kısmını açar.
- Şifreli metin kısa olduğu için otomatik çözücüler anahtarı tahmin edemez. İpucu mailin kendisinde: *gönderen her şeyi söyler*.

## Flag

```
CTF{gonderen_her_seyi_soyler}
```
