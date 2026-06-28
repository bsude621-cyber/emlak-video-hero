# emlak-hero — Videolu Scroll-Hero (çalışan örnek)

Kullanıcı kaydırdıkça sinematik daire turu videosu **kare kare** ilerler (Apple ürün sayfası tekniği). Scroll = videoyu sürmek.

## İçerik
- `index.html` — tek dosya, canvas scroll-scrubbing mekaniği (framework yok)
- `frames/` — 120 JPG kare (videodan ffmpeg ile bölündü)
- `daire-tur.mp4` — kaynak video (9.5MB)
- **`NASIL-YAPILDI.md`** — sıfırdan yeniden üretim için tam teknik reçete (Claude → Claude)

## Çalıştır
```bash
python -m http.server 8021
# http://localhost:8021/  → yavaşça aşağı kaydır
```
> `file://` değil, server şart (`frames/` fetch için).

## Yeniden markalama
Mekanik sabit. Sadece `frames/` (yeni video kareleri) + `index.html` içindeki overlay metin/palet/ilan kartı değişir. Adımlar: **`NASIL-YAPILDI.md`**.
