# ❓ Sıkça Sorulan Sorular ve Sorun Giderme / FAQ & Troubleshooting

> **Son Güncelleme / Last Updated:** `12.08.2026`  
> **İlgili Sürüm / Target Version:** `v1.0.1+`  

---

## 🇹🇷 Türkçe Sıkça Sorulan Sorular

### Q1: ETDClip internete veri gönderir mi?
**Cevap:** Kesinlikle hayır. ETDClip %100 çevrimdışı (offline) çalışacak şekilde tasarlanmıştır. Uygulama içerisinde hiçbir ağ (network), sunucu iletişimi veya telemetri kodu bulunmamaktadır.

### Q2: Bilgisayarımın performansını etkiler mi?
**Cevap:** Hayır. Uygulama boşta beklerken **0% CPU** tüketir ve sadece **~15 MB RAM** kullanır. Resim veya metin okuma işlemleri mikro-saniye seviyesinde tamamlanır.

### Q3: Kopyaladığım aynı metin neden tekrar eklenmiyor?
**Cevap:** ETDClip v1.0.1+ sürümünden itibaren SHA-256 içerik hash mükerrer önleme sistemi aktiftir. Pano geçmişinizde zaten var olan birebir aynı metin, görsel veya dosya grubu tekrar kopyalandığında lüzumsuz kalabalık oluşturmamak için tekrardan eklenmez.

### Q4: Orijinal bir dosyayı sildiğimde pano geçmişinden kopyalayabilir miyim?
**Cevap:** Evet! Belirlediğiniz boyuttan (varsayılan 100 MB, maksimum 1024 MB / 1 GB) küçük dosyalar otomatik olarak diske yedeklenir. Masaüstünüzdeki orijinal dosyayı silseniz bile ETDClip üzerinden tekrar kopyalayabilirsiniz.

### Q5: Windows SmartScreen uyarısı alırsam ne yapmalıyım?
**Cevap:** ETDClip executable dosyaları Authenticode dijital kod imzalama sertifikası ile imzalanmıştır. Windows yeni indirilen bağımsız uygulamalarda "Bilinmeyen Yayıncı" veya SmartScreen uyarısı gösterebilir. **"Daha fazla bilgi"** butonuna basarak **"Yine de çalıştır"** seçeneğiyle güvenle başlatabilirsiniz.

---

## 🇬🇧 English FAQ

### Q1: Does ETDClip send any data over the internet?
**Answer:** Absolutely not. ETDClip is 100% offline by design. It contains zero network calls, zero telemetry, and zero server communication code.

### Q2: Will it affect system performance or lag my PC?
**Answer:** No. ETDClip consumes **0% CPU** while idle and operates at **~15 MB RAM**.

### Q3: Why is identical copied text ignored?
**Answer:** Starting in v1.0.1, SHA-256 content deduplication is active. Copying content that already exists in your history will be skipped to prevent clutter.

### Q4: Can I recover files deleted from my desktop?
**Answer:** Yes! Files under the configured cache limit (up to 1024 MB) are backed up locally.
