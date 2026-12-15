# Air

The air quality where you are, drawn as haze over the hills. Clean air is crisp and you can see the far ridges. As it gets worse the haze closes in, warms to dust and smoke, and the sun goes orange and then red. From "unhealthy for sensitive groups" up, a plain warning comes up with what it means for being outside, and from "unhealthy" the edges of the screen glow red.

**Use it:** https://mgilvryallen.github.io/air/

- Starts in Medford, Oregon. Tap the place name to search any town or city in the world, or tap **Where I am** to follow your location (it checks again each time the app opens).
- Shows the US Air Quality Index and its category, what it means for being outside, and when the forecast has it easing or getting worse.
- In the US (and parts of Canada and Mexico) the number is measured at the nearest EPA monitor, with its name and distance. Everywhere else, or when no monitor is reporting within about 30 miles, it's the CAMS air model's estimate.
- Tap the scene or the number for the details: particles and ozone, which one is driving the number, wind, a chart of the last day and the next three, and the full scale.
- The specks in the air thicken with fine particles and drift with the real wind. The sun and sky follow the time of day at that place, and the stars fade out in smoke.
- Now and then a bird of that part of the world passes by, picked by region and season: geese and cranes in a V when they migrate, swallows in summer, an owl or bats at night. Fewer come when the air is bad, none when it's hazardous. Add `?visit=any` to the link to call one up sooner.
- To link straight to a place, add its coordinates: `mgilvryallen.github.io/air/#42.33,-122.88/Medford`, or `#here` for your location.

## Put it on your phone

- **iPhone:** open the link in Safari, tap Share, then **Add to Home Screen**.
- **Android:** open it in Chrome, tap the menu, then **Install app** (or **Add to Home screen**).

It then opens like a regular app. Offline it shows the last reading it loaded for that place.

## Where the numbers come from

- **Measured readings:** the U.S. EPA's [AirNow](https://www.airnow.gov) hourly monitor data, from its public ArcGIS feature service (no key needed). These are the latest hourly values and haven't been fully checked yet. Particle readings use AirNow's own index, which follows the EPA's NowCast.
- **The model and the forecast:** the [CAMS](https://atmosphere.copernicus.eu) global and European air quality forecasts from the EU's Copernicus Atmosphere Monitoring Service, through [Open-Meteo](https://open-meteo.com)'s free air quality API. The global model is coarse (about 45 km, about 11 km in Europe) and can miss smoke close to a fire. Where a monitor is close, the forecast line is nudged toward what it measures now.
- **Wind** from Open-Meteo's weather forecast. **Place search** from Open-Meteo's geocoding, and the name for "where I am" from [OpenStreetMap](https://www.openstreetmap.org/copyright) through komoot's free [Photon](https://photon.komoot.io) search.

The guidance follows AirNow's wording for each category. It isn't medical advice.

## Make your own copy

Click **Use this template** on GitHub, change `DEFAULT_PLACE` in `index.html` to your own town, then go to **Settings → Pages**, set the source to the `main` branch, and GitHub hosts it for free at `your-username.github.io/air/`. No build step.

Made by [M'Gilvry Allen](https://mgilvryallen.com).
