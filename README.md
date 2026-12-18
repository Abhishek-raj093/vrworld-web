# 🎮 VR World

<p align="center">
  <img src="src/assets/logo.png" alt="VR World logo" width="180" />
</p>

<p align="center">
  <img src="public/Hero.png" alt="VR World interface screenshot" />
</p>

<div align="center">

  <img src="https://img.shields.io/badge/-Vite-646CFF?style=for-the-badge&logo=vite&logoColor=white" alt="Vite" />
  <img src="https://img.shields.io/badge/-React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB" alt="React" />
  <img src="https://img.shields.io/badge/-JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black" alt="JavaScript" />
  <img src="https://img.shields.io/badge/-Tailwind_CSS-06B6D4?style=for-the-badge&logo=tailwindcss&logoColor=white" alt="Tailwind CSS" />
  <img src="https://img.shields.io/badge/-CSS-1572B6?style=for-the-badge&logo=css&logoColor=white" alt="CSS" />

</div>

---

## 📖 Overview

> **VR World** is a responsive virtual reality landing page for exploring immersive games and experiences. It features an animated hero section, promotional banners, platform features, app download links, dark mode, and a demo video popup.

Built with **React 18**, **Vite**, **Tailwind CSS 3**, **AOS**, and **React Icons**, the application provides a polished virtual reality experience on desktop and mobile devices.

### 🔍 What You Can Do

| Feature | Details |
| :--- | :--- |
| **Explore VR Games** | Discover an immersive platform for VR games and experiences |
| **Watch a Demo** | Open the demo video popup from the hero or promotional sections |
| **Discover Features** | View the platform's feature cards and highlights |
| **Switch Appearance** | Use the theme control to toggle light and dark modes |
| **Download the App** | Explore App Store and Google Play download links |
| **Navigate on Any Screen** | Use a responsive layout on desktop and mobile |

### 🧭 How It Works

<table>
  <tr>
    <td width="33%" align="center">
      <h3>🕶️ 1. Discover</h3>
      <p>Open the page and explore the VR World hero section.</p>
    </td>
    <td width="33%" align="center">
      <h3>🎮 2. Explore Features</h3>
      <p>Browse VR games, promotional banners, and platform benefits.</p>
    </td>
    <td width="33%" align="center">
      <h3>▶️ 3. Play a Demo</h3>
      <p>Select <strong>See Demo</strong> to open the video popup.</p>
    </td>
  </tr>
</table>

> ⚡ **Built for a smooth experience** — React renders reusable UI sections, Tailwind CSS creates the responsive layout, and AOS adds scroll animations.

## ✨ Features

- 📱 Responsive desktop and mobile navigation
- 🕶️ VR-focused hero and promotional sections
- 🎮 Platform feature cards
- ▶️ YouTube demo video popup
- 🌙 Light and dark theme support
- 🎞️ AOS entrance animations
- 📲 App Store and Google Play download section
- 🖼️ Local VR and app artwork
- 🔗 Footer navigation and social links
- 🧩 Reusable React components

## 🛠️ Tech Stack

- ⚛️ React 18
- ⚡ Vite
- 🎨 Tailwind CSS 3
- 🧰 PostCSS
- 🎯 React Icons
- 🎬 AOS
- 🟨 JavaScript and JSX

## 🚀 Getting Started

### 📋 Prerequisites

- Node.js 18 or newer
- npm
- A modern browser such as Chrome, Edge, Firefox, or Safari
- Visual Studio Code or another code editor

Check the installed versions:

```bash
node --version
npm --version
```

### 📂 Open the Project

```bash
cd D:\vrworld-web
```

The project can also be opened directly through Visual Studio Code.

### 📦 Install Dependencies

Install the exact dependency versions in `package-lock.json`:

```bash
npm ci
```

Use `npm install` instead when adding or updating packages:

```bash
npm install
```

### ▶️ Run the Development Server

```bash
npm run dev
```

Open the local URL printed by Vite, usually `http://localhost:5173`.

Vite automatically reloads the page whenever source files change. Press `Ctrl+C` to stop the server.

To use another port:

```bash
npm run dev -- --port 3000
```

### 🏗️ Build for Production

```bash
npm run build
```

The production files are generated in the `dist` directory.

### 👀 Preview the Production Build

```bash
npm run preview
```

## 🖥️ Local Preview

After starting the development server, open `http://localhost:5173` in a browser. Confirm that the navigation, hero, promotional banners, feature cards, app download section, footer, and demo popup render correctly.

Before finishing changes, run:

```bash
npm run build
```

## 🔗 Available Sections

