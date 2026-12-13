# Rapor

**Ad Soyad:**Muhammed Doruk Karataş
**Numara:**93

# E-Ticaret Platformu Yazılım Mimarisi Tasarımı – Rapor
 
Bu belge, bir e-ticaret platformunun temel işlevlerini yerine getirecek yazılım mimarisinin **tasarımını** içerir. Çalışan bir uygulama kodu yoktur. Amaç, sistemin hangi sınıflardan oluşacağını ve bu sınıfların birbiriyle nasıl iletişim kuracağını göstermektir.
 
> Diyagramlar [Mermaid](https://mermaid.js.org/) ile yazılmıştır ve GitHub üzerinde doğrudan görüntülenir.
 
## İçindekiler
 
1. [Sistem gereksinimleri](#1-sistem-gereksinimleri)
2. [UML sınıf diyagramı](#2-uml-sınıf-diyagramı)
3. [Sınıfların özellikleri ve metotları](#3-sınıfların-özellikleri-ve-metotları)
4. [Sınıflar arasındaki ilişkiler](#4-sınıflar-arasındaki-ilişkiler)
5. [Tasarım sorularının cevapları](#5-tasarım-sorularının-cevapları)
6. [Sepetten siparişe akış diyagramı](#6-sepetten-siparişe-akış-diyagramı)
7. [Ek görev: indirim kuponu](#7-ek-görev-indirim-kuponu)
 
---
 
## 1. Sistem gereksinimleri
 
- Kullanıcı kaydı ve kullanıcı bilgileri
- Ürün listeleme
- Ürün stok takibi
- Sepete ürün ekleme ve çıkarma
- Sipariş oluşturma
- Sipariş toplamının hesaplanması
- Sipariş durumunun takip edilmesi
 
Başlangıç sınıfları (`Kullanici`, `Urun`, `Sepet`, `SepetKalemi`, `Siparis`, `Odeme`) korunmuş, bunlara üç sınıf eklenmiştir:
 
- `SiparisKalemi`: satın alma anındaki ürün ve fiyat kaydını tutar.
- `SiparisDurumu`: sipariş yaşam döngüsünü gösteren sabit listedir (enum).
- `SiparisServisi`: sepetten siparişe geçişi yöneten koordinatör sınıftır.
 
> Not: Diyagramlarda sınıf ve alan adları, Mermaid ile uyumluluk için Türkçe karakter içermeyen biçimde yazılmıştır (ör. `Kullanici`, `Siparis`, `Odeme`).
 
---
 
## 2. UML sınıf diyagramı
 
```mermaid
classDiagram
direction TB
 
class Kullanici {
  -int id
  -String adSoyad
  -String eposta
  -String sifreHash
  -List~Adres~ adresler
  +kayitOl() void
  +girisYap() bool
  +profilGuncelle() void
}
 
class Urun {
  -int id
  -String ad
  -String aciklama
  -Decimal fiyat
  -int stokMiktari
  -bool aktif
  +stokVarMi(adet) bool
  +stokDus(adet) void
  +stokArtir(adet) void
  +fiyatDegistir(yeniFiyat) void
}
 
class Sepet {
  -int id
  -int kullaniciId
  -List~SepetKalemi~ kalemler
  +urunEkle(urunId, adet) void
  +urunCikar(urunId) void
  +toplamHesapla() Decimal
  +temizle() void
}
 
class SepetKalemi {
  -int urunId
  -int adet
  +araToplam() Decimal
}
 
class Siparis {
  -int id
  -int kullaniciId
  -List~SiparisKalemi~ kalemler
  -Adres teslimatAdresi
  -Decimal toplamTutar
  -SiparisDurumu durum
  -DateTime olusturmaZamani
  +toplamHesapla() Decimal
  +durumGuncelle(durum) void
  +iptalEt() void
}
 
class SiparisKalemi {
  -int urunId
  -String urunAdi
  -Decimal birimFiyat
  -int adet
  +araToplam() Decimal
}
 
class Odeme {
  -int id
  -int siparisId
  -Decimal tutar
  -String yontem
  -String durum
  -String islemNo
  +isle() bool
  +iadeEt() bool
}
 
class SiparisDurumu {
  <<enumeration>>
  ODEME_BEKLIYOR
  ODENDI
  HAZIRLANIYOR
  KARGODA
  TESLIM_EDILDI
  IPTAL_EDILDI
}
 
class SiparisServisi {
  +siparisOlustur(kullanici, sepet) Siparis
  +siparisIptalEt(siparisId) void
}
 
Kullanici "1" --> "0..1" Sepet : sahiptir
Kullanici "1" --> "0..*" Siparis : verir
Sepet "1" *-- "0..*" SepetKalemi : içerir
SepetKalemi "0..*" --> "1" Urun : referans verir
Siparis "1" *-- "1..*" SiparisKalemi : içerir
SiparisKalemi ..> Urun : adı ve fiyatı kopyalar
Siparis "1" --> "0..*" Odeme : ödenir
Siparis --> SiparisDurumu : durum
SiparisServisi ..> Sepet : okur
SiparisServisi ..> Siparis : oluşturur
SiparisServisi ..> Urun : stok ayırır
```
 
---
 
## 3. Sınıfların özellikleri ve metotları
 
| Sınıf | Sorumluluğu | Önemli özellikler | Önemli metotlar |
|---|---|---|---|
| `Kullanici` | Kayıt, giriş, profil ve adres bilgileri | `id`, `adSoyad`, `eposta`, `sifreHash`, `adresler` | `kayitOl()`, `girisYap()`, `profilGuncelle()` |
| `Urun` | Ürün bilgisi, güncel fiyat ve stok | `id`, `ad`, `aciklama`, `fiyat`, `stokMiktari`, `aktif` | `stokVarMi()`, `stokDus()`, `stokArtir()`, `fiyatDegistir()` |
| `Sepet` | Henüz satın alınmamış seçimler (geçici veri) | `id`, `kullaniciId`, `kalemler` | `urunEkle()`, `urunCikar()`, `toplamHesapla()`, `temizle()` |
| `SepetKalemi` | Sepetteki tek bir ürün satırı | `urunId`, `adet` | `araToplam()` |
| `Siparis` | Satın almanın değiştirilemez kaydı | `id`, `kullaniciId`, `kalemler`, `teslimatAdresi`, `toplamTutar`, `durum`, `olusturmaZamani` | `toplamHesapla()`, `durumGuncelle()`, `iptalEt()` |
| `SiparisKalemi` | Satın alma anındaki ürün ve fiyat kopyası | `urunId`, `urunAdi`, `birimFiyat`, `adet` | `araToplam()` |
| `Odeme` | Bir ödeme denemesi ve sonucu | `id`, `siparisId`, `tutar`, `yontem`, `durum`, `islemNo` | `isle()`, `iadeEt()` |
| `SiparisDurumu` | Sipariş yaşam döngüsü (enum) | `ODEME_BEKLIYOR`, `ODENDI`, `HAZIRLANIYOR`, `KARGODA`, `TESLIM_EDILDI`, `IPTAL_EDILDI` | — |
| `SiparisServisi` | Sepetten siparişe geçişi tek işlem olarak yönetir | — | `siparisOlustur()`, `siparisIptalEt()` |
 
---
 
## 4. Sınıflar arasındaki ilişkiler
 
| İlişki | Tür | Açıklama |
|---|---|---|
| `Kullanici` → `Sepet` (1 – 0..1) | İlişki | Bir kullanıcının en fazla bir aktif sepeti olur. Sepet kullanıcıyı `kullaniciId` ile referans alır. |
| `Sepet` ◆— `SepetKalemi` | Kompozisyon | Sepet silinirse kalemleri de silinir. Kalem tek başına anlamsızdır. |
| `SepetKalemi` → `Urun` | İlişki | Kalem ürünü sahiplenmez, `urunId` ile ona bakar. Sepet silinince ürün silinmez. |
| `Kullanici` → `Siparis` (1 – 0..*) | İlişki | Bir kullanıcının birden çok siparişi olabilir. |
| `Siparis` ◆— `SiparisKalemi` | Kompozisyon | Sipariş kalemleri siparişle birlikte var olur. |
| `SiparisKalemi` ┈> `Urun` | Bağımlılık | Ürün adı ve fiyatı sipariş anında kopyalanır. Sonrasında ürüne bağlı kalınmaz. |
| `Siparis` → `Odeme` (1 – 0..*) | İlişki | Başarısız denemeler olabileceği için bir siparişin birden çok ödeme kaydı olabilir. |
| `Siparis` → `SiparisDurumu` | İlişki | Siparişin güncel durumu enum ile tutulur. |
| `SiparisServisi` ┈> `Sepet`, `Siparis`, `Urun` | Bağımlılık | Servis bu sınıfları kullanır ama hiçbirinin parçası değildir. |
 
---
 
## 5. Tasarım sorularının cevapları
 
### 5.1 Bir ürün ile sepet arasında nasıl bir ilişki olmalıdır?
 
Sepet ürünü doğrudan içermemelidir. İkisi arasında `SepetKalemi` bulunmalıdır. Bu sınıf, ürün ile sepet arasındaki çoktan çoğa ilişkiyi çözer. Kalem, ürüne `urunId` ile referans verir ve miktarı (`adet`) tutar. Böylece aynı ürün birçok sepette olabilir, bir sepet de birçok ürün içerebilir.
 
### 5.2 Sepet neden doğrudan kullanıcı sınıfının içinde tutulmak zorunda değildir?
 
- `Kullanici` kimlik ve profil bilgisini yönetir, alışveriş durumunu değil. Sepeti içine koymak tek sorumluluk ilkesini bozar.
- Sepet geçici ve sık değişen bir veridir. Kullanıcı bilgisi ise nadiren değişir. Yaşam döngüleri farklıdır.
- Üye olmayan ziyaretçilerin de sepeti olabilir (misafir sepeti). Sepet bağımsız olursa bu mümkündür.
- Sepet ayrı bir sınıf olunca kendi başına test edilebilir, farklı bir yerde saklanabilir (ör. Redis) ve kullanıcı sınıfı değişmeden evrilebilir.
 
### 5.3 Sipariş oluşturulduğunda hangi bilgiler saklanmalıdır?
 
- Sipariş numarası, kullanıcı referansı ve oluşturulma zamanı
- Teslimat adresinin bir kopyası (kullanıcı sonradan adresini değiştirse bile sipariş eski adresle kalmalıdır)
- Her kalem için ürün referansı, ürün adı, birim fiyat ve adet (`SiparisKalemi`)
- Hesaplanmış toplam tutar (varsa kargo ve indirim kalemleri ayrı)
- Sipariş durumu ve durum geçmişi (zaman damgalarıyla)
- Ödeme referansı
 
### 5.4 Stok kontrolü hangi bileşenin sorumluluğunda olmalıdır?
 
Kural `Urun` içinde olmalıdır, çünkü stok verisi ondadır. `stokVarMi(adet)` ve `stokDus(adet)` metotları, yetersiz stokta hata fırlatarak negatif stoku engeller.
 
Sepetten siparişe geçişi bir bütün olarak koordine eden bileşen ise `SiparisServisi` olmalıdır. Servis işlemi tek bir veritabanı transaction'ı içinde yürütmeli ve aynı anda iki kişinin son ürünü almasını (yarış durumu) kilitleme veya iyimser eşzamanlılık denetimiyle önlemelidir.
 
`Sepet` stoka karışmamalıdır. En fazla ekleme anında bilgilendirme amaçlı bir ön kontrol yapılabilir.
 
### 5.5 Ödeme işlemleri neden ayrı bir sınıfta tasarlanabilir?
 
- Ödeme, siparişten farklı bir yaşam döngüsüne sahiptir (başarılı, başarısız, iade).
- Bir siparişin birden çok ödeme denemesi olabilir.
- Ödeme yöntemi (kart, havale, cüzdan) değişse bile `Siparis` etkilenmez. Yeni bir yöntem eklemek için `Odeme` bir arayüz veya strateji ile genişletilebilir.
- Hassas finansal veri ayrı tutulur. Güvenlik, loglama ve denetim kuralları ayrı uygulanabilir.
 
### 5.6 Bir ürünün fiyatı değiştiğinde geçmiş siparişlerin fiyatı etkilenmeli midir?
 
**Hayır.** Sipariş, satın alma anında yapılmış bir sözleşmedir. Bu yüzden `SiparisKalemi` birim fiyatı ve ürün adını kopyalar (snapshot). `Urun.fiyat` yalnızca bundan sonraki siparişleri etkiler. Aksi halde faturalar, raporlar ve iadeler tutarsız olurdu.
 
Aynı mantıkla sepetteki fiyatlar kalıcı değildir. Sepet güncel fiyattan hesaplanır, fiyat sipariş anında sabitlenir.
 
---
 
## 6. Sepetten siparişe akış diyagramı
 
```mermaid
flowchart TD
    A(["Başla"]) --> B["Ürün seç, sepete ekle"]
    B --> C{"Stok yeterli mi?"}
    C -- Hayır --> X1["Uyarı: stok yetersiz"]
    C -- Evet --> D["Sepeti düzenle<br/>(ürün ekle / çıkar)"]
    D --> E["Adres seç, siparişi onayla"]
    E --> F{"Stok ayrılabildi mi?"}
    F -- Hayır --> X2["Sipariş reddedilir"]
    F -- Evet --> G["Sipariş oluştur<br/>fiyatları kopyala, toplamı hesapla<br/>durum: ODEME_BEKLIYOR"]
    G --> H{"Ödeme başarılı mı?"}
    H -- Hayır --> X3["Ödeme başarısız<br/>sipariş iptal, stok iade"]
    H -- Evet --> I["Durum: ODENDI<br/>sepeti boşalt"]
    I --> J(["Bitti"])
 
    style X1 fill:#fdecea,stroke:#c0392b
    style X2 fill:#fdecea,stroke:#c0392b
    style X3 fill:#fdecea,stroke:#c0392b
    style I fill:#e6f4ea,stroke:#2e7d32
```
 
`SiparisServisi.siparisOlustur()` aşağıdaki adımları **tek bir transaction** içinde yapar:
 
1. Stoğu ayırır (`Urun.stokDus`).
2. Her sepet kalemi için `SiparisKalemi` oluşturur ve fiyatı kopyalar.
3. `toplamHesapla()` ile toplamı hesaplar.
4. Siparişi `ODEME_BEKLIYOR` durumunda kaydeder.
5. Ödeme başarısız olursa ayrılan stoku geri verir (`Urun.stokArtir`).
 
Sipariş durumları şu sırayla ilerler:
 
```mermaid
stateDiagram-v2
    [*] --> ODEME_BEKLIYOR
    ODEME_BEKLIYOR --> ODENDI : ödeme başarılı
    ODEME_BEKLIYOR --> IPTAL_EDILDI : ödeme başarısız / iptal
    ODENDI --> HAZIRLANIYOR
    HAZIRLANIYOR --> KARGODA
    KARGODA --> TESLIM_EDILDI
    ODENDI --> IPTAL_EDILDI : teslimattan önce iptal
    HAZIRLANIYOR --> IPTAL_EDILDI : teslimattan önce iptal
    TESLIM_EDILDI --> [*]
    IPTAL_EDILDI --> [*]
```
 
---
 
## 7. Ek görev: indirim kuponu
 
Yeni bir **`Kupon`** sınıfı eklenir. Mevcut sınıflarda yapılacak değişiklikler:
 
| Sınıf | Değişiklik |
|---|---|
| `Kupon` (yeni) | `kod`, `indirimTuru`, `indirimDegeri`, `gecerlilikBitis`, `minimumTutar`, `kullanimLimiti`, `kullanilanAdet`. Metotlar: `gecerliMi(sepet)`, `indirimHesapla(tutar)` |
| `Sepet` | `uygulananKupon` alanı ve `kuponUygula()` / `kuponKaldir()` metotları eklenir. `toplamHesapla()` indirimi hesaba katar, böylece kullanıcı sepette indirimli tutarı görür. |
| `Siparis` | `kuponKodu`, `indirimTutari` ve indirimsiz `araToplam` alanları eklenir. `toplamHesapla()` indirimi düşer. İndirim siparişe **kopyalanır**, böylece kupon kuralları sonradan değişse bile geçmiş siparişin tutarı sabit kalır. |
| `SiparisServisi` | Sipariş anında kuponu yeniden doğrular ve `kullanilanAdet` değerini artırır. Sipariş iptal edilirse kullanım hakkını geri verir. |
 
`Urun`, `SepetKalemi`, `Kullanici` ve `Odeme` **değişmez**. Ödeme zaten `Siparis.toplamTutar` üzerinden çalıştığı için indirimli tutarı otomatik olarak tahsil eder.
 
Farklı indirim türleri (yüzde, sabit tutar, kargo bedava) gerekirse `Kupon` bir arayüz yapılıp her tür için ayrı bir alt sınıf yazılabilir (strateji deseni).
 
```mermaid
classDiagram
class Kupon {
  -String kod
  -String indirimTuru
  -Decimal indirimDegeri
  -Date gecerlilikBitis
  -Decimal minimumTutar
  -int kullanimLimiti
  -int kullanilanAdet
  +gecerliMi(sepet) bool
  +indirimHesapla(tutar) Decimal
}
class Sepet {
  -Kupon uygulananKupon
  +kuponUygula(kod) void
  +kuponKaldir() void
}
class Siparis {
  -String kuponKodu
  -Decimal indirimTutari
  -Decimal araToplam
}
class SiparisServisi {
  +siparisOlustur(kullanici, sepet) Siparis
}
Sepet "0..*" --> "0..1" Kupon : uygular
SiparisServisi ..> Kupon : doğrular ve sayaç artırır
SiparisServisi ..> Siparis : indirimi kopyalar
```
 

