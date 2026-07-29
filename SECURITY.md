# Güvenlik Politikası
Virus Total : 62392f83e498c69e4b442196bed14b1b7fd7df4fcda8a582ce183f51e66ba7c5
## Desteklenen Sürümler

UMAI Browser şu anda beta aşamasındadır. Güvenlik düzeltmeleri öncelikli olarak en güncel beta sürümüne uygulanır.

| Sürüm | Destek |
|---|---|
| En güncel beta | Destekleniyor |
| Eski beta sürümleri | Sınırlı |
| Geliştirme sürümleri | Garanti edilmez |

## Güvenlik Açığı Bildirme

Güvenlik açığı veya hassas bir sorun tespit ettiyseniz bunu herkese açık GitHub Issue içinde ayrıntılı olarak paylaşmayın.

Proje sahibi Furkan Kapan ile GitHub üzerinden iletişime geçerek özel bir iletişim kanalı talep edin:

- [github.com/fkapan](https://github.com/fkapan)

İlk bildirimde hassas ayrıntıları yazmadan aşağıdaki bilgileri paylaşabilirsiniz:

- Etkilenen UMAI Browser sürümü
- İşletim sistemi sürümü
- Sorunun genel kategorisi
- Sorunun tekrarlanabilir olup olmadığı
- Özel iletişim talebi

## Kapsam

Güvenlik değerlendirmesinde özellikle şu alanlar önemlidir:

- Yerel dosya erişimi
- Electron güvenlik sınırları
- Yapay zekâ modeli bağlantıları
- Harici ağ istekleri
- Güncelleme ve kurulum paketi bütünlüğü
- Kullanıcı verilerinin saklanması
- Credential veya token sızıntısı
- Dependency güvenlik açıkları

## Kurulum Paketi Doğrulama

Release ile birlikte SHA-256 özeti yayımlanmışsa dosyanın bütünlüğünü doğrulayın.

PowerShell örneği:

```powershell
Get-FileHash .\UMAI-Browser-Setup-0.1.0-beta.exe -Algorithm SHA256
```

Çıktıyı release sayfasındaki SHA-256 değeriyle karşılaştırın.

## Sorumlu Açıklama

Güvenlik bildirimlerinin makul bir inceleme süresi tanınarak sorumlu biçimde paylaşılması rica edilir.
