# Mondora - Monad Ecosystem Dapp Directory

A modern, interactive web platform for discovering and exploring decentralized applications (dapps) built on the Monad blockchain. Mondora provides an immersive 3D experience to browse, search, and interact with the Monad ecosystem.

## 🌟 Features

- **3D Interactive Experience**: WebGL-powered 3D mountain model and interactive globe showcasing dapps
- **Comprehensive Dapp Directory**: Browse dapps by category (DeFi, NFTs, Gaming, Social, Infrastructure)
- **Advanced Search & Filtering**: Find dapps by name, keyword, or category
- **Featured Section**: Explore popular dapps in an interactive 3D format with rotation and pan controls
- **Documentation**: Complete guide for navigating and using the platform
- **Responsive Design**: Optimized for desktop, tablet, and mobile devices
- **Smooth Animations**: GSAP-powered animations and transitions

## 🚀 Getting Started

### Prerequisites

- Node.js (v18 or higher recommended)
- npm or yarn package manager

### Installation

1. Clone the repository:
```bash
git clone <repository-url>
cd mondora
```

2. Install dependencies:
```bash
npm install
```

3. Start the development server:
```bash
npm run dev
```

4. Open your browser and navigate to `http://localhost:4321`

### Build for Production

```bash
npm run build
```

The built files will be in the `dist/` directory.

## 📁 Project Structure

```
mont_fort_com/
├── _astro/              # Compiled Astro assets
│   ├── *.js            # JavaScript bundles
│   └── *.css           # Compiled stylesheets
├── assets/              # Static assets
│   ├── dapps.json      # Dapp directory data
│   ├── models/         # 3D models (GLB format)
│   ├── textures/       # Texture images
│   ├── fonts/          # Custom fonts
│   └── sounds/         # Audio files
├── documentation/       # Documentation pages
│   └── index.html      # Documentation page
├── libs/                # Third-party libraries
│   └── basis/          # Basis texture transcoder
├── index.html           # Homepage
└── README.md           # This file
```

## 🛠️ Technologies Used

- **Astro** (v5.2.6) - Static site generator
- **Three.js** - 3D graphics and WebGL rendering
- **GSAP** - Animation library
- **WebGL** - Hardware-accelerated 3D graphics
- **GLSL Shaders** - Custom shaders for visual effects

## 🎨 Key Components

### Homepage Sections

1. **Hero Section**: 3D mountain model with Monad branding
2. **Featured Section**: Interactive 3D globe with dapp locations
3. **Explore Section**: Comprehensive dapp directory with search and filters
4. **Documentation**: User guide and resources

### 3D Assets

- Mountain model with cloud texture
- Interactive globe for featured dapps
- Various 3D models for visual elements

## 📝 Dapp Data

Dapp information is stored in `assets/dapps.json`. Each dapp entry includes:
- Name and description
- Logo and banner images
- Website URL
- Social media links
- Categories

## 🎯 Categories

Dapps are organized into the following categories:
- **DeFi**: Decentralized finance applications
- **NFTs**: Non-fungible token platforms
- **Gaming**: Blockchain games
- **Social**: Social and community platforms
- **Infrastructure**: Developer tools and infrastructure

## 📚 Documentation

Visit `/documentation` for:
- Navigation guide
- How to use the dapp directory
- Understanding Monad dapps
- Safety tips
- Monad resources and links

## 🔧 Development

### Key Files

- `index.html` - Main homepage
- `documentation/index.html` - Documentation page
- `assets/dapps.json` - Dapp directory data
- `_astro/GlobalApp.CGTlQdR2.js` - Main WebGL application logic

### Customization

To add or modify dapps, edit `assets/dapps.json`. The file structure follows:
```json
{
  "name": "Dapp Name",
  "description": "Dapp description",
  "logo": "logo-url",
  "banner": "banner-url",
  "website": "website-url",
  "social_links": ["social-url-1", "social-url-2"]
}
```

## 🌐 Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## 📄 License

© MIT

## 🤝 Contributing

To contribute dapps or improvements:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Submit a pull request

## 📧 Contact

For questions or support, visit the [documentation](/documentation) page.

---

**Monad unlocks a new era of EVM performance, enabling products the EVM has never seen before.**

