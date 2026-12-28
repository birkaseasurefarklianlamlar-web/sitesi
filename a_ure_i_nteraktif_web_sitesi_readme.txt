AŞURE — İnteraktif Web Sitesi
================================

Bu proje, aşurenin kültürel hikayesini, malzemelerini ve topluluk/paylaşım geleneğini görsel sahneler, etkileşimli katmanlar ve özel tipografiyle anlatan tek sayfalık statik bir web sitesidir.

1. PROJE YAPISI
---------------
sondur-2-4-2-3-4-2/
├── index.html          # Tüm sayfa yapısı, stiller ve etkileşim kodları (tek dosya)
├── README.txt          # Bu dokümantasyon dosyası
└── assets/             # Görseller ve özel yazı tipleri
    ├── fonts/          # Gotham, Gotham Narrow, Gotham Extra Narrow ve Gotham Rounded font ailesi (.otf / .ttf)
    ├── *.png           # İllüstrasyonlar, malzemeler, haritalar, kapı/kazan/kase katmanları ve arka planlar

2. NASIL ÇALIŞTIRILIR?
----------------------
Bu proje herhangi bir kurulum, paket yöneticisi (npm vb.) veya derleme (build) adımı gerektirmez.

Yöntem A (En Hızlı):
- ZIP arşivini bir klasöre çıkartın.
- `index.html` dosyasına çift tıklayarak modern bir tarayıcıda (Chrome, Safari, Firefox, Edge) açın.

Yöntem B (Önerilen — Yerel Sunucu ile):
Fontların ve görsellerin tüm tarayıcılarda sorunsuz yüklenmesi için basit bir yerel sunucu ile açabilirsiniz:
- VS Code kullanıyorsanız "Live Server" eklentisi ile `index.html` dosyasını çalıştırın.
- Terminal üzerinden:
  python3 -m http.server 8000
  komutunu proje klasöründe çalıştırıp tarayıcıda `http://localhost:8000` adresine gidin.

3. İÇERİK VE VARLIK (ASSETS) ÖZETİ
----------------------------------
- Arayüz & Hikaye Öğeleri: Kapı animasyonları (`door-closed-clean.png`, `door-open.png`), kazan ve duman katmanları (`kazan-only.png`, `duman-2.png`, `kazan-son-sayfa.png`, `kazan-kapak-son-sayfa.png`, `kazan-kasik-son-sayfa.png`), başlık ve el illüstrasyonları (`asure-title.png`, `hand-asure.png`, `eller.png`).
- Malzeme Görselleri: Buğday, nohut, fasulye, incir, kayısı, nar, üzüm, hurma, badem, fındık, ceviz, çam fıstığı, yıldız anason ve diğer malzemeler (`assets/*.png`).
- Sahneler & Haritalar: Topluluk ve paylaşım sahneleri (`topluluk-*.png`, `mutfak-arkaplan.png`, `kamusal.png`, `dergah.png`, `evler.png`, `nuhun-gemisi.png`), harita katmanları (`harita.png`, `harita-golgesiz.png`, `haritaa.png`) ve kase görselleri (`bowl-1.png`–`bowl-8.png`, `kase1_2.png`–`kase5_2.png`).
- Tipografi: `assets/fonts/` klasöründe yerel olarak barındırılan Gotham font ailesi (Regular, Book, Medium, Bold, Light, Thin, ExtraLight, Black, Ultra ve Narrow/Rounded/Italic varyasyonları).

4. NOTLAR
---------
- Klasör yapısını bozmayın: `index.html` dosyası görsellere ve fontlara `assets/` yolu üzerinden erişir. Dosyaları taşırken tüm klasörü birlikte taşıyın.
- Arşiv içinde macOS tarafından otomatik oluşturulan `__MACOSX/` klasörü ve `._*` dosyaları projeye dahil değildir; isterseniz silebilirsiniz.
- Harici bir veritabanı veya arka uç (backend) bağlantısı yoktur; çevrimdışı (offline) olarak da çalışır.