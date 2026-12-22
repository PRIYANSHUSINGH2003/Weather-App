# Weather App

A browser-based weather dashboard built with HTML and JavaScript. The page requests city weather data from the Weather by API-Ninjas service through RapidAPI and renders weather measurements such as temperature, feels-like temperature, humidity, cloud cover, wind, sunrise and sunset.

## Stack

- HTML
- JavaScript
- Weather by API-Ninjas API via RapidAPI

## Run locally

1. Clone the repository.
2. Open the `Weather App` folder and review `index.html` and `script.js`.
3. Configure the weather API integration before running the page.

## Security notice

The current JavaScript implementation contains a hard-coded RapidAPI credential. It has been removed from the public source as part of this cleanup. **Revoke or regenerate that credential in RapidAPI immediately**: removing it from the latest commit does not remove it from the repository's Git history.

A browser-only application cannot keep a provider key secret. For a production deployment, call the weather provider from a small backend/serverless proxy and keep the key in that server's environment variables. Do not put a private API key in frontend JavaScript or a `REACT_APP_*` / `VITE_*` variable.
