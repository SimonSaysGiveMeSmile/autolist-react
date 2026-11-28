# AutoList — React Edition

AutoList is an AI car listing generator that writes ready-to-paste used car ads for Facebook Marketplace, Craigslist, Kijiji, AutoTrader.ca and Cars.com for private sellers, using Claude.

![AutoList car listing generator: a "Your car" form with make, model, year, price and mileage fields beside a "Your marketplace listings" panel, with EN / 中文 / FR language switch](docs/screenshot.png)

AutoList is a React + TypeScript app that turns one set of car details into polished, ready-to-paste listings for major marketplaces, in **English, Chinese (简体), and French**.

## Modern Black & White Glass Design

Clean, minimal interface with glassmorphism effects and a monochrome color scheme.

## Features

- 🌐 **Multilingual**: English, Chinese, French
- 🤖 **AI-Powered**: Claude generates tailored listings
- 📋 **Multi-Platform**: Facebook Marketplace, Craigslist, Kijiji, AutoTrader.ca, Cars.com
- 🎨 **Modern Glass UI**: Black & white glassmorphism design
- 💾 **Local Storage**: All data stays in your browser
- 🔗 **Copy, open and track**: Copy each listing, open the marketplace's post page, and mark each one as draft or posted

## How it works

You enter the car's details once (make, model, year, price, mileage, transmission, fuel type, condition, VIN, location, contact, notes and photos). The app sends one request to the Anthropic Messages API with a prompt that includes each marketplace's style and length limits (`src/lib/platforms.ts`, `src/lib/prompt.ts`), and gets back a title and body per marketplace in each language. Marketplaces do not allow automatic posting, so you copy each listing and paste it on the site's own post page.

## Getting started

```bash
npm install

# Create .env.local and add your API key
echo "VITE_ANTHROPIC_API_KEY=your-sk-ant-key-here" > .env.local

# Optional: use custom base URL
echo "VITE_ANTHROPIC_BASE_URL=https://your-proxy.com" >> .env.local

npm run dev
```

## Environment Variables

- `VITE_ANTHROPIC_API_KEY` - Your Anthropic API key (required)
- `VITE_ANTHROPIC_BASE_URL` - Custom API endpoint (optional)
- `VITE_ANTHROPIC_MODEL` - Model to use (default: claude-sonnet-4-6)

## Build for Production

```bash
npm run build
npm run preview  # Test production build locally
```

## Tech Stack

- **React 19** - UI framework
- **TypeScript** - Type safety
- **Vite** - Build tool
- **Anthropic Messages API** - AI generation (called with `fetch` from `src/services/api.ts`)
- **CSS Variables** - Theming

## Project Structure

```
src/
  components/        React components (CarForm, PlatformCard)
  lib/              Utilities and types (i18n, marketplaces, prompt, storage)
  services/         API integration (Anthropic Messages API)
  App.tsx           Main application
  App.css           Glass design styles
```

## Security

The API key is used client-side: the browser calls the Anthropic API directly with the key from `VITE_ANTHROPIC_API_KEY`, so it is visible to anyone who can open the built app. For production, consider using a backend proxy to keep your API key secure.

## License

MIT (see [LICENSE](LICENSE))
