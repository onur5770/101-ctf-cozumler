# Başkan

**Kategori:** Stego · **Puan:** 300 · **Dosya:** [baskan.jpg](dosyalar/baskan.jpg)

> Başkan formasını gururla gösteriyor. Peki ya gizledikleri?

## Çözüm

`baskan.jpg` normal bir fotoğraf gibi açılıyor ama sonuna **şifreli bir zip dosyası** eklenmiş.

1. **Dosyanın içinde başka bir şey olduğunu bulmak:**
   - Aperi'Solve: binwalk çıktısında `Zip archive data ... name: flag.txt` görünür.
   - Terminal: `binwalk baskan.jpg`
2. **Zip'i çıkarmak:**
   - Dosyanın uzantısı `.zip` yapılır ve 7-Zip / WinRAR ile açılır.
   - Ya da: `unzip baskan.jpg` veya `binwalk -e baskan.jpg`
3. **Zip şifre istiyor.** Şifre fotoğrafın metadata'sında, `Artist` (Sanatçı) alanında:
   ```
   $ exiftool baskan.jpg
   Artist : quaresma
   ```
4. `quaresma` şifresiyle `flag.txt` açılır.

> Dikkat: Şifre olan `quaresma` flag değil, sadece zip'in anahtarı.

## Flag

```
CTF{tr1v3l4}
```
