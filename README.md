# 🎮 JALWA.GAME - Premium Gaming Platform

A complete all-in-one HTML gaming platform with Firebase integration, admin panel, and dynamic game loading system.

## ✨ Features

- **🎯 All-in-One HTML File** - Complete platform in single `jalwa-game.html`
- **🔥 Firebase Integration** - Real-time database and cloud storage
- **⚡ Lightning Theme** - Beautiful blue & black lighting effects
- **🛠️ Admin Panel** - Manage games, images, and banners
- **📁 Dynamic Game Loading** - Automatically detects games from folders
- **📱 Responsive Design** - Works on all devices
- **🖼️ Image Management** - Upload and organize PNG/Banner images
- **🎮 Provider System** - Support for multiple game providers

## 🚀 Quick Start

1. **Download/Clone** this repository
2. **Setup Firebase** (see `firebase-setup.md`)
3. **Open** `jalwa-game.html` in your browser
4. **Access Admin Panel** to start adding games
5. **Upload** to InfinityFree hosting

## 📁 Project Structure

```
├── jalwa-game.html          # Main platform file (ALL-IN-ONE)
├── firebase-setup.md        # Firebase configuration guide
├── PNG/                     # Game images and icons
├── Banner/                  # Promotional banners
└── games/                   # Game provider configurations
    ├── jdb/                 # JDB Gaming provider
    │   └── game.json        # Game configuration
    ├── jilli/               # Jilli Games provider
    │   └── game.json        # Game configuration
    └── jet/                 # Jet Gaming provider
        └── game.json        # Game configuration
```

## 🎮 Adding New Games

### Method 1: Through Admin Panel
1. Open `jalwa-game.html`
2. Click "Admin Panel"
3. Fill in game details
4. Upload game images
5. Save to Firebase

### Method 2: Create Game Folder
1. Create new folder in `games/` (e.g., `games/pragmatic/`)
2. Add `game.json` with game configuration:
```json
{
  "name": "Pragmatic Play",
  "provider": "PRAGMATIC",
  "description": "Premium casino games",
  "icon": "pragmatic-icon.png",
  "banner": "pragmatic-banner.png",
  "games": [
    {
      "id": "sweet-bonanza",
      "name": "Sweet Bonanza",
      "image": "sweet-bonanza.png",
      "url": "https://game-url.com/sweet-bonanza"
    }
  ]
}
```
3. Refresh platform to see new provider!

## 🖼️ Image Management

### PNG Folder
- Game icons and thumbnails
- Recommended: 200x200px or 400x300px
- Formats: PNG, JPG, GIF

### Banner Folder  
- Provider banners and promotions
- Recommended: 800x400px or 1200x300px
- Formats: PNG, JPG

Upload through Admin Panel or directly to folders.

## 🔧 Admin Panel Features

- **📷 Image Upload** - Drag & drop to PNG/Banner folders
- **🎮 Game Management** - Add providers and games
- **📊 Database Status** - Monitor Firebase connection
- **🔄 Refresh System** - Reload games and providers
- **⚙️ Real-time Sync** - Changes reflect immediately

## 🌐 Firebase Setup

1. Create Firebase project
2. Enable Firestore & Storage
3. Copy configuration to `jalwa-game.html`
4. Set security rules
5. Test connection

See detailed guide in `firebase-setup.md`

## 🚀 Hosting on InfinityFree

1. Upload all files to `public_html/`
2. Maintain folder structure
3. Access via `yourdomain.com/jalwa-game.html`
4. Configure Firebase for your domain

## 🎨 Theme Customization

The platform uses a **Lightning Blue & Black** theme with:
- Gradient backgrounds
- Glowing effects
- Smooth animations
- Responsive design

Colors can be customized in the CSS section of `jalwa-game.html`:
```css
/* Main colors */
--primary-blue: #00a2ff;
--secondary-blue: #1e90ff;
--accent-blue: #00bfff;
--dark-bg: #0a0a0a;
```

## 📱 Responsive Features

- Mobile-friendly design
- Touch-optimized buttons
- Adaptive grid layouts
- Collapsible admin panel

## 🔒 Security Features

- Firebase security rules
- Input validation
- CORS protection
- Secure file uploads

## 🎯 Supported Game Providers

Current providers included:
- **JDB Gaming** - Premium slot games
- **Jilli Games** - Arcade and slots  
- **Jet Gaming** - High-speed action games

Easy to add more providers using the dynamic system!

## 📊 Browser Support

- Chrome 70+
- Firefox 65+
- Safari 12+
- Edge 79+
- Mobile browsers

## 🆘 Troubleshooting

**Games not loading?**
- Check `game.json` syntax
- Verify file paths
- Check browser console

**Firebase not connecting?**
- Verify configuration keys
- Check security rules
- Test network connection

**Images not uploading?**
- Check Firebase Storage setup
- Verify file permissions
- Check file size limits

## 📄 License

This project is open source. Feel free to modify and use for your gaming platform.

## 🤝 Support

For issues or questions:
1. Check `firebase-setup.md`
2. Review browser console errors
3. Verify folder structure
4. Test Firebase connection

---

**🎮 JALWA.GAME - Where Gaming Meets Innovation! ⚡**