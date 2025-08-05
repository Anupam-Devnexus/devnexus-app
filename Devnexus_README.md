
# Devnexus

A desktop app built with **Vite**, **React**, and **Electron**.  
This project wraps a React frontend in Electron to create a cross-platform desktop application.

---

## Prerequisites

- [Node.js](https://nodejs.org/) (v16 or newer recommended)
- npm (comes with Node.js)

---

## Setup & Installation

1. Clone the repository:

   ```bash
   git clone <your-repo-url>
   cd <your-project-folder>
   ```

2. Install dependencies:

   ```bash
   npm install
   ```

---

## Running in Development Mode (Hot Reload)

To start the app with hot reload on both frontend and Electron processes:

```bash
npm run dev:electron
```

- This runs the Vite development server.
- Opens the Electron app window.
- Any changes you make in React components or Electron code will reload automatically.

> **Tip:** To edit the app, open your code editor and modify files under:
> - `/src` for React frontend
> - `/electron` for Electron main process

---

## Build React Frontend for Production

```bash
npm run build
```

Generates optimized production files in the `/dist` folder.

---

## Package the Desktop App (Create Installer)

```bash
npm run package
```

- Packages the app using `electron-builder`.
- Installer files are created inside the `/dist-electron` folder.
- On Windows, you’ll get an installer like `Devnexus Setup 0.0.0.exe`.

---

## Installing the App

- Locate the installer in `/dist-electron`.
- Run the installer.
- Follow the wizard to install.
- Launch the app from the Start Menu or Desktop shortcut.

---

## Project Structure

```
/electron         # Electron main process scripts (main.js, preload.js)
/public           # Static assets and icons
/src              # React frontend source code
/dist             # Production frontend build output
/dist-electron    # Electron packaged app and installer
package.json      # Project config & scripts
vite.config.js    # Vite configuration
```

---

## Useful npm Scripts

| Script          | Description                             |
|-----------------|-----------------------------------------|
| `npm run dev`    | Run Vite frontend dev server            |
| `npm run build`  | Build React frontend for production     |
| `npm run dev:electron` | Run both Vite and Electron with hot reload |
| `npm run electron` | Launch Electron app using production build |
| `npm run package` | Package app and create installer        |

---

## Tips for Development

- To see live updates, keep `npm run dev:electron` running.
- Edit React components inside `/src`.
- Modify Electron main process inside `/electron/main.js`.
- If you make dependency changes, run `npm install` again.
- For packaging on Windows, run your terminal as Administrator to avoid permissions issues.

---

## Customization

- Update app name, version, author, description in `package.json`.
- Customize app icon in the `"build"` section of `package.json` (e.g., `"icon": "public/icon.ico"`).
- Modify Electron window settings in `/electron/main.js`.

---

## Troubleshooting

- If packaging fails with errors about symbolic links or permissions, run the terminal as Administrator.
- Delete `node_modules` and reinstall dependencies if errors occur:  
  ```bash
  rm -rf node_modules
  npm install
  ```
- Clear Electron-builder cache at `%LOCALAPPDATA%\electron-builder\Cache` on Windows if you face repeated download errors.

---

Feel free to contribute or raise issues. Happy coding! 🚀

