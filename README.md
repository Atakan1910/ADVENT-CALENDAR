# Aralık Takvimi (Advent Calendar) — Zaman Kilitli İnteraktif Web Uygulaması

31 günlük Aralık takvimi boyunca her gün belirlenen saatte (+03:00 saat dilimine göre) otomatik açılan animasyonlu zarf/lotus kartları ve **GitHub REST API** üzerinden durum güncelleyebilen yönetim paneli (`admin.html`) içeren etkileşimli web uygulaması.

**Canlı Demo:** [https://adventcalendar-smoky.vercel.app](https://adventcalendar-smoky.vercel.app)

---

## Öne Çıkan Özellikler

- **Saat Dilimi Duyarlı Zaman Kilidi:** Her günün içeriği belirlenen tarih ve saatte (+03:00) otomatik olarak erişime açılır; gelecek günler kilitli durumda kalır.
- **İstemci Tarafı Yönetim Paneli (`admin.html`):** Sunucu kurulumu gerektirmeden, yalnızca tarayıcı belleğinde saklanan GitHub Personal Access Token ile `status.json` dosyasını doğrudan GitHub Contents API üzerinden günceller.
- **Sıfır Bağımlılıklı & Mobil Öncelikli Tasarım:** Harici framework olmadan saf HTML5, CSS3 animasyonları, inline SVG ikonları ve mobil PWA meta etiketleriyle Vercel üzerinde yayınlanır.

## Teknoloji Yığını

- **HTML5**, **CSS3**, **Vanilla JavaScript**
- **GitHub Contents API** (`status.json` durum yönetimi)
- **Vercel** (Statik dağıtım)
