# Travel Itinerary App

A mobile-style travel itinerary screen built with React: plan a trip, then see its flight, hotels and day-by-day activities, in light or dark mode.

This is a front-end prototype. All trip data is sample data (a 5-day Delhi to Tokyo trip), and the Google sign-in, map and weather parts are mock UI that does not call real services yet.

## What it does

- Onboarding form: pick a destination, trip length and who you travel with (light and dark versions).
- Trip view: trip card, flight card, hotel list and an activity calendar for each day.
- Detail pane: tap a trip, flight, hotel or activity to open more details next to the main view (side by side on wide screens, stacked on phones).
- Theme switch between light and dark mode.
- A small "screen selector" at the bottom to jump between screens for demos.

## Stack

- React 19, written as plain JSX components in `src/`
- Next.js 15 as the runner: `app/page.tsx` just renders `src/App.jsx`
- Plain CSS (`src/styles/global.css`) with CSS variables for the two themes
- React Context for shared state

## Setup and run

```bash
npm install      # or: pnpm install (a pnpm-lock.yaml is included)
npm run dev      # http://localhost:3000
```

Other scripts from `package.json`: `npm run build`, `npm start`, `npm run lint`.

No environment variables are needed.

## Project structure

```
app/
  layout.tsx            loads src/styles/global.css
  page.tsx              renders <App />
src/
  App.jsx               picks the screen and opens the detail pane
  contexts/
    AppContext.jsx      shared state and the sample trip data
    ThemeContext.jsx    light/dark theme
  components/
    screens/            OnboardingScreen, TripViewScreen, DetailPaneScreen
    layout/             StatusBar, BottomNavigation
    ui/                 TripCard, FlightCard, HotelList, ActivityCalendar, ActivityList,
                        Button, Input, Select, TravelCompanionSelector, UserHeader
    integrations/       GoogleAuthButton, MapView, WeatherWidget (mock UI)
  styles/global.css
public/placeholder.svg  placeholder image used by the cards
```

## How state works

- `ThemeContext` holds the current theme (light or dark) and a toggle.
- `AppContext` holds app-wide data: sign-in status, travel preferences, the active tab, the user, and the trip, flight, hotel and activity data.
- Each component keeps its own small UI state, like which item is selected, whether the detail pane is open, and form values.

## Responsive detail pane

The main view and the detail pane sit in one flex container. On wide screens they show side by side; a media query stacks them on phones.

```jsx
<div className="screen-container">
  <div className={`trip-view-container ${showDetailPane ? "with-detail-pane" : ""}`}>
    <TripViewScreen onItemClick={handleItemClick} />
  </div>
  {showDetailPane && (
    <div className="detail-pane-container">
      <DetailPaneScreen
        itemType={selectedItem?.type || "trip"}
        itemId={selectedItem?.id || ""}
        itemData={selectedItem?.data}
        onClose={handleCloseDetailPane}
      />
    </div>
  )}
</div>
```

## Why

Most trip plans end up spread over emails, booking apps and notes. I wanted to design one clean screen that shows the whole trip, flight, hotels and daily plan together, and works well on a phone.

## What I learned

- Sharing state across many components with React Context instead of passing props down every level.
- Building light and dark themes with CSS variables and a theme context.
- Making a list and detail layout that goes side by side on desktop and stacks on mobile with flexbox and media queries.
- Splitting a UI into screens, layout parts and small reusable components.

## License

MIT License with Claude Restriction. See [LICENSE](LICENSE).
