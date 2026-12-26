# Terfi

**Kategori:** Web · **Puan:** 300 · **Link:** [ucan-ayran.onurocal.com](https://ucan-ayran.onurocal.com)

> Kantinde herkesin bir rolü var. Seninki pek parlak değil.

## Çözüm

1. Ana sayfada "Yönetim paneli" bağlantısı var. `/yonetim/` sayfası "Erişim reddedildi" diyor.
2. Sayfa ilk açıldığında tarayıcıya bir **çerez (cookie)** kaydediliyor. Ana sayfanın kaynağında:
   ```js
   if (!document.cookie.split("; ").some(c => c.startsWith("rol="))) {
     document.cookie = "rol=musteri; path=/; max-age=31536000; SameSite=Lax";
   }
   ```
   Çerez F12 → Application (Uygulama) → Cookies bölümünde de görülür: `rol=musteri`.
3. `/yonetim/` sayfasının kaynağında panelin bu çereze baktığı görülür:
   ```js
   let rol = cerezOku("rol");
   ...
   if (rol === "admin") {
     document.getElementById("flag").textContent = coz("IjArEl0NVTICGxNQD1gXUjsGXRhVCl0TGw8AWRQ=", rol);
     document.getElementById("panel").classList.add("aktif");
   } else {
     document.getElementById("red").classList.add("aktif");
   }
   ```
   Yani rol `admin` olursa panel açılıyor.
4. Çerezin değeri `musteri` yerine `admin` yapılır: Application → Cookies'te değere çift tıklanıp değiştirilir, ya da konsola şu yazılır:
   ```js
   document.cookie = "rol=admin; path=/"
   ```
5. `/yonetim/` sayfası yenilenince yönetim paneli açılır ve flag görünür. Flag kaynakta açık yazmıyor, `admin` değeriyle XOR'lanarak çözülüyor.

> Dikkat: Rol adı (`CTF{musteri}` ya da `CTF{admin}`) flag değil.
>
> Ders: Çerezler kullanıcının bilgisayarında durur ve kullanıcı tarafından değiştirilebilir. Yetki bilgisi çereze düz metin olarak güvenilerek tutulmamalı.

## Flag

```
CTF{3l1_kur4b1y3_k4v4n0zund4}
```
