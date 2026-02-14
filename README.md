# Valentine Card Generator 💝

A beautiful, interactive web app that lets users create personalized Valentine's Day cards with custom names and messages, then download and share them on social media.

## Features

✨ **Personalization**
- Custom recipient name
- Personal heartfelt message
- Choose between handwritten or elegant font styles
- Custom signature

💝 **Interactive Card**
- Beautiful envelope animation
- Click to open and reveal the message
- Animated roses and effects
- Responsive design for all devices

📥 **Download & Share**
- Download as high-quality PNG image
- Easy sharing instructions for WhatsApp, Facebook, Instagram, and TikTok
- Optimized for social media

## How to Deploy to Vercel

### Method 1: Using Vercel CLI (Recommended)

1. **Install Vercel CLI**
   ```bash
   npm install -g vercel
   ```

2. **Login to Vercel**
   ```bash
   vercel login
   ```

3. **Deploy**
   ```bash
   cd /path/to/your/project
   vercel
   ```

4. **Follow the prompts:**
   - Set up and deploy? `Y`
   - Which scope? Select your account
   - Link to existing project? `N`
   - What's your project's name? `valentine-card-generator`
   - In which directory is your code located? `./`
   - Want to modify settings? `N`

5. **Your app is now live!** 🎉

### Method 2: Using Vercel Dashboard (Easiest)

1. **Go to [vercel.com](https://vercel.com)** and sign up/login

2. **Click "Add New Project"**

3. **Import from Git:**
   - Push your code to GitHub/GitLab/Bitbucket first
   - Select your repository
   - Vercel will auto-detect the settings

4. **Or Import without Git:**
   - Click "Import from" → "Import Third-Party Git Repository"
   - Or drag and drop your project folder

5. **Click "Deploy"**

6. **Your app is live!** 🚀

### Method 3: GitHub Integration

1. **Create a GitHub repository:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/yourusername/valentine-card-generator.git
   git push -u origin main
   ```

2. **Connect to Vercel:**
   - Go to [vercel.com/new](https://vercel.com/new)
   - Click "Import Git Repository"
   - Select your repository
   - Click "Deploy"

## Project Structure

```
valentine-card-generator/
├── valentine-generator.html   # Main application file
├── package.json               # Project metadata
├── vercel.json               # Vercel configuration
└── README.md                 # This file
```

## Usage

1. **Enter Details:**
   - Type the recipient's name
   - Write your personal message
   - Choose font style (Handwritten or Elegant)
   - Add your signature

2. **Preview:**
   - Click the envelope to see the opening animation
   - Check how your card looks

3. **Download:**
   - Click "Download Card" button
   - Save the PNG image to your device

4. **Share:**
   - Use the share buttons for platform-specific instructions
   - Upload your downloaded card to WhatsApp, Facebook, Instagram, or TikTok

## Technologies Used

- Pure HTML, CSS, and JavaScript
- Google Fonts (Dancing Script, Playfair Display, Cormorant Garamond)
- html2canvas library for image capture
- CSS animations and 3D transforms
- Responsive design with CSS Grid and Flexbox

## Customization

You can easily customize:
- Colors in the CSS `:root` variables
- Fonts by changing the Google Fonts imports
- Animation speeds and effects
- Card design and layout

## Browser Support

- Chrome/Edge (recommended)
- Firefox
- Safari
- Mobile browsers

## License

MIT License - Feel free to use and modify!

## Support

For issues or questions:
1. Check the browser console for errors
2. Ensure you're using a modern browser
3. Try clearing cache and refreshing

---

Made with ❤️ for Valentine's Day
