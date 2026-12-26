# Kulak Misafiri

**Kategori:** Forensics · **Puan:** 200 · **Dosya:** [kulak_misafiri.pcap](dosyalar/kulak_misafiri.pcap)

> İki kişi bir şeyler konuşmuş, biz de kulak misafiri olduk.

## Çözüm

1. `kulak_misafiri.pcap` **Wireshark** ile açılır.
2. `192.168.1.34` (çaycı) ile `192.168.1.41` (tostçu) arasında 5000 portunda şifresiz bir sohbet var.
   Bir pakete sağ tıklanıp **Follow → TCP Stream** ile konuşma okunur:
   - Tostçu tarifleri sunucuya `tarifler.zip` olarak koyduğunu söylüyor.
   - Şifre sorulunca cevap: `simit_cay. küçük harf, arada alt çizgi`
3. **File → Export Objects → HTTP** menüsünden `tarifler.zip` kaydedilir (`kantin.local:8000/paylasim/tarifler.zip`).
4. Zip `simit_cay` şifresiyle açılır, içindeki `flag.txt`'de flag var.

**Komut satırından:**
```bash
tshark -r kulak_misafiri.pcap -q --export-objects http,cikti
unzip -P simit_cay cikti/tarifler.zip && cat flag.txt
```

> Not: Kayıtta oyalamak için DNS sorguları ve birkaç alakasız HTTP isteği (haber, hava, menü) de var.
>
> Ders: Şifresiz bir kanaldan şifre paylaşmak, şifreyi herkesle paylaşmaktır.

## Flag

```
CTF{p4k3tl3r_y4l4n_s0yl3m3z}
```
