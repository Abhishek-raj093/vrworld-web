# VR World

<p align="center">
  <img src="src/assets/logo.png" alt="VR World logo" width="180" />
</p>

<p align="center">
  <img src="public/Hero.png" alt="VR World landing page preview" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />

</div>

---

## Overview

**VR World** is a responsive virtual reality landing page built with React and Vite. It presents VR games and experiences through a modern interface with animated sections, promotional banners, feature cards, app download badges, dark mode, and a demo video popup.

Built with **React 18**, **Vite**, **Tailwind CSS**, and **AOS**, the project provides a smooth, responsive experience across desktop and mobile devices.

## What You Can Do

| Feature | Details |
| :--- | :--- |
| Explore VR Content | Learn about VR games and virtual experiences |
| Watch a Demo | Open the in-page video popup |
| Browse Features | View the platform's key feature cards |
| Switch Themes | Toggle between light and dark modes |
| Download the App | View App Store and Google Play download sections |
| Navigate on Any Screen | Use responsive desktop and mobile layouts |

## How It Works

| Step | Description |
| :--- | :--- |
| 1. Discover | Review the hero section and VR platform introduction |
| 2. Explore | Browse promotional banners and platform features |
| 3. Play a Demo | Select **See Demo** to open the video player |
| 4. Get the App | Use the app download section for available platforms |

## Features

- Responsive navigation for desktop and mobile
- Light and dark theme support
- AOS scroll animations
- VR hero presentation
- Promotional banner sections
- Feature highlight cards
- App Store and Google Play download links
- YouTube demo popup
- Tailwind CSS gradient and responsive styling
- Social and contact links in the footer

## Tech Stack

- React 18
- Vite
- Tailwind CSS 3
- PostCSS
- Autoprefixer
- AOS
- React Icons
- JavaScript and JSX

## Getting Started

### Prerequisites

- Node.js 18 or newer
- npm
- A modern browser

Check the installed versions:

```bash
node --version
npm --version
```

### Open the Project

```bash
cd D:\vrworld-web
```

The project can also be opened directly in Visual Studio Code.

### Install Dependencies

Install the exact dependency versions from `package-lock.json`:

```bash
npm ci
```

Use `npm install` instead when adding or updating packages:

```bash
npm install
```

### Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

Press `Ctrl+C` to stop the development server.

To use another port:

```bash
npm run dev -- --port 3000
```

### Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### Preview the Production Build

```bash
npm run preview
```

## Available Sections

| Section | Component | Description |
| :--- | :--- | :--- |
| Navigation | `Navbar.jsx` | Logo, menu links, mobile navigation, and theme toggle |
| Hero | `Hero.jsx` | Main VR platform introduction |
| Quote | `Quotes.jsx` | Featured virtual reality quote |
| Promotional Banner | `Banner.jsx` | VR movie promotion |
| Secondary Banner | `Banner2.jsx` | Additional VR platform promotion |
| Features | `Features.jsx` | Platform feature cards |
| App Download | `AppStore.jsx` | App Store and Google Play buttons |
| Footer | `Footer.jsx` | Contact details and navigation links |
| Demo Player | `PopupPlayer.jsx` | YouTube demo popup |

## Customization

- Update global colors and fonts in `src/index.css`.
- Change the main page composition in `src/App.jsx`.
- Update the hero content and image in `src/Components/Hero/Hero.jsx`.
- Update promotional sections in `src/Components/Banner/`.
- Add or edit feature cards in `src/Components/Features/Features.jsx`.
- Update app download buttons in `src/Components/AppStore/AppStore.jsx`.
- Replace images in `src/assets/`.
- Update navigation links in `src/Components/Navbar/Navbar.jsx`.
- Update footer content in `src/Components/Footer/Footer.jsx`.

## Browser Support

- Google Chrome
- Microsoft Edge
- Mozilla Firefox
- Safari
- Other modern browsers with ES module support

## Troubleshooting

### Dependencies Cannot Be Installed

Confirm that Node.js and npm are installed, open the terminal in the project folder, and reinstall dependencies:

```bash
npm ci
```

If installation is interrupted, remove `node_modules` and retry.

### Port 5173 Is Already in Use

Start Vite with another port:

```bash
npm run dev -- --port 3000
```

Open `http://localhost:3000`, or use the alternate URL printed by Vite.

### Images Do Not Load

- Confirm that imported paths match files in `src/assets/`.
- Check that file and directory capitalization is exact.
- Restart Vite after moving or renaming assets.

### Demo Video Does Not Open

- Check the browser console for iframe or network errors.
- Confirm that the browser allows embedded YouTube content.
- Verify the demo URL in `src/Components/PopupPlayer/PopupPlayer.jsx`.

## Setup Health Checklist

| Check | Expected Result |
| :--- | :--- |
| Node.js | Installed and available in the terminal |
| npm | Installed with Node.js |
| Dependencies | `node_modules/` is created successfully |
| Development Server | Vite prints a local URL |
| Browser Page | Logo, hero, banners, features, and footer are visible |
| Production Build | `npm run build` finishes successfully |

## Project Structure

```text
vrworld-web/
├── public/
│   ├── Hero.png
│   └── vite.svg
├── src/
│   ├── assets/
│   │   ├── banner1.png
│   │   ├── banner2.png
│   │   ├── hero.png
│   │   ├── logo.png
│   │   └── website/
│   │       ├── app_store.png
│   │       ├── play_store.png
│   │       └── green-bg.jpg
│   ├── Components/
│   │   ├── Navbar/
│   │   ├── Hero/
│   │   ├── Quotes/
│   │   ├── Banner/
│   │   ├── Features/
│   │   ├── AppStore/
│   │   ├── Footer/
│   │   └── PopupPlayer/
│   ├── App.jsx
│   ├── index.css
│   └── main.jsx
├── package.json
├── package-lock.json
├── vite.config.js
└── README.md
```

## Scripts

| Command | Description |
| :--- | :--- |
| `npm run dev` | Start the Vite development server |
| `npm run build` | Create a production build |
| `npm run preview` | Preview the production build locally |
| `npm run lint` | Run ESLint |

## Development Notes

- The application is composed of reusable React components.
- Tailwind CSS utilities control layout, spacing, typography, and breakpoints.
- AOS initializes page entrance animations in `App.jsx`.
- Theme preference is stored in local storage.
- The demo popup is controlled by React state.
- Image assets are stored locally in `src/assets/` and `public/`.
