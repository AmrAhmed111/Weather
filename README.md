# Weather app

A weather card for any city: temperature, description, humidity and wind, with an icon that matches the conditions.

![The weather app page: a Cairo weather card showing 17 degrees, clear sky, 45 percent humidity and 5 km per hour wind, centered on a yellow and blue background](images/demo-full.png)

That picture is the app running with a real OpenWeatherMap response, captured and committed as `images/demo-full.png`, because the live version needed an API key in client-side JavaScript. See [Why the page shows a picture](#why-the-page-shows-a-picture).

## What the app does

- Search box for a city, results load without a page reload
- Temperature in Celsius, weather description, humidity and wind speed
- Icons for clear, rain, snow, clouds, mist and haze
- A "not found" state for a city the API does not know
- One glass card over a full-page background photo, centered on any screen

## Stack

HTML, CSS and vanilla JavaScript, no build step and no framework. Data came from the OpenWeatherMap current weather endpoint (`/data/2.5/weather`, metric units). Bootstrap Icons for the UI icons.

## What is in the repo

```
index.html              the page, showing the captured card
assets/css/style.css    layout, the glass card, the responsive rules
images/demo-full.png    the screenshot above, the whole page
images/demo.png         the card on its own, the picture the page itself shows
images/*.png            the weather icons and the not-found art
images/background.jpg   the page background
```

## Run locally

```bash
git clone https://github.com/AmrAhmed111/Weather.git
cd Weather
python3 -m http.server 8000
```

Open `http://localhost:8000`. The page is static, so it looks the same as the picture above.

## Why the page shows a picture

A page that calls OpenWeatherMap from the browser has to carry the API key in the JavaScript it ships, which means anyone can read it and spend the account's quota. That is what happened here: the key was published with the page.

Rather than rotate a key that would be published again on the next deploy, the live call was removed and the page shows a captured screenshot of the finished app. Nothing in the repository calls the API or contains a key.

If you want this running live, the key has to stay server side. The shape of it:

1. A tiny endpoint on a server or edge function that holds the key, takes a city name and returns the OpenWeatherMap JSON.
2. The page calls that endpoint instead of `api.openweathermap.org`.
3. The search box and the render code come back, and the screenshot goes away.

## What it demonstrates

Layout and state work with plain CSS and JavaScript, and a judgement call about where a secret can live: the version that worked in the browser was the version that could not keep a key private.
