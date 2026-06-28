# Videolu Scroll-Hero — Teknik Reçete (Claude → Claude devir)

> **Okuyucu:** bir LLM agent (Claude). Tam teknik bilgi varsayılır.
> **Amaç:** kullanıcı kaydırdıkça sinematik video kare kare ilerler (Apple AirPods/iPhone ürün sayfası tekniği). Bu repodaki `index.html` + `frames/` bunun çalışan emlak örneği. Aşağısı sıfırdan yeniden üretim spec'i.
> **Brand-agnostic.** Mekanik sabit; her projede yalnızca `frames/` + overlay metin + palet token değişir.

---

## 0. Mimari karar — ALTIN KURAL

`<video>` elementini scroll ile scrub ETME. `currentTime`'ı scroll'a bağlamak tarayıcıda keyframe-seek yüzünden takılır (özellikle mobil/Safari). Bunun yerine:

```
video  →  ~120 JPG kare  →  scrollProgress(0..1)  →  frameIndex  →  canvas.drawImage
```

requestAnimationFrame döngüsü her karede `scrollY`'den progress okur, ilgili JPG'yi canvas'a cover-fit çizer. Kareler RAM'de preload. Pürüzsüz + mobil + GPU-ucuz. Apple da bunu yapıyor.

---

## 1. Video üretimi (Veo / Flow / Kling)

Scrubbing'in pürüzsüz olması TAMAMEN kaynağın şu kurallara uymasına bağlı:

- **Tek sürekli hareket** — kesme/cut/duraklama YOK (her cut karede sıçrama olur)
- **Yavaş + SABİT hız** — ivmelenme kareye bölününce hız atlaması yapar
- **16:9 yatay**, **8 saniye** (15fps × 8s = 120 kare)
- **Yazı / logo / insan / watermark YOK** — canvas temiz kalmalı, metni HTML overlay ile biz koyuyoruz
- Kamera: yumuşak gimbal dolly-in, sarsıntı yok

**Bu projede kullanılan prompt iskeleti** (emlak = "kapıdan içeri yürüme"; konuya göre köşeli parantezleri değiştir):

```
Slow cinematic dolly-in shot, camera glides smoothly and continuously forward
through the front door into a warm sunlit modern apartment — living room,
large windows with soft daylight, wooden floor, open plan, minimal furniture.
The camera maintains a constant slow forward speed the entire time, like a smooth
gimbal walkthrough. Architectural photography style, photorealistic, natural light,
subtle imperfections. No people, no text, no logos, no UI.
Gentle gimbal stabilization, absolutely no camera shake, no fast moves, no cuts.
16:9 widescreen, high detail, 8 seconds.
```

Çıktı: `daire-tur.mp4` (bu repoda mevcut, 9.5MB, ~8sn).

---

## 2. Video → kareler (ffmpeg)

```bash
cd <proje>
mkdir -p frames
ffmpeg -y -i daire-tur.mp4 -vf "fps=15,scale=1440:-2" -q:v 4 "frames/%04d.jpg"
```

- `fps=15` × 8s = **120 kare** (pürüzsüz için yeterli; daha fazlası ağırlaştırır)
- `scale=1440:-2` web-optimize genişlik, `-2` en-boy korur + çift sayıya yuvarlar
- `-q:v 4` yüksek JPG kalite (1=en iyi, 31=en kötü); toplam ~11MB
- Çıktı `0001.jpg`…`0120.jpg`, sıfır-pad **4 hane** (HTML `padStart(4,'0')` ile birebir)

**Flow/Veo watermark'ı (sağ alt ✦) varsa** — kırpmadan `delogo` ile sil:

```bash
ffmpeg -y -i daire-tur.mp4 \
  -vf "delogo=x=1715:y=875:w=175:h=165,fps=15,scale=1440:-2" -q:v 4 "frames/%04d.jpg"
```

> x/y/w/h = 1920×1080 koordinatında watermark kutusu. Bir kareye bakıp ayarla. CSS ile köşeyi kapatma — sonradan yine sırıtır, kaynakta temizle.

---

## 3. Web mekaniği — `index.html` anatomisi

Tek dosya, framework yok. Bu repodaki `index.html`'in mantığı:

**DOM iskeleti:**
```
#scene (height:520vh)        ← scroll sürücü alanı; yükseklik = scroll uzunluğu
  └ #stick (sticky, 100vh)   ← ekranda sabit kalan sahne
       ├ <canvas>            ← kareler buraya çizilir
       ├ .grade              ← radial vignette + sıcaklık (mix-blend:multiply)
       ├ .top                ← marka çubuğu (overlay)
       ├ .stage.s1 / .s2     ← scroll'a bağlı fade'lenen metin sahneleri
       ├ .card               ← kapanış ilan kartı (oda/m²/kat + CTA)
       └ .hint               ← "Kaydır" ipucu
```

