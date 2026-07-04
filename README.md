# 📦 Ürün Galerisi Şablonu

Müşteri bazlı fotoğraf galerisi + sipariş listesi sistemi.

---

## 🚀 Yeni Müşteri İçin Kurulum (5 Adım)

### 1. Bu repoyu kopyala
GitHub'da **"Use this template"** butonuna tıkla → yeni repo adı ver (örn: `ahmet-galerisi`)

### 2. `app.js` içinde repoyu güncelle
```js
// 19. satır — repo adını değiştir
if (window.location.hostname === 'shqiptarzeko.github.io') return '/ulusoy-galerisi/' + encoded;
//                                                                     ^^^^^^^^^^^^^^^^
// → müşterinin GitHub kullanıcı adı ve repo adıyla değiştir
```

### 3. Fotoğrafları ekle
`assets/` klasörü içine şu yapıyla koy:
```
assets/
  2025/
    ANA KATEGORİ ADI/
      ÜRÜN ADI RENK/
        1.jpg   ← kapak fotoğrafı
        2.jpg
        3.jpg
        ...
```

### 4. Manifest oluştur
```powershell
PowerShell -ExecutionPolicy Bypass -File "scripts\build_manifest.ps1"
```

### 5. GitHub'a push et
```bash
git add -A
git commit -m "Ilk yukleme"
git push origin main
```

GitHub Pages **Settings → Pages → Source: GitHub Actions** seçili olsun.

---

## 📁 Dosya Yapısı

| Dosya | Açıklama |
|-------|----------|
| `index.html` | Ana sayfa |
| `app.js` | Tüm uygulama mantığı |
| `styles.css` | Stiller |
| `scripts/build_manifest.ps1` | Klasör yapısından manifest oluşturur |
| `scripts/manifest.json` | Ürün listesi (otomatik üretilir) |
| `.github/workflows/deploy.yml` | GitHub Pages otomatik deploy |

---

## ✨ Özellikler
- 📂 Kategori bazlı gezinme
- 🖼️ Lightbox (tam ekran fotoğraf görüntüleme)
- 🛒 Listeye Ekle + adet girişi
- 📱 WhatsApp'a liste gönderme
- 🔍 Arama
- 📲 Mobil uyumlu
