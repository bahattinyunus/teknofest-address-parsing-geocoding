<!-- TEKNOFEST-README-HEADER: v1 -->
<a id="ust"></a>

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/banner-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="./docs/assets/banner-light.svg" />
  <img alt="🚀 TEKNOFEST 2025 - Yapay Zeka Destekli Adres Çözümleme banner" src="./docs/assets/banner-dark.svg" width="100%" />
</picture>

<h1>🚀 TEKNOFEST 2025 - Yapay Zeka Destekli Adres Çözümleme</h1>

<p><strong>TEKNOFEST 2026 için geliştirilen açık mühendislik projesi.</strong></p>

<p>
  <img src="https://img.shields.io/badge/TEKNOFEST-2026-E30A17?style=for-the-badge&logo=rocket&logoColor=white" alt="TEKNOFEST 2026" />
  <img src="https://img.shields.io/badge/README-TECHNICAL-0B192C?style=for-the-badge" alt="Technical README" />
  <a href="https://github.com/bahattinyunus/teknofest-address-parsing-geocoding/commits/main"><img src="https://img.shields.io/github/last-commit/bahattinyunus/teknofest-address-parsing-geocoding?style=for-the-badge&color=06B6D4&label=SON%20COMMIT" alt="Son commit" /></a>
</p>

<p>
  <a href="#proje-ozeti"><strong>Özet</strong></a> •
  <a href="#mimari-ve-teknik-kapsam"><strong>Mimari</strong></a> •
  <a href="#dogrulama-ve-metrikler"><strong>Metrikler</strong></a> •
  <a href="#kurulum-ve-calistirma"><strong>Kurulum</strong></a> •
  <a href="#guvenli-kullanim"><strong>Güvenlik</strong></a>
</p>

</div>

---

<a id="proje-ozeti"></a>
## Proje Özeti

