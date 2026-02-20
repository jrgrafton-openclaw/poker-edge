# ♠ Poker Edge

> Texas Hold'em Quick Reference — Balatro-Inspired Design

**Live App:** https://jrgrafton-openclaw.github.io/poker-edge/

A beautiful, mobile-first Texas Hold'em poker reference app built as a single HTML file with zero dependencies (except Google Fonts). Inspired by the dark neon roguelike aesthetic of Balatro.

## Features

### 🃏 Hand Rankings
- All 10 poker hands displayed with CSS-rendered playing cards
- Rarity badges, neon glow effects, frequency stats

### 📊 Pre-Flop Odds
- 13×13 starting hand matrix with color-coded strength ratings
- Hand categories: Premium, Strong, Playable, Marginal
- Classic matchup percentages (AA vs KK, etc.)
- Key statistics (set odds, flush draw odds, etc.)

### 💡 Strategy Tips
- Beginner and intermediate tips in scannable card format
- Position play, pot odds, continuation betting, SPR, tells

### 🎲 Win Probability Calculator
- Select your hole cards and optional board cards
- Pre-flop equity from a 169-hand lookup table
- Post-flop draw equity using rule of 4/2
- Fold/Call/Raise recommendation

## Design
- Dark background with neon accents (gold, red, green, purple)
- Cinzel + Inter fonts (Google Fonts)
- CSS playing card art with suit symbols
- Mobile-first, optimized for 430px viewport (iPhone 17 Pro Max)
- PWA-ready with service worker for offline support

## Tech Stack
- Pure HTML + CSS + JavaScript
- Zero build step
- Single `index.html` file
- Service worker (cache-first)
- PWA manifest

## Development
Just open `index.html` in a browser. No build step needed.

---
Built with ♠ by James Grafton
