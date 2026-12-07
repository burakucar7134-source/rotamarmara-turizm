# RotaMarmara Turizm — Kurumsal Tur Sitesi

<p align="center">
  <img src="tourism-website-template.jpg" alt="RotaMarmara Turizm proje görseli" width="900">
</p>

RotaMarmara Turizm için geliştirilen; yurt içi turlar, yurt dışı rotalar, özel turlar, kurumsal organizasyonlar, vize danışmanlığı ve tur ön rezervasyonu özelliklerini içeren responsive web projesidir. Proje, HTML/CSS/Bootstrap tabanlı statik bir turizm sitesi olarak tasarlanmıştır.

> **Demo:** GitHub Pages için `Settings > Pages > Deploy from a branch` seçeneğiyle `main` branch'i yayınlanabilir.

## İçindekiler

- [Proje Özeti](#proje-özeti)
- [Özellikler](#özellikler)
- [Sayfa Listesi](#sayfa-listesi)
- [Teknolojiler](#teknolojiler)
- [Görsel ve Mimari Diyagramları](#görsel-ve-mimari-diyagramları)
- [Kurulum](#kurulum)
- [Proje Yapısı](#proje-yapısı)
- [Genel Proje Gereksinimleri](#genel-proje-gereksinimleri)
- [Katkıda Bulunma](#katkıda-bulunma)
- [Lisans](#lisans)

## Proje Özeti

RotaMarmara Turizm; Kocaeli ve Marmara Bölgesi odaklı olarak kültür, doğa, gemi ve vizesiz yurt dışı tur hizmetleri sunan bir seyahat acentesi örneği olarak hazırlanmıştır.

Öne çıkan işlevler:

- Yurt içi ve yurt dışı tur katalogları
- Tur detay sayfaları
- Ön rezervasyon formu
- Hızlı tur arama alanı
- Duyuru ve kampanya yönetimi için arayüz sayfaları
- Kurumsal, müşteri ilişkileri ve vize birimi tanıtımları
- İletişim, misyon-vizyon ve istatistik sayfaları
- Mobil, tablet ve masaüstü uyumlu responsive yapı

## Özellikler

### Kullanıcı Arayüzü

- Bootstrap 5 uyumlu responsive tasarım
- Ana sayfa tur vitrini ve slider alanı
- Tur, paket, destinasyon ve rehber kartları
- Duyuru açılır pencereleri (modal)
- Misafir yorumları ve kampanya bölümü
- E-bülten kayıt alanı
- Bootstrap ve Font Awesome ikon desteği
- Owl Carousel, Lightbox ve Bootstrap bileşenleri

### Turizm İçeriği

- Kapadokya kültür turu
- Büyük Balkanlar Ekspres turu
- Doğu Karadeniz ve yayla turu
- GAP ve Mezopotamya rotaları
- Gemi/cruise ve özel tur seçenekleri
- Vize ve pasaport danışmanlığı
- Kurumsal organizasyon ve MICE hizmetleri

### Form ve Etkileşim

- Tur ön kayıt formu
- Katılımcı sayısı ve kalkış noktası seçimi
- Hızlı tur arama
- E-posta abonelik alanı
- İletişim ve öneri formu alanları

> Formlar mevcut sürümde statik arayüz örnekleridir; gerçek rezervasyon, veri saklama veya bildirim sistemi için backend/API entegrasyonu gerekir.

## Sayfa Listesi

| Sayfa | Açıklama |
|---|---|
| `index.html` | Ana sayfa, öne çıkan turlar, rezervasyon ve duyurular |
| `hakkimizda.html` | Kurumsal hakkında bilgileri |
| `misyon-vizyon.html` | Misyon, vizyon ve değerler |
| `yurt-ici-turlar.html` | Yurt içi kültür ve doğa turları |
| `yurt-disi-turlar.html` | Vizesiz ve yurt dışı tur seçenekleri |
| `ozel-turlar.html` | Gemi, doğa ve özel organizasyonlar |
| `tur-detay.html` | Seçilen tur için detay sayfası |
| `birim-vize.html` | Vize ve pasaport danışmanlık birimi |
| `birim-kurumsal.html` | Kurumsal organizasyon birimi |
| `birim-musteri.html` | Müşteri ilişkileri ve rehberlik birimi |
| `istatistikler.html` | Kurumsal istatistikler |
| `duyurular.html` | Kampanya ve duyurular |
| `iletisim.html` | İletişim ve konum bilgileri |
| `gallery.html` | Görsel galeri |
| `about.html` | İngilizce şablon sayfası |
| `404.html` | Bulunamayan sayfa şablonu |

## Teknolojiler

- HTML5
- CSS3
- Bootstrap 5
- JavaScript
- jQuery
- Bootstrap Icons
- Font Awesome
- Owl Carousel
- Lightbox
- Google Fonts

## Görsel ve Mimari Diyagramları

### 1. Kullanıcı Akışı

```mermaid
flowchart LR
    A[Ziyaretçi] --> B[Ana Sayfa]
    B --> C{Hizmet Seçimi}
    C --> D[Yurt İçi Turlar]
    C --> E[Yurt Dışı Turlar]
    C --> F[Özel Turlar]
    C --> G[Vize / Kurumsal Birimler]
    D --> H[Tur Detay]
    E --> H
    F --> H
    H --> I[Ön Rezervasyon]
    I --> J[Bilgi Talebi Oluşturma]
    J --> K[Danışman Bilgilendirmesi]
```

### 2. Sistem Mimari Yapısı

```mermaid
flowchart TD
    Browser[Tarayıcı] --> HTML[HTML Sayfaları]
    Browser --> Bootstrap[Bootstrap / CSS]
    Browser --> JS[JavaScript / jQuery]
    JS --> Carousel[Slider ve Carousel]
    JS --> Modal[Duyuru Modalları]
    JS --> Form[Arama ve Rezervasyon Formları]
    HTML --> Assets[img / lib / css / dosyalar]
    Form -. Backend yok .-> FutureAPI[Gelecek API/Veritabanı]
```

### 3. Sayfa İlişki Haritası

```mermaid
graph TD
    index[index.html] --> about[hakkimizda.html]
    index --> mission[misyon-vizyon.html]
    index --> domestic[yurt-ici-turlar.html]
    index --> abroad[yurt-disi-turlar.html]
    index --> special[ozel-turlar.html]
    domestic --> detail[tur-detay.html]
    abroad --> detail
    special --> detail
    detail --> booking[Ön Rezervasyon]
    index --> stats[istatistikler.html]
    index --> news[duyurular.html]
    index --> contact[iletisim.html]
```

## Kurulum

Bu proje herhangi bir paket yöneticisi veya derleme işlemi gerektirmeden çalışır.

### Seçenek 1 — Doğrudan Açma

1. Depoyu klonlayın:

```bash
git clone https://github.com/burakucar7134-source/rotamarmara-turizm.git
```

2. Proje klasörüne girin:

```bash
cd rotamarmara-turizm
```

3. `index.html` dosyasını bir tarayıcıda açın.

### Seçenek 2 — VS Code Live Server

1. VS Code içinde **Live Server** uzantısını yükleyin.
2. `index.html` dosyasına sağ tıklayın.
3. **Open with Live Server** seçeneğini çalıştırın.

### Seçenek 3 — Python HTTP Sunucusu

```bash
python -m http.server 5500
```

Tarayıcıdan `http://localhost:5500` adresine gidin.

## Proje Yapısı

```text
rotamarmara-turizm/
├── index.html                  # Ana sayfa
├── hakkimizda.html             # Hakkımızda
├── misyon-vizyon.html          # Misyon / vizyon
├── yurt-ici-turlar.html        # Yurt içi tur kataloğu
├── yurt-disi-turlar.html       # Yurt dışı tur kataloğu
├── ozel-turlar.html            # Özel tur kataloğu
├── tur-detay.html              # Tur detay sayfası
├── birim-vize.html             # Vize birimi
├── birim-kurumsal.html         # Kurumsal birim
├── birim-musteri.html          # Müşteri ilişkileri
├── istatistikler.html          # İstatistikler
├── duyurular.html              # Duyurular
├── iletisim.html               # İletişim
├── css/                        # Bootstrap ve özel stil dosyaları
├── js/                         # JavaScript dosyaları
├── img/                        # Görseller
├── lib/                        # Owl Carousel, Lightbox vb. kütüphaneler
├── dosyalar/                   # Kampanya ve belge PDF'leri
├── tourism-website-template.jpg # Proje önizleme görseli
└── README.md
```

## Genel Proje Gereksinimleri

Bu README, projenin aşağıdaki değerlendirme beklentilerini karşılamasına yardımcı olmayı hedefler:

- Mobil ve masaüstü uyumlu kullanıcı arayüzü
- Anlaşılır menü, gezinme ve sayfa hiyerarşisi
- Tur, destinasyon, paket ve birim içerikleri
- Geliştirilmiş rezervasyon ve iletişim form alanları
- Görsel zenginlik ve carousel/slayt bileşenleri
- Kurumsal kimlik ve Marka tutarlılığı
- Genel, servis, kullanım ve lisans bilgilerinin belgelenmesi
- Kullanıcı akışı ve sistem mimarisinin diyagramlarla anlatılması
- Gelecek geliştirmeler için backend entegrasyonu hazırlığı

### Önerilen Geliştirmeler

- Gerçek rezervasyon backend'inin eklenmesi
- Veritabanı ile tur ve kampanya yönetimi
- Yönetici panelinin işlevsel hale getirilmesi
- Kullanıcı oturumu ve yetkilendirme
- İletişim/veri doğrulama ve KVKK onayı
- Gerçek Google Maps ve iletişim bilgilerinin kullanılması
- SEO meta etiketlerinin tüm sayfalara eklenmesi
- Altı tamamlanan sayfalarda Türkçe dil tutarlılığı
- Formlar için e-posta veya API entegrasyonu

## Katkıda Bulunma

1. Bu depoyu fork edin.
2. Yeni bir özellik dalı oluşturun:

```bash
git checkout -b feature/yeni-ozellik
```

3. Değişikliklerinizi commit edin:

```bash
git commit -m "Yeni özellik eklendi"
```

4. Dalınızı GitHub'a gönderin:

```bash
git push origin feature/yeni-ozellik
```

5. Pull Request açın.

## Lisans

Bu proje, HTML Codex Travela turizm şablonunu temel almaktadır. Şablon lisans bilgileri için `LICENSE.txt` ve `READ-ME.txt` dosyalarını inceleyebilirsiniz.

---

**RotaMarmara Turizm** · Marmara'dan Dünyaya Güvenli Seyahat
