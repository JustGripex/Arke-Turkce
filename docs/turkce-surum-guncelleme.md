# Arke Türkçe: yeni resmi sürüme geçiş

Resmi Arke yeni bir sürüm çıkardığında bu fork'u o sürüme taşımanın adımları. Resmi sürüm
çıktığında `upstream-watch-tr` iş akışı bu depoda **"Yeni resmi sürüm: vX.Y.Z"** başlıklı bir issue
açar; bu rehber o issue'yu kapatmak içindir.

## 1. Resmi kodu al

```powershell
git remote add upstream https://github.com/Koimsurai/Arke.git   # yalnızca ilk sefer
git fetch upstream --tags
git checkout main
git merge vX.Y.Z
```

Çakışma çıkabilecek yerler ve ne yapılacağı:

| Dosya | Ne yapılır |
| --- | --- |
| `crates/*/locales/*.yml` | Her iki tarafı da koru: resmi taraftaki yeni/değişen satırlar ve bizim `tr:` satırlarımız. |
| `README*.md` dil satırı | Resmi satırı al, sonuna ` · <a href="README.tr.md">Türkçe</a>` ekle. |
| `README.md` en üstteki not, `NOTICE`, `README.tr.md` | Bizim hâlimiz kalır. |
| `release.toml` | `repo = ""` kalır (yoksa derleme resmi depodan kendini günceller). |
| `crates/app/src/build_info.rs` | `SOURCE_URL` bu fork'u göstermeye devam eder. |
| `installer/arke.iss` | Resmi değişiklikler alınır; bizim `tr` dili, `tr.*` mesajları ve fork adresleri korunur. |
| `crates/lang/src/lib.rs` | Türkçe girişi (`code: "tr"`, `readme: true`) korunur. |

## 2. Yeni metinleri çevir

```powershell
cargo xtask i18n report                          # tr satırında "missing" kaç?
cargo xtask i18n missing tr --out tr-eksik.tsv   # çevrilecekler: anahtar<TAB>İngilizce
```

`tr-eksik.tsv` dosyasındaki her satırın İngilizcesini Türkçeyle değiştirin. Kurallar dosyanın
başında yazar; kısaca:

- `%{ad}` yer tutucuları aynen kalır, yenisi eklenmez; yer tutucunun sonuna ek yapıştırılmaz
  (`%{folder}'a` değil, `%{folder} klasörüne`).
- `⏎` satır sonudur, sayısı ve yeri İngilizceyle aynı olur.
- İngilizcede nokta yoksa Türkçede de olmaz; `…` ve kısayollar (`Ctrl+F`) aynen kalır.
- Windows Dosya Gezgini'nin Türkçe terimleri kullanılır (Birlikte aç, Yol olarak kopyala,
  Geri Dönüşüm Kutusu, Bu bilgisayar…); kullanıcıya "-in/-ın" ile hitap edilir.
- Yüzdeler `%%{percent}` biçiminde yazılır (ekranda `%43`).
- `access.*` satırları menü kısayol harfidir: satırın kendi Türkçe kelimesindeki bir harf; aynı
  menüde iki satır aynı harfi alamaz.

Sonra:

```powershell
cargo xtask i18n merge tr tr-eksik.tsv   # bir metin kurala uymazsa hiçbir şey yazmaz
cargo xtask i18n check
cargo test -p arke-app --lib -- access   # menü harflerinin testleri
```

## 3. Dene

```powershell
$env:ARKE_VERSION = "X.Y.Z"; $env:ARKE_CHANNEL = "stable"
cargo build --profile release -p arke-app --bin arke --target x86_64-pc-windows-msvc
```

`target\x86_64-pc-windows-msvc\release\arke.exe`'yi açıp yeni özelliklerin Türkçe göründüğüne
bakın (resmi ya da kurulu Arke açıksa önce bildirim alanından kapatın).

## 4. Yayınla

```powershell
git commit -am "feat(i18n): Turkish for X.Y.Z"
git push
git tag -a tr-vX.Y.Z-1 -m "Arke Türkçe X.Y.Z (1)"
git push origin tr-vX.Y.Z-1
```

`release-tr` iş akışı x64 ve ARM64 için exe'leri ve kurulum dosyalarını derler ve
**Arke Türkçe X.Y.Z** sürümünü yayınlar. Aynı resmi sürümün çeviri düzeltmeleri için sondaki
sayıyı artırın: `tr-vX.Y.Z-2`.
