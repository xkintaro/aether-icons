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
     A clean SVG icon library delivered as a single JavaScript file.
  </p>

![HTML](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![SVG](https://img.shields.io/badge/SVG-FFB13B?style=for-the-badge&logo=svg&logoColor=black)
![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg?style=for-the-badge)

  <p>
    <a href="#demo">Demo</a> •
    <a href="#about">About</a> •
    <a href="#features">Features</a> •
    <a href="#tech">Tech</a> •
    <a href="#setup">Setup</a> •
    <a href="#gallery">Gallery</a> •
    <a href="#license">License</a>
  </p>

  <br />
  <br />
</div>

## <a id="demo"></a> 📷 Demo

- [https://xkintaro.github.io/aether-icons/](https://xkintaro.github.io/aether-icons/)

## <a id="about"></a> 📋 About

**Aether Icons** is an SVG icon library that fits in a single JavaScript file. It contains 132 icons, from basic actions like add, close and check to media controls, arrows and brand logos. There are no build steps or dependencies. Include the script, place an `<i>` tag with an icon name and the library replaces it with the icon when the page loads.

The project also includes a preview page where you can search all icons, see how each one is used and copy its code with a single click.

## <a id="features"></a> ✨ Features

- **Single file**: All 132 icons live in `aether-icons.js`, with no dependencies or build tools.
- **Simple usage**: Write `<i data-aether-icon="heart"></i>` and the tag is replaced with the inline SVG icon.
- **Easy styling**: Classes and attributes on the `<i>` tag are carried over to the icon. Icons use the current text color, so you can style them with regular CSS.
- **Accessibility**: `aria-hidden="true"` is added to every icon automatically.
- **Custom icons**: Add your own icons with `AetherUI.Icons.add` and render new content with `AetherUI.Icons.render`.
- **Preview page**: Search the icons, copy an icon's HTML tag or SVG code and download it as an `.svg` file.

## <a id="tech"></a> 🛠️ Tech

- `JavaScript`: icon loading and rendering
- `SVG`: icon format
- `HTML`: preview page
- `CSS`: preview page styling

## <a id="setup"></a> 🚀 Setup

### Step-by-Step Installation

1. **Clone the repository**

   ```bash
   git clone https://github.com/xkintaro/aether-icons.git
   cd aether-icons
   ```

2. **Open the preview page**

   Open `index.html` in your browser to browse all icons.

### Usage

1. **Include the library**

   Add `aether-icons.js` to your project and include it in your HTML:

   ```html
   <script src="aether-icons.js"></script>
   ```

2. **Use an icon**

   Place an `<i>` tag with the `data-aether-icon` attribute set to the icon name:

   ```html
   <i data-aether-icon="heart"></i>
   ```

3. **Style the icon**

   Size and color the icon with regular CSS:

   ```html
   <i data-aether-icon="heart" style="width:32px; height:32px; color:tomato;"></i>
   ```

Icons are rendered automatically when the page loads. If you add new content to the page later, call `AetherUI.Icons.render()` again to render its icons.

## <a id="gallery"></a> 🖼️ Gallery

<img src="readme-assets/gallery/01.jpg" />

## <a id="license"></a> 📄 License

This project is licensed under the MIT License. See the [LICENSE](LICENSE) file for details.

#

<p align="center">
  <sub>❤️ Mustafa TAŞAL (kintaro)</sub>
</p>
