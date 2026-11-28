# RoseLimiter 2.0

![RoseLimiter](logo.png)

Windows 10 / 11 (x64) icin gercek zamanli uygulama bazli ag trafigi izleme, hiz sinirlama (WinDivert), kullanim gecmisi ve Windows Defender Guvenlik Duvari yoneticisi.

> Bu depo yalnizca derlenmis dagitim paketlerini (**GitHub Releases**) barindirir. Kaynak kodlari kapali tutulmaktadır.

## Indirme ve Kurulum

1. Sagdaki **Releases** bolumunden son surumun `RoseLimiter-v2.0.0-win-x64.zip` dosyasini indirin.
2. ZIP arsivini bir klasore cikartin (ornek: `C:\RoseLimiter`).
3. Ag trafigi izleme icin **[Npcap](https://npcap.com/#download)** kurulu olmalidir.
4. `RoseLimiter.exe` dosyasini **Yonetici olarak** calistirin ve Rosee hesabinizla giris yapin.

## Ozellikler

- **Canli Trafik Izleme:** Uygulama bazli anlik indirme/yukleme hizi, canli grafikler ve aktif baglanti tablosu.
- **Hiz Sinirlama:** WinDivert 2.2 tabanli cift yonlu (indirme + yukleme) uygulama bazli bant genisligi sinirlama.
- **Kullanim Gecmisi & Disk Yonetimi:** SQLite tabanli saatlik/gunluk kullanim raporlari, maksimum veritabani boyutu ve otomatik temizlik (7/30/90 gun).
- **Guvenlik Duvari:** Tek tikla uygulama bazli internet erisimi engelleme (Windows Defender Firewall).
- **Sistem Tepsisi & Otomatik Baslatma:** Arka planda calisma ve Windows acilisinda simge durumunda baslatma.

## Sistem Gereksinimleri

- Windows 10 veya Windows 11 (64-bit)
- [Npcap](https://npcap.com/#download)
- Yonetici (Administrator) yetkisi

> **Not:** Paket icindeki `WinDivert64.sys` surucusu ag paketlerini yonlendirdigi icin Windows Defender tarafindan uyari verebilir; kullanmak icin Windows Guvenligi uzerinden izin vermeniz gerekebilir. WinDivert LGPLv3 lisansina tabidir (`LICENSE-WinDivert.txt`).

## Lisans

Tum haklari saklidir — **Rose Cyber Security**.