| Section | Component | Description |
| :--- | :--- | :--- |
| `Navigation` | `Navbar.jsx` | VR World logo, menu links, mobile navigation, and theme toggle |
| `Hero` | `Hero.jsx` | Main virtual reality introduction |
| `Quote` | `Quotes.jsx` | Featured virtual reality quote |
| `VR Banner` | `Banner.jsx` | Promotional VR movies section |
| `Secondary Banner` | `Banner2.jsx` | Additional VR platform promotion |
| `Features` | `Features.jsx` | Platform feature cards |
| `App Download` | `AppStore.jsx` | App Store and Google Play buttons |
| `Footer` | `Footer.jsx` | Contact details and navigation links |
| `Demo Player` | `PopupPlayer.jsx` | Video popup controlled by React state |

## 🎨 Customization

- Update theme colors and background values in `src/index.css`.
- Change Tailwind utilities directly in the React components.
- Replace VR artwork in `src/assets/`.
- Replace app download badges in `src/assets/website/`.
- Update the app composition in `src/App.jsx`.
- Update feature cards in `src/Components/Features/Features.jsx`.
- Change navigation links in `src/Components/Navbar/Navbar.jsx`.
- Update footer content in `src/Components/Footer/Footer.jsx`.
- Replace the preview screenshot at `public/Hero.png`.

## 🌐 Browser Support

- 🌐 Google Chrome
- 🔷 Microsoft Edge
- 🦊 Mozilla Firefox
- 🧭 Safari
- ⚙️ Other modern browsers with ES module support

## 🔍 Troubleshooting

> 💡 **Quick tip:** Check the terminal and browser console first. Most setup issues are related to dependencies, ports, asset paths, theme state, or embedded video content.

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>📦 Dependencies Cannot Be Installed</h3>
      <p><strong>Symptoms:</strong> npm reports missing packages or exits with installation errors.</p>
      <p><strong>Try this:</strong></p>
      <p>Confirm that Node.js and npm are installed, open the terminal inside the project folder, and reinstall the dependencies using the package lock file.</p>
      <p>Also remove an interrupted <code>node_modules</code> folder before retrying.</p>
    </td>
    <td width="50%" valign="top">
      <h3>🚪 Port 5173 Is Already in Use</h3>
      <p><strong>Symptoms:</strong> Vite cannot start on the default local address.</p>
      <p><strong>Try this:</strong></p>
      <p>Start the development server with port 3000 instead. Open <code>http://localhost:3000</code>, or use the alternate URL printed in the terminal.</p>
    </td>
  </tr>
  <tr>
    <td width="50%" valign="top">
      <h3>🖼️ Images Do Not Load</h3>
      <p><strong>Symptoms:</strong> Blank image areas or broken asset icons appear in the page.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>Imported asset paths match files in <code>src/assets/</code>.</li>
        <li>File and directory capitalization is exact.</li>
        <li>Vite is restarted after moving or renaming assets.</li>
      </ul>
    </td>
    <td width="50%" valign="top">
      <h3>🎬 Demo Video Does Not Open</h3>
      <p><strong>Symptoms:</strong> Selecting <strong>See Demo</strong> does not display a video.</p>
      <p><strong>Check these items:</strong></p>
      <ul>
        <li>The browser allows embedded YouTube content.</li>
        <li>The browser console does not contain a network or iframe error.</li>
        <li>The demo URL is valid in <code>PopupPlayer.jsx</code>.</li>
      </ul>
    </td>
  </tr>
</table>

### ✅ Setup Health Checklist

| Check | Expected Result |
| :--- | :--- |
| 🟢 Node.js | Installed and available in the terminal |
| 🟢 npm | Installed with Node.js |
| 🟢 Dependencies | `node_modules/` is created successfully |
| 🟢 Development Server | Vite prints a local URL |
| 🟢 Browser Page | Logo, hero, banners, features, and footer are visible |
| 🟢 Production Build | `npm run build` finishes successfully |

## 📁 Project Structure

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

## 🗺️ Roadmap

| Status | Planned Enhancement |
| :---: | :--- |
| 🟢 | Improve keyboard and touch navigation |
| 🟢 | Add additional accessible labels |
| 🟡 | Implement working navigation routes |
| 🟡 | Add product detail sections |
| 🟡 | Add app and platform account links |
| 🔵 | Replace placeholder content |
| 🔵 | Add automated component and end-to-end tests |

<div align="center">

**🟢 Ready to build • 🟡 In exploration • 🔵 Planned for the future**

</div>

## 📝 Development Notes

> A lightweight, component-driven virtual reality interface built to stay simple, responsive, and easy to extend.

| Area | Implementation |
| :--- | :--- |
| 🎮 **Content** | VR platform information is rendered through reusable React components |
| 🎨 **Design System** | Tailwind CSS defines layouts, spacing, breakpoints, and typography |
| 🖼️ **Assets** | VR artwork and app badges are stored locally |
| 📱 **Responsive Layout** | Tailwind breakpoints reorganize content across screen sizes |
| 🧩 **Architecture** | Major page areas are separated into reusable React components |
| 🌙 **Theme Support** | The selected theme is stored in local storage |

<div align="center">

**Fast ⚡ • Modular 🧩 • Responsive 📱 • Easy to customize 🎨**

</div>
