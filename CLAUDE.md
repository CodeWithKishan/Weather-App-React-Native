# CLAUDE.md — Weather App React Native

This file provides context for AI assistants working in this repository.

## Project Overview

A single-screen React Native weather app built with Expo. Users can search for any city and view current conditions plus a 7-day forecast. Data comes from [weatherapi.com](https://www.weatherapi.com/).

## Tech Stack

| Layer | Technology |
|---|---|
| Framework | React Native 0.71.8 via Expo ~48.0.6 |
| Styling | NativeWind ^2.0.11 (Tailwind CSS for RN) |
| Navigation | React Navigation 6 (native-stack) |
| HTTP | Axios ^1.3.5 |
| Persistence | @react-native-async-storage/async-storage |
| Icons | react-native-heroicons ^3.2.0 |
| Utilities | Lodash ^4.17.21 (debounce) |
| Loading UI | react-native-progress ^5.0.0 |

## Repository Structure

```
Weather-App-React-Native/
├── App.js                    # Entry point — renders AppNavigation
├── app.json                  # Expo config (name, icons, splash, orientation)
├── babel.config.js           # Babel + nativewind/babel plugin
├── tailwind.config.js        # Tailwind content paths for NativeWind
├── package.json
├── api/
│   └── weather.js            # Axios wrappers for weatherapi.com
├── constants/
│   └── index.js              # API key + weatherImages mapping
├── navigation/
│   └── appNavigation.js      # NavigationContainer + Stack.Navigator
├── screens/
│   └── HomeScreen.js         # Entire app UI lives here (~230 lines)
├── theme/
│   └── index.js              # theme.bgWhite(opacity) helper
├── utils/
│   └── asyncStorage.js       # storeData / getData wrappers
└── assets/
    ├── icons/                # sun, wind, drop, social login PNGs
    └── images/               # weather condition illustrations + bg
```

## Development Commands

```bash
# Install dependencies
npm install        # or: yarn install

# Start Expo dev server
npm start          # expo start
npm run android    # expo start --android
npm run ios        # expo start --ios
npm run web        # expo start --web
```

There is no separate build, lint, test, or type-check script. Run `npx expo start` directly if the npm scripts are unavailable.

## API Integration

**Provider:** [weatherapi.com](https://www.weatherapi.com/)

**Key location:** `constants/index.js` — `export const apiKey = '...'`

> **Security note:** The API key is hardcoded in source. Do not commit real production keys here. Use an `.env` file and `expo-constants` or a similar approach for any production deployment.

**Endpoints used (`api/weather.js`):**

| Function | Endpoint | Purpose |
|---|---|---|
| `fetchWeatherForecast(params)` | `/v1/forecast.json` | Current + 7-day forecast |
| `fetchLocations(params)` | `/v1/search.json` | City autocomplete |

Both functions accept a `params` object:
- `fetchWeatherForecast`: `{ cityName, days }` — `days` is typically `7`
- `fetchLocations`: `{ cityName }`

Errors are caught silently and return `{}`.

## Key Conventions

### Styling
- **All styling uses NativeWind className props** (Tailwind utility classes).
- The `theme` module (`theme/index.js`) exports one helper: `theme.bgWhite(opacity)` returns `rgba(255,255,255, opacity)`. Use it for translucent white backgrounds.
- Do not introduce a separate StyleSheet unless absolutely necessary — keep styling in `className`.
- Tailwind content paths are configured in `tailwind.config.js`; update this file if new directories with styled components are added.

### State Management
- **No global state library.** All state lives in `HomeScreen.js` via `useState`.
- Persistent data (the last selected city) is stored in AsyncStorage under the key `"city"`.
- If the app grows to multiple screens, introduce React Context before reaching for Redux.

### Navigation
- Single `Stack.Navigator` in `navigation/appNavigation.js`.
- `headerShown: false` is set on the Home screen.
- `LogBox.ignoreLogs` suppresses the non-serializable navigation state warning — do not remove unless the underlying cause is fixed.
- `@react-navigation/bottom-tabs` is installed but not wired up yet.

### Weather Images
- `constants/index.js` maps weatherapi.com condition strings to local `require()` image assets.
- Add new weather conditions to this map when supporting additional condition strings.
- The fallback key is `"other"` — always keep it present.

### Debounced Search
- City search in `HomeScreen.js` uses `lodash.debounce` with a **1200 ms** delay before calling `fetchLocations`.
- Do not reduce this delay significantly to avoid hammering the free-tier API.

### AsyncStorage Helpers
- Use `storeData(key, value)` and `getData(key)` from `utils/asyncStorage.js`.
- Values are strings; serialize objects with `JSON.stringify` / `JSON.parse` as needed.

## Currently Unused Dependencies

These packages are installed but not yet used:

| Package | Likely Intended Use |
|---|---|
| `expo-linear-gradient` | Gradient overlays / backgrounds |
| `lottie-react-native` | Animated weather illustrations |
| `react-native-animatable` | Entry/exit animations |
| `react-native-snap-carousel` | Swipeable forecast carousel |
| `react-native-ratings` / `react-native-star-rating` | Location rating UI |
| `@react-navigation/bottom-tabs` | Multi-tab navigation |

Do not remove them without confirming they are not part of planned features.

## Assets Reference

```
assets/images/
  bg.png              Background image used in HomeScreen
  sun.png             Sunny / Clear condition
  partlycloudy.png    Partly cloudy condition
  cloud.png           Overcast / Cloudy condition
  moderaterain.png    Light / Moderate rain conditions
  heavyrain.png       Heavy rain conditions
  mist.png            Mist condition
  avatar.png          User avatar placeholder
  line.png            Decorative divider

assets/icons/
  sun.png             UV / sunrise indicator
  wind.png            Wind speed indicator
  drop.png            Humidity indicator
  apple.png           Apple login (not implemented)
  facebook.png        Facebook login (not implemented)
  google.png          Google login (not implemented)
```

## Known Issues / Improvement Areas

1. **Hardcoded API key** — move to environment variable before any public deployment.
2. **No error UI** — failed API calls return `{}` silently; the screen shows no feedback to the user.
3. **No tests** — no Jest config, no test files.
4. **No ESLint / Prettier config** — add `.eslintrc.js` and `.prettierrc` for consistent formatting.
5. **All logic in one screen** — `HomeScreen.js` handles data fetching, state, and rendering; extract a custom hook (`useWeather`) for maintainability.
6. **No TypeScript** — the project uses plain JavaScript; migrating to TypeScript would improve reliability.

## External Documentation

- [Expo documentation](https://docs.expo.dev/)
- [React Navigation docs](https://reactnavigation.org/docs/getting-started)
- [NativeWind docs](https://www.nativewind.dev/)
- [weatherapi.com docs](https://www.weatherapi.com/docs/)
