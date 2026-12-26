# Kötü Şifreler

**Kategori:** Kripto · **Puan:** 100 · **Dosya:** [sizinti.txt](dosyalar/sizinti.txt)

> Bir sitenin veritabanı sızdı. Üç kullanıcının şifresini kır ve sırayla birleştir. Flag biçimi: CTF{sifre1_sifre2_sifre3}

## Çözüm

1. `sizinti.txt` içinde üç hash var. Türleri uzunluklarından anlaşılır (ya da hash-identifier / hashes.com ile):

   | Kullanıcı | Uzunluk | Tür | Hash |
   |---|---|---|---|
   | ask_adami | 32 | MD5 | `f25a2fc72690b780b2a14e140ef6a9e0` |
   | admin | 40 | SHA1 | `5baa61e4c9b93f3f0682250b6cf8331b7ee68fd8` |
   | tembel_ali | 64 | SHA256 | `8d969eef6ecad3c29a3a629280e686cf0c3f5d5a86aff3ca12020c923adc6c92` |

2. Hash'ler [crackstation.net](https://crackstation.net) üzerinde kırılır (ya da hashcat / john + rockyou.txt):
   - ask_adami → `iloveyou`
   - admin → `password`
   - tembel_ali → `123456`
3. Sırayla birleştirilir.

> Ders: Hash geri çevrilemez ama yaygın şifrelerin hash'leri hazır tablolarda bulunur. Zayıf şifre, hash'lense bile zayıftır.

## Flag

```
CTF{iloveyou_password_123456}
```
