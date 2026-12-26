# Kaldırdık

**Kategori:** OSINT · **Puan:** 200 · **Link:** [duyurular.onurocal.com](https://duyurular.onurocal.com)

> Bu sitede bir şeyler varmış ama kaldırmışlar. Geç kaldın mı?

## Çözüm

1. [duyurular.onurocal.com](https://duyurular.onurocal.com) açılır: "Bu duyuru kaldırılmıştır." yazıyor.
2. Sitenin eski hâli **Wayback Machine**'de (internet arşivi) aranır: [web.archive.org/web/*/duyurular.onurocal.com](https://web.archive.org/web/*/duyurular.onurocal.com)
3. 23 Aralık 2026 tarihli kayıt açılır: [web.archive.org/web/20261223081420/https://duyurular.onurocal.com/](https://web.archive.org/web/20261223081420/https://duyurular.onurocal.com/)
4. Sayfada flag görünmüyor; **kaynak kod** açılır (Ctrl+U). Duyurular arasındaki HTML yorumunda:
   ```html
   <!-- not: bu satiri yayindan once silmeyi unutma -> CTF{1nt3rn3t_h1c_unutm4z} -->
   ```

> Ders: İnternete bir kez çıkan şey silinse de arşivlerde kalabilir.

## Flag

```
CTF{1nt3rn3t_h1c_unutm4z}
```
