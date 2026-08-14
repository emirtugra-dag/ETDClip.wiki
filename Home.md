# 🚀 ETDClip Wiki & Kullanım Belgeleri

Welcome to the official documentation and wiki for **ETDClip** — the modern, high-performance, transparent Clipboard Manager for Windows 10 & Windows 11.

> **Son Güncelleme / Last Updated:** `14.08.2026`  
> **Mevcut Sürüm / Current Version:** `v1.0.2 (Kararlı Sürüm / Stable)`  
> **Geliştirici / Author:** Emir Tuğra Dağ  

---

## 📌 Hızlı Gezinti / Quick Navigation

| Sayfa / Page | Açıklama (TR) | Description (EN) |
| :--- | :--- | :--- |
| 📖 **[Kullanım Kılavuzu](User-Guide)** | Kısayol kullanımı, pano geçmişi, önbellekleme ve ayarlar | Hotkeys, clipboard history, file caching & settings |
| 💻 **[Kurulum ve Gereksinimler](Installation-and-Requirements)** | İndirme, kurulum adımları ve sistem gereksinimleri | Download, setup instructions & system requirements |
| 🛡️ **[Yasal Haklar, Gizlilik ve Telif](Legal-Privacy-and-Trademark)** | Bağımsız geliştirici bildirimi, gizlilik, lisans ve telif korumaları | Independent developer notice, privacy, license & trademark |
| 🏗️ **[Mimari ve Teknik Detaylar](Architecture-and-Technical-Details)** | .NET 8 WPF mimarisi, Win32 P/Invoke kancaları ve algoritmalar | .NET 8 WPF architecture, Win32 P/Invoke & algorithms |
| ❓ **[SSS ve Sorun Giderme](Troubleshooting-and-FAQ)** | Sıkça sorulan sorular ve sorun giderme rehberi | Frequently asked questions & troubleshooting guide |

---

<p align="center">
  <img src="https://raw.githubusercontent.com/emirtugra-dag/ETDClip/main/Assets/screenshots/main_dark.png" alt="Dark Mode" width="31%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/emirtugra-dag/ETDClip/main/Assets/screenshots/main_light.png" alt="Light Mode" width="31%" />
  &nbsp;
  <img src="https://raw.githubusercontent.com/emirtugra-dag/ETDClip/main/Assets/screenshots/settings.png" alt="Settings" width="31%" />
</p>

---

## 🇹🇷 Türkçe Özet

**ETDClip**, Windows için geliştirilmiş şeffaf ve modern arayüze, her zaman en üstte (Topmost) konumlandırmaya, akıllı mükerrer kopyalama korumasına, silinmeye karşı gelişmiş dosya önbellekleme sistemine ve aşırı düşük bellek kullanımına (**~15 MB RAM, %0 CPU**) sahip bağımsız bir pano yöneticisidir.

### Temel Öne Çıkanlar
- **Her Zaman En Üstte (Topmost)**: Diğer tüm pencerelerin üzerinde konumlanır, Alt+V ile anında açılır ve kapanır.
- **Şeffaf ve Modern Arayüz**: Yarı şeffaf paneller ve `Segoe MDL2 Assets` vektör ikonları.
- **Akıllı Hash Mükerrer Önleme**: SHA-256 algoritmasıyla birebir aynı metin, görsel veya dosya gruplarını mükerrer olarak geçmişe eklemez.
- **Gelişmiş Görsel Yakalama (5 Aşamalı Çözücü)**: Windows ekran alıntısı araçlarının (Lightshot, Snipping Tool, ShareX vb.) ham Win32 `CF_BITMAP` ve `CF_DIB` formatlarını %100 doğrulukla yakalar.
- **Özelleştirilebilir Kısayol**: Varsayılan `Alt+V` kısayolu veya dilediğiniz tuş kombinasyonu.
- **Dosya Güvencesi**: 1 GB'a kadar olan dosyaları diske önbellekleyerek orijinal dosya silinse bile kurtarma imkanı sunar.

---

## 🇬🇧 English Summary

**ETDClip** is a high-performance, transparent and modern Clipboard Manager for Windows designed for simplicity, smart deduplication, offline privacy, and ultra-low background memory footprint (**~15 MB RAM, 0% CPU**).

### Core Features
- **Always on Top (Topmost)**: Stays reliably on top of all windows and seamlessly toggles with Alt+V.
- **Transparent & Modern UI**: Translucent slate panels with `Segoe MDL2 Assets` vector icons.
- **SHA-256 Hash Deduplication**: Ignores identical text, image, or file entries to prevent clutter.
- **5-Stage Master Image Decoder**: Captures raw Win32 `CF_BITMAP` and `CF_DIB` screenshots from external capture tools (Lightshot, Snipping Tool, ShareX, etc.).
- **Customizable Hotkey**: Toggle window anytime using default `Alt+V` or your custom combination.
- **File Loss Protection**: Caches files up to 1024 MB to disk so items can be reclaimed even if deleted from their original locations.

---

📥 **[ETDClipSetup.exe İndir (v1.0.2)](https://github.com/emirtugra-dag/ETDClip/releases/download/v1.0.2/ETDClipSetup.exe)**
