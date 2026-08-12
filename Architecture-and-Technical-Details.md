# 🏗️ Mimari ve Teknik Detaylar / Architecture & Technical Details

> **Son Güncelleme / Last Updated:** `12.08.2026`  
> **İlgili Sürüm / Target Version:** `v1.0.1+`  

---

## 🇹🇷 Türkçe Teknik Dokümantasyon

### 1. Teknoloji Yığını (Tech Stack)
- **Framework:** .NET 8.0 WPF (Windows Presentation Foundation)
- **Dil:** C# 12.0
- **Derleme Modeli:** Self-Contained, Single-File (Bağımsız tek dosya exe)
- **P/Invoke / Win32 API'leri:** User32.dll, Gdi32.dll, Kernel32.dll, Psapi.dll

---

### 2. Çekirdek Servisler Mimarisi

```mermaid
graph TD
    A[WindowMessageSink - HWND Hook] -->|WM_CLIPBOARDUPDATE| B[ClipboardMonitor]
    A -->|WM_HOTKEY| C[HotkeyManager]
    B -->|SHA-256 Check| D[HistoryManager]
    B -->|File Backup| E[FileCacheManager]
    D -->|Persistence| F[history.json]
    E -->|Disk Purge| G[AppData Local Cache]
```

#### A. `WindowMessageSink` (Merkezi HWND Mesaj Havuzu)
Tek bir `HwndSource` hook üzerinden Windows'un `WM_CLIPBOARDUPDATE (0x031D)` ve `WM_HOTKEY (0x0312)` mesajlarını yakalar ve ilgili servislere dağıtır. Çift hook açılmasını ve performans kayıplarını engeller.

#### B. `ClipboardMonitor` (5 Aşamalı Master Görsel Çözücü)
Pano içeriğini hatasız okumak için 5 kademeli yedekli okuma pipeline'ı çalıştırır:
1. WPF `Clipboard.GetImage()`
2. `PNG` Bellek Akışı (MemoryStream)
3. Windows Forms `Forms.Clipboard.GetImage()` (COM/OLE DIB Köprüsü)
4. Win32 GDI `CF_BITMAP` `CreateBitmapSourceFromHBitmap`
5. Win32 Ham `CF_DIB` / `CF_DIBV5` bellek başlığı dönüşümü (14-byte `BITMAPFILEHEADER` inşası).

Pano kilitleme (`CLIPBRD_E_CANT_OPEN`) hatalarına karşı WPF UI Dispatcher üzerinde **5 kademeli üstel bekleme döngüsü** (15ms, 100ms, 200ms, 350ms, 500ms) kullanır.

#### C. `HistoryManager` (SHA-256 Hash Mükerrer Önleme)
Kopyalanan her ögenin SHA-256 hash değerini hesaplar. Panoda aynı içerik varsa mükerrer öge oluşturmaz ve disk/RAM tasarrufu sağlar. Öğe silindiğinde `ItemRemoved` olayı tetiklenerek önbelleklenen diske yazılmış dosyalar otomatik temizlenir.

---

## 🇬🇧 English Architecture Documentation

### 1. Technology Stack
- **Framework:** .NET 8.0 WPF (Windows Presentation Foundation)
- **Language:** C# 12.0
- **Publish Mode:** Self-Contained, Single-File Executable
- **Native APIs:** User32.dll, Gdi32.dll, Kernel32.dll, Psapi.dll

---

### 2. Core Subsystems

- **`WindowMessageSink`**: Handles `WM_CLIPBOARDUPDATE` and `WM_HOTKEY` via a unified HWND hook.
- **`ClipboardMonitor`**: Implements a 5-stage master image decoder for raw Win32 `CF_BITMAP` / `CF_DIB` memory handles alongside STA Dispatcher retries.
- **`HistoryManager`**: Computes SHA-256 hashes to enforce strict content deduplication and triggers garbage collection purges for deleted files.
