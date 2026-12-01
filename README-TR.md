<a href="README.md">
  <img src="https://img.shields.io/badge/Language-English-blue?style=flat-square&logo=google-translate&logoColor=white" alt="English">
</a>
<a href="README-TR.md">
  <img src="https://img.shields.io/badge/Language-Türkçe-red?style=flat-square&logo=google-translate&logoColor=white" alt="Türkçe">
</a>

  <br />
  <br />

<div align="center">
  <img src="readme-assets/readme-logo.png" width="120" height="120" />
  <br />
  <br />

  <p>
     Tek bir JavaScript dosyasından oluşan sade bir SVG ikon kütüphanesi.
  </p>

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SVG](https://img.shields.io/badge/SVG-FFB13B?style=for-the-badge&logo=svg&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

  <p>
    <a href="#demo">Demo</a> •
    <a href="#about">Hakkında</a> •
    <a href="#features">Özellikler</a> •
    <a href="#tech">Teknolojiler</a> •
    <a href="#setup">Kurulum</a> •
    <a href="#gallery">Galeri</a> •
    <a href="#license">Lisans</a>
  </p>

  <br />
  <br />
</div>

## <a id="demo"></a> 📷 Demo

- [https://xkintaro.github.io/aether-icons/](https://xkintaro.github.io/aether-icons/)

## <a id="about"></a> 📋 Hakkında

**Aether Icons**, tek bir JavaScript dosyasına sığan bir SVG ikon kütüphanesidir. Ekleme, kapatma ve onay gibi temel işlemlerden medya kontrollerine, oklara ve marka logolarına kadar 132 ikon içerir. Derleme adımı veya bağımlılık gerektirmez. Betiği sayfanıza ekleyin, ikon adıyla bir `<i>` etiketi yerleştirin, kütüphane sayfa yüklendiğinde etiketi ikonla değiştirsin.

Projede ayrıca tüm ikonlar arasında arama yapabileceğiniz, her ikonun nasıl kullanıldığını görebileceğiniz ve kodunu tek tıkla kopyalayabileceğiniz bir önizleme sayfası bulunur.

## <a id="features"></a> ✨ Özellikler

- **Tek dosya**: 132 ikonun tamamı `aether-icons.js` dosyasında bulunur, bağımlılık veya derleme aracı gerekmez.
- **Kolay kullanım**: `<i data-aether-icon="heart"></i>` yazın, etiket satır içi SVG ikonla değiştirilsin.
- **Kolay stillendirme**: `<i>` etiketindeki sınıflar ve öznitelikler ikona aktarılır. İkonlar geçerli metin rengini kullandığı için onları normal CSS ile stillendirebilirsiniz.
- **Erişilebilirlik**: Her ikona `aria-hidden="true"` otomatik olarak eklenir.
- **Özel ikonlar**: Kendi ikonlarınızı `AetherUI.Icons.add` ile ekleyin, sonradan eklenen içeriği `AetherUI.Icons.render` ile çizin.
- **Önizleme sayfası**: İkonlar arasında arama yapın, bir ikonun HTML etiketini veya SVG kodunu kopyalayın ve `.svg` dosyası olarak indirin.

## <a id="tech"></a> 🛠️ Teknolojiler

- `JavaScript`: simge yükleme ve oluşturma
- `SVG`: simge biçimi
- `HTML`: önizleme sayfası
- `CSS`: önizleme sayfası stili

## <a id="setup"></a> 🚀 Kurulum

### Adım Adım Kurulum

1. **Depoyu klonlayın**

   ```bash
   git clone https://github.com/xkintaro/aether-icons.git
   cd aether-icons
   ```

2. **Önizleme sayfasını açın**

   Tüm ikonlara göz atmak için `index.html` dosyasını tarayıcınızda açın.

### Kullanım

1. **Kütüphaneyi ekleyin**

   `aether-icons.js` dosyasını projenize ekleyin ve HTML'inize dahil edin:

   ```html
   <script src="aether-icons.js"></script>
   ```

2. **Bir ikon kullanın**

   `data-aether-icon` özniteliğine ikon adını verdiğiniz bir `<i>` etiketi yerleştirin:

   ```html
   <i data-aether-icon="heart"></i>
   ```

3. **İkonu stillendirin**

   İkonun boyutunu ve rengini normal CSS ile ayarlayın:

   ```html
   <i data-aether-icon="heart" style="width:32px; height:32px; color:tomato;"></i>
   ```

İkonlar sayfa yüklendiğinde otomatik olarak çizilir. Sayfaya sonradan yeni içerik eklerseniz, o içerikteki ikonları çizmek için `AetherUI.Icons.render()` fonksiyonunu tekrar çağırın.

## <a id="gallery"></a> 🖼️ Galeri

<img src="readme-assets/gallery/01.jpg" />

## <a id="license"></a> 📄 Lisans

Bu proje MIT Lisansı altında lisanslanmıştır. Detaylar için [LICENSE](LICENSE) dosyasına bakabilirsiniz.

#

<p align="center">
  <sub>❤️ Mustafa TAŞAL (kintaro)</sub>
</p>
