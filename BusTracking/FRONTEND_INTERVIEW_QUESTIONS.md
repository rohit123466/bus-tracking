# Frontend Interview Questions: DTC Bus Tracker

Every question an interviewer is likely to ask about the **frontend** of this project, with answers
taken from the actual code in `BusTracking/frontend`. Each answer names the file to open if you
want to check or show it.

Backend, database, system design and DevOps questions are in [INTERVIEW_PREP.md](INTERVIEW_PREP.md).

**How to use it**

- **Q** is the question as an interviewer would ask it.
- **A** is the short spoken answer. Say this first.
- **Deeper** is the follow-up detail, if they keep asking.
- Questions marked ⭐ are the ones most likely to come up.

**Stack at a glance**

| Concern | Choice |
|---|---|
| UI library | React 19 (`StrictMode`, function components and hooks only) |
| Build tool | Vite 8 (Rolldown bundler), `@vitejs/plugin-react` |
| Routing | React Router 7 (`BrowserRouter`, lazy routes, `useSearchParams`) |
| HTTP | axios with interceptors, `AbortController` everywhere |
| Real time | STOMP over SockJS (`@stomp/stompjs`, `sockjs-client`), plus long polling |
| Maps | Leaflet 1.9 + react-leaflet 5, OpenStreetMap tiles, canvas renderer |
| State | Local state, custom hooks, a small `useSyncExternalStore` store, one Context (admin) |
| Lint | oxlint |
| Tests | `node --test` for pure logic, Playwright browser test with mocked API |
| Hosting | Vercel (static, SPA rewrite) or nginx in Docker (proxies `/api` and `/ws`) |

---

## Contents

