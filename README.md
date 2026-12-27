<p align="center">
  <img src="docs/images/kapak-tr.png" alt="Cengaver DM: dosya, torrent ve video tek bir pencerede">
</p>

<p align="center">
  <a href="../../releases/latest"><img alt="Sürüm 0.6.0 beta 5" src="https://img.shields.io/badge/s%C3%BCr%C3%BCm-0.6.0%20beta%205-257de0?style=for-the-badge"></a>
  <img alt="Windows 10 ve 11, 64 bit" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0a4a7a?style=for-the-badge">
  <img alt="Arayüz Türkçe ve İngilizce" src="https://img.shields.io/badge/aray%C3%BCz-T%C3%BCrk%C3%A7e%20%7C%20English-7a4dff?style=for-the-badge">
  <a href="https://microsoftedge.microsoft.com/addons/detail/cengaverdm-link-catcher/nhbgnjbdlamjbigifbcmodjfndcanbkc"><img alt="Edge Eklentileri mağazasında" src="https://img.shields.io/badge/Edge-eklentisi-0078d4?style=for-the-badge&logo=microsoftedge&logoColor=white"></a>
</p>

<p align="center">
  <b><a href="../../releases/latest">İndir</a></b> ·
  <a href="#neler-yapar">Neler yapar</a> ·
  <a href="#hız">Hız</a> ·
  <a href="#kurulum">Kurulum</a> ·
  <a href="README.en.md">English</a>
</p>

Cengaver DM; dosyaları, torrentleri ve internet videolarını aynı listede indiren bir Windows uygulamasıdır.
Bağlantıyı yapıştır, gerisini o halletsin.

## Neler yapar

| | |
|---|---|
| **Dosya** | Dosyayı parçalara bölüp aynı anda indirir. Bağlantı sayısını hıza göre kendi ayarlar. Yarım kalan indirme kaldığı yerden sürer. |
| **Torrent** | Magnet bağlantısı ve `.torrent` dosyası. Eşler, izleyiciler, dosya seçimi, paylaşım oranı ve isteğe bağlı tohumlama. |
| **Video ve ses** | YouTube ve `yt-dlp`'nin desteklediği diğer siteler. Kalite seçimi ya da yalnızca MP3. |
| **Tarayıcı** | Edge ve Chrome eklentisi indirmeleri ve bağlantıları uygulamaya gönderir. |
| **Hız sınırı** | Hepsi için ya da tek bir indirme için. Torrentte indirme ve yükleme ayrı ayrı. |
| **Kuyruk** | Aynı anda kaç dosya ve kaç torrent ineceğini sen seçersin. |

## Ekran görüntüleri

<table>
  <tr>
    <td width="50%"><img src="docs/images/ana-koyu.png" alt="Koyu temada indirme listesi"><br><sub>Koyu tema</sub></td>
    <td width="50%"><img src="docs/images/ana-acik.png" alt="Açık temada indirme listesi"><br><sub>Açık tema</sub></td>
  </tr>
  <tr>
    <td><img src="docs/images/yeni-torrent.png" alt="Yeni indirme penceresinde torrent önizlemesi"><br><sub>Eklemeden önce torrentin içeriği</sub></td>
    <td><img src="docs/images/ayarlar.png" alt="Torrent ayarları"><br><sub>Torrent ayarları</sub></td>
  </tr>
</table>

<p align="center">
  <img src="docs/images/ayrinti.png" width="560" alt="İndirme ayrıntıları ve hız grafiği"><br>
  <sub>Her indirmenin kendi penceresi: bağlantılar, kalan süre ve hız grafiği</sub>
</p>

## Hız

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="docs/images/hiz-tr-dark.svg">
    <img src="docs/images/hiz-tr-light.svg" width="760" alt="Yeni ve eski motorun medyan hızları, MiB/s. 512 MiB: 604 ve 922. 1 GiB: 372 ve 445. 2 GiB: 582 ve 931. 4 GiB: 551 ve 649.">
  </picture>
</p>

Bu test motorun kendisini ölçer, internet hızını değil. 10 GB'lık gerçek internet indirmesinde fark %8,6 oldu.
16 GiB'lık dosyada ise iki motor eşit çıktı, çünkü orada sınırı disk belirliyor.

## Nasıl çalışır

```mermaid
flowchart LR
    A[Bağlantı ya da pano] --> D{Cengaver DM}
    B[Tarayıcı eklentisi] --> D
    C[Magnet ya da .torrent] --> D
    D --> E[Çok parçalı<br>HTTP motoru]
    D --> F[libtorrent]
    D --> G[yt-dlp + ffmpeg]
    E --> H[(Diskin)]
    F --> H
    G --> H
```

## Kurulum

1. [Son sürümden](../../releases/latest) `win-Setup.exe` ile biten dosyayı indir.
2. Dosyayı çalıştır; uygulama kurulup açılır. Başka bir şey kurman gerekmez; `yt-dlp` ve `ffmpeg` içinde gelir.
3. Tarayıcı eklentisi için: **Ayarlar > Tarayıcı > Eklentiyi kur**.

Windows 10 (1809) ya da üstü, 64 bit gerekir. Uygulama imzalı olmadığı için Windows ilk açılışta uyarı gösterebilir.

Yeni sürüm çıkınca uygulama haber verir ve sen istersen kendini günceller. Kurmadan kullanmak için `win-x64.zip` dosyasını
bir klasöre çıkarıp `CengaverDM.App.exe` dosyasını aç; bu kopya kendini güncellemez.

> [!NOTE]
> Ayarlar ve indirme listesi `%LocalAppData%\CengaverDM` klasöründe durur. Beta 5'ten önceki sürümlerin
> verileri ilk açılışta kendiliğinden buraya kopyalanır.

## Tarayıcı eklentisi

Edge'de eklentiyi [Edge Eklentileri mağazasından](https://microsoftedge.microsoft.com/addons/detail/cengaverdm-link-catcher/nhbgnjbdlamjbigifbcmodjfndcanbkc) kurabilirsin. Eklenti uygulamayla birlikte de gelir ve Chrome'da da çalışır.

## Gizlilik

Performans kayıtları yalnızca bilgisayarında tutulur. Tam adresler, kimlik bilgileri ve dosya yolları kaydedilmez. Tarayıcı eklentisinin [gizlilik politikası](PRIVACY.md) ayrı sayfada.

Kurulu uygulama açılışta ve günde bir kez GitHub'dan yeni sürüm olup olmadığına bakar. **Ayarlar > Hakkında** bölümünden kapatabilirsin.

## Daha fazlası

[Sorun bildir](../../issues) · [Eklenti gizlilik politikası](PRIVACY.md) · [Üçüncü taraf lisansları](THIRD_PARTY_NOTICES.md)

Bu depoda uygulamanın sürümleri ve tanıtımı bulunur, kaynak kodu bulunmaz.

<sub>Giriş, DRM ya da bölge kısıtlaması olan videolar indirilemeyebilir. Yalnızca indirme hakkın olan içerikleri indir.</sub>
