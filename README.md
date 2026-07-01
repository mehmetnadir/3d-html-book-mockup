# 3D HTML Book Mockup

Tek dosyalık, bağımlılıksız (CDN) **WebGL 3D kitap kapağı stüdyosu**. Bir PDF veya spread görseli yükle, ön/sırt/arka bölgelerini seç, gerçek zamanlı 3D katı kitap mockup'ı üret.

**Canlı demo:** https://mehmetnadir.github.io/3d-html-book-mockup/

![önizleme](ornek-kapak-spread.png)

## Özellikler

- **Temiz katı kitap** — yüksek bölünmüş pürüzsüz yüzey, watertight kenarlar, kapalı köşeler (faceting yok).
- **Bölge seçici** — spread üzerinde ön / sırt / arka kutularını sürükle-boyutlandır (üst/alt magnet, silinebilir sırt/arka).
- **Sırt otomatik tespiti** — kolon renk-gradyanı + satır-bazlı oylama ile ön/arka kapağın kesildiği iki dikey seam'i bulur → sırt genişliğini otomatik belirler.
- **Sayfa bloğu** — kalınlığa bağlı ince sayfa çizgileri (üstten yatay, yandan dikey).
- **Canlı ışık** — tek nokta ışık havuzu (konum/uzaklık/şiddet/renk ayarlı), hafif-mat yüzey, idle mikro-hareket ile parıltı kayması.
- **Serbest yönlendirme** — sürükle: döndür (Y) + eğ (X), Shift+sürükle: yatır (Z), wheel: zoom.
- **Parametreler** — kalınlık, bleed, kıvrım (bow), köşe curl, arka uzaklık (magnet), squab, hareket hızı, ışık seti.
- **PDF → görsel** — pdf.js ile ilk sayfayı otomatik raster'lar.

## Kullanım

```bash
# yerelde
python3 -m http.server 8080
# → http://localhost:8080
```

Ya da `index.html`'i doğrudan tarayıcıda aç. "Kapak yükle (PDF/görsel)" ile kendi kapağını dene.

## Teknoloji

- [Three.js](https://threejs.org) r161 (WebGL, ESM importmap)
- [pdf.js](https://mozilla.github.io/pdf.js/) 4.0 (PDF ilk sayfa raster)
- Framework yok, build yok — tek `index.html`.

## Lisans

MIT — bkz [LICENSE](LICENSE).
