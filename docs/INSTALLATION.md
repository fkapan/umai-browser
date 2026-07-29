# UMAI Browser Kurulum Rehberi

Link : https://upload.detera.net/u3qOdLfH

## Sistem Gereksinimleri

Önerilen temel ortam:

- Windows 10 veya Windows 11
- 64-bit işletim sistemi
- Güncel ekran kartı sürücüleri
- Yeterli boş disk alanı
- Yerel yapay zekâ kullanılacaksa modele uygun RAM ve GPU/VRAM

Kesin gereksinimler sürüme göre değişebilir.

## Kurulum Dosyasını İndirme

1. GitHub repository sayfasını açın.
2. **Releases** bölümüne girin.
3. En güncel beta sürümünü seçin.
4. `UMAI-Browser-Setup-<version>.exe` dosyasını indirin.

## Dosya Bütünlüğünü Doğrulama

Release sayfasında SHA-256 değeri yayımlanmışsa PowerShell ile doğrulayabilirsiniz:

```powershell
Get-FileHash .\UMAI-Browser-Setup-0.1.0-beta.exe -Algorithm SHA256
```

Çıktıdaki hash değerini release notunda yayımlanan değerle karşılaştırın.

## Kurulum

1. Kurulum dosyasını çalıştırın.
2. Windows SmartScreen uyarısı görülürse uygulamanın release kaynağını ve dosya bütünlüğünü doğrulayın.
3. Kurulum konumunu seçin.
4. Kurulumu tamamlayın.
5. UMAI Browser'ı Başlat menüsünden veya masaüstü kısayolundan açın.

## SmartScreen Uyarısı

Kod imzalama sertifikası bulunmayan beta uygulamalarında Windows SmartScreen uyarısı görülebilir.

Bu uyarı tek başına dosyanın zararlı olduğunu kanıtlamaz; ancak kullanıcı release kaynağını ve SHA-256 değerini doğrulamalıdır.

## Yerel Yapay Zekâ Kullanımı

Yerel AI modelinin kurulumu kullanılan modele ve donanıma göre değişebilir.

Dikkat edilmesi gerekenler:

- Model dosya boyutu
- RAM
- GPU VRAM
- Sürücü uyumluluğu
- Model lisansı
- Kurumun bilgi güvenliği politikaları

## Kaldırma

UMAI Browser Windows Ayarlar > Uygulamalar bölümünden kaldırılabilir.

Uygulama kaldırıldıktan sonra kullanıcı verisi veya ayar klasörleri kalabilir. Bunları silmeden önce gerekli verilerin yedeğini alın.

## Destek

Kurulum sorunları için:

[UMAI Browser Issues](https://github.com/fkapan/umai-browser/issues)