1. [Project overview and pitch](#1-project-overview-and-pitch)
2. [Architecture and folder structure](#2-architecture-and-folder-structure)
3. [React hooks and component design](#3-react-hooks-and-component-design)
4. [State management](#4-state-management)
5. [Data fetching, polling and race conditions](#5-data-fetching-polling-and-race-conditions)
6. [Real-time updates (WebSocket / STOMP / long polling)](#6-real-time-updates-websocket--stomp--long-polling)
7. [Maps and rendering performance (Leaflet)](#7-maps-and-rendering-performance-leaflet)
8. [Performance, bundle size and caching](#8-performance-bundle-size-and-caching)
9. [Error handling and resilience](#9-error-handling-and-resilience)
10. [Browser APIs](#10-browser-apis)
11. [Accessibility (a11y)](#11-accessibility-a11y)
12. [Internationalisation and theming](#12-internationalisation-and-theming)
13. [Routing](#13-routing)
14. [Frontend security](#14-frontend-security)
15. [Build, tooling and deployment](#15-build-tooling-and-deployment)
16. [Testing](#16-testing)
17. [Feature deep dives (admin, conductor, seats, alerts)](#17-feature-deep-dives-admin-conductor-seats-alerts)
18. [Debugging and "what if" scenarios](#18-debugging-and-what-if-scenarios)
19. [Core JavaScript / browser concepts tied to this project](#19-core-javascript--browser-concepts-tied-to-this-project)
20. [Weaknesses and what you would improve](#20-weaknesses-and-what-you-would-improve)
21. [Behavioural questions about the frontend](#21-behavioural-questions-about-the-frontend)
22. [Rapid-fire revision sheet](#22-rapid-fire-revision-sheet)

---

## 1. Project overview and pitch

### ⭐ Q1.1 Describe the frontend in 60 seconds.

**A:** It is a React 19 single-page app built with Vite that shows live Delhi buses on a Leaflet map.
Riders can see buses moving, check arrival times at a bus stand, find which routes go between two
stands, plan a journey and get walking directions to the stop. There are also staff tools: an admin
console with a live fleet map, KPIs and a command palette, and a conductor console for seat-level
ticketing. Live positions come in two ways: STOMP over WebSocket, and HTTP long polling with ETags.
Most of the engineering work went into keeping a map with hundreds of moving buses smooth, never
showing stale or wrong data, and handling a backend that sleeps and wakes up on a free host.

### Q1.2 Who are the users and what are the main screens?

**A:**

| Route | Screen | Who |
|---|---|---|
| `/` | Explore: live map, route filter, bus details | Riders |
| `/stands` | Bus stand search, arrivals board, route finder between two stands | Riders |
| `/nearby` | Stops and buses near the user's GPS position | Riders |
| `/journey` | Journey planner with place search and walking directions | Riders |
| `/saved` | Favourite routes/stops, recent searches, arrival alerts | Riders |
| `/search`, `/replay`, `/accessibility` | Older tools: one vehicle, replay its track, wheelchair reports | Riders |
| `/seats` | Seat availability demo | Demo |
| `/conductor` | Conductor console: sell tickets, seat map, standing-area camera | Staff (JWT) |
| `/admin/:section?` | Admin console: overview, live map, routes, fleet, alerts, occupancy, health | Staff (JWT) |

### Q1.3 What was the hardest frontend problem?

**A:** Drawing hundreds of buses that update every few seconds without the map stuttering. The
first version re-rendered every marker on each update. I fixed it in layers: batch WebSocket frames
into one render every 250 ms, draw far-zoom buses as canvas dots managed outside React in a pool keyed
by vehicle ID, only draw labelled pins for buses inside the viewport, and keep prop identities stable
so react-leaflet only touches the markers that actually moved. (Section 7 has the details.)

### Q1.4 Why React and not Angular, Vue or plain JS?

**A:** The UI is many small pieces of state that change often: a selected bus, filters, live
positions, connection state. React's "UI is a function of state" model and custom hooks let me put
each concern (polling, socket, GPS, search) in one reusable hook. The ecosystem had what I needed
(react-leaflet, React Router). Vue would also have worked; Angular is heavier than this app needs.

### Q1.5 Why no Next.js / server-side rendering?

**A:** Almost every screen is live, user-specific data behind a map. SSR would not help SEO (nothing
here needs indexing) and Leaflet needs `window`, so it would have to be client-only anyway. A static
SPA can be hosted free on Vercel or served by nginx. If I needed SEO for stop pages ("bus stops near
Azadpur") I would add SSR or static generation for just those pages.

---

## 2. Architecture and folder structure

### ⭐ Q2.1 How is the frontend code organised?

**A:**

```
src/
  main.jsx            entry: init theme + language, render <App/> in StrictMode
  App.jsx             router, lazy pages, ErrorBoundary, Suspense, global ArrivalWatcher
  api/
    client.js         axios instance, interceptors, every endpoint, request de-duplication
    errors.js         classifyError(): turns any failure into { kind, message, retryable }
    connection.js     app-wide "is the backend reachable" state
  hooks/              usePolling, useBusSocket, useSearch, useUserLocation,
                      useWalkingNavigation, useNotifications, useSeatMap, useStores…
  store/              persistent.js (tiny localStorage store) + favourites, watches, theme
  components/         ui/ (Combobox, Icon, Badges, States), map/, admin/, conductor/, transit/…
  pages/              one file per route
  utils/              pure functions: geo, liveMap, journey, format, regionalWire, admin (CSV)…
  i18n/               English + Hindi dictionaries
tests/                node --test unit tests + Playwright e2e
```

**Deeper:** The rule is: pages compose, hooks fetch and subscribe, `utils/` and `store/` are pure
JavaScript with no React so they can be unit tested with plain Node.

### Q2.2 Why keep so much logic in `utils/` instead of components?

**A:** Pure functions (`busFreshness`, `feedState`, `groupStands`, `dueAnnouncements`, `toCsv`,
`expandRegional`) can be tested with `node --test` in milliseconds, without a DOM or React. Components
stay thin: they call the function and render the result. It also makes it easy to reuse the same rule
(e.g. "a GPS fix older than 2 minutes is stale") in the map, the list and the alerts.

### Q2.3 How do pages talk to the backend?

**A:** Only through `api/client.js`. It exports one function per endpoint (`getStandArrivals`,
`getRegionalBuses`, `sellTicket`…). Components never build URLs or call axios directly. That gives one
place for the base URL, timeouts, auth headers, error reporting and request de-duplication.

### Q2.4 What is a custom hook and which ones did you write?

**A:** A function starting with `use` that calls other hooks, so stateful logic can be reused across
components. Mine:

| Hook | Job |
|---|---|
| `usePolling` | Fetch now and every N ms, abort on key change, back off on errors, pause when tab hidden |
| `useBusSocket` | STOMP subscription to `/topic/buses`, batched updates, reconnect status |
| `useSearch` | Debounced search with cancellation of the previous request |
| `useUserLocation` | One shared GPS watch for the whole app, permission handling |
| `useWalkingNavigation` | Walking route, progress, off-route re-routing with a cooldown |
| `useNotificationPermission` | Browser notification permission, kept in sync |
| `useSeatMap` | Seat map for a bus + journey segment, keeps from/to stops valid |
| `useStore`, `useConnection`, `useT`, `useNow`, `useMediaQuery` | Small subscriptions (`useStores.js`) |

### Q2.5 Why did you write your own data-fetching hook instead of React Query / SWR?

**A:** Partly to learn it, and partly because I needed specific behaviour: aligning the next poll to
the server's `X-Next-Update-In` header, passing the previous answer to the fetcher for long polling,
treating 4xx as "don't retry" and 5xx/network as "retry with backoff". `usePolling` does what React
Query's `refetchInterval`, `retry`, `refetchOnWindowFocus` and `keepPreviousData` do. In a team
project I would use TanStack Query and plug these rules into it.

---

## 3. React hooks and component design

### ⭐ Q3.1 Explain `useEffect` cleanup with an example from your code.

**A:** The function returned from an effect runs before the effect runs again and on unmount. In
`usePolling` the cleanup sets `disposed = true`, clears the timer, aborts the in-flight request and
removes the `visibilitychange` and `online` listeners. Without it, a page you left would keep polling
and call `setState` on an unmounted component, and changing the selected stop would leave two loops
running.

### ⭐ Q3.2 What is the "latest ref" pattern and why do you use it?

**A:** Store a callback in a ref and update the ref after every render:

```js
const fetcherRef = useRef(fetcher);
useEffect(() => { fetcherRef.current = fetcher; });
```

The effect that runs the polling loop calls `fetcherRef.current(...)`, so it always uses the newest
function but does **not** list `fetcher` as a dependency. If it did, every parent render (which
creates a new arrow function) would tear down and restart the polling loop. I use the same pattern in
`useSearch`, `useWalkingNavigation` (`onStopRef`) and the map layers (`useClick`, `latest`).

**Deeper:** React's upcoming `useEffectEvent` is the official form of this pattern.

### Q3.3 `useMemo` vs `useCallback` vs `React.memo`: where did each actually matter?

**A:**

- `React.memo` on `BusPin`, `RouteStop`, `StopPin` (`components/map/TransitLayers.jsx`): a pin re-renders
  only if its primitive props (id, lat, lng, selected, label) change.
- `useMemo` for `usePosition(lat, lng)` so the `[lat, lng]` array keeps the same identity until the
  numbers change. react-leaflet calls `setLatLng` whenever the array identity changes, so without
  this every pin would be moved on every render.
- `useMemo` for the dots/pins split of the whole fleet and the filtered `dotColors` object.
- `useCallback` for `refresh` in `usePolling`, `dismiss`/`announce` in `ArrivalWatcher`, and `t` in
  `useT`, so children and effect dependency lists see a stable function.

**Deeper:** Memoisation only helps when something downstream compares identity. I added it where
profiling showed react-leaflet re-applying props, not everywhere.

### Q3.4 What does `StrictMode` do and did it find bugs?

**A:** In development it renders components twice and mounts, unmounts and re-mounts effects once,
to surface missing cleanups and impure renders. It is why every effect here cleans up properly: the
STOMP client is deactivated, the GPS watch is reference-counted, timers are cleared. A
non-cleaned-up socket would show as two connections in dev.

### Q3.5 Why is `key` important in lists? Give an example where it mattered.

**A:** React uses `key` to match old and new list items. Bus pins are keyed by `vehicleId`, so when
the list reorders, each bus keeps its own marker instead of React moving markers between buses.
`ArrivalWatcher` renders one `<WatchPoller key={w.id}>` per alert, so removing an alert unmounts
exactly that poller.

**Deeper:** I also use `key` to **reset** state on purpose: `ErrorBoundary` is keyed by the first
path segment, so going to another page creates a fresh boundary and clears an old crash.

### Q3.6 Why is `ErrorBoundary` a class component?

**A:** Error boundaries need `getDerivedStateFromError` / `componentDidCatch`, which only exist on
classes. I wrap the class in a small function component that reads `useLocation()` to compute the
reset key, since hooks can't be used inside the class.

### Q3.7 What is `useSyncExternalStore` and where do you use it?

**A:** It is React's official way to subscribe to state that lives outside React, safely with
concurrent rendering (no "tearing" where two components see different values in one render). I pass
it a `subscribe` function and a `getSnapshot` function. I use it for the localStorage stores
(`useStore`), the backend connection state (`useConnection`) and the shared GPS location
(`useUserLocation`).

### Q3.8 Where do you use Context and why only there?

**A:** Only in the admin console (`components/admin/adminContext.js`). `AdminConsole` polls stats,
live positions and alerts once and provides them, plus `toast` and `expireSession`, to all seven
sections. Without it each section would start its own polls. Everywhere else I prefer small external
stores, because Context re-renders every consumer whenever its value changes.

### Q3.9 What is `useId` for?

**A:** It generates a unique, stable ID per component instance, safe with SSR. `Combobox` and
`CommandPalette` use it to build `id`s for the input, the listbox and each option, which ARIA needs
(`aria-controls`, `aria-activedescendant`). Two comboboxes on the same page never clash.

### Q3.10 How do `lazy` and `Suspense` work in your app?

**A:** Every page is `lazy(() => import('./pages/X'))`, so its code is a separate chunk downloaded on
first visit. `<Suspense fallback="Loading…">` shows while the chunk loads. The admin console does the
same per section. The rider landing page doesn't download the admin or conductor code.

### Q3.11 Controlled vs uncontrolled inputs: which do you use?

**A:** Controlled. `Combobox` takes `value` and `onInputChange` from its parent, so the parent owns
the query, can debounce it with `useSearch`, put it in the URL, or clear it.

### Q3.12 How do you avoid prop drilling?

**A:** Custom hooks that subscribe directly (`useStore(favourites)`, `useConnection()`,
`useUserLocation()`), so any component can read shared state without passing it through parents.
Context only for the admin console's shared polls.

### Q3.13 What re-renders a component?

**A:** Its own state changing, its parent re-rendering (unless it's `memo` and props are equal), or a
context/external store it subscribes to changing. That is why the map layers get primitive props and
stable objects: so the parent's 250 ms socket updates don't cascade into every marker.

---

## 4. State management

### ⭐ Q4.1 Why no Redux / Zustand?

**A:** The app has little truly global state: theme, language, favourites, alerts, connection status
and GPS position. Everything else is server state (handled by `usePolling`) or local UI state. For
the global pieces I wrote `createPersistentStore` (`store/persistent.js`, ~50 lines): a value, a set
of listeners, `get`/`set`/`subscribe`, saved to localStorage, read with `useSyncExternalStore`. That is
essentially what Zustand gives you. If the app grew, Zustand would be my first choice.

### Q4.2 Walk me through `createPersistentStore`.

**A:**

1. On creation it reads `localStorage[key]`, parses JSON, and runs a `validate` function. Corrupt or
   unexpected data falls back to the default.
2. `set(next)` accepts a value or an updater function, writes to localStorage inside `try/catch`
   (storage can be full or blocked in private mode, then it just lives in memory), then notifies
   listeners.
3. It listens to the `storage` event, so a change in another tab updates this tab too.
4. `subscribe` returns an unsubscribe function, exactly the shape `useSyncExternalStore` wants.

### Q4.3 How do you separate server state and client state?

**A:** Server state (buses, arrivals, seat maps) comes from `usePolling`, is cached per `key`, and is
never copied into a store. Client state (theme, favourites, alerts, selected bus) lives in stores or
`useState`. Filters and selections that should survive a reload or be shareable go in the URL.

### Q4.4 What state lives in the URL?

**A:** Admin fleet filters and the selected route on the live map (`useSearchParams` in
`FleetSection`, `LiveMapSection`), the route finder's from/to stands (`RouteFinder`), and the admin
section itself (`/admin/:section`). So a link can be shared, and Back/Forward work.

### Q4.5 How do you sync state across browser tabs?

**A:** The `storage` event fires in other tabs when localStorage changes. The persistent store
re-reads its key and notifies listeners, so favourites, theme and language update everywhere.
Arrival alerts store which buses were already announced, so two open tabs don't both notify.

### Q4.6 How do you validate data read from localStorage?

**A:** Each store takes a `validate` function. For example `watches` checks it's an array where every
item has a string `stopId` and finite `lat`/`lng`; theme must be one of `system|light|dark`. Anything
else (old format, manual edit, corruption) falls back to the default instead of crashing.

---

## 5. Data fetching, polling and race conditions

### ⭐ Q5.1 Explain `usePolling` end to end.

**A:** `usePolling(key, fetcher, { interval, ... })` returns `{ data, error, loading, updatedAt, refresh }`.

1. When `key` changes, the effect cleanup aborts the old request and stops the old timer, and a new
   loop starts. Old data is cleared (unless `keepPrevious`), so you never see stop A's arrivals under
   stop B's title.
2. `run()` skips if a request is already in flight, so requests never overlap.
3. Each run gets a fresh `AbortController`.
4. On success: reset the failure count, store the data, schedule the next run after `interval`, or
   after `nextDelay(data)` if given (used to poll right after the server's next update).
5. On failure: keep the last good data, classify the error, and if it is retryable schedule a retry
   with exponential backoff `max(interval, 5s) × 2^(failures−1)` capped at `maxBackoff` (60 s). A
   404/400 isn't retried automatically.
6. While the tab is hidden it doesn't fetch; on `visibilitychange` or `online` it refreshes at once
   if the data is old.
7. On unmount everything is cancelled.

### ⭐ Q5.2 What is a race condition in the frontend and how do you prevent it?

**A:** The user clicks stop A, then quickly stop B. If A's request is slower, its response arrives
last and overwrites B's data. I prevent it three ways:

- **Abort:** the old request is aborted when the key changes (`AbortController`).
- **Ignore:** after `await`, check `disposed` / `ctrl.signal.aborted` / a generation counter before
  calling `setState`.
- **Tag results:** `usePolling` stores the `key` with the state and only returns it when it matches the
  current key.

`useWalkingNavigation` uses a `generationRef` that is bumped on start/stop; any response from an
older generation is dropped.

### Q5.3 What is debouncing and where do you use it?

**A:** Waiting until the user stops typing before doing work. `useSearch` waits 300 ms after the last
keystroke before searching stands or places, and aborts the previous request. That avoids one request
per letter, and respects Nominatim's usage policy for place search.

**Follow-up: debounce vs throttle?** Debounce runs once after activity stops. Throttle runs at most
once per interval during activity. My socket batching (flush at most every 250 ms) is closer to
throttling, and `ResizeObserver` → `requestAnimationFrame` is frame-throttling.

### ⭐ Q5.4 Explain the request de-duplication in `api/client.js`.

**A:** Two panels can poll the same stop at the same moment. `sharedGet` keeps a `Map` of in-flight
requests by URL + query string. A second caller for the same key gets the same promise, so the
server sees one request. Each caller still has its own `AbortSignal`: a counter tracks how many
callers are waiting, and the real request is aborted only when **all** of them have aborted. One
panel closing doesn't cancel the other's data.

### Q5.5 How do you handle timeouts?

**A:** The axios instance has a 30 s timeout, transit calls 60 s (the free backend can take a while to
wake), Nominatim 10 s. A timeout becomes `kind: 'timeout'`, which is retryable, with the message "The
server took too long to answer. It may be starting up."

### Q5.6 How did you implement CSV export of the whole fleet efficiently?

**A:** `getAllAdminBuses` fetches page 0 (500 rows) to learn `totalPages`, then fetches the remaining
pages **in parallel** with `Promise.all`, capped at 20 pages. It reports whether the export is
complete. Then `toCsv` builds the file and it's downloaded via a `Blob` URL.

### Q5.7 Why do you pause polling in background tabs?

**A:** Nobody is looking, so it wastes battery, data and server capacity. Browsers also throttle
timers in hidden tabs. `usePolling` checks `document.hidden` and resumes with an immediate refresh on
`visibilitychange`. The exception is `ArrivalWatcher` (`pauseWhenHidden: false`), because the whole
point of an alert is to tell you while you're in another tab.

### Q5.8 Optimistic updates: did you use them?

**A:** No, on purpose. Selling a ticket must reflect what the server accepted, because another
conductor might have taken the seat. The UI waits for the response, shows the server's error message
("Seat 05 is already occupied from B to C."), and reloads the seat map. For favourites, which are
local only, the update is instant anyway.

---

## 6. Real-time updates (WebSocket / STOMP / long polling)

### ⭐ Q6.1 How does the WebSocket connection work?

**A:** `useBusSocket` creates a `@stomp/stompjs` `Client` whose transport is `new SockJS(WS_BASE)`.
On connect it subscribes to `/topic/buses`. Each message is one bus position as JSON. It keeps a map
`vehicleId → latest event`. `reconnectDelay: 4000` makes STOMP reconnect automatically. The hook
exposes `status`: `connecting` (never connected), `connected`, or `reconnecting` (was connected, lost
it), so the UI can say the right thing.

### Q6.2 Why STOMP and SockJS rather than a raw WebSocket?

**A:** STOMP adds topics and subscriptions on top of WebSocket, which Spring supports out of the box
(`/topic/buses`). SockJS falls back to HTTP streaming/polling if a proxy or network blocks
WebSockets. The cost is a bigger bundle and the Vite `define: { global: 'globalThis' }` workaround,
because sockjs-client expects Node's `global`.

### ⭐ Q6.3 Hundreds of messages arrive per feed update. How do you avoid lagging the browser?

**A:** I don't call `setState` per message. Messages go into a plain `pending` object (latest per
bus), and a 250 ms timer flushes it in **one** `setPositions(prev => ({ ...prev, ...batch }))`. So
hundreds of messages become at most 4 renders a second. If the tab is hidden the flush is skipped
and frames keep accumulating (only the latest per bus), then one flush happens when the tab is shown.

### Q6.4 What happens when the connection drops?

**A:** `onWebSocketClose` sets `connected=false` and `status='reconnecting'`, STOMP retries every 4 s,
and on reconnect it subscribes again. A `disposed` flag stops a client that was replaced (e.g. by
StrictMode's remount) from marking the new one as down. Separately the global connection banner shows
"reconnecting" or "offline".

### ⭐ Q6.5 Explain the long polling on the Live Map.

**A:** `getRegionalBuses` sends the ETag of the answer it already shows (`known=...`) and `waitMs`.
If the server supports it, it **holds** the request until the data changes or the wait expires.
- Data changed → 200 with new data.
- Nothing changed → 204, and the client keeps showing the previous answer.

So new positions appear as soon as the server has them instead of at the next guess of a poll
interval, with no wasted requests. The ETag and the server's `X-Wait-Max` are kept in a `WeakMap`
keyed by the answer object, so they're garbage-collected with it.

### Q6.6 Polling vs long polling vs SSE vs WebSocket: when would you pick each?

**A:**

| Technique | Good for | In this app |
|---|---|---|
| Short polling | Simple, cache-friendly, low change rate | Stand arrivals, admin stats |
| Long polling | Near-real-time over plain HTTP, works through any proxy | Live map (`/buses/regional`) |
| SSE | One-way server → client streams, auto-reconnect built in | Would also fit bus positions |
| WebSocket | Two-way, high frequency | `/topic/buses` per-bus stream |

The source data only changes every ~11 s, so long polling gives almost the same freshness as a
socket with simpler infrastructure and HTTP caching.

### Q6.7 Why is there a compact wire format and what does `expandRegional` do?

**A:** The regional answer can hold hundreds of buses. Sending an array of objects repeats every
field name for every bus. The compact format is **column-oriented**: one array per field, positions as
integers (`round(degrees × 100000)`), timestamps as an age relative to `fetchedAt`, and trip IDs that
start with the route ID shortened with a `^` prefix. `utils/regionalWire.js` turns it back into the
normal `{ buses: [...] }` shape in one loop, so no other code knows the compact format exists. A
non-compact answer passes through unchanged, so old servers and test fixtures still work.

---

## 7. Maps and rendering performance (Leaflet)

### ⭐ Q7.1 How do you render hundreds of moving buses smoothly?

**A:** A "dense map" strategy instead of clustering (`components/map/TransitLayers.jsx`):

1. **Zoomed out (< 14):** each bus is a small `circleMarker` on a **canvas** (`preferCanvas`), not a DOM
   element. Hundreds of canvas dots are cheap.
2. **Dots are managed outside React** in a pool (`Map` by vehicleId). On each update: a bus that moved
   gets one `setLatLng`, a bus whose state changed gets one `setStyle`, a new label gets
   `setTooltipContent`. Nothing else is touched. Buses that disappeared are removed.
3. **One click listener** on the feature group serves every dot (event delegation), reading the
   `vehicleId` stored in the marker options.
4. **Zoomed in (≥ 14):** labelled DOM pins are drawn only for buses inside the viewport padded by 25%.
5. Pins are `memo` and only get primitive props; positions and event handlers keep identity.
6. Style objects are shared and frozen (`pathStyle` cache), so `setStyle` only runs when the style
   really changes.
7. Buses with GPS older than 2 minutes are not drawn at all.

### Q7.2 Why not marker clustering?

**A:** Clustering hides individual buses and makes clusters jump around as buses move, which is
confusing for live tracking. Riders want to see each bus. Canvas dots at low zoom keep every bus
visible and clickable, and cost less than recalculating clusters on every update.

### Q7.3 Why does react-leaflet re-apply props when "nothing changed"?

**A:** It compares props by identity. `position={[lat, lng]}` creates a new array every render, so it
calls `setLatLng` every time. Same for a new `pathOptions` object (`setStyle`) or a new
`eventHandlers` object (removes and re-adds listeners). That's why I memoise positions with
`usePosition`, cache styles, and build event handlers once with `useClick` + a latest-ref.

### Q7.4 What does `AutoResize` fix?

**A:** Leaflet measures its container once. When the side panel collapses or the bottom sheet is
resized, the map gets grey tiles or a wrong centre. A `ResizeObserver` on the container calls
`map.invalidateSize()`, inside `requestAnimationFrame` so many resize events in one frame cause one
recalculation.

### Q7.5 How do `FitBounds` and `ViewTracker` work?

**A:** They are "renderless" components (return `null`) that use `useMap()`. `FitBounds` zooms to a
set of points only when `fitKey` changes, not on every data refresh, otherwise the map would jump
back while the user is panning. `ViewTracker` reports `{ zoom, bounds }` on `moveend`/`zoomend` so the
bus layer can decide between dots and pins and which pins are in view.

### Q7.6 How do you show data freshness on the map?

**A:** `busFreshness()` returns LIVE (≤ 30 s), DELAYED (30–120 s) or STALE. Live and delayed buses get
different colours (with a legend); stale ones are hidden. Buses whose reported route is unconfirmed
(`routeCheck === 'OFF_ROUTE'`) are drawn as dashed rings and can be hidden with a toggle. For the
feed as a whole, `feedState()` says live / stale (no success in 45 s) / down / error, and the UI
shows a banner.

### Q7.7 Why was Leaflet put in its own chunk?

**A:** Leaflet and react-leaflet change far less often than my code. In `vite.config.js` a code
splitting group puts them in a separate `leaflet` chunk with its own content hash, so after a
deploy users re-download only the app chunk; the Leaflet chunk stays in the browser cache.

### Q7.8 Leaflet vs Google Maps vs Mapbox?

**A:** Leaflet with OpenStreetMap tiles is free, needs no API key or billing, and is small. Google
Maps and Mapbox GL have better vector maps and 3D, but cost money at scale. For production traffic I'd
use a paid tile provider or self-host tiles, because OSM's public tile servers have a usage policy.

---

## 8. Performance, bundle size and caching

### ⭐ Q8.1 What did you do for performance? List it.

**A:**

- Route-level and admin-section code splitting with `lazy`.
- Leaflet in its own long-cached vendor chunk.
- Canvas rendering, pooled markers, viewport culling (section 7).
- Socket frames batched into ≤ 4 renders/second.
- Request de-duplication, abort of stale requests, no overlapping polls.
- Polling paused in hidden tabs; long polling instead of fast polling.
- Compact column-oriented payload for the biggest response.
- Immutable caching of hashed assets, `no-cache` for `index.html`, gzip in nginx.
- Memoisation where react-leaflet compares identity.

### Q8.2 How would you measure frontend performance?

**A:** Chrome DevTools Performance panel for long tasks and frame drops while buses update; React
DevTools Profiler with "highlight updates" to see what re-renders; Lighthouse for LCP, CLS and INP;
the Network panel for payload sizes and duplicate requests. Core Web Vitals in production via the
`web-vitals` library or Vercel analytics.

### Q8.3 Explain your caching headers.

**A:** Vite puts a content hash in every file under `/assets/` (`index-3f9a1c.js`). If the content
changes, the name changes, so those files are safe to cache forever: `max-age=31536000, immutable` in
nginx (7 days on Vercel). `index.html` is `no-cache`, so the browser always checks for a new version
and picks up a deploy on the next load. API responses keep the backend's own headers.

### Q8.4 What are Core Web Vitals and what would hurt them here?

**A:** LCP (largest content paint, loading), INP (interaction to next paint, responsiveness), CLS
(layout shift, stability). Here: map tiles and the JS bundle affect LCP; heavy re-renders on socket
updates would hurt INP; panels that pop in after data loads cause CLS, which is why `States.jsx` has a
`SkeletonList` placeholder shaped like the content.

### Q8.5 How do you prevent memory leaks?

**A:** Every effect cleans up: intervals, timeouts, event listeners, `ResizeObserver`, STOMP client,
GPS watch, `AbortController`. The marker pool is cleared on unmount. Blob URLs are revoked after
download. `WeakMap`s hold per-answer metadata so it is freed with the answer. The in-flight request
map deletes entries when they settle.

### Q8.6 What is tree shaking and does your code allow it?

**A:** The bundler removes exports nobody imports. It needs ES modules and no side effects at import
time. `api/client.js` exports named functions, so unused endpoints are dropped. Modules like
`connection.js` and `persistent.js` do add `window` listeners at import, which is a deliberate side
effect.

---

## 9. Error handling and resilience

### ⭐ Q9.1 How do you handle API errors?

**A:** Every failure goes through `classifyError(err)` (`api/errors.js`) and becomes
`{ kind, status, message, retryable }`:

| Kind | Cause | Retry? |
|---|---|---|
| `aborted` | We cancelled it | No (ignored) |
| `offline` | `navigator.onLine === false` | Yes |
| `timeout` | No answer in time | Yes |
| `unreachable` | No response at all (server down, DNS, CORS) | Yes |
| `starting` | 502/503/504 while the host boots | Yes |
| `not-found` | 404 | No |
| `bad-request` | Other 4xx | No |
| `server` | 5xx | Yes |

Pages show `error.message`; `usePolling` uses `retryable` to decide whether to back off and retry.

### ⭐ Q9.2 The backend is on a free tier that sleeps. How does the UI handle cold starts?

**A:** `api/connection.js` is a small app-wide state machine fed by the axios interceptors:
`connecting → online`, or `waking` (never answered yet), `reconnecting` (answered before, lost it) or
`offline`. If the first request is still pending after 6 s, the state becomes `waking`, and the
banner says the server is waking up instead of showing an error. Gateway errors (502/503/504) count
as "still starting". Any other HTTP status, even a 404, proves the server is up.

### Q9.3 What does your Error Boundary catch and not catch?

**A:** It catches errors thrown while **rendering** a page, including a lazy chunk that fails to load
after a redeploy replaced the old files. It shows "Something went wrong on this page" with a Reload
button, while the nav bar keeps working. It does **not** catch errors in event handlers, timers or
promises; those are handled with `try/catch` and error state.

### Q9.4 What does the user see while data loads, fails or is empty?

**A:** `components/ui/States.jsx` has shared loading, error (with retry) and empty components, so
every screen handles all three states the same way. When a refresh fails, the last good data stays
visible with a "stale" note instead of disappearing.

### Q9.5 How do you handle an expired admin token?

**A:** `useAdminPolling` wraps `usePolling`; if an admin endpoint returns 401/403, it calls
`expireSession()`, which clears the token and shows the login form, rather than every section showing
its own error.

---

## 10. Browser APIs

### ⭐ Q10.1 How does geolocation work in your app?

**A:** `hooks/useUserLocation.js` keeps **one** `watchPosition` for the whole app, shared by every page
that needs it, with a reference count: the watch stops when the last user unmounts. It never prompts
on its own: on load it checks the Permissions API; if permission is already granted it starts, otherwise
it waits for the user to tap "Use my location" (`locate()`, which calls `getCurrentPosition`). Errors
are mapped to helpful messages (denied / unavailable / timeout), and on a temporary error the last good
position is kept. The position is never stored or sent anywhere except as query parameters for nearby
searches.

**Deeper:** Geolocation only works on HTTPS or localhost. Older Safari has no Permissions API, so the
`catch` falls back to "idle, waiting for a tap".

### ⭐ Q10.2 Explain walking navigation.

**A:** `useWalkingNavigation` fetches a walking route from the backend (OpenRouteService, or a straight
line if not configured) to the chosen stop, or finds the nearest stop first. On every GPS update it
computes progress along the route on the client: distance remaining, current manoeuvre, and time left
in proportion. It re-fetches only if the user is off route (more than `max(45 m, 2 × GPS accuracy)`)
and the last fetch was over 30 s ago, or if the target stop changed. It ignores fixes worse than
±150 m and stops when the remaining distance is under 15 m.

### Q10.3 How do browser notifications work for arrival alerts?

**A:** Permission is only requested from a click (`useNotificationPermission().request()`), as
browsers require. It re-syncs if the user changes it in site settings (Permissions API `change` event
and window `focus`). `ArrivalWatcher` creates `new Notification(title, { tag })`; the `tag` makes the
OS replace rather than stack duplicates. There is always an in-app toast as well, because some mobile
browsers only allow notifications from a service worker.

### Q10.4 Which other browser APIs did you use?

**A:**

| API | Use |
|---|---|
| Page Visibility (`document.hidden`, `visibilitychange`) | Pause polling and socket rendering |
| `online` / `offline` events, `navigator.onLine` | Offline banner, refresh on reconnect |
| `AbortController` | Cancel fetches |
| `ResizeObserver` + `requestAnimationFrame` | Keep the map sized correctly |
| `matchMedia` | System dark mode, responsive layout (`useMediaQuery`) |
| `localStorage` + `storage` event | Persistence and cross-tab sync |
| Permissions API | Know geolocation/notification permission without prompting |
| `Blob` + `URL.createObjectURL` | CSV download |
| `WeakMap` | Per-response metadata |

### Q10.5 How does the CSV download work without a server endpoint?

**A:** Build the CSV string, wrap it in a `Blob` with type `text/csv`, create an object URL, add a
temporary `<a download="fleet-<timestamp>.csv">`, click it, remove it, and revoke the URL a second later.

---

## 11. Accessibility (a11y)

### ⭐ Q11.1 What did you do for accessibility?

**A:**

- A **skip link** ("Skip to content") as the first focusable element.
- `Combobox` follows the **WAI-ARIA 1.2 combobox pattern**: `role="combobox"`, `aria-expanded`,
  `aria-controls`, `aria-activedescendant`, `role="listbox"`/`option`, `aria-selected`; arrow keys,
  Enter and Escape work.
- **Live regions**: toasts and results use `aria-live="polite"`; the stop progress list uses
  `assertive` for "next stop" announcements.
- Icon-only buttons have `aria-label`s; menus have `aria-expanded` and close on Escape, returning
  focus to the button.
- `prefers-reduced-motion` turns animations off.
- `<html lang>` follows the chosen language so screen readers pronounce Hindi correctly.
- Status is never colour-only (legend text, dashed ring for "unconfirmed").
- Error boundary fallback uses `role="alert"`.

### Q11.2 How does the command palette manage focus?

**A:** It's a modal dialog (`role="dialog"`, `aria-modal="true"`). On open it remembers
`document.activeElement` and focuses the input; on close the effect cleanup puts focus back where it
was. Tab is trapped (the input is the only stop), Escape or clicking the backdrop closes it. Options are
navigated with `aria-activedescendant`, so focus stays in the input while the highlighted option changes.

### Q11.3 Why `onMouseDown={e => e.preventDefault()}` on options?

**A:** Clicking an option would first blur the input, which closes the list before the `click`
arrives, so the click would be lost. Preventing default on mousedown keeps focus in the input and the
click goes through.

### Q11.4 How is a map made accessible?

**A:** A map is hard for screen reader users, so the same information is always available as lists:
arrivals board, nearby stops, route timeline, bus list. Pins have `title`s, map controls have labels,
and the map is never the only way to reach a feature.

### Q11.5 How would you test accessibility?

**A:** Keyboard-only walkthrough of every flow; screen reader checks (NVDA/VoiceOver); axe DevTools or
`@axe-core/playwright` in the e2e test; Lighthouse accessibility score; contrast checking in both themes.

---

## 12. Internationalisation and theming

### Q12.1 How does i18n work?

**A:** `i18n/index.js` has one dictionary per language (English, Hindi) keyed by message IDs like
`nav.explore`. `translate(lang, key, vars)` falls back to English, then to the key itself, and fills
`{placeholders}`. `useT()` returns a `t` function that re-renders when the language changes. The
language is a persistent store, and `<html lang>` is kept in sync. Data (route numbers, stop names)
is never translated.

**Follow-up: why not i18next / react-intl?** Only a few dozen UI strings are translated so far; a
40-line module is enough. With plurals, dates and many languages I would switch to i18next or `Intl`-based
formatting.

### Q12.2 How does dark mode work?

**A:** `store/theme.js` keeps a preference `system | light | dark`. The resolved theme is written to
`document.documentElement.dataset.theme`, and CSS custom properties under `:root[data-theme="dark"]`
switch the colours. For `system` it listens to `matchMedia('(prefers-color-scheme: dark)')` changes.
It also updates `<meta name="theme-color">` so the mobile browser bar matches. `initTheme()` runs in
`main.jsx` **before** React renders, so there's no flash of the wrong theme.

### Q12.3 What is the `Classic` wrapper in `App.jsx`?

**A:** Older tool pages were written before the theme tokens existed and assume light colours.
Wrapping them in `<div data-theme="light">` forces the light tokens for that subtree, so they stay
readable in dark mode until they are migrated. It's a deliberate, documented piece of tech debt.

### Q12.4 How do you organise CSS?

**A:** Plain CSS with custom properties (design tokens) in `index.css`, shared component styles in
`styles/components.css`, page styles in `styles/pages.css` and `styles/admin.css`, and a few
component-specific CSS files (`SeatMap.css`, `ConductorConsole.css`) with prefixed class names
(`cc-…`). No CSS-in-JS, so no runtime cost.

---

## 13. Routing

### Q13.1 How is routing set up?

**A:** `BrowserRouter` with `<Routes>` in `App.jsx`. Each page is lazy-loaded. `/stops` redirects to
`/nearby` with `<Navigate replace>` for old links. `/admin/:section?` uses an optional parameter for
the console section. `*` shows a 404 page.

### ⭐ Q13.2 Why do you need a rewrite rule on Vercel / `try_files` in nginx?

**A:** With `BrowserRouter`, `/journey` is a client-side route; there is no `journey` file on the
server. If the user reloads or opens a shared link, the server must return `index.html` and let React
Router render the page. `vercel.json` rewrites every path to `/index.html`; nginx uses
`try_files $uri /index.html`.

**Follow-up: HashRouter?** It avoids the server rule (`/#/journey`) but gives uglier URLs; it's an
option for hosts without rewrites, like GitHub Pages.

### Q13.3 How do you keep layout state across admin sub-routes but reset it across pages?

**A:** The `ErrorBoundary` key is the **first** path segment. `/admin/map → /admin/routes` keeps the same
key (so the console doesn't remount), but `/admin → /journey` changes it.

### Q13.4 How do you protect admin routes?

**A:** The admin and conductor pages show a login form when there is no token. That's only UX: the real
protection is the backend, which rejects requests without a valid JWT. Anything shipped to the browser
can be read, so the frontend is never trusted for authorisation.

---

## 14. Frontend security

### ⭐ Q14.1 Where is the JWT stored and what are the risks?

**A:** In `localStorage` (`dtc_admin_token`), and an axios request interceptor adds
`Authorization: Bearer …` only to `/admin` and `/conductor` calls. Risk: any XSS can read
localStorage and steal the token. The mitigation is preventing XSS (React escapes output, no
`dangerouslySetInnerHTML`) and short token lifetimes. The more secure option is an **httpOnly,
Secure, SameSite cookie**, which JavaScript can't read, plus CSRF protection.

### Q14.2 How does React protect against XSS?

**A:** JSX escapes strings before inserting them, so a stop name like `<script>` is shown as text. The
risks are `dangerouslySetInnerHTML`, `href="javascript:..."` from user data, and third-party HTML. This
app uses no `dangerouslySetInnerHTML`. One subtle spot: Leaflet's `bindTooltip(string)` inserts the
string as **HTML**, outside React's escaping. The labels are route codes from our own backend, but to be
strict they should be escaped or passed as a DOM text node.

### ⭐ Q14.3 What is CSV injection and how did you prevent it?

**A:** If a cell starts with `=`, `+`, `-`, `@`, tab or carriage return, Excel may run it as a formula
(e.g. `=HYPERLINK(...)`). `toCsv` in `utils/admin.js` prefixes such cells with `'` (except plain
negative numbers), and quotes cells containing commas, quotes or newlines, doubling inner quotes.

### Q14.4 What security headers does nginx add?

**A:** `X-Content-Type-Options: nosniff`, `X-Frame-Options: DENY` (no clickjacking via iframes),
`Referrer-Policy: strict-origin-when-cross-origin`, and `Permissions-Policy` allowing geolocation
for this site only and blocking camera and microphone. They are declared at server level because an
`add_header` inside a `location` would silently drop the others. Next step: a Content-Security-Policy.

### Q14.5 What is CORS and how does it affect this app?

**A:** Browsers block JavaScript from reading responses from another origin unless that server allows
it with `Access-Control-Allow-Origin`. In dev the Vite proxy makes `/api` same-origin. In Docker, nginx
proxies `/api` and `/ws`, so it's same-origin too. On Vercel the API is on another domain, so the backend
must allow the Vercel origin. The actuator health check is outside the CORS rules, so it is called
with plain axios so its failure doesn't mark the whole API as down.

### Q14.6 Are environment variables in the frontend secret?

**A:** No. `VITE_` variables are inlined into the JavaScript at build time and anyone can read them.
Only public config like `VITE_API_URL` goes there. API keys (OpenRouteService, the DTC feed) stay on
the backend.

---

## 15. Build, tooling and deployment

### ⭐ Q15.1 Why Vite instead of Create React App / Webpack?

**A:** Vite serves source files as native ES modules in dev, so start-up and hot reload are near
instant regardless of app size. Production builds use Rolldown (Rust). CRA is deprecated. Config is
small: React plugin, dev proxy, one define, one chunk group.

### Q15.2 Explain `vite.config.js`.

**A:**

- `server.proxy`: `/api` and `/ws` (with `ws: true`) go to the Spring backend on 8080, so the browser
  sees one origin in dev and there's no CORS issue.
- `define: { global: 'globalThis' }`: sockjs-client expects Node's `global`.
- `build.rolldownOptions…codeSplitting.groups`: Leaflet in its own chunk.
- `host: 0.0.0.0` so the dev server is reachable from a phone on the same Wi-Fi (to test GPS).

### Q15.3 How does the API URL change between environments?

**A:** `VITE_API_URL`, defaulting to `http://localhost:8080/api`. The Docker build sets it to `/api`
(relative, proxied by nginx). Vercel sets it to the Render backend URL. The WebSocket URL is derived
from it (`/api` → `/ws`).

### Q15.4 Explain the frontend Dockerfile.

**A:** Multi-stage. Stage 1 (`node:alpine`): `npm ci` with only `package*.json` copied first, so the
dependency layer is cached until the lockfile changes, then copy source and `npm run build`. Stage 2
(`nginx:alpine`): copy only `dist/` and the nginx config. The final image has no Node and no
`node_modules`, so it's small and has a smaller attack surface.

### Q15.5 Why does nginx need special settings for `/ws`?

**A:** WebSocket starts as an HTTP request with `Upgrade: websocket`. A proxy must forward HTTP/1.1
and the `Upgrade`/`Connection` headers, otherwise the handshake fails. `proxy_read_timeout 3600s` stops
nginx closing quiet connections after the default 60 s.

### Q15.6 What does CI run for the frontend?

**A:** On every push and PR (GitHub Actions, Node 22): `npm ci`, `npm run lint` (oxlint),
`npm test` (node unit tests), `npm run build`, and a job that builds the Docker image.
`concurrency: cancel-in-progress` stops superseded runs.

### Q15.7 `npm ci` vs `npm install`?

**A:** `npm ci` installs exactly what `package-lock.json` says, fails if it doesn't match
`package.json`, and deletes `node_modules` first. Reproducible, so it's used in CI and Docker.

### Q15.8 Why oxlint instead of ESLint?

**A:** It's a Rust linter, much faster, and covers the rules I need (including React hooks rules) with
zero config. ESLint has a bigger plugin ecosystem if I needed custom rules.

---

## 16. Testing

### ⭐ Q16.1 How is the frontend tested?

**A:** Two layers:

1. **Unit tests** with Node's built-in runner (`node --test tests/*.test.js`), no Jest. They cover the
   pure modules: error classification, connection state machine, persistent store, favourites,
   alert rules, formatting, freshness, journey URL params, stand grouping, nearest stop, the compact
   wire format, CSV, admin search. This is why logic is kept out of components.
2. **Browser test** (`tests/e2e.mjs`) with Playwright. It starts its own Vite server and intercepts
   every `/api` request with fixtures, so it needs no backend and is deterministic. Fixtures include
   tricky cases on purpose: look-alike route numbers (`106` vs `106A`, `1060`), a duplicate record, stale
   and off-route buses, and 404s.

### Q16.2 Why Node's test runner instead of Jest or Vitest?

**A:** The tested code is plain ES modules with no JSX, so Node runs it directly with no transform, no
config and no extra dependency. If I started testing components, I'd use Vitest (shares the Vite config)
with React Testing Library.

### Q16.3 How would you test `usePolling`?

**A:** With Vitest + React Testing Library's `renderHook` and fake timers: check that it fetches on
mount, again after `interval`, aborts on key change (the old promise's result is ignored), backs off
after failures (5 s, 10 s, 20 s…), doesn't retry on 404, pauses when `document.hidden` is true, and
cleans up on unmount.

### Q16.4 How do you test a WebSocket feature?

**A:** Mock the STOMP client in unit tests, or in Playwright use `page.routeWebSocket` to send fake
frames. Assert that 500 frames in quick succession cause one render batch and the map shows the last
position of each bus.

### Q16.5 What isn't tested that should be?

**A:** Component rendering and hooks (no React Testing Library yet), visual regression for the map,
automated accessibility checks, and the conductor/admin flows end to end.

---

## 17. Feature deep dives (admin, conductor, seats, alerts)

### Q17.1 How does the admin console work?

**A:** `AdminConsole` lays out a sidebar and lazy-loads seven sections (overview, live map, routes,
fleet, alerts, occupancy, health). It polls shared data once and shares it via `AdminContext`. The
fleet table uses **server-side** search, filter, sort and pagination, with filters in the URL. There's
a KPI sparkline from the last two hours of samples, toast notifications, a "not responding routes" card
with a diagnosis dialog, and a Ctrl/Cmd+K command palette.

### Q17.2 How does the command palette search work?

**A:** Items (sections, routes, buses) are built from data already in the console. `searchItems` in
`utils/admin.js` filters and ranks them (memoised on `items` and `query`), up to 14 results, grouped
with headings. Because live positions can shrink the list while it's open, the active index is clamped
to the list length on each render.

### Q17.3 How does arrival alert ("notify me when route X is 5 minutes away") work?

**A:** Alerts are saved in a persistent store (max 5). `ArrivalWatcher` is mounted once at the app
root, outside the routes, so it runs on every page. It renders one invisible `WatchPoller` per alert
that polls the stop every 30 s, even in background tabs. `dueAnnouncements` picks buses that match
the route, have a real ETA within the threshold, a GPS fix under 2 minutes old, and weren't announced
before. Announced keys are stored for 2 hours, so a reload or second tab doesn't repeat them.
Limitation: there's no push server, so alerts only work while a tab is open.

### Q17.4 How does the seat map handle the journey segment?

**A:** `useSeatMap` loads seats for a bus, a from-stop, a to-stop and a passenger category. Seats are
booked per segment, so a seat can be free from A to B but taken from B to C. When the user picks a
from-stop at or after the to-stop, it moves the to-stop to the next stop so the segment is always valid.
If the server says the bus already left the chosen stop, it falls back to "now". It refreshes every 10 s.

### Q17.5 How do you prevent a conductor double-tapping "Sell"?

**A:** Two layers. The UI sets `busy` and disables the button while the request is in flight (and
returns early if `busy`). And each sale carries an **idempotency key**: `requestId` is a `useMemo` over
the form contents (bus, passenger, seat, stops, category, sale count), so the same form gives the same
ID. If a retry or double tap reaches the server, it answers with the original ticket marked `replayed`,
and the UI says "already processed as ticket #N, no duplicate issued". After a successful sale
`saleCount` increments, which produces a new ID for the next sale.

### Q17.6 How is the journey planner's place search built?

**A:** A `Combobox` with `useSearch` calling OpenStreetMap's Nominatim, debounced 300 ms, restricted
to a Delhi bounding box and India, cancelling the previous request. The from/to places are stored
in the URL so a planned journey can be shared.

---

## 18. Debugging and "what if" scenarios

### Q18.1 Users say the map freezes for a moment every few seconds. How do you debug it?

**A:** Record in the Performance panel and look for long tasks at each update. Turn on React DevTools
"highlight updates" to see if all markers re-render. Likely causes: a new array/object prop per render
making react-leaflet re-apply everything, one `setState` per socket message, or DOM markers at low zoom.
Fixes are the ones in section 7.

### Q18.2 After a deploy, some users see a blank page. Why?

**A:** Their open tab still has the old `index.html`, which lazy-loads an old chunk that the new
deploy deleted, so `import()` fails. The `ErrorBoundary` catches it and offers Reload. Improvements:
keep old assets for a while after deploys, or catch chunk-load errors and reload automatically once.

### Q18.3 Arrival times flicker between two stops' data.

**A:** A race: an older request resolved after a newer one. Check that the request is aborted on
change and the result is ignored if the key changed. `usePolling` tags state with its key to prevent
exactly this.

### Q18.4 "Location doesn't work" on a deployed preview.

**A:** Geolocation requires a secure context (HTTPS or localhost). Also check the permission was not
denied and that the `Permissions-Policy` header allows `geolocation=(self)`.

### Q18.5 WebSocket works locally but not in production.

**A:** Usually the proxy: missing `Upgrade`/`Connection` headers or HTTP/1.1, an idle timeout, or a
mixed-content block (`ws://` from an `https://` page). SockJS falls back to HTTP transports, so check
the Network tab for which transport it chose.

### Q18.6 The app makes the same request twice on load in development.

**A:** That's `StrictMode` mounting effects twice in dev. The first request is aborted by the cleanup.
It doesn't happen in production. If it happened in production, I'd look for two components using the
same data, which `sharedGet` already de-duplicates.

### Q18.7 What happens if 2,000 buses come online instead of 300?

**A:** The canvas dot layer scales well; pins are limited to the viewport. The bigger costs would be
the JSON payload and `useMemo` over the whole list. Next steps: server-side filtering by map bounds,
moving decoding to a Web Worker, and sending only changed buses (deltas).

### Q18.8 How would you make it work offline?

**A:** Add a service worker (e.g. Workbox via `vite-plugin-pwa`) to cache the app shell, the static
stop list and recent arrivals, show the last data with a clear "offline, last updated at…" note, and
use it for real push notifications for arrival alerts.

---

## 19. Core JavaScript / browser concepts tied to this project

### ⭐ Q19.1 Explain the event loop using your polling code.

**A:** `setTimeout(run, ms)` puts `run` in the task queue after `ms`. `await fetcher()` pauses `run`;
when the promise resolves, the rest runs as a microtask. React batches the `setState` calls made in
that continuation into one render (automatic batching since React 18). Long synchronous work (e.g.
processing a big payload) blocks the main thread, which is why decoding is a single tight loop.

### Q19.2 What is a closure and where can it bite you in React?

**A:** A function that remembers variables from where it was created. In effects, a callback can
capture an **old** value of state or props (a "stale closure"). Example: a socket handler created once
would always see the first `onSelect`. Fixes: list the value as a dependency, use a functional update
(`setPositions(prev => …)`), or a latest-ref. `usePolling` keeps its loop variables (`failures`,
`previous`, `inFlight`) in the effect's closure on purpose, so each key gets its own fresh set.

### Q19.3 `Promise.all` vs `Promise.allSettled` vs `Promise.race`?

**A:** `all` resolves when all succeed, rejects on the first failure (used for the parallel CSV pages,
where a partial export would be wrong). `allSettled` waits for all and reports each result (good when
showing whatever loaded). `race` settles with the first (can build a timeout).

### Q19.4 What does `AbortController` actually do?

**A:** It creates a `signal` you pass to `fetch`/axios. Calling `abort()` makes the request reject with
an `AbortError`/`CanceledError` and lets the browser close the connection. One signal can cancel many
things, and you can listen to it with `signal.addEventListener('abort', …)`, which `sharedGet` does.

### Q19.5 `Map` vs object, `WeakMap` vs `Map`?

**A:** `Map` keeps insertion order, allows any key type and has `.size`; good for the marker pool and
in-flight requests. `WeakMap` keys must be objects and don't stop garbage collection; I use it to attach
the ETag and update hint to a response object without leaking memory.

### Q19.6 What is event delegation?

**A:** One listener on a parent handles events for many children, using the event target. The bus dot
layer has one click listener on the feature group instead of one per dot.

### Q19.7 `localStorage` vs `sessionStorage` vs cookies vs IndexedDB?

**A:** localStorage: per origin, persistent, synchronous, ~5 MB, strings only (favourites, theme).
sessionStorage: same but per tab and cleared on close. Cookies: sent with every request, can be httpOnly
(best for auth tokens). IndexedDB: async, large, structured (would suit an offline cache of stops).

### Q19.8 How does the browser render a page (critical rendering path)?

**A:** HTML → DOM, CSS → CSSOM, combine into the render tree, layout (sizes and positions), paint, and
composite. JS can block parsing. Changing layout properties triggers re-layout; that's why moving canvas
dots is cheaper than moving hundreds of DOM markers.

### Q19.9 What is `requestAnimationFrame` and why use it in `AutoResize`?

**A:** It runs a callback just before the next repaint. Many resize events can fire within one frame;
cancelling the previous frame and scheduling one `invalidateSize` per frame avoids repeated layout work.

### Q19.10 What is the difference between `==` and `===`, `null` and `undefined`, `??` and `||`?

**A:** `===` doesn't convert types. `undefined` means not set; `null` means intentionally empty. `??`
only falls back on `null`/`undefined`, so `0` stays `0`; `||` also replaces `0` and `''`. This matters
for ETAs: `etaMinutes ?? '—'` correctly shows `0` minutes as "arriving now".

---

## 20. Weaknesses and what you would improve

Be honest; interviewers like candidates who know their trade-offs.

1. **No TypeScript.** The API shapes are documented in comments. I'd migrate starting with
   `api/client.js` and the utilities, ideally generating types from the backend's OpenAPI spec.
2. **Hand-written data fetching.** `usePolling` works and is tested, but TanStack Query would give
   caching across components, devtools and fewer custom edge cases.
3. **JWT in localStorage.** Move to httpOnly cookies.
4. **No component tests.** Add Vitest + React Testing Library, and axe accessibility checks to e2e.
5. **Alerts need an open tab.** Add a service worker and Web Push.
6. **Legacy pages** forced to light theme; migrate them to tokens.
7. **No CSP header.** Add a Content-Security-Policy.
8. **No error monitoring.** Add Sentry (or similar) to report render errors and failed requests.
9. **i18n is partial.** Only the shell and map controls are translated.
10. **Public OSM tile and Nominatim servers** have usage limits; production needs a paid or
    self-hosted provider.

Also note: the older `INTERVIEW_PREP.md` Q11.3 says walking directions pause at > 50 m accuracy and
use a 35 m deviation threshold. The current code uses **150 m** and **max(45 m, 2 × accuracy)**. Quote
the code's numbers.

---

## 21. Behavioural questions about the frontend

### Q21.1 Tell me about a bug you're proud of fixing.

**Suggested story:** Arrivals for the previous stop briefly showing under the newly selected stop.
Cause: a slow response from the old request arriving after the new one. Fix: abort on change and tag
state with its key in `usePolling`, so a stale response can never be displayed. Then I applied the same
pattern to search, walking navigation and the seat map.

### Q21.2 Tell me about a performance problem you solved.

**Suggested story:** The map stuttering with hundreds of live buses. Measure with the Profiler, find
every marker re-rendering every update, then batch socket frames, switch to pooled canvas dots at low
zoom, cull pins to the viewport, and stabilise prop identities. Result: only buses that moved are touched.

### Q21.3 How did you handle unreliable data in the UI?

**A:** Never present a guess as a fact. Freshness labels (live / delayed / hidden), "route unconfirmed"
styling, ETA labels that say whether they're from live GPS or the timetable, "about 5 min" vs "5 min",
and a banner when the whole feed is stale.

### Q21.4 How did you make decisions without a designer?

**A:** Followed platform conventions (bottom-right zoom, bottom sheet on mobile), WAI-ARIA patterns for
widgets, tested on a real phone outdoors for GPS, and kept a consistent set of design tokens.

### Q21.5 What would you do differently if you started again?

**A:** TypeScript and TanStack Query from day one, component tests alongside the unit tests, and the
theme tokens before writing any page, so there would be no legacy light-only pages.

---

## 22. Rapid-fire revision sheet

| Question | One-line answer |
|---|---|
| React version? | 19, function components + hooks, StrictMode |
| Bundler? | Vite 8 (Rolldown) |
| Router? | React Router 7, lazy routes, `/admin/:section?` |
| Global state? | `createPersistentStore` + `useSyncExternalStore`; Context only in admin |
| Data fetching? | Custom `usePolling` (abort, backoff, hidden-tab pause, server-aligned delay) |
| Race conditions? | AbortController + key-tagged state + generation counters |
| Duplicate requests? | `sharedGet`: one in-flight request per URL, ref-counted abort |
| Debounce delay? | 300 ms in `useSearch` |
| Real time? | STOMP over SockJS on `/topic/buses`, plus ETag long polling (204 = unchanged) |
| Socket batching? | Flush every 250 ms, latest per bus, skip while hidden |
| Map perf? | Canvas dots in a pool below zoom 14, viewport-culled memo pins above |
| Freshness? | Live ≤ 30 s, delayed ≤ 120 s, else hidden; feed stale after 45 s |
| Backoff? | `max(interval, 5s) × 2^(n−1)`, cap 60 s, no retry on 4xx |
| Cold start UX? | `waking` state after 6 s with no first answer |
| Error boundary key? | First path segment |
| GPS? | One shared `watchPosition`, ref-counted, never prompts on its own |
| Walking re-route? | Off route > max(45 m, 2 × accuracy) and 30 s cooldown |
| Notifications? | Asked on click, `tag` de-dupes, in-app toast fallback |
| Token storage? | localStorage, Bearer header via interceptor (cookie would be safer) |
| CSV injection? | Prefix `= + - @ \t \r` cells with `'` |
| Caching? | `/assets/*` immutable (hashed), `index.html` no-cache |
| SPA fallback? | Vercel rewrite / nginx `try_files $uri /index.html` |
| i18n? | English + Hindi dictionaries, English fallback, `<html lang>` synced |
| Theme? | `data-theme` on `<html>`, CSS variables, set before first render |
| Tests? | `node --test` for pure logic, Playwright with intercepted API |
| CI? | oxlint, unit tests, build, Docker image build |
