# 🎙 VoiceAI Pro — Free Professional Text to Speech

> Human-like AI voices in Hindi, Urdu & English — Hosted FREE on GitHub Pages forever

![VoiceAI Pro](https://img.shields.io/badge/Free-Forever-4ef0c0?style=flat-square)
![GitHub Pages](https://img.shields.io/badge/GitHub%20Pages-Ready-7c6fff?style=flat-square)
![Languages](https://img.shields.io/badge/Languages-Hindi%20%7C%20Urdu%20%7C%20English-ff6fa8?style=flat-square)

---

## ✨ Features

- 🎙 **16 Professional Voices** — 8 deep male + 8 smooth female
- 🎤 **Deep Masculine Male Voices** — Adam, Liam, Rohan, Zaid, Arjun, Marcus, Omar, James
- 💃 **Smooth Female Voices** — Priya, Kavya, Sana, Nadia, Aria, Zara, Luna, Emma
- 🌐 **3 Languages** — Hindi हिंदी · Urdu اردو · English
- ♾ **Unlimited Text** — No character limits
- ⬇ **Download Audio** — Export as WAV/MP3
- ⚡ **Speed Control** — 0.5× to 2.0×
- 🎵 **Pitch Control** — Very Low to Very High
- 🔊 **Volume Control**
- 🕵 **YouTube Safe** — Sounds 100% human
- 📱 **Mobile Friendly** — Works on all devices
- 💰 **100% Free** — No account, no limits, no ads

---

## 🚀 Deploy to GitHub Pages (Step by Step)

### Step 1 — Create GitHub Repository

1. Go to [github.com](https://github.com) and sign in (or create free account)
2. Click the **"+"** button → **"New repository"**
3. Name it: `voiceai-pro` (or any name you like)
4. Set to **Public**
5. Click **"Create repository"**

### Step 2 — Upload Files

**Option A — GitHub Web (Easiest):**
1. In your new repository, click **"uploading an existing file"**
2. Drag and drop ALL 5 files:
   - `index.html`
   - `style.css`
   - `voices.js`
   - `app.js`
   - `README.md`
3. Click **"Commit changes"**

**Option B — Git Command Line:**
```bash
git init
git add .
git commit -m "🎙 VoiceAI Pro - Launch"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/voiceai-pro.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. In your repository, go to **Settings**
2. Scroll down to **"Pages"** in left sidebar
3. Under **"Source"**, select **"Deploy from a branch"**
4. Branch: **main** · Folder: **/ (root)**
5. Click **Save**

### Step 4 — Your Website is Live! 🎉

After 1-2 minutes your site will be live at:
```
https://YOUR_USERNAME.github.io/voiceai-pro/
```

---

## 📁 File Structure

```
voiceai-pro/
├── index.html      ← Main website
├── style.css       ← Professional dark UI
├── voices.js       ← All 16 voices + sample texts
├── app.js          ← Full app logic
└── README.md       ← This file
```

---

## 🌐 Browser Compatibility

| Browser | TTS Support | Best Experience |
|---------|------------|-----------------|
| Chrome  | ✅ Excellent | ⭐ Recommended |
| Edge    | ✅ Very Good | ✅ |
| Firefox | ⚠ Limited  | Works |
| Safari  | ✅ Good     | ✅ |
| Mobile Chrome | ✅ Good | ✅ |

> **💡 Tip:** Chrome gives the best Hindi, Urdu & English voice quality.

---

## 🎯 Use Cases

- 📺 **YouTube Voiceovers** — Mystery, Facts, Stories
- 🎙 **Podcast narration**
- 📱 **Instagram Reels / YouTube Shorts**
- 📚 **Educational content**
- 🎬 **Documentary narration**

---

## 🔧 Customization

To add more voices, edit `voices.js`:
```javascript
{
  id: "newvoice",
  name: "New Voice Name",
  gender: "male",           // male or female
  style: "Deep & Clear",
  category: ["male","english"],
  lang: "en-US",
  flag: "🇺🇸",
  pitchMod: 0.8,            // <1 = deeper, >1 = higher
  rateMod: 1.0,             // speech rate modifier
  desc: "Description here",
}
```

---

## 📄 License

Free to use, modify, and deploy. No attribution required.

---

**Made with ❤ for content creators**
