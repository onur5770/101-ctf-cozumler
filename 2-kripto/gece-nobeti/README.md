# Gece Nöbeti

**Kategori:** Kripto · **Puan:** 100 · **Dosya:** [telsiz.wav](dosyalar/telsiz.wav)

> Gece nöbetinde telsizden bir sinyal geldi, kaydettim. Ne diyorlar? Flag biçimi: CTF{kelime_kelime_kelime}

## Çözüm

1. `telsiz.wav` dinlenince kısa ve uzun bipler duyulur: **mors kodu**.
2. Ses bir mors çözücüye verilir, örneğin [morsecode.world ses çözücü](https://morsecode.world/international/decoder/audio-decoder-adaptive.html). Kulakla ya da Audacity'de dalga formuna bakarak elle de okunabilir.
3. Çıkan metin: `D3N1ZD3 K1M V4R`
4. Kelimeler alt çizgiyle birleştirilir, küçük harfe çevrilir (flag büyük/küçük harf duyarsız).

## Flag

```
CTF{d3n1zd3_k1m_v4r}
```
