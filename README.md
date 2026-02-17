# 🛒 Grocery Master List Web App

## What This Does

- **Master grocery list** — all 77 items from your orders pre-loaded
- **Voice input** — speak items to add them
- **BOGO highlighting** — paste Publix weekly ad items, auto-highlights matches
- **AI meal suggestions** — get recipe ideas based on what's on BOGO
- **Export to Instacart** — one-click copy of your shopping list

## Quick Setup (5 minutes)

### Option 1: Run Locally (Simplest)
1. Download `grocery-app.html`
2. Double-click to open in Chrome/Edge/Safari
3. Done! It works offline and saves to your browser.

### Option 2: Deploy to Vercel (Free Hosting)
1. Go to [vercel.com](https://vercel.com) and sign up (free)
2. Click "Add New Project"
3. Upload `grocery-app.html` 
4. Click "Deploy"
5. You'll get a URL like `your-grocery-app.vercel.app`

### Option 3: Deploy to GitHub Pages (Free)
1. Create a new repo on GitHub
2. Upload `grocery-app.html` and rename it to `index.html`
3. Go to Settings → Pages
4. Select "main" branch → Save
5. Your app will be live at `username.github.io/repo-name`

## Features Guide

### 1. Voice Input
- Click the 🎤 button
- Speak the item name
- It auto-fills the "Item name" field
- Choose category/store and click "Add Item"

### 2. Weekly BOGO Highlighting
1. Go to [publix.com/savings/weekly-ad](https://www.publix.com/savings/weekly-ad)
2. Copy BOGO item names (just the product name, one per line)
3. Paste into the "Highlight This Week's BOGOs" box
4. Click "Highlight BOGOs"
5. Items turn yellow with a ⭐ badge

**Example paste:**
```
Haagen-Dazs
Chicken Breast
Bertolli Olive Oil
```

### 3. AI Meal Suggestions
1. Highlight your BOGOs first
2. Click "Get Meal Ideas from BOGOs"
3. Claude suggests 3-4 recipes based on what's on sale
4. **Requires API key** (see setup below)

### 4. Export to Instacart
- Click "Copy Instacart List"
- Opens grouped by store (Publix / Walmart)
- Shows BOGO badges
- Paste into Instacart search or keep in a note

### API Key Setup (for meal suggestions)
1. Go to [console.anthropic.com](https://console.anthropic.com)
2. Sign up and get an API key
3. Paste it in the blue box at the top of the app
4. It's saved in your browser (never leaves your computer)

**Cost:** ~$0.02 per meal suggestion request (very cheap)

## How It Works

- **Storage:** Everything saves to `localStorage` (your browser)
- **No backend:** Runs 100% in your browser
- **Privacy:** Your data never leaves your device (except API calls to Claude for meal suggestions)
- **Offline:** Works without internet (except meal suggestions)

## Tips

- **Filter by category** — narrow down to just "Meat & Protein" or "Snacks"
- **Search** — type to find items quickly
- **BOGO-only view** — toggle "BOGO only" to see just highlighted deals
- **Delete items** — remove things you don't buy anymore
- **Portable** — works on phone, tablet, desktop

## Weekly Workflow

1. **Sunday:** Check Publix weekly ad, paste BOGOs into the app
2. **Get meal ideas:** Click the meal button, plan dinners around sales
3. **Build your list:** Filter/search for what you need this week
4. **Export:** Copy to clipboard, paste into Instacart

## Troubleshooting

**Voice input not working?**
- Use Chrome (Safari/Firefox have limited support)
- Allow microphone permissions

**Meal suggestions not working?**
- Check your API key is entered correctly
- Make sure you highlighted BOGOs first

**Items disappeared?**
- Check if you have filters active (category, BOGO-only, search)
- Clear browser cache only as last resort (you'll lose your custom items)

## Customization

The app is a single HTML file — you can edit it directly:
- Change colors (search for `bg-green-` and replace)
- Add more stores (find the store dropdown, add options)
- Modify categories (update the `categories` array)

---

**Built with:** React, Tailwind CSS, Web Speech API, Anthropic Claude API
**No tracking, no analytics, no nonsense.**