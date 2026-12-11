# Weather Checker

A single-page weather dashboard built with HTML, CSS, and JavaScript. It fetches current conditions from WeatherAPI and also includes a small sticky-notes panel with color choices and PDF export.

## Contents

- [Features](#features)
- [Run locally](#run-locally)
- [API key and privacy](#api-key-and-privacy)
- [Live demo](#live-demo)

## Features

- Look up current weather by a selected city and view temperature, condition, humidity, and wind details.
- Configure a WeatherAPI key in the app; the key is saved in browser `localStorage`.
- Show a live clock and date and customize the page theme.
- Use the built-in notes panel and export notes to PDF.

## Run locally

No build step or package installation is required. From the repository root, start a static server:

```sh
python3 -m http.server 8000
```

Open [http://localhost:8000/WeatherCheckerProject.html](http://localhost:8000/WeatherCheckerProject.html).

## API key and privacy

Live weather lookup requires a [WeatherAPI](https://www.weatherapi.com/) key. Enter it using the app's **Key Settings** control. The key is stored in this browser's local storage; avoid using a private key on a shared device or publishing it in the source. Weather requests are sent to WeatherAPI. Notes are stored locally in the browser.

## Live demo

[Open Weather Checker](https://styleweather.netlify.app/)
