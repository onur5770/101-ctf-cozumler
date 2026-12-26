# Anlamsız Mesaj

**Kategori:** Kripto · **Puan:** 100 · **Dosya:** [mesaj.txt](dosyalar/mesaj.txt)

> Bir hacker forumunda anlamsız görünen bir mesaj bulundu.

## Çözüm

`mesaj.txt` içindeki metin:

```
UTFSR2UySmhjMlUyTkY5cGMxOXViM1JmWlc1amNubHdkR2x2Ym4wPQ==
```

Sondaki `==` Base64'ün tipik işaretidir. Metin **iki kez** Base64 ile kodlanmış.

1. Bir kez Base64'ten çözülünce `Q1RGe2Jhc2U2NF9pc19ub3RfZW5jcnlwdGlvbn0=` çıkar. Bu da `=` ile biten bir Base64 metni.
2. Bir kez daha çözülünce flag çıkar.

**CyberChef:** "From Base64" işlemi arka arkaya iki kez eklenir.

**Terminal:**
```bash
base64 -d mesaj.txt | base64 -d
```

> Ders: Base64 bir şifreleme değil, kodlamadır. Anahtar gerekmez, herkes geri çevirebilir.

## Flag

```
CTF{base64_is_not_encryption}
```
