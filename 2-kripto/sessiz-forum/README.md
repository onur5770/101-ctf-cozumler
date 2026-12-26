# Sessiz Forum

**Kategori:** Kripto · **Puan:** 200 · **Dosya:** [mesaj.txt](dosyalar/mesaj.txt)

> Galiba hacker'ın hiç dostu yok, kendi kendine foruma mesaj atıyor.

## Çözüm

Mesaj üç katman halinde kodlanmış. Katmanlar sırayla soyulur:

1. `mesaj.txt` yalnızca `0-9` ve `a-f` karakterlerinden oluşuyor, yani **hex**. "From Hex" ile çözülür:
   ```
   UEdTe3hyYXF2X3BueXZjX3hyYXF2X2JsYWhsYmV9
   ```
2. Çıkan metin **Base64**. "From Base64" ile çözülür:
   ```
   PGS{xraqv_pnyvc_xraqv_blahlbe}
   ```
3. `PGS` kısmının `CTF` olması gerektiğinden **ROT13** olduğu anlaşılır. "ROT13" ile çözülür:
   ```
   CTF{kendi_calip_kendi_oynuyor}
   ```

**Kısa yol:** CyberChef'te From Hex → From Base64 → ROT13 arka arkaya eklenir. CyberChef'in "Magic" işlemi bu katmanları kendisi de bulabilir.

**Terminal:**
```bash
xxd -r -p mesaj.txt | base64 -d | tr 'A-Za-z' 'N-ZA-Mn-za-m'
```

## Flag

```
CTF{kendi_calip_kendi_oynuyor}
```
