# Şehit Öğretmen İzzet Yüksel Ortaokulu - Web Sitesi

Çekmeköy, İstanbul'da bulunan Şehit Öğretmen İzzet Yüksel Ortaokulu'nun resmi web sitesi.

## 📋 İçerik

- **Ana Sayfa**: Okul hakkında bilgi ve istatistikler
- **Haberler**: Son haberler ve duyurular
- **İletişim**: Adres, telefon ve e-posta bilgileri

## 🎨 Tasarım

- Modern ve responsive tasarım
- Mobil uyumlu
- Hızlı yükleme
- Kolay navigasyon

## 📁 Dosya Yapısı

```
okul-site/
├── index.html      # Ana HTML dosyası
├── style.css       # Stil dosyası
├── script.js       # JavaScript dosyası
└── README.md       # Bu dosya
```

## 🚀 Kullanım

### Yerel Olarak Çalıştırma

1. Dosyaları indir
2. `index.html` dosyasını tarayıcıda aç

### GitHub Pages'te Yayınlama

1. GitHub'da yeni bir repository oluştur
2. Dosyaları repository'ye yükle
3. Settings → Pages → Source: main branch seç
4. Sitene `https://kullaniciadi.github.io/okul-site` adresinden erişebilirsin

### Heroku/Render'de Yayınlama

Basit bir Node.js sunucusu ekleyebilirsin:

```bash
npm install express
```

`server.js` dosyası oluştur:

```javascript
const express = require('express');
const app = express();
const port = process.env.PORT || 3000;

app.use(express.static('.'));

app.listen(port, () => {
    console.log(`Server running on port ${port}`);
});
```

## 🎯 Özellikler

- ✅ Responsive Design
- ✅ Smooth Scroll
- ✅ Hover Animasyonları
- ✅ Mobil Menü Uyumlu
- ✅ SEO Friendly
- ✅ Hızlı Yükleme

## 📞 İletişim

**Telefon:** 0216 641 42 90  
**E-Posta:** info@izzetyukselortaokulu.edu.tr  
**Adres:** Mimar Sinan Mahallesi Selim Dede Caddesi No 43, Çekmeköy/İSTANBUL

## 📄 Lisans

© 2026 Şehit Öğretmen İzzet Yüksel Ortaokulu. Tüm Hakları Saklıdır.
