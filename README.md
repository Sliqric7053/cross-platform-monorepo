# Angular cross-platform Tetris demo

Companion repository for [Building Web, Desktop and Mobile apps from a single codebase using Angular](https://angular.love/building-web-desktop-and-mobile-apps-from-a-single-codebase-using-angular). The demo shares an Angular game engine across web, Electron desktop, and Capacitor mobile targets.

This is a historical Angular 11, Electron 11, and Capacitor 2 example, not a current app starter. For a local reproduction, use an isolated runtime from the [Angular 11 compatibility table](https://angular.dev/reference/versions#unsupported-angular-versions). Its supported Node versions are end-of-life; do not make one your system default or expose this demo as a production service.

## Run the web demo

From the repository root:

```sh
npm ci
npm run build:libs
npm run start:tetris
```

Open [localhost:4200](http://localhost:4200/). The `@game-engine-lib` and `@shared-lib` aliases point into `dist/`, not the libraries' sources. Build both libraries before the first start and after changes to them. To rebuild continuously while editing, run `npm run build:shared-lib:watch` and `npm run build:game-engine-lib:watch` separately.

## Run the desktop and web demos together

After installing dependencies, run `npm run build:libs` and then `npm start`. This launches the web dev server and Electron; Electron waits for port 4200. A desktop session is required for the Electron window.

The existing `npm run build` script builds the libraries and bundles Tetris, then copies web assets to both Capacitor projects. See the article for the Android Studio and Xcode setup. You do not need either mobile toolchain just to serve the web demo.
