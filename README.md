# Cosmic Desktop Flow: a web workspace launcher

**A browser "desktop" that collects the web apps you use (portals, dashboards, tools) into one workspace. Launch each one as a tile into its own window, switch between them from a taskbar, and organise them into groups.**

![Workspace with app tiles for Flow Builder, Portal, Analytics and Monitoring, and a taskbar](docs/screenshots/workspace.png)

## Features

- **App tiles**: each app has a name, URL, emoji icon and colour. Click a tile to open the app in a window.
- **Windows and taskbar**: open apps show in a taskbar. Windows can be minimised, restored, refreshed and closed, and the active window comes to the front.
- **Settings**: add, edit and delete apps, and manage **groups** (for example Work, Productivity, Development) to organise them.
- **User menu**: settings and log out from the avatar menu.

![Settings: the app list with Add App, edit and delete](docs/screenshots/settings.png)

> Apps open inside an `<iframe>`. Sites that send `X-Frame-Options: DENY` or a strict `frame-ancestors` policy (Google, GitHub, Notion and others) show a blank window. Point the tiles at your own internal tools and dashboards, which usually allow framing.

## Use cases

- A single start page for a team's internal portals and dashboards.
- A kiosk or operations screen that switches between several web consoles.

## Tech stack

React 18, TypeScript, Vite, Tailwind CSS and shadcn/ui (Radix UI).

## Run it locally

```bash
npm install
npm run dev        # http://localhost:8080
npm run build      # production build in dist/
```

The sample apps and groups are defined at the top of [`src/pages/Index.tsx`](src/pages/Index.tsx). Apps you add in Settings live in memory and reset on reload.

## Project layout

```
src/pages/Index.tsx            workspace state: apps, groups, windows, z-order
src/components/Dashboard.tsx    tile grid
src/components/AppTile.tsx      one app tile
src/components/AppWindow.tsx    app window (iframe) with minimise, refresh and close
src/components/Taskbar.tsx      taskbar of open apps
src/components/Settings.tsx     manage apps and groups
src/types/app.ts               App, Group and WindowPosition types
```
