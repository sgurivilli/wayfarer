<p align="center"><img src="screenshots/icon.png" width="96" alt="Wayfarer app icon"></p>
<h1 align="center">Wayfarer</h1>
<p align="center"><b>Plan the whole trip in one place.</b><br>An iPhone app by Swaroop (<a href="https://github.com/sgurivilli">@sgurivilli</a>)</p>

<p align="center"><img src="screenshots/screen-1.jpg" width="200" alt="Wayfarer screen 1"> <img src="screenshots/screen-2.jpg" width="200" alt="Wayfarer screen 2"> <img src="screenshots/screen-3.jpg" width="200" alt="Wayfarer screen 3"> <img src="screenshots/screen-4.jpg" width="200" alt="Wayfarer screen 4"> <img src="screenshots/screen-5.jpg" width="200" alt="Wayfarer screen 5"> <img src="screenshots/screen-6-dark.jpg" width="200" alt="Wayfarer screen 6"></p>

## About

Wayfarer keeps every part of a trip together. Set your dates and see a countdown to departure, then fill each day with plans: flights, sights, meals, stays and activities, sorted by time and easy to move between days.

Track spending against your budget by category, see how much you have left, and spot the days you overspent. Packing lists build themselves from your trip style, whether city, beach, hiking, work or cold weather, and adjust to the length of your trip. The world clock compares home and destination time and suggests good times to call home.

The home screen is a 3D globe with your plane circling it.

## Features

- Multiple trips with a live countdown
- Day-by-day itinerary sorted by time
- Move plans between days
- Budget by category with daily spend chart
- Packing lists that adapt to trip style and length
- World clock with best time to call home
- Live 3D globe and plane

## Try it

- **In a browser:** open `index.html`, or visit https://sgurivilli.github.io/wayfarer/ once GitHub Pages is turned on.
- **On your iPhone:** you need a Mac with Xcode 15 or later and Node 20 or later.

```bash
git clone https://github.com/sgurivilli/wayfarer.git
cd wayfarer
npm install
npm run ios
```

In Xcode, select the **App** target, open **Signing & Capabilities**, choose your Apple ID as the team, pick your iPhone or a simulator and press **Run**.

## How it's built

- One self-contained `index.html`: plain HTML, CSS and JavaScript with iPhone-style navigation, including a tab bar, large titles, swipe-down sheets and swipe-back.
- The 3D home-screen model is built from Three.js primitives. The iOS build bundles Three.js so it works offline.
- Capacitor 7 with Swift Package Manager, plus the Haptics, Status Bar and Splash Screen plugins.
- The app icon and launch screen are generated and live in `ios/App/App/Assets.xcassets`.
- All data is stored on the device. There are no accounts and no tracking.

| | |
|---|---|
| Bundle ID | `com.sgurivilli.wayfarer` |
| Category keywords | travel planner, itinerary, trip, packing list, budget, vacation |
| App Store listing text | [APP_STORE.md](APP_STORE.md) |

## License

MIT © Swaroop
