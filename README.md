# Property Project: Navanagar

A 3D property explorer set in an invented smart city, built with [Three.js](https://threejs.org/) r128 in a single HTML file.

## Features

- **52 properties in 9 areas**: towers, villas, bungalows, row houses, farmhouses, lofts, serviced suites and offices, each with illustrative prices, facilities and specifications
- **Area strip**: scroll sideways through districts, fly to one and see its facilities
- **Search, filters and compare**: search, budget, status and sort; save favourites; compare up to three homes side by side; shareable `#property-name` links
- **AI city guide**: ask in plain words for homes by size, budget, area or style (uses Claude when the page can reach it, plain word search otherwise), plus an EMI affordability helper
- **Sky and layers**: time-of-day slider, clear, cloudy, rain and fog, and noise and air-quality map layers
- **Neighbourhood facts**: Vastu badge, noise and air estimates, commute times and a view from any floor's window
- **Four-lane roads**, double-track metro and rail with platforms on both sides, train doors, and people entering and leaving every building
- **Walkthroughs**: a guided tour of every property, plus first-person walking (WASD or arrows) and a 360° city spin
- **Floor selector**: scroll to raise the tower, pick any floor and step into a furnished interior
- **Living city**: traffic with working signals, zebra crossings, parks with children playing and people walking
- **Transit**: metro, rail and buses that stop for passengers to board and get off
- **Airport**: two terminals, two parallel runways, passenger and cargo aircraft, jet bridges, stairs and ground services
- **Day, dusk and night** lighting, and a light detail mode for slower devices

## Run it

Open `index.html` in a browser with WebGL turned on. There is no build step. An internet connection is needed to load Three.js and the fonts from their CDNs.

To publish it with GitHub Pages, go to **Settings → Pages**, choose **Deploy from a branch**, then select `main` and `/ (root)`.

## Controls

| Action | Control |
| --- | --- |
| Raise the tower and change floor | Scroll |
| Enter a floor or open another property | Click it |
| Rotate a city or airport view | Drag |
| Jump to a viewpoint | Buttons at the top |
| Switch between city and airport | **Airport** / **City views** |
| Free city view | **Explore city**; drag to move or rotate, scroll to zoom |
| Walk inside a home | **Walk in person**; WASD or arrows, drag to look |
| Find, save and compare homes | **All properties** panel |
| Ask the city guide | **✦ Guide** |
| Change time, weather or map layer | **☀ Sky** |

## Note

Navanagar, its properties, airlines and prices are all fictional. Nothing here is a real listing or offer.
