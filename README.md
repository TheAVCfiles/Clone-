# Clone-
GeorgeCloney

## GitHub Pages Setup

This repository is configured for GitHub Pages deployment.

### Quick Setup Instructions

1. **Repository Setup**: This repository (`TheAVCfiles/Clone-`) is ready for GitHub Pages.

2. **Files Included**: All MVP files are in the root directory:
   - `index.html` - Main landing page
   - `style.css` - Styling
   - `app.js` - PWA functionality
   - `sw.js` - Service worker for offline support
   - `manifest.json` - PWA manifest
   - `icon-192.svg` & `icon-512.svg` - App icons

3. **Enable GitHub Pages**:
   - Go to **Settings > Pages** in this repository
   - Under **Source**, select branch `main` (or your preferred branch)
   - Select **root** as the folder
   - Click **Save**
   - Your site will be available at: `https://theavcfiles.github.io/Clone-/`

4. **Access on Mobile**:
   - Open the GitHub Pages URL on your mobile device
   - The site is mobile-responsive and PWA-enabled
   - **iOS**: Tap Share button → "Add to Home Screen"
   - **Android**: Tap menu → "Install app" or "Add to Home Screen"
   - The app can now be launched from your home screen like a native app

### Features

- 📱 Mobile-friendly responsive design
- 🚀 Progressive Web App (PWA) support
- 📌 Install to home screen capability
- ⚡ Service worker for offline functionality
- 🎨 Clean, modern UI

### Alternative Deployment (using /docs folder)

If you prefer to use a `/docs` folder for deployment:
1. Move all files to a `/docs` directory
2. In GitHub Pages settings, select `/docs` as the folder instead of root

### Testing Locally

To test the site locally before deployment:
```bash
# Using Python's built-in server
python3 -m http.server 8000

# Or using Node.js http-server
npx http-server -p 8000
```

Then open `http://localhost:8000` in your browser.

## License

MIT License - see LICENSE file for details.
