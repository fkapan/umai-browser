# UMAI Browser

Download : https://upload.detera.net/u3qOdLfH

**UMAI Browser**, teknik ekiplerin günlük araştırma, inceleme, troubleshooting ve bilgi yönetimi çalışmalarını daha düzenli ve verimli hale getirmek amacıyla geliştirilen, **yerel-öncelikli (local-first) yapay zekâ destekli bir Windows masaüstü uygulamasıdır**.

> **Durum:** Beta  
> **Dağıtım modeli:** Kapalı kaynak / kurulum paketi  
> **Platform:** Windows 
> **Geliştirici:** Furkan Kapan


<img width="1437" height="972" alt="resim" src="https://github.com/user-attachments/assets/6af4f938-f101-4104-bcdc-7d46f720bd7e" />

## Genel Bakış

UMAI Browser; teknik araştırmaların, log ve hata çıktılarının, notların, dokümanların ve sık kullanılan çalışma akışlarının tek bir masaüstü arayüzü üzerinden yönetilebilmesini hedefler.

Uygulama özellikle aşağıdaki kullanım alanları düşünülerek geliştirilmektedir:

- Teknik araştırma ve dokümantasyon
- Log ve hata çıktılarının incelenmesi
- Yerel yapay zekâ modelleriyle çalışma
- Sistem ve uygulama sorunlarının değerlendirilmesi
- Teknik notların ve çalışma geçmişinin düzenlenmesi
- Günlük mühendislik iş akışlarının tek noktada toplanması

## Yerel Yapay Zekâ ve Bilgi Güvenliği

UMAI Browser, uyumlu bir **yerel yapay zekâ modeli** ile kullanıldığında verilerin kullanıcının kendi bilgisayarında işlenmesine imkân sağlayabilir.

Bu yaklaşım özellikle aşağıdaki içerikler açısından önemli avantajlar sunar:

- Kurum içi teknik dokümanlar
- Uygulama ve sistem logları
- Altyapı bilgileri
- Hata çıktıları
- İç prosedür ve çalışma notları

Yerel kullanım; verilerin harici bir yapay zekâ hizmetine gönderilmemesi bakımından **gizlilik, bilgi güvenliği ve pratik kullanım** avantajı sağlayabilir.

> Kullanım öncesinde kurumunuzun bilgi güvenliği, veri sınıflandırma ve yazılım kullanım politikalarını dikkate almanız önerilir.

## Kullanılan Teknolojiler

UMAI Browser aşağıdaki teknolojiler kullanılarak geliştirilmiştir:

- Electron
- React
- TypeScript
- Vite
- Tailwind CSS

UMAI Browser; Google Chrome, Mozilla Firefox veya başka bir hazır tarayıcı ürününün değiştirilmiş dağıtımı ya da fork'u değildir. Uygulamanın arayüzü, masaüstü çalışma akışları ve özellikleri proje için özel olarak geliştirilmiştir.

Teknik doğruluk açısından Electron, uygulama içeriğini görüntülemek için kendi bünyesinde **Chromium tabanlı bir render motoru** kullanır. Ancak UMAI Browser, son kullanıcıya sunulan Chrome/Firefox benzeri hazır bir tarayıcının yeniden paketlenmiş sürümü değildir.

## Beta Sürümü Hakkında

UMAI Browser şu anda **beta aşamasındadır**.

Bu nedenle:

- Bazı özellikler henüz tamamlanmamış olabilir.
- Arayüz ve çalışma akışları zaman içinde değişebilir.
- Beklenmeyen hatalarla karşılaşılabilir.
- Performans ve uyumluluk iyileştirmeleri devam etmektedir.

Geri bildirimler, hata bildirimleri ve kullanım önerileri ürünün geliştirilmesine katkı sağlar.

## Kurulum

Kurulum paketi GitHub deposunun **Releases** bölümünden yayımlanır.

1. En güncel beta sürümünü Releases bölümünden indirin.
2. `UMAI-Browser-Setup-<version>.exe` dosyasını çalıştırın.
3. Kurulum adımlarını tamamlayın.
4. Windows SmartScreen uyarısı görülürse dosya bütünlüğünü ve release kaynağını doğrulayın.

Ayrıntılı bilgi için [Kurulum Rehberi](docs/INSTALLATION.md) belgesine bakın.

## Kaynak Kod ve İletişim

UMAI Browser'ın kaynak kodu bu public depoda yayımlanmamaktadır.

Aşağıdaki konular için proje sahibi **Furkan Kapan** ile iletişime geçebilirsiniz:

- Kaynak kod erişim talepleri
- Kurumsal kullanım ve lisanslama
- İş birliği ve geliştirme önerileri
- Teknik değerlendirme
- Güvenlik incelemesi
- Özel kurulum veya entegrasyon talepleri

İletişim:

- GitHub profili: [github.com/fkapan](https://github.com/fkapan)
- Repository Issues: [UMAI Browser Issues](https://github.com/fkapan/umai-browser/issues)

> Hassas güvenlik bildirimlerini herkese açık Issue olarak paylaşmayın. Güvenlik süreci için [SECURITY.md](SECURITY.md) belgesini inceleyin.

## Kaynak Kod Durumu

Bu depo aşağıdaki amaçlarla kullanılmaktadır:

- Kurulum paketlerinin yayımlanması
- Sürüm notlarının paylaşılması
- Dokümantasyon
- Hata bildirimi
- Geri bildirim ve özellik talepleri
- Ürün güncellemeleri

Bu depo bir açık kaynak kod deposu değildir.

## Lisans ve Kullanım

UMAI Browser kapalı kaynak bir beta üründür. Açıkça yazılı izin verilmediği sürece uygulamanın yeniden dağıtılması, tersine mühendisliği, değiştirilmesi veya ticari olarak kullanılması yetkilendirilmiş sayılmaz.

Ayrıntılar için [NOTICE.md](NOTICE.md) belgesine bakın.

## Belgeler

- [Kurulum Rehberi](docs/INSTALLATION.md)
- [Gizlilik ve Yerel Veri İşleme](PRIVACY.md)
- [Güvenlik Politikası](SECURITY.md)
- [Değişiklik Geçmişi](CHANGELOG.md)
- [Destek ve İletişim](SUPPORT.md)
- [Beta Sürüm Notları](RELEASE_NOTES_v0.1.0-beta.md)

---

**UMAI Browser — Local-first AI-powered desktop workspace for technical research, log analysis and engineering productivity.**