**JS çekirdeği (4 fonksiyon):**

1. `resize()` — `DPR = min(devicePixelRatio, 2)` ile cap'le (retina'da 3x çizmek bedava FPS yakar). canvas backing-store = clientW/H × DPR, `setTransform(DPR,...)`.

2. **Preload** — döngüde 120 `Image()`, `src = frames/${padStart(4,'0')}.jpg`. `loaded >= COUNT*0.6` olunca `framesReady=true` (yarısı yüklenince başla, hepsini bekleme). `onerror` sessiz → kareler yoksa placeholder'a düşer.

3. `getProgress()` → `scrollY / (scene.offsetHeight - innerHeight)`, `0..1` clamp.

4. `drawFrame(p)` — `idx = floor(p*(COUNT-1))`, cover-fit matematiği (`ir>cr ? height-fit : width-fit`), `drawImage` ortalı. Kare hazır değilse `drawPlaceholder(p)`.

**Döngü:** `requestAnimationFrame(render)` → progress oku → frame çiz → metin sahnelerini fade'le.

**Metin zamanlaması — band/bell fonksiyonları (reçetenin kalbi):**
```js
band(p,a,b)  // a'da 0 → b'de 1, sonra 1 kalır   (gir ve kal)
bell(p,a,b)  // a'da 0 → ortada 1 → b'de 0        (gir-çık)
```
- `setStage(st1, 1 - band(p,0.16,0.30))` → başlık açılışta görünür, %30'da kaybolur
- `setStage(st2, bell(p,0.36,0.66))` → orta sahne metni gir-çık
- `card.opacity = band(p,0.74,0.9)` → ilan kartı sonda gelir ve KALIR
- `setStage` aynı anda `translateY` uygular → fade + hafif yukarı kayma

**Placeholder fallback (önemli):** `frames/` yokken `drawPlaceholder(p)` procedural "oda tüneli" çizer (perspektif kapı halkaları + pencere ışığı + parke + film grain). Sebep: **mekaniği önce kur, videoyu sonra swap et** — kareler gelmeden de scroll/metin akışını test edersin. Gerçek proje teslimde kareler hazır → placeholder hiç görünmez ama kod kalır (güvenlik ağı).

---

## 4. Test (local server ŞART)

```bash
cd <proje>
python -m http.server 8021
# http://localhost:8021/  → yavaşça kaydır
```
> `file://` ile açma — `frames/` fetch'i CORS yüzünden çalışmaz, server zorunlu.

---

## 5. Ayar noktaları (yeniden markalama)

| Ne | Nerede | Etki |
|---|---|---|
| Scroll hızı/uzunluğu | `#scene { height:520vh }` | büyük = yavaş scrub |
| Kare sayısı | `FRAME_COUNT` + ffmpeg `fps` | senkron olmalı |
| Sahne zamanları | `band/bell` aralıkları (0.16, 0.36, 0.74…) | videona göre kaydır |
| Açılış başlığı | `.s1 h1` / `.kicker` | marka mesajı |
| Orta sahne | `.s2 .room` + `p` | "Salon", "Mutfak" vb. |
| Kapanış kartı | `.card` (h2/loc/specs/price/CTA) | ilan verisi |
| Palet | `:root` token (`--ink --cream --clay`) | marka rengi |
| DPR cap | `resize()` `min(...,2)` | mobil FPS |

---

## 6. Tuzaklar (deneyimle sabit)

- Kaynak video **yazılı / dikey / sarsıntılı / cut'lı** olursa scrubbing çöp olur → §1 kuralları pazarlık edilemez.
- **Mobil:** 120 kare × 1440px ağır olabilir → mobilde `FRAME_COUNT` düşür veya ikinci bir `scale=960` kare seti üret, `matchMedia` ile seç.
- **İlk yük:** tüm kareler preload — ağ yavaşsa ilk paint gecikir. `framesReady` %60 eşiği bunu yumuşatır; daha agresif istersen lazy-load + öncelikli ilk 20 kare.
- Watermark'ı §2'de (ffmpeg) temizle, asla CSS overlay ile kapatma.
- `padStart` hane sayısı = ffmpeg `%04d` ile **birebir** olmalı, yoksa `onerror` → hep placeholder.

---

## 7. Yeni proje akışı (özet)

1. §1 prompt'u konuya uyarla → 8sn 16:9 temiz video üret → `<isim>.mp4`
2. §2 ffmpeg → `frames/0001..0120.jpg`
3. `index.html`'i kopyala → overlay metin + palet + ilan kartını değiştir
4. `band/bell` aralıklarını videoya göre ayarla
5. §4 local server'da kaydırarak test
6. Deploy: statik klasör (Cloudflare Pages / Netlify / GitHub Pages) — build yok

---

*KARNER ajans recipe · emlak-hero + innova-led projelerinde kanıtlandı.*
