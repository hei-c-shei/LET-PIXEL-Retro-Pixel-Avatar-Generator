# PIXEL ME! – Retro Pixel Avatar Generator

Transform any photo into a charming **retro pixel-art character** in seconds. Pure front-end canvas pixelation—no server, no API keys, 100% browser-based.

## ✨ Features

- **Instant Pixelation**: Convert photos to classic 8-bit / 16-bit pixel art with a single click
- **Zero Server Overhead**: Runs entirely in your browser—your photo never leaves your device
- **Multiple Palettes**:
  - Original colors (adjustable color levels)
  - PICO-8 (iconic 16-color retro palette)
  - Game Boy (classic monochrome green)
  - Black & White (4 shades)
- **Fine-Tuned Controls**:
  - Pixel grain size (24–160px resolution)
  - Dithering (Off / Low / Mid / High) for authentic 8-bit texture
  - Saturation, Contrast, Brightness
  - Dark outlines (comic/sticker effect)
  - Optional pixel grid overlay
- **Trilingual UI**: English, 繁體中文 (Hong Kong), 简体中文 (Mainland)
- **Light & Dark Themes**: White + cyan polka-dot light mode (Game Boy vibes) and deep purple dark mode
- **Download as PNG**: Export your pixel creation in high resolution
- **Responsive Design**: Works on desktop, tablet, and mobile

## 🎮 Live Demo

Open `pixel-avatar-generator-v4.html` directly in your browser—no build step required.

## 🚀 Quick Start

1. **Clone the repo**:
   ```bash
   git clone https://github.com/yourusername/pixel-me.git
   cd pixel-me
   ```

2. **Open in your browser**:
   - Simply double-click `pixel-avatar-generator-v4.html`
   - Or use a local server: `python -m http.server 8000` then visit `http://localhost:8000`

3. **Use it**:
   - Upload or drag a photo
   - Tweak pixel size, palette, dithering, contrast
   - Download your pixel avatar

## 📋 How It Works

### Processing Pipeline
1. **Load & Scale**: Resize image to target pixel dimensions (24–160px)
2. **Color Transform**: Apply saturation, contrast, brightness filters
3. **Dithering** (optional): Apply ordered Bayer matrix dithering for authentic 8-bit texture
4. **Quantization**: Reduce colors to chosen palette (PICO-8, Game Boy, etc.) using perceptual color distance
5. **Edge Detection** (optional): Draw dark outlines along color boundaries for comic/sticker effect
6. **Upscaling**: Enlarge back to display size with **sharp pixel edges** (`imageSmoothingEnabled: false`)
7. **Grid Overlay** (optional): Add pixelated grid for extra retro vibe

All processing happens **in-memory** using Canvas 2D API—instant feedback, no round-trips.

## 🎨 Customization

### Add a New Palette
Edit the `PALETTES` object in the script:
```javascript
const PALETTES={
  myPalette: ["#000000", "#FF0000", "#00FF00", "#0000FF"]
};
```

### Adjust Dithering Strength
Modify the `DIT_AMT` array:
```javascript
const DIT_AMT=[0, 16, 32, 52]; // Off, Low, Mid, High
```

### Add More Languages
Extend the `I18N` object:
```javascript
const I18N={
  en: { /* ... */ },
  hk: { /* ... */ },
  cn: { /* ... */ },
  es: { tagline: "Sube una foto...", /* ... */ }
};
```

Then add a language button in the toolbar HTML.

## 🛠 Tech Stack

- **Canvas API**: Image processing & pixelation
- **Pure JavaScript**: No frameworks, no dependencies
- **Responsive CSS**: Mobile-first design
- **Retro Typography**: Press Start 2P (Google Fonts)
- **i18n**: Data-attribute driven multi-language support

## 📱 Browser Support

- ✅ Chrome / Chromium (88+)
- ✅ Firefox (87+)
- ✅ Safari (14+)
- ✅ Edge (88+)
- ✅ Mobile browsers (iOS Safari, Chrome Android)

## 🎯 Use Cases

- **Gaming Avatar Generators**: Turn selfies into game characters
- **Profile Picture Tools**: Create retro avatars for Discord, Twitch, etc.
- **Nostalgic Social Media**: Pixel-art DP generators for themed communities
- **Educational Tools**: Learn image processing, color quantization, dithering algorithms
- **Art Projects**: Batch-convert photo collections into pixel art

## 🔒 Privacy

- **100% Client-Side**: No data transmission, no logging
- **No Cookies**: No tracking or analytics
- **No External Requests**: Works offline (fonts cached by browser)
- Processed images exist only in browser memory and are discarded after download

## 📝 File Structure

```
pixel-me/
├── README.md
├── pixel-avatar-generator-v4.html   # Main app (single file)
├── LICENSE
└── CHANGELOG.md
```

## 🚧 Future Enhancements

- [ ] **Auto Background Removal**: Segment the subject from background (client-side ML)
- [ ] **White Outline Effect**: Add outer glow/border for sticker-style output
- [ ] **Animated GIF Export**: Multi-frame pixel variations
- [ ] **Color Palette Extraction**: Auto-generate palette from uploaded image
- [ ] **Transparent PNG Output**: Alphachannel support with background removal
- [ ] **Batch Processing**: Convert multiple images at once
- [ ] **Preset Styles**: "NES", "Atari", "8-bit Classic" quick configs

## 🤝 Contributing

Contributions welcome! Ideas:
- Bug reports & fixes
- New palettes (Commodore 64, Amiga, etc.)
- Language additions
- Performance optimizations
- UX/Design improvements

**Steps**:
1. Fork the repo
2. Create a feature branch (`git checkout -b feature/cool-palette`)
3. Commit changes (`git commit -m "Add Commodore 64 palette"`)
4. Push & open a PR

## 📄 License

MIT License – see LICENSE file for details. Use freely in commercial or personal projects.

## 🙋 FAQ

**Q: Does my photo get uploaded anywhere?**  
A: No. Everything runs locally in your browser. No server communication, no tracking.

**Q: What file sizes are supported?**  
A: Technically any size, but large images (>10MB) may slow down processing. Recommended: under 5MB.

**Q: Can I use this offline?**  
A: Yes! After your browser caches the HTML file, the entire app works offline (except for Google Fonts CDN on first load).

**Q: How is dithering different from just lowering color levels?**  
A: Dithering uses spatial patterns (dot patterns) to fake intermediate colors—it's what 8-bit consoles did to display millions of shades with only 16 colors. Without it, color banding is visible.

**Q: Can I embed this on my website?**  
A: Yes! It's a single HTML file. Just host it and link/embed as needed.

## 🎮 Inspiration

- Demoscene pixel art & retro game culture
- Game Boy, PICO-8, NES color palettes
- Ordered dithering algorithms used in classic computer graphics

## 📧 Contact & Support

- **Issues**: Report bugs on GitHub Issues
- **Suggestions**: Open a GitHub Discussion
- **Email**: [your-email]

---

**Made with ❤️ for retro enthusiasts and pixel art lovers.**

*Transform. Pixelate. Share. Enjoy.*
