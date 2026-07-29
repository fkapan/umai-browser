# Gizlilik ve Yerel Veri İşleme

## Genel İlke

UMAI Browser, **yerel-öncelikli (local-first)** kullanım yaklaşımıyla geliştirilmektedir.

Uyumlu bir yerel yapay zekâ modeli kullanıldığında teknik içerikler kullanıcının kendi bilgisayarında işlenebilir.

## İşlenebilecek İçerikler

Kullanıcı tercihlerine ve kullanılan özelliklere bağlı olarak aşağıdaki içerikler uygulamada işlenebilir:

- Teknik notlar
- Log dosyaları
- Hata çıktıları
- Dokümanlar
- Yerel çalışma geçmişi
- Yapılandırma bilgileri

## Bulut Servisleri

Yerel yapay zekâ modeli kullanımı, içeriğin harici bir AI sağlayıcısına gönderilmesini gerektirmeyebilir.

İleride isteğe bağlı bir harici servis veya API entegrasyonu sunulursa:

- Yerel ve bulut kullanımı açıkça ayrılmalıdır.
- Kullanıcı onayı olmadan veri gönderilmemelidir.
- İlgili sağlayıcının gizlilik koşulları ayrıca geçerli olabilir.

## Hassas Veriler

Aşağıdaki bilgileri uygulamaya eklemeden önce kurum politikalarınızı kontrol edin:

- Parolalar
- API tokenları
- Özel anahtarlar
- Kubeconfig ve erişim dosyaları
- Müşteri bilgileri
- Kişisel veriler
- Gizli veya sınıflandırılmış dokümanlar

Yerel işleme, tek başına tüm güvenlik risklerini ortadan kaldırmaz. Cihaz güvenliği, disk şifreleme, kullanıcı yetkileri ve işletim sistemi güvenliği de önemlidir.

## Telemetri

Public beta sürümünde telemetri kullanılıyorsa bunun ürün içinde ve sürüm notlarında açıkça belirtilmesi gerekir. Telemetri kullanılmıyorsa uygulama bu durumu kullanıcıya doğru şekilde göstermelidir.

## Veri Silme

Yerel verilerin silinmesi veya uygulamanın kaldırılması sırasında geride kalabilecek kullanıcı verileri, ilgili sürümün dokümantasyonuna göre kontrol edilmelidir.

## İletişim

Gizlilik veya veri işleme hakkında sorular için:

- [github.com/fkapan](https://github.com/fkapan)
- [UMAI Browser Issues](https://github.com/fkapan/umai-browser/issues)

Hassas bilgi içeren bildirimleri public Issue olarak paylaşmayın.
