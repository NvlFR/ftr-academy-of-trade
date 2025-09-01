# 🚀 Landing Page - Academy Of Trade

<div align="center">
  
![Astro](https://img.shields.io/badge/Astro-FF5D01?style=for-the-badge&logo=astro&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?style=for-the-badge&logo=vercel&logoColor=white)
![Responsive](https://img.shields.io/badge/Responsive-Design-green?style=for-the-badge)

**Platform edukasi trading forex premium untuk transformasi finansial Anda**

[![Live Demo](https://img.shields.io/badge/🚀_Live_Demo-Click_Here-blue?style=for-the-badge&logo=vercel)](https://academy-of-trade.vercel.app)
[![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)](LICENSE)

</div>

## 📋 Overview

Landing page modern dan responsif untuk **Academy Of Trade** - platform edukasi trading forex terdepan yang membimbing Anda dari tingkat pemula hingga mahir. Dibangun dengan teknologi terbaru untuk memberikan pengalaman pengguna yang optimal dan konversi yang tinggi.

![Academy Of Trade Preview](./screenshot.png)

## ✨ Fitur Utama

- 🎨 **Desain Modern** - Interface yang elegan dan profesional dengan gradient yang menarik
- 📱 **Fully Responsive** - Optimal di semua perangkat (desktop, tablet, mobile)
- ⚡ **Blazing Fast** - Dibangun dengan Astro untuk performa terbaik (95+ Lighthouse Score)
- 🎭 **Animasi Halus** - Efek scroll dan hover yang sophisticated
- ♿ **Accessibility** - Memenuhi standar aksesibilitas web
- 🔍 **SEO Optimized** - Struktur semantic untuk ranking mesin pencari terbaik
- 🌙 **Dark Theme** - Desain dark mode yang mudah di mata

## 🛠 Tech Stack

| Teknologi | Deskripsi |
|-----------|-----------|
| [**Astro**](https://astro.build) | Framework modern untuk website yang lebih cepat |
| [**Tailwind CSS**](https://tailwindcss.com) | Utility-first CSS framework untuk styling |
| [**AOS Library**](https://michalsnik.github.io/aos/) | Animasi on scroll untuk efek yang menarik |
| [**Vercel**](https://vercel.com) | Platform deployment dan hosting |

## 🏗 Struktur Proyek

```
src/
├── components/          # Komponen reusable
│   ├── Header.astro     # Navigation header
│   ├── HeroSection.astro # Main hero section
│   ├── FeaturesSection.astro # Fitur unggulan
│   ├── TestimonialsSection.astro # Testimoni user
│   ├── FaqSection.astro # Frequently Asked Questions
│   ├── CtaSection.astro # Call-to-Action section
│   └── Footer.astro     # Site footer
├── layouts/             # Layout templates
└── pages/               # Halaman website
    └── index.astro      # Homepage utama
```

## 🚀 Getting Started

### Prerequisites

- Node.js 16.0.0 atau lebih baru
- npm atau yarn package manager

### Installation

1. **Clone repository**
   ```bash
   git clone https://github.com/your-username/academy-of-trade.git
   cd academy-of-trade
   ```

2. **Install dependencies**
   ```bash
   npm install
   # atau
   yarn install
   ```

3. **Jalankan development server**
   ```bash
   npm run dev
   # atau
   yarn dev
   ```

4. **Buka browser**
   ```
   http://localhost:4321
   ```

### Build untuk Production

```bash
npm run build
# atau
yarn build
```

## 🎨 Customization

### Warna Branding

Edit file `tailwind.config.mjs` untuk mengubah palette warna:

```javascript
theme: {
  extend: {
    colors: {
      primary: {
        400: '#60a5fa', // Blue
        500: '#3b82f6', 
        600: '#2563eb',
      },
      secondary: {
        400: '#22d3ee', // Cyan
        500: '#06b6d4',
        600: '#0891b2',
      }
    }
  }
}
```

### Konten

- **Text & Copy**: Edit langsung di file `.astro` components
- **Images**: Ganti gambar di folder `public/`
- **SEO**: Update metadata di `src/layouts/`

## 📈 Performance Optimizations

- **Lazy Loading** untuk images dan components
- **CSS Minification** dan purging
- **Optimized Assets** (WebP format where supported)
- **Efficient Bundling** dengan Astro's zero-JS approach

## 🌐 Deployment

### Vercel (Recommended)

1. Push code ke GitHub repository
2. Connect repository ke [Vercel](https://vercel.com)
3. Deploy otomatis pada setiap push ke main branch

### Alternative Platforms

- **Netlify**: `npm run build` → deploy `dist/` folder
- **GitHub Pages**: Gunakan GitHub Actions untuk deploy
- **Shared Hosting**: Upload `dist/` folder contents

## 🤝 Contributing

Kontribusi selalu diterima! Silakan:

1. Fork the Project
2. Create your Feature Branch (`git checkout -b feature/AmazingFeature`)
3. Commit your Changes (`git commit -m 'Add some AmazingFeature'`)
4. Push to the Branch (`git push origin feature/AmazingFeature`)
5. Open a Pull Request

## 📄 License

Distributed under the MIT License. See `LICENSE` file for more information.

## 📞 Support

Untuk pertanyaan atau dukungan:

- 📧 Email: support@academyoftrade.com
- 💬 Discord: [Join Community](https://discord.gg/your-invite-link)
- 🐛 Issues: [GitHub Issues](https://github.com/your-username/academy-of-trade/issues)

## 🙏 Acknowledgments

- [Astro Team](https://astro.build) untuk framework yang amazing
- [Tailwind CSS](https://tailwindcss.com) untuk utility classes yang powerful
- [AOS Library](https://michalsnik.github.io/aos/) untuk animasi scroll
- [Vercel](https://vercel.com) untuk hosting dan deployment yang seamless

---

<div align="center">

**Dibuat dengan ❤️ untuk komunitas ftr Indonesia**

[![Academy Of Trade](./public/logo.svg)](https://academy-of-trade.vercel.app)

© 2025 Academy Of Trade. All rights reserved.

</div>