> [!IMPORTANT]
> **Yarışma bağlamı:** TEKNOFEST 2026
> **Depo:** [`bahattinyunus/teknofest-address-parsing-geocoding`](https://github.com/bahattinyunus/teknofest-address-parsing-geocoding)
> **Kapsam:** Bu README, teknik hakemin ilk incelemesinde projenin amacı, çalıştırılabilirliği ve doğrulama durumunu hızlıca değerlendirebilmesi için standardize edilmiştir.

**Yarışma İçin En Kapsamlı Başlangıç Rehberi, Araç Kiti ve Strateji Haritası**.

> **Kaynak içerik:** Aşağıdaki özgün dokümantasyon, proje ayrıntılarının asıl kaynağıdır. Bu üst bölüm yalnızca ortak TEKNOFEST sunum standardını sağlar; proje metrikleri ve iddiaları mevcut içerikteki kanıtlarla birlikte değerlendirilmelidir.

<a id="mimari-ve-teknik-kapsam"></a>
## Mimari ve Teknik Kapsam

Bu depodaki modüller, çalışma akışları ve sistem sınırları için aşağıdaki özgün README bölümlerine bakın. Yeni teknik iddialar eklenmemiş; proje sahibinin mevcut dokümantasyonu korunmuştur.

```mermaid
flowchart LR
    A[Veri / Sensör / Girdi] --> B[İşleme ve Karar Katmanı]
    B --> C[Çıktı / Kontrol / Görselleştirme]
    C --> D[Loglama ve Doğrulama]
    D -. geri besleme .-> B
    classDef input fill:#0B192C,stroke:#06B6D4,color:#F8FAFC
    classDef core fill:#1E293B,stroke:#E30A17,color:#F8FAFC
    classDef output fill:#0F172A,stroke:#10B981,color:#F8FAFC
    class A input
    class B core
    class C,D output
```

<a id="dogrulama-ve-metrikler"></a>
## Doğrulama ve Metrikler

> [!NOTE]
> Metrik değerleri, test koşulları veya saha sonuçları bu otomatik üst bölümde uydurulmamıştır. Projeye özgü ölçümler aşağıdaki özgün dokümantasyonda mevcutsa oradan alınmalıdır; yoksa gerçek test sonuçlarıyla güncellenmelidir.

| Kontrol alanı | Beklenen kanıt | Durum |
| :--- | :--- | :---: |
| Kurulum | Bağımlılıklar ve çalıştırma komutu | README aşağıda |
| Test / simülasyon | Tekrarlanabilir test veya demo adımı | Projeye göre |
| Performans | Donanım, veri seti ve ölçüm yöntemiyle birlikte metrik | Projeye göre |
| Güvenilirlik | Hata senaryosu, log ve geri kazanım davranışı | Projeye göre |

<a id="kurulum-ve-calistirma"></a>
## Kurulum ve Çalıştırma

Projenin gerçek kurulum, kullanım ve test komutları özgün README içeriğinde aşağıda korunmuştur. Donanım veya hareketli aktüatör içeren projelerde ilk denemeleri simülasyon, kuru çalışma veya güvenli test düzeneğinde yapın.

<a id="guvenli-kullanim"></a>
## Güvenli Kullanım

> [!WARNING]
> Uçuş, roket, sualtı, otonom araç, yüksek gerilim, tıbbi veya siber güvenlik bağlamındaki bileşenleri yalnızca yetkili ekip, uygun test ortamı ve ilgili mevzuata uygun prosedürlerle çalıştırın. Gerçek sistemde denemeden önce simülasyon/kuru çalışma ve geri dönüş planı kullanın.

---

<!-- TEKNOFEST-REPOSITORY-NAME:START -->
> **Canonical repository:** `teknofest-adres-cozumleme-yolbul`
<!-- TEKNOFEST-REPOSITORY-NAME:END -->




# 🚀 TEKNOFEST 2025 - Yapay Zeka Destekli Adres Çözümleme

<div align="center">

![TEKNOFEST Banner](assets/banner.png)

## 🏆 Hepsiburada & Teknofest Adres Çözümleme Hackathonu

[![Python](https://img.shields.io/badge/Python-3.8%2B-blue?style=for-the-badge&logo=python&logoColor=white)](https://www.python.org/)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)
[![PRs Welcome](https://img.shields.io/badge/PRs-Welcome-brightgreen?style=for-the-badge&logo=github)](CONTRIBUTING.md)
[![Teknofest](https://img.shields.io/badge/Teknofest-2025-red?style=for-the-badge&logo=rocket)](https://www.teknofest.org/)
[![Durum](https://img.shields.io/badge/Durum-Aktif-success?style=for-the-badge)]()

**Yarışma İçin En Kapsamlı Başlangıç Rehberi, Araç Kiti ve Strateji Haritası**

[📜 Şartnameyi Oku](docs/) •
[🗺️ Yol Haritası](yol2.md) •
[🛠️ Araçlar](#-araçlar-ve-teknolojiler) •
[🤝 Katkıda Bulun](CONTRIBUTING.md)

</div>

---

## 🌟 Proje Hakkında

Bu repository, **TEKNOFEST 2025** kapsamında düzenlenen Adres Çözümleme Yarışması'na katılacak ekiplere **süper güç** kazandırmak için hazılanmıştır! 🚀

Adres verileriyle boğuşurken kaybolmayın! Burada, karmaşık adres metinlerini yapılandırılmış, temiz ve koordinatlı verilere dönüştürmek için ihtiyacınız olan her şeyi bulacaksınız.

> **💡 Vizyonumuz:** Türkiye'deki adres veri kaliliği problemini en son teknoloji AI modelleriyle çözmek!

---

## 📂 İçerik Vitrini

| Dosya / Klasör | Açıklama |
| :--- | :--- |
| **[`docs/`](docs/)** | 📄 Yarışma şartnamesi ve resmi kurallar burada. |
| **[`yolharitası.md`](yolharitası.md)** | 🧭 Başlangıç seviyesi strateji ve görev dağılımı. |
| **[`yol2.md`](yol2.md)** | 🧠 **MASTER CLASS:** İleri seviye teknik pipeline ve mimari tasarım. |
| **[`1_usaddress/`](1_usaddress/)** | 🧩 Python tabanlı örnek bir adres ayrıştırma modülü. |

---

## ⚡ Hızlı Başlangıç

Projenin yol haritasını takip ederek sıfırdan zirveye çıkabilirsiniz:

1.  **Analiz Et**: `yolharitası.md` dosyasını ekibinizle inceleyin.
2.  **Planla**: `yol2.md` dosyasındaki pipeline mimarisini baz alarak kendi çözümünüzü kurgulayın.
3.  **Geliştir**: Aşağıdaki araçları kullanarak kodlamaya başlayın!

---

## 🛠️ Araçlar ve Teknolojiler

Bu yarışmada fark yaratmanızı sağlayacak açık kaynak cephaneliği:

### 🧹 Veri Temizleme & Normalizasyon
*   `libpostal` 🌍 - Adres parsing dünyasının ağır siklet şampiyonu.
*   `usaddress` 🇺🇸 - Öğretilebilir adres ayrıştırıcı (Repo içinde mevcut!).

### 🔍 Eşleştirme & Benzerlik (The Magic ✨)
*   `fuzzywuzzy` & `rapidfuzz` ⚡ - Kelime hatalarını affetmeyen benzerlik hesaplayıcılar.
*   `dedupe` 👯‍♀️ - Mükürrer kayıtları bulup tekilleştiren yapay zeka.

### 📍 Coğrafi Zeka (GIS)
*   `geopy` 🌐 - Adreslerinizi harita koordinatlarına dönüştürün.
*   `Nominatim` 🗺️ - OpenStreetMap gücüyle ücretsiz geocoding.

---

## 📈 Repo İstatistikleri

![Alt](https://repobeats.axiom.co/api/embed/3c734006c64993149d5870077c5703058852ab16.svg "Repobeats analytics image")

---

## <div align="center">🤝 Katkıda Bulunanlar</div>

Bu proje, açık kaynak topluluğunun gücüyle büyüyor. Siz de katkıda bulunun, isminiz burada parlasın! ✨

<div align="center">
  <a href="https://github.com/bahattinyunuscetin/ai_hackathon/graphs/contributors">
    <img src="https://contrib.rocks/image?repo=bahattinyunuscetin/ai_hackathon" />
  </a>
</div>

---

<div align="center">
  <b>TEKNOFEST 2025'te Başarılar Dileriz! 🚀</b><br>
  <sub>Created with ❤️ for the AI Community</sub>
</div>



<h3 align="center">TEKNOFEST Projesi</h3>

---

<!-- ARAT-DYNAMICS-BRAND -->
<div align="center">
<img src="./assets/teknofest-project-footer.svg" width="100%" alt="teknofest-adres-cozumleme-yolbul — TEKNOFEST Arat Dynamics" />
<br/>
<sub><a href="https://www.teknofest.org/"><strong>TEKNOFEST</strong></a> · <a href="https://github.com/ARAT-DYNAMICS"><strong>Arat Dynamics</strong></a> · <a href="https://github.com/bahattinyunus"><strong>Bahattin Yunus ÇETİN</strong></a> · <a href="#readme">↑ Başa Dön</a></sub>
</div>
<!-- /ARAT-DYNAMICS-BRAND -->
