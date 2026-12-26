# İkinci Mail

**Kategori:** Kripto · **Puan:** 300 · **Dosya:** [mail.txt](dosyalar/mail.txt)

> kayitsiz yine yazmış. Bu sefer ne yazdığı hiç anlaşılmıyor.

## Çözüm

1. `mail.txt` gövdesindeki dizi yalnızca `0-9` ve `a-f` karakterlerinden oluşuyor, yani hex:
   ```
   19 0e 1c 21 20 35 28 36 3b 29 3b 34 05 3d 3f 28 33 29 33 05 3d 3f 36 33 28 27
   ```
2. CyberChef'te "From Hex" ile çözülünce anlamsız karakterler çıkar. Demek ki metin ayrıca şifrelenmiş.
3. Metin **tek byte'lık bir anahtarla XOR**'lanmış. Tek byte'ın sadece 256 olası değeri var, hepsi denenebilir (brute force).
4. CyberChef'te From Hex'in ardından **"XOR Brute Force"** eklenir, **Crib** alanına `CTF{` yazılır. Listede tek sonuç kalır: anahtar `5a`.
5. İstenirse From Hex'in ardından "XOR" eklenip Key alanına `5a` (HEX) yazılarak flag doğrudan görülür.

**Python ile:**
```python
veri = bytes.fromhex("19 0e 1c 21 20 35 28 36 3b 29 3b 34 05 3d 3f 28 33 29 33 05 3d 3f 36 33 28 27")
for k in range(256):
    metin = bytes(b ^ k for b in veri)
    if metin.startswith(b"CTF{"):
        print(hex(k), metin.decode())
```

## Flag

```
CTF{zorlasan_gerisi_gelir}
```
