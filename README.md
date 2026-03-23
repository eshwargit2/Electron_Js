# My Electron App

A simple Electron sample desktop app that loads a local HTML UI and runs as a native desktop window.

## Project Details

- App name: MyElectronApp
- Description: My Electron Desktop App
- Entry file: main.js
- Renderer page: index.html
- UI example: Task Tide to-do app (HTML + Tailwind via CDN + localStorage)
- Electron version: ^30.0.0
- Builder version: ^26.8.1

## Folder Structure

- main.js: Electron main process (creates the app window)
- index.html: Renderer process UI and client-side logic
- package.json: Scripts, metadata, and electron-builder configuration

## How Electron Works (Simple Flow)

1. Node starts Electron using the start script.
2. Electron runs main.js in the main process.
3. main.js creates a BrowserWindow.
4. BrowserWindow loads index.html in the renderer process.
5. Your HTML/CSS/JS inside index.html controls the app UI and interactions.

In this project, the app menu is hidden with Menu.setApplicationMenu(null), and a single 800x600 window is created.

## Setup

### Prerequisites

- Node.js 18 or newer (recommended)
- npm (comes with Node.js)

### Install Dependencies

Run in project root:

npm install

### Start the App

npm start

This runs:

electron .

## Build Packages (Linux)

This project is configured to build Linux packages using electron-builder.

- Build both DEB and RPM:

npm run dist

- Build only DEB:

npm run dist:deb

- Build only RPM:

npm run dist:rpm

Generated outputs are placed in the dist folder.

## Current Build Config

- appId: com.example.myelectronapp
- productName: MyElectronApp
- Linux targets: deb, rpm
- Category: Utility

## Notes

- The renderer in index.html currently uses Tailwind from CDN.
- Task data is saved in localStorage in the renderer.
- If you want Windows installer output (.exe), we can add NSIS target to electron-builder config.

## Useful Next Improvements

- Add preload.js and enable context isolation for better security.
- Move inline renderer script from index.html into a separate file.
- Add icons and metadata for production packaging.
