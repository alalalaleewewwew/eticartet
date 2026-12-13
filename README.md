# Ödev: E-Ticaret Sistemi Yazılım Mimarisi Tasarımı

> Bu bir ödev şablonudur. Ödevi **yapay zekâ kullanmadan**, kendi başınıza yapmanız beklenir.

Bu çalışmada **kod yazmanız gerekmiyor**. Sistemin hangi parçalardan oluşacağını ve bu parçaların nasıl iletişim kuracağını tasarlayacaksınız.

## Repo Yapısı

```
.
├── README.md                 -> Ödev tanımı (bu dosya)
├── RAPOR.md                  -> Doldurmanız gereken rapor
└── docs/
    ├── uml-sinif-diyagrami.png   -> UML sınıf diyagramınız
    └── akis-diyagrami.png        -> Sipariş süreci akış diyagramınız
```

## Problem

Bir e-ticaret platformunun temel işlevlerini yerine getirebilecek bir yazılım mimarisi tasarlayın.

## Sistem Gereksinimleri

- Kullanıcı kaydı ve kullanıcı bilgileri
- Ürün listeleme
- Ürün stok takibi
- Sepete ürün ekleme ve çıkarma
- Sipariş oluşturma
- Sipariş toplamının hesaplanması
- Sipariş durumunun takip edilmesi

## Tasarım Görevi

Sistemde bulunması gereken sınıfları kendiniz belirleyin. Başlangıç için şu sınıfları değerlendirebilirsiniz:

`User`, `Product`, `Cart`, `CartItem`, `Order`, `Payment`

### Cevaplanacak Sorular

1. Bir ürün ile sepet arasında nasıl bir ilişki olmalıdır?
2. Sepet neden doğrudan kullanıcı sınıfının içerisinde tutulmak zorunda değildir?
3. Sipariş oluşturulduğunda hangi bilgiler saklanmalıdır?
4. Stok kontrolü hangi bileşenin sorumluluğunda olmalıdır?
5. Ödeme işlemleri neden ayrı bir sınıfta tasarlanabilir?
6. Bir ürünün fiyatı değiştiğinde geçmiş siparişlerin fiyatı etkilenmeli midir?

## Sizden İstenenler (Teslim)

1. UML sınıf diyagramı. (`docs/uml-sinif-diyagrami.png`)
2. Sınıfların özellikleri ve metotları. (`RAPOR.md`)
3. Sınıflar arasındaki ilişkilerin açıklaması. (`RAPOR.md`)
4. Kullanıcının ürün seçmesinden sipariş oluşturmasına kadar olan sürecin akış diyagramı. (`docs/akis-diyagrami.png`)
5. Yukarıdaki soruların cevapları. (`RAPOR.md`)

## Ek Görev (Opsiyonel)

Sisteme **indirim kuponu** özelliği eklemek isteseniz hangi sınıfı veya sınıfları değiştirirdiniz?

Bu repoyu kendi hesabınıza kopyalayın, çalışmanızı commit'leyip sistemin belirttiği şekilde teslim edin.
