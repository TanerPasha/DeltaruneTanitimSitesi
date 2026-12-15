# Deltarune Tanıtım Sitesi

Toby Fox tarafından geliştirilen **Deltarune** rol yapma oyununu tanıtan, yalnızca **HTML5** ve **CSS3** kullanılarak hazırlanmış çok sayfalı web sitesi.

- **Hazırlayan:** Taner Yektaş
- **Ders / Ödev:** Web Teknolojileri Dönem Ödevi (Seçenek A – Bireysel)
- **Kullanılan Teknolojiler:** HTML5, CSS3 (JavaScript kullanılmamıştır)

---

## Sayfalar

1. **`index.html` (Ana Sayfa):** Karşılama (hero) alanı, oyunun genel tanıtımı, öne çıkan 3 özellik kartı ve oyun künye tablosu.
2. **`bolumler.html` (Hikâye ve Bölümler):** Light World / Dark World açıklaması, yayımlanmış bölümlerin (Bölüm 1–5) özetleri, JS'siz açılıp kapanan spoiler kutuları (`<details>`) ve çıkış tarihleri tablosu.
3. **`karakterler.html` (Karakterler):** Ana Kadro, Dark World Karakterleri ve Light World Karakterleri olmak üzere 13 karakterin piksel sprite'ları ve tanıtım kartları.
4. **`iletisim.html` (İletişim):** HTML5 doğrulamalı hayran ve iletişim formu ile resmî bağlantıların yer aldığı yan bilgi kutusu.

---

## Klasör Yapısı

```text
DeltaruneTanitimSitesi/
├── index.html
├── bolumler.html
├── karakterler.html
├── iletisim.html
├── css/
│   └── style.css          # Tüm sayfalar için ortak CSS stilleri
├── fonts/                 # OFL lisanslı yerel fontlar (@font-face)
│   ├── PixelifySans.ttf
│   ├── PixelifySans-OFL.txt
│   ├── IBMPlexMono-Regular.ttf
│   ├── IBMPlexMono-Bold.ttf
│   └── IBMPlexMono-OFL.txt
├── img/
│   ├── bolumler/          # Oyun içi ekran görüntüleri
│   ├── karakterler/       # Karakter sprite görselleri
│   └── ui/                # Logo, key-art ve SOUL kalbi
└── README.md
```

---

## Nasıl Çalıştırılır?

Proje statik HTML ve CSS dosyalarından oluşur; herhangi bir kurulum veya sunucu gerektirmez:

1. Depoyu bilgisayarınıza indirin veya klonlayın:
   ```bash
   git clone https://github.com/TanerPasha/DeltaruneTanitimSitesi.git
   ```
2. Klasör içindeki `index.html` dosyasını herhangi bir modern web tarayıcısında (Chrome, Firefox, Edge vb.) açın.

> **Form Notu:** İletişim sayfasındaki formda `action="#"` kullanılmıştır. Proje yalnızca istemci taraflı HTML5 ve CSS3 ile geliştirildiği için form verileri bir sunucuya gönderilmez; alan doğrulamaları tarayıcı tarafından yapılır.

---

## Görsel ve Font Kaynakları

- **Oyun Görselleri:** Logo, ana görsel (`key-art.png`) ve tanıtım ekran görüntüleri [deltarune.com](https://deltarune.com/) resmî sitesinden; karakter sprite'ları, SOUL ikonu ve Bölüm 4 ekran görüntüsü [Deltarune Wiki](https://deltarune.wiki/) üzerinden alınmıştır.
  - *Telif Hakkı:* Deltarune ve ilgili tüm görseller, karakterler ve isimler **Toby Fox**'a aittir. Bu proje yalnızca eğitim amaçlı hazırlanmıştır.
- **Yazı Tipleri:**
  - **Pixelify Sans** (SIL Open Font License 1.1) — Google Fonts
  - **IBM Plex Mono** (SIL Open Font License 1.1) — Google Fonts

---

## Yapay Zekâ Kullanım Notu

Bu projenin planlama, tasarım geliştirme, kod yazımı ve hata kontrolü süreçlerinde yapay zekâ araçlarından yardım alınmıştır. Tüm HTML ve CSS kodları ödev kurallarına uygun olarak sade, okunabilir ve açıklanabilir biçimde düzenlenmiştir.
