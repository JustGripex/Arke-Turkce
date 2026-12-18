<p align="center"><img src="crates/app/assets/brand/arke.svg" width="96" alt="Arke logosu"></p>

<h1 align="center">Arke Türkçe</h1>

<p align="center"><b>Windows için donmayan, hızlı dosya gezgini Arke, Türkçe arayüzle.</b><br>
GPU ile çizilen, Rust ile yazılmış, tek bir exe.</p>

<p align="center"><a href="README.md">English</a> · <a href="README.zh-CN.md">简体中文</a> · <a href="README.zh-TW.md">繁體中文</a> · <a href="README.ja.md">日本語</a> · <a href="README.de.md">Deutsch</a> · <a href="README.es.md">Español</a> · <a href="README.pt-BR.md">Português (Brasil)</a> · <a href="README.ru.md">Русский</a> · <a href="README.fr.md">Français</a> · <a href="README.ko.md">한국어</a> · <b>Türkçe</b></p>

> [!IMPORTANT]
> Bu depo, [Koimsurai/Arke](https://github.com/Koimsurai/Arke) projesinin **resmi olmayan** bir
> fork'udur. Arke'yi Koimsurai geliştiriyor; bu fork'un tek farkı **Türkçe arayüz**. Programın
> çalışma şekline dokunan hiçbir kod değiştirilmedi. Hata ve öneriler için önce resmi projeye
> bakın; Türkçe çeviriyle ilgili her şeyi bu depoya yazabilirsiniz.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/hero-dark.webp">
  <img src=".github/assets/hero.webp" alt="Önizleme bölmesi ve bağlam menüsüyle bir klasörü gösteren Arke">
</picture>

## Bu fork'ta ne var?

- **Tamamen Türkçe arayüz:** menüler, ayarlar, iletişim kutuları, hata mesajları, karşılama
  ekranı, Hızlı Bakış, dosya işlemleri; yaklaşık 2.000 metnin hepsi.
- **Windows'un kendi terimleri:** Dosya Gezgini'nin Türkçesinde ne deniyorsa o: *Birlikte aç*,
  *Yol olarak kopyala*, *Daha fazla seçenek*, *Geri Dönüşüm Kutusu*, *Bu bilgisayar*,
  *Sıralama ölçütü*, *Ekranı Kapla*…
- **Türkçe menü kısayol harfleri:** menüde Alt ile çıkan altı çizili harfler Türkçe kelimelerden
  seçildi (**K**es, **Ö**zellikler…), aynı menüde iki satır aynı harfi paylaşmaz.
- **Türkçe arama kelimeleri:** Bu bilgisayar aramasında `dm:bugün`, `dm:dün`, `dm:buhafta`,
  `dm:buay`, `dm:buyıl` çalışır (İngilizceleri de çalışmaya devam eder).
- **Türkçe tarih biçimi:** `18.12.2026`, `Bugün 19:02`.

Windows'unuz Türkçeyse Arke kendiliğinden Türkçe açılır. Değilse **Ayarlar › Dil › Türkçe**'yi seçin.

### Resmi Arke'den farkı

| | Resmi Arke | Arke Türkçe |
| --- | --- | --- |
| Arayüz dili | 15 dil, Türkçe yok | Aynı 15 dil + **Türkçe** |
| Kod | — | Resmi sürümle aynı; eklenenler: çeviriler, dil listesindeki Türkçe satırı, Türkçe kurulum sihirbazı, bu fork'u gösteren "Kaynak kod" bağlantısı, README'ler ve yayın iş akışı |
| Otomatik güncelleme | Açık | **Kapalı** (resmi güncelleme Türkçeyi silmesin diye); yeni sürümde bu fork güncellenir |
| Temel sürüm | 0.14.0 | 0.14.0 |

Neyin değiştiğini kendiniz görebilirsiniz: bu deponun commit'leri resmi projenin üzerine eklenmiş
birkaç commit'ten ibaret. [Resmi projeyle karşılaştır](https://github.com/Koimsurai/Arke/compare/main...JustGripex:Arke-Turkce:main).

## Neden Arke?

- **Donmaz.** Listeleme, sıralama, küçük resimler, arama ve dosya işlemleri arayüzü kilitlemez.
  100.000 dosyalı bir klasör ya da kapalı bir ağ paylaşımı kaydırmanızı, yazmanızı, sekme
  değiştirmenizi durdurmaz.
- **Dosyalarla da hızlı.** Kopyalama birden çok dosyayla aynı anda çalışır; koca bir klasör tek
  adımda Geri Dönüşüm Kutusuna gider.
- **Her şeyi anında bulur.** Yerel sürücülerinizin dosya adı dizinini tutar.
- **Birçok klasörle çalışmak için.** Dikey sekmeler, çalışma alanları, eşzamanlı gezinen ya da
  karşılaştıran iki bölme.
- **Sisteminize saygılı.** Siz istemedikçe Windows'ta hiçbir şeyi değiştirmez; telemetri, hesap,
  reklam yok.

Özellikler, ölçümler ve ayrıntılar için resmi projenin [İngilizce README'sine](README.md) ve
[belgelerine](docs/README.md) bakın.

## İndir

<div align="center">

| | x64 | ARM64 |
| --- | --- | --- |
| **Kurulum** | [arke-turkce-setup.exe](https://github.com/JustGripex/Arke-Turkce/releases/latest/download/arke-turkce-setup.exe) | [arke-turkce-arm64-setup.exe](https://github.com/JustGripex/Arke-Turkce/releases/latest/download/arke-turkce-arm64-setup.exe) |
| **Taşınabilir** | [arke-turkce.exe](https://github.com/JustGripex/Arke-Turkce/releases/latest/download/arke-turkce.exe) | [arke-turkce-arm64.exe](https://github.com/JustGripex/Arke-Turkce/releases/latest/download/arke-turkce-arm64.exe) |

Hangisi olduğundan emin değilseniz: çoğu bilgisayar x64'tür. · [Tüm sürümler](https://github.com/JustGripex/Arke-Turkce/releases)

</div>

- **Kurulum:** Arke'yi Başlat menüsüne ve Ayarlar › Uygulamalar'a ekler; yalnızca sizin hesabınız
  için (yönetici izni gerekmez) ya da tüm kullanıcılar için. Kurulum sihirbazı Türkçedir.
  **Resmi Arke kuruluysa onun yerine geçer;** ayarlarınız, sık kullanılanlarınız ve çalışma
  alanlarınız olduğu gibi kalır.
- **Taşınabilir:** tek bir exe; istediğiniz klasörden çalışır. Resmi Arke açıksa önce bildirim
  alanındaki simgesinden tamamen kapatın, yoksa yeni exe açık olana devreder.

Bu dosyalar bu deponun [GitHub Actions iş akışında](.github/workflows/release-tr.yml) derlenir,
bilgisayarda elle derlenip yüklenmez. Her sürümde SHA-256 değerleri yazar; bir dosyanın bu
depodan ve bu iş akışından çıktığını [GitHub CLI](https://cli.github.com) ile doğrulayabilirsiniz:

```powershell
gh attestation verify arke-turkce-setup.exe -R JustGripex/Arke-Turkce
```

Exe'ler kod imzalı olmadığı için Windows SmartScreen ilk açılışta uyarabilir.

**Yeni sürümlerden haberdar olmak için:** sayfanın üstündeki **Watch › Custom › Releases**.
Arke Türkçe kendini güncellemez; resmi Arke yeni sürüm çıkardığında bu fork da güncellenip yeni
sürüm olarak yayınlanır ([nasıl yapıldığı](docs/turkce-surum-guncelleme.md)).

> [!WARNING]
> Arke Türkçe'yi yalnızca bu depodan alın. Başka sitelerde ya da depolarda dolaşan "Türkçe Arke"
> exe'lerinin içinde ne olduğu bilinemez; resmi proje de bazı kopyalarda
> [zararlı yazılım bulunduğunu](https://github.com/Koimsurai/Arke/issues/1034) duyurdu. Arke ilk
> açılışta yönetici izni istemez; isteyen bir kopyayı çalıştırmayın.

## Kaynaktan derleme

Hazır exe yerine kendiniz derlemek isterseniz.

### Gerekenler

- [Rust](https://rustup.rs) (`rustup`; projenin istediği Rust sürümünü ilk derlemede kendisi indirir)
- [Visual Studio Derleme Araçları](https://visualstudio.microsoft.com/visual-cpp-build-tools/),
  **C++ ile masaüstü geliştirme** iş yüküyle
- [Git](https://git-scm.com)

### Derleme

PowerShell'de:

```powershell
git clone https://github.com/JustGripex/Arke-Turkce.git
cd Arke-Turkce
$env:ARKE_VERSION = "0.14.0"; $env:ARKE_CHANNEL = "stable"
cargo build --profile release -p arke-app --bin arke --target x86_64-pc-windows-msvc
```

İlk derleme bilgisayara göre 15–30 dakika sürebilir. Exe şurada çıkar:
`target\x86_64-pc-windows-msvc\release\arke.exe`

`ARKE_RELEASES_REPO` tanımlanmadığı için bu exe kendini güncellemez. Kurulu bir Arke'nin yerine
koymak için Arke'yi kapatıp `C:\Program Files\Arke\arke.exe` (ya da
`%LOCALAPPDATA%\Programs\Arke\arke.exe`) dosyasını yedekleyin ve derlediğiniz `arke.exe` ile
değiştirin; geri dönmek için yedeği yerine koymanız yeterli.

## Çeviri hatası mı gördünüz?

Garip, yanlış ya da eksik bir metin gördüyseniz bu depoda bir **issue** açın: metnin nerede
çıktığını (ekran görüntüsü çok yardımcı olur), şu an ne yazdığını ve ne yazması gerektiğini
belirtin. Çeviriler `crates/*/locales/*.yml` dosyalarında, her anahtarın altındaki `tr:`
satırlarında durur.

Arke'nin kendisiyle ilgili (çeviri dışı) hataları [resmi projeye](https://github.com/Koimsurai/Arke/issues)
bildirin; ama önce resmi sürümde de olup olmadığını deneyin.

Resmi projede Türkçe desteği isteği açık:
[Koimsurai/Arke#1307](https://github.com/Koimsurai/Arke/issues/1307). Resmi sürüme Türkçe
gelirse bu fork'a gerek kalmaz; orada 👍 bırakmak işe yarar.

## Lisans

Arke, [GNU Affero Genel Kamu Lisansı v3](LICENSE) ile yayımlanır; bu fork da aynı lisansla.
Telif hakkı Koimsurai'ye aittir; bu fork'taki değişiklikler [NOTICE](NOTICE) dosyasında belirtilmiştir.

---

**Anahtar kelimeler:** Arke Türkçe, Arke Turkish, Arke Türkçe yama, Arke Türkçe dil paketi,
Türkçe dosya gezgini, Türkçe dosya yöneticisi, Windows dosya yöneticisi Türkçe, Windows 11 dosya
gezgini alternatifi, Dosya Gezgini alternatifi, File Explorer alternatifi Türkçe, hızlı dosya
gezgini, sekmeli dosya gezgini, çift bölmeli dosya yöneticisi, Rust dosya gezgini, açık kaynak dosya
yöneticisi, ücretsiz dosya gezgini, Turkish file explorer, Turkish file manager for Windows, Arke
file explorer Turkish translation, tr-TR.
