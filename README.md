# Doğu Çelik — Çelik Konstrüksiyon İmalat Montaj

Alan adı: https://celikkonstruksiyonimalatmontaj.com.tr

## Çalıştırma (Windows / PowerShell)

Node.js 22 önerilir. ZIP'i çıkarıp proje klasöründe:

```powershell
npm install
npm run dev
```

Tarayıcı: http://127.0.0.1:4173

Hazır `dist` klasörüyle npm bağımlılığı kurmadan da `npm run preview` çalışır. Sunucuyu Ctrl+C ile kapatın. `npm run build` tüm sayfaları yeniden üretir; `npm run check` bağlantıları, başlıkları, canonical, JSON-LD ve görselleri kontrol eder.

## Mimari
- `src/content.mjs`: marka/iletişim, hizmet, rehber, bölge ve SEO içerikleri.
- `src/components.mjs`: React createElement uyumlu bileşen ağacı.
- `scripts/build.mjs`: React 19 `renderToStaticMarkup` ile her URL'ye HTML; paketler yoksa çevrimdışı statik çıktı desteği.
- `public/`: CSS, logo, favicon, küçük etkileşim betiği ve web için iyileştirilmiş gerçek medya.
- `dist/`: 24 indekslenebilir sayfa, 404 ve tüm yayın dosyaları. İstemci tarafında React yüklemek gerekmez.
- `.github/workflows/pages.yml`: GitHub Pages Actions dağıtımı; React bağımlılığını kurup React ile üretim yapar.

## Yayınlama
1. GitHub reposuna kaynak dosyaları gönderin. Settings > Pages > Source: GitHub Actions.
2. Özel alan adını Settings > Pages altında tanımlayın. Domain sağlayıcınızda GitHub Pages için gereken DNS kayıtlarını güncel GitHub dokümantasyonuna göre ayarlayın. HTTPS etkinleşince Enforce HTTPS'i açın.
3. Yayın sonrası Search Console'da alan adını doğrulayın, `sitemap.xml` gönderin. Canlı Lighthouse, Rich Results Test, URL denetimi, telefon/WhatsApp ve Google Haritalar konumunu doğrulayın.

## Yayın öncesi müşteri kontrolü
- Doğu Çelik, önceki projeler ve yetkili soyadına göre seçilen görünen marka; resmi ticari unvan doğrulanmadı.
- Hizmetlerin kapsamı, çalışma bölgeleri, izin/belge ve referanslar müşteri tarafından onaylanmalı. Gerçek olmayan yorum, deneyim yılı, proje sayısı veya garanti yazılmadı. İstanbul dışı talepler uygunluk görüşmesine bağlandı. 81 benzer şehir sayfası oluşturulmadı.
- Adres kullanıcı tarafından sağlandı. Google Haritalar adres sorgusu tıklanınca yüklenir; bina numarası pin konumu bağımsız teyit edilmedi.
- Teklif formu sunucuya veri yazmaz; WhatsApp mesajı oluşturur. Harici platformda mesaj gönderimini kullanıcı yapar. Gizlilik metnini gerçek veri işleme şartları ve şirket unvanıyla kontrol edin.
- İki gerçek fotoğrafın tonları iyileştirildi; kısa video yeniden kodlandı ve ses kanalı tamamen çıkarıldı. Diğer iki video kullanılmadı. Gerçek proje adı, metrajı veya konumu uydurulmadı.
- Bu ortamda npm kayıt deposu erişimi engellendi. Paketli dist, çevrimdışı dışa aktarıcıyla oluşturuldu; gerçek React 19 SSR derlemesi ve canlı Lighthouse puanı burada doğrulanamadı. Chromium'da yerel içerik üzerinden 1440px ve 390px ana sayfa/iletişim yerleşimi, mobil menü ve harita iframe oluşturma denendi. Dış hizmetlere canlı bağlantı doğrulanmadı.
- SEO: benzersiz meta, canonical, sayfa başlıkları, sitemap, robots, LocalBusiness, Service ve BreadcrumbList. Bunlar taranabilirlik için altyapıdır; sıralama garantisi vermez.

Google SEO kılavuzu: https://developers.google.com/search/docs/fundamentals/seo-starter-guide
