# Samayamiiti · समयमिति

A Nepali calendar, clock, date converter, and world clock app for the browser.

[Open Samayamiiti](https://samayamiiti.vercel.app)

## Features

- View Nepal time at UTC+5:45 or switch to your device's timezone. Choose 12-hour or 24-hour time and English or Nepali numerals.
- Browse Bikram Sambat months with Gregorian dates, tithis, holidays, and festivals. Add notes to individual dates.
- Convert dates between Bikram Sambat and Gregorian calendars. See how many days a date is from today.
- Compare world clocks with offsets relative to Kathmandu.
- View sunrise, sunset, and moon phase calculations for Kathmandu.
- Open a fullscreen particle clock that responds to pointer movement.
- Enable an hourly singing bowl chime or a tick each second.

The clock uses your device's time. Calendar notes stay in this browser's local storage.

## Keyboard shortcuts

| Key | Action |
| --- | --- |
| <kbd>F</kbd> | Toggle the fullscreen clock |
| <kbd>Esc</kbd> | Exit fullscreen mode |

## Run locally

Use Node.js 22.12 or later and npm.

```sh
git clone https://github.com/qvost/samayamiiti.git
cd samayamiiti
npm ci
npm run dev
```

Open the local URL printed by Vite.

To build and preview the production app:

```sh
npm run build
npm run preview
```

The build writes static files to `dist/`.

## Stack

The app uses React 19, Vite 8, and Tailwind CSS 4. Animations use Motion and GSAP, icons use Lucide, and fonts use Geist and Geist Mono.

Date conversion uses `nepali-date-converter`. Tithi and festival calculations live in [`src/modules/astronomy.js`](./src/modules/astronomy.js) and [`src/modules/nepaliCalendar.js`](./src/modules/nepaliCalendar.js).

## Deployment

Import the repository into Vercel with the Vite preset, `npm run build` as the build command, and `dist` as the output directory.

To deploy with the Vercel CLI:

```sh
npx vercel --prod
```

## License

[MIT](./LICENSE).
