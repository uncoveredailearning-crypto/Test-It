# Tempo - Time Tracker

A beautiful time tracking app with goals, insights, and organization.

## Features

- ⏱️ Multiple simultaneous timers
- 📁 Folder organization
- 🎯 Goals with progress tracking
- 📊 Insights with calendar view
- ⏰ Manual time entry
- 💾 Auto-saves to localStorage

## Deploy to Vercel

### Option 1: One-Click Deploy

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https://github.com/YOUR_USERNAME/tempo)

### Option 2: Manual Deploy

1. **Push to GitHub:**
   ```bash
   git init
   git add .
   git commit -m "Initial commit"
   git branch -M main
   git remote add origin https://github.com/YOUR_USERNAME/tempo.git
   git push -u origin main
   ```

2. **Deploy on Vercel:**
   - Go to [vercel.com](https://vercel.com)
   - Click "New Project"
   - Import your GitHub repo
   - Click "Deploy"
   - Done! Your app is live.

## Local Development

```bash
npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000)

## Add App Icons

Replace these placeholder files with your actual icons:
- `public/icon-192.png` (192x192 pixels)
- `public/icon-512.png` (512x512 pixels)

## PWA Installation

Users can install the app on their devices:
- **iOS**: Safari → Share → Add to Home Screen
- **Android**: Chrome → Menu → Add to Home Screen
- **Desktop**: Click install icon in address bar

## Tech Stack

- Next.js 14
- React 18
- TypeScript
- localStorage for data persistence
