# İşler Büyüyor

**Kategori:** Web · **Puan:** 200 · **Link:** [uykulu-tost.onurocal.com](https://uykulu-tost.onurocal.com)

> Kantin büyüdü, artık çalışanları bile var.

## Çözüm

1. Ana sayfada giriş yok. `robots.txt` açılır, gizlenen sayfa görülür:
   ```
   Disallow: /personel/
   ```
2. `/personel/` sayfasında bir giriş formu var. Kaynakta (Ctrl+U) formun `giris.js` dosyasını kullandığı görülür:
   ```html
   <script src="giris.js"></script>
   ```
3. `giris.js` açılır. Giriş kontrolü **sunucuda değil, tarayıcıda** yapılıyor:
   ```js
   form.addEventListener("submit", function (e) {
     e.preventDefault();
     const kullanici = document.getElementById("kullanici").value.trim();
     const sifre = document.getElementById("sifre").value;

     const kodla = (x) => { try { return btoa(x); } catch (e) { return ""; } };

     if (kullanici === "admin" && kodla(sifre) === "c3V0X2hlbHZhc2k=") {
       paneliAc(sifre);
     } else {
       hataGoster();
     }
   });
   ```
   `btoa()` JavaScript'te Base64 kodlama fonksiyonu. Yani şifrenin Base64 hâli `c3V0X2hlbHZhc2k=` olmalı.
4. `c3V0X2hlbHZhc2k=` Base64'ten çözülür (CyberChef ya da konsolda `atob("c3V0X2hlbHZhc2k=")`): **`sut_helvasi`**
5. Kullanıcı adı `admin`, şifre `sut_helvasi` ile giriş yapılınca panelde flag görünür.

**Neden doğrudan flag'i kodda aramak işe yaramıyor?** Flag JS'te açık yazmıyor, doğru şifreyle XOR'lanarak çözülüyor:
```js
function paneliAc(sifre) {
  const flag = document.getElementById("flag");
  flag.textContent = coz("MCEyJFwLWB4VRxssBUAsGFEfRw8sXR8BRTEMURE=", sifre);
  ...
}
```
Bu yüzden şifreyi bulmak şart.

> Ders: Tarayıcıya gönderilen her kod kullanıcı tarafından okunabilir. Şifre kontrolü istemci tarafında yapılmamalı.

## Flag

```
CTF{4n4ht4r_p4sp4s1n_4lt1nd4}
```
