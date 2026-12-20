# Weather app

Search any city and get its current conditions: temperature, description, humidity and wind, with an icon that matches the weather.

**Demo:** https://amrahmed111.github.io/Weather/

## Features

- City search box, results load without a page reload
- Temperature in Celsius, weather description, humidity and wind speed
- Weather icons for clear, rain, snow, clouds, mist and haze
- A dedicated "not found" state for an unknown city
- Responsive layout

## Stack

HTML, CSS and vanilla JavaScript. Data comes from the OpenWeatherMap current weather endpoint (`/data/2.5/weather`, metric units). Bootstrap Icons for the UI icons.

## Run locally

```bash
git clone https://github.com/AmrAhmed111/Weather.git
cd Weather
python3 -m http.server 8000
```

Open `http://localhost:8000`, then edit the API key in `vendor/js/main.js`:

```js
const APIKey = 'YOUR_OPENWEATHERMAP_KEY';
```

Get a free key at https://openweathermap.org/api. **Do not commit the real key**; the version currently in the repo is a public one and should be rotated.

## What it demonstrates

Fetching and rendering a third party JSON API, handling its error codes, and swapping UI state based on the response.
