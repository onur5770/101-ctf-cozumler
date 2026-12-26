# Eski Usul

**Kategori:** Forensics · **Puan:** 100 · **Dosya:** [kayit.pcap](dosyalar/kayit.pcap)

> Ağdan bir kayıt ele geçirdik. Biri bir yere giriş yapmış gibi.

## Çözüm

`kayit.pcap` bir ağ trafiği kaydı. **Wireshark** ile açılır (198 paket: DNS, HTTP, Telnet, ARP).

**Tuzak:** Dosya açılınca ilk göze çarpanlar HTTP giriş istekleri (filtre: `http.request.method == "POST"`):

```
forum.example: mehmet / 123456      -> 401
forum.example: mehmet / Kahve2025!  -> 401
forum.example: mehmet.k / Kahve2025! -> 401
forum.example: mehmet.k / Kahve2026! -> 302
posta.example: ayse.y / yazTatili24 -> 401
posta.example: ayse.y / admin123    -> 401
posta.example: ayse.y / yazTatili25 -> 302
```

Bunların hiçbirinde flag yok.

**Asıl giriş Telnet'te:**

1. *Statistics → Protocol Hierarchy*'de Telnet trafiği göze çarpar. Ya da filtre kutusuna `telnet` yazılır.
2. Telnet şifresizdir ama her tuş ayrı bir pakette gider, bu yüzden paketlere tek tek bakınca bir şey anlaşılmaz.
   Telnet paketlerinden birine sağ tıklanır → **Follow → TCP Stream**.
3. Akışta oturumun tamamı okunur:
   ```
   sunucu login: aaddmmiinn
   Password: CTF{t3ln3t_1980l3rd3_k4ld1}
   Last login: Tue Dec  1 09:12:44 2026 from 192.168.1.23
   admin@sunucu:~$ wwhhooaammii
   admin
   admin@sunucu:~$ llss
   notlar.txt  yedek
   admin@sunucu:~$ eexxiitt
   logout
   ```
   Sunucu yazılan her harfi geri gönderdiği (echo) için kullanıcı adı ve komutlar çift harfli görünür: `aaddmmiinn` = `admin`. Şifre geri gönderilmez, tek görünür.

> Not: Şifre harf harf paketlere bölündüğü için dosyada `CTF` diye arama yapmak (`strings`, Not Defteri) işe yaramaz. Follow TCP Stream şart.
>
> Ders: Telnet her şeyi şifresiz gönderir. Ağı dinleyen herkes kullanıcı adını ve şifreyi okuyabilir; bu yüzden yerini SSH aldı.

## Flag

```
CTF{t3ln3t_1980l3rd3_k4ld1}
```
