# 📖 ETDClip Kullanım Kılavuzu / User Guide

> **Son Güncelleme / Last Updated:** `12.08.2026`  
> **İlgili Sürüm / Target Version:** `v1.0.1+`  

---

## 🇹🇷 Türkçe Kullanım Rehberi

### 1. Uygulamayı Başlatma ve Pencereyi Açma
ETDClip çalıştırıldığında doğrudan arka planda sistem tepsisine (System Tray / Sağ Alt Köşe) yerleşir.
- **Global Kısayol (Hotkey):** Klavyenizden `Alt + V` tuşlarına bastığınızda pencere anında fare imlecinin veya ekranın ortasında açılır. Aynı kısayola tekrar bastığınızda pencere gizlenir.
- **Sözleşmeli Tepsi İkonu:** Sağ alt köşedeki ETDClip simgesine çift tıklayarak veya sağ tıklayıp **"ETDClip'i Aç"** seçeneğini seçerek pencereyi görüntüleyebilirsiniz.

---

### 2. Pano Geçmişi Yönetimi
Pano geçmişi maksimum **50 öğeye** kadar saklanır (Ayarlar panelinden değiştirilebilir):
- **Öğeyi Tekrar Kopyalama:** Geçmişteki herhangi bir kartın üzerine tıkladığınızda veya **"Panoya Kopyala"** butonuna bastığınızda ilgili içerik panoya aktarılır ve bildirim gösterilir.
- **Sabitleme (Pinning):** Önemli şifreleri, adresleri veya metinleri kartın üzerindeki **Sabitle (İğne)** simgesine basarak sabitleyebilirsiniz. Sabitlenmiş öğeler geçmiş temizlendiğinde veya kapasite dolduğunda **asla silinmez**.
- **Filtreleme ve Arama:** Üst kısımdaki sekmelerden `Tümü`, `Metin`, `Resim`, `Dosya` ve `Sabitlenenler` arasında filtreleme yapabilir, arama çubuğunu kullanarak geçmişte anında arama gerçekleştirebilirsiniz.

---

### 3. Akıllı SHA-256 Hash Mükerrer Engelleme
ETDClip, panoya kopyaladığınız verilerin SHA-256 hash değerlerini hesaplar:
- Birebir aynı metin, aynı resim veya aynı dosya grubu tekrar kopyalandığında geçmişte gereksiz kalabalık ve mükerrer kayıt oluşturulmaz.
- Veri pano geçmişinde zaten mevcutsa tekrar eklenmez, sistem kaynağı ve disk alanı korunur.

---

### 4. Dosya Önbellekleme (File Caching)
Orijinal konumundan silinen veya taşınan dosyaları kaybetmemeniz için gelişmiş bir önbellek motoru mevcuttur:
- **Otomatik Önbellekleme:** Ayarlar panelinde belirlenen MB limitinden (varsayılan 100 MB, maksimum 1024 MB / 1 GB) küçük dosyalar otomatik olarak uygulamanın yerel klasörüne yedeklenir.
- **Otomatik Temizleme (Garbage Collection):** Pano geçmişinden bir dosya öğesini sildiğinizde, diske kopyalanmış yedek dosyalar anında silinerek disk şişmesi engellenir.

---

### 5. Ayarlar Paneli
Pencerenin sağ üst köşesindeki **Ayarlar (Çark)** simgesine tıklayarak:
- **Kısayol Değiştirme:** "Tuş Kaydet" butonuna basıp istediğiniz klavye kombinasyonunu basarak kaydedebilirsiniz.
- **Tema Seçimi:** `Sistem Varsayılanı`, `Koyu Tema` veya `Açık Tema` arasında geçiş yapabilirsiniz. Sistem modu seçildiğinde Windows tema değişimleri anında uygulamaya yansır.
- **Dil Seçimi:** `Türkçe` veya `English` dillerini anında değiştirebilirsiniz.

---

## 🇬🇧 English User Manual

### 1. Launching & Showing the Window
When ETDClip starts, it runs silently in the background via the Windows System Tray (Bottom-Right Corner).
- **Global Hotkey:** Press `Alt + V` anywhere in Windows to open or hide the window.
- **System Tray:** Double-click the tray icon or right-click and select **"Open ETDClip"**.

---

### 2. Managing History
Retains up to **50 items** (configurable in settings):
- **Re-copying:** Click on any history card or press the Copy icon to place that item back onto your Windows Clipboard.
- **Pinning Items:** Click the Pin icon to lock important snippets, passwords, or images. Pinned items are **never deleted** during history clears or capacity rotation.
- **Filtering & Search:** Use the top tabs (`All`, `Text`, `Images`, `Files`, `Pinned`) and live search bar to quickly locate past clips.

---

### 3. SHA-256 Content Deduplication
ETDClip computes SHA-256 hashes for all copied content:
- Copying identical text, images, or file sets will not create redundant duplicate entries in history.

---

### 4. Smart File Caching
Prevents data loss if source files are deleted or moved:
- Files smaller than the user-defined limit (up to 1024 MB / 1 GB) are backed up locally.
- When an item is removed from history, its cached disk files are immediately purged.
