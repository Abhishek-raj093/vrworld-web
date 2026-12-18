# VR World

A responsive virtual reality landing page built with React and Vite. The page showcases a metaverse-style VR platform with animated sections, promotional banners, feature cards, app download links, and a demo video popup.

![VR World preview](public/Hero.png)

## Features

- Responsive navigation for desktop and mobile layouts
- Light and dark theme support
- AOS-powered entrance animations
- VR games and movies promotional sections
- Feature highlight cards
- App Store and Google Play download section
- YouTube demo video popup
- Tailwind CSS styling

## Tech Stack

- React 18
- Vite
- Tailwind CSS
- AOS
- React Icons

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm

### Installation

```bash
npm install
```

### Development Server

```bash
npm run dev
```

Open the local URL displayed by Vite in your browser.

### Production Build

```bash
npm run build
```

### Preview the Production Build

```bash
npm run preview
```

### Lint

```bash
npm run lint
```

## Project Structure

```text
src/
├── App.jsx                 # Main application layout
├── main.jsx                # React entry point
├── index.css               # Global and Tailwind styles
├── assets/                 # Images and media
└── Components/
    ├── Navbar/             # Navigation and theme toggle
    ├── Hero/               # Hero section
    ├── Quotes/             # VR quote section
    ├── Banner/             # Promotional banners
    ├── Features/           # Feature cards
    ├── AppStore/           # Mobile download links
    ├── Footer/             # Footer
    └── PopupPlayer/        # Demo video popup
```

## Scripts

| Command | Description |
| --- | --- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Assets

The project includes VR and app-store artwork in:

- `src/assets/`
- `src/assets/website/`
- `public/`
