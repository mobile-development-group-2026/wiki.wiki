## 1. Sprint 4 General Information

[Android Repository](https://github.com/mobile-development-group-2026/flutter)


[iOS Repository](https://github.com/mobile-development-group-2026/swift)


---

## 2. Value Proposition


<details>
<summary><b>(Summary)</b></summary>

### 2.1 App Value Proposition

Roomora connects university students seeking housing and roommates through a single mobile platform, addressing the fragmented and high-pressure process of searching for off-campus housing. Students who need a place can browse verified listings with map-based search, apply directly, and find compatible roommates based on lifestyle preferences like sleep schedule, cleanliness, and budget. Students who already have a place can find vetted roommates through a mutual matching system and in-app messaging. Unlike generic rental platforms, Roomora centralizes what previously required navigating social media groups, rental sites, and informal interviews into a single verified, student-oriented experience designed for intensive short-term use without generating long-term dependency.
For landlords, the platform reduces vacancy time by offering direct visibility to a verified student audience alongside application management tools that remove operational complexity. The freemium model monetizes at peak intent through a one-time 30-day unlock for unlimited roommate interactions and paid listing boosts for landlords, without requiring subscriptions. Demand renews naturally each semester as new student cohorts enter the housing market, enabling cyclic growth, and platform analytics including conversion funnels, application approval rates, and proximity-based engagement data provide continuous feedback to improve matching quality and demonstrate measurable value to both sides of the marketplace.

### 2.2 Implemented Features Supporting the Value Proposition

| Sprint | Feature | Description | How it supports the value proposition |
|---|---|---|---|
| Sprint 4 | Roommate Feed & Like System | Students browse roommate cards and like profiles; mutual likes create a match | Enables students to discover compatible roommates in a familiar, low-friction interaction model |
| Sprint 4 | Match System | Mutual likes automatically create a match record stored server-side | Gives both users a verified signal of mutual interest before any contact is made |
| Sprint 4 | In-App Chat | Matched students can message each other via a polling-based chat system | Removes the need to exchange personal contact info before trust is established |
| Sprint 4 | Profile Editing | Students can update all lifestyle and housing preferences after onboarding | Keeps matching data accurate as students' situations change |
| Sprint 4 | Filters | Students can filter the roommate and listing feeds by lifestyle and housing attributes | Helps users narrow results to only the most relevant matches, reducing noise |
| Sprint 4 | Activity Tab | Shows matches and applications in one place | Gives students a single view of their active social and housing pipeline |

### 2.3 Implemented Business Questions Supporting the Value Proposition

| Sprint | Business Question | Data used | How it supports the value proposition |
|---|---|---|---|
| Sprint 4 | What percentage of users who receive a like also send one back (mutual match rate)? | likes table, matches table | Measures core social loop health; low rates indicate the matching UX needs adjustment |
| Sprint 4 | Which lifestyle tags appear most frequently among matched users? | lifestyle_profiles, matches | Helps surface which compatibility signals actually drive matches, informing future ranking |
| Sprint 4 | How many messages does the average matched pair exchange before going silent? | messages table | Indicates whether the chat feature converts matches into real conversations or just noise |
| Sprint 4 | What is the average time from match creation to first message sent? | matches.created_at, messages.created_at | Measures urgency and engagement; long delays suggest the contact CTA needs improvement |
| Sprint 4 | Which university has the highest ratio of havePlace to needPlace users? | users, student_profiles, lifestyle_profiles | Reveals supply/demand imbalances per institution, enabling targeted growth campaigns |

### 2.4 Proposed Revenue Model

Roomora operates on a freemium model. Core features — browsing, liking, matching, and messaging — are free. Premium students pay a monthly subscription for boosted profile visibility in the roommate feed, unlimited likes per day (free tier is rate-limited), and priority placement in search results. Landlords pay per listing or a monthly subscription for featured placement and analytics access. A future data monetization layer could offer anonymized housing demand insights to real estate developers and university housing offices.

### 2.5 Collected Data Used

| Data source | Data collected | Purpose |
|---|---|---|
| Proximity sensor + GPS | Time, location, and listing proximity events | Detect when a student is physically near a listed property to infer interest |
| User interactions | Likes sent, matches created, messages exchanged | Measure engagement quality and social loop health |
| Profile data | Sleep schedule, cleanliness, lifestyle tags, university, budget | Drive compatibility matching and feed personalization |
| Application data | Applications submitted, status, visit requests | Track the housing funnel from discovery to lease |
</details>




## 3. Functionalities Implemented by Sprint
<details>
<summary><b>(Summary)</b></summary>


## 3.1 Sprint 4 Functionalities 

| ID | Functionality | Description | Platform | Status | Evidence |
|---|---|---|---|---|---|
| S4-F1 | Roommate Feed | Students browse roommate cards filtered by housing situation; havePlace users see needPlace students and vice versa | iOS / Android | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter)|
| S4-F2 | Like & Match System | Heart button on roommate card queues a like with offline support; mutual likes trigger a match and a Lottie match animation | iOS / Android | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter) |
| S4-F3 | Activity Tab — Matches & Applications | Unified activity screen showing matches for all users and applications for needPlace users | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-F4 | In-App Chat | Matched students can open a chat sheet from the match card; messages polled every 3 seconds with optimistic send | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-F5 | Profile Editing | Students can edit all onboarding preferences (profile, lifestyle, situation) from the Profile tab with dirty-state detection and offline queue | iOS / Android | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter)|
| S4-F6 | Feed Filters | Roommate and listing feeds support local filters (sleep schedule, cleanliness, university, move-in month, price, bedrooms, property type) applied only on tap of Apply | iOS / Android | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter)|
| S4-F7 | Roommate Profile View | Tapping a roommate card opens the full profile sheet; Contact button only shown to matched users | iOS / Android| Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter)|
</details>

## 4. New Features Summary 

<details>
<summary><b>(Summary)</b></summary>


| ID | Feature | Owner | Platform | Description | Related requirement | Evidence |
|---|---|---|---|---|---|---|
| S4-NF1 | Like & Match System with Eventual Connectivity | Andy Ortiz | iOS | Likes are queued locally via SwiftData PendingLikeOp when offline and flushed automatically on network restore via NWPathMonitor | Eventual Connectivity + Local Storage | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-NF2 | In-App Chat with Polling Concurrency | Andy Ortiz | iOS | Chat polls for new messages every 3 seconds using a cancellable async Task; send is optimistic with local state rollback on failure | Concurrency | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-NF3 | Profile Editing with Offline Queue | Juan David Ortiz / Esteban Quiroga | iOS / Android | Profile saves are persisted to CacheService when offline and flushed on reconnect via NWPathMonitor; dirty-state detection disables Save until a change is made | Eventual Connectivity + Local Storage | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter)|
| S4-NF4 | Feed Filters with Local Filtering | Andy Ortiz / Nicole Martinez| iOS / Android| Draft/applied filter pattern; filters computed locally over cached feed data without additional network calls | Caching | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter)|
| S4-NF5 | Lottie Match Animation | Andy Ortiz | iOS | Full-screen Lottie animation plays on mutual match detection; heart burst animation plays on like tap | — | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |


</details>


## 5. Sprint 4 New Views
<details>
<summary><b>(Summary)</b></summary>


| ID | View | Owner | Platform | Related functionality | Different from Sprint 2? | Evidence |
|---|---|---|---|---|---|---|
| S4-V1 | RoommateListView | Andy Ortiz / Esteban Quiroga| iOS / Android | Roommate feed with like button, match overlay, and profile sheet | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter)|
| S4-V2 | MatchAnimationScreen | Andy Ortiz | iOS | Full-screen Lottie match celebration shown on mutual like | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-V3 | ChatView | Andy Ortiz | iOS | Polling-based in-app messaging between matched students | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-V4 | MyProfileView | Juan David Ortiz / Nicole Martinez| iOS / Android | Editable student profile screen with lifestyle, housing, and bio sections | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) / [Android repo](https://github.com/mobile-development-group-2026/flutter)|
| S4-V5 | RoommateFilterSheet / ListingFilterSheet | Andy Ortiz | iOS | Bottom sheets for applying lifestyle and housing filters to the feed | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |



</details>


## 6. Sprint 4 Business Questions 
<details>
<summary><b>(Summary)</b></summary>


| ID | Business Question | Type | Data used | Owner | Status | Evidence |
|---|---|---|---|---|---|---|
| S4-BQ1 | What is the mutual match rate — i.e., what percentage of likes result in a mutual match? | Type 3 | likes, matches tables | Andy Ortiz| Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-BQ2 | What is the average time between a match being created and the first message being sent? | Type 2 | matches.created_at, messages.created_at | Andy Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-BQ3 | Which lifestyle tags are most common among users who successfully match? | Type* | lifestyle_profiles, matches | Andy Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-BQ4 | How many messages does the average matched pair exchange before the conversation goes silent (no messages for 7+ days)? | Type 3 | messages, conversations tables | Andy Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-BQ5 | What percentage of users who edit their profile after onboarding receive more likes in the following 7 days compared to the 7 days before? | Type* | users, likes, student_profiles, lifestyle_profiles | Juan David Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |


</details>

## 7 Micro-Optimization Strategy
## 7.1 Android
<details>
<summary><b>(Summary)</b></summary>



### 7.1.1 Selected Feature or Functionality

| Field | Description |
|---|---|
| Feature / Functionality | Registration and login flow, main page navigation, property creation with 10 sequential image uploads, and offline/online network recovery |
| Platform | Android |
| Optimization goal | Evaluate performance, memory usage, rendering behavior, and network stability before implementing optimizations |

### 7.1.2 Profiling Tool

| Platform | Profiling tool used |
|---|---|
| Android | Flutter DevTools (Performance, Memory, and Network profiling) |

### 7.1.3 Performance Before Micro-Optimization

| Metric | Before optimization result | Evidence |
|---|---|---|
| Authentication performance | Minor rendering spikes during registration and login transitions, but no crashes or critical frame drops were detected | [Flutter DevTools performance traces](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/dart_devtools_2026-05-21_13_42_03.034.json) |
| Main navigation performance | Navigation remained stable overall, although some frame timing increases were observed during screen transitions | [Flutter DevTools performance traces](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/dart_devtools_2026-05-21_13_47_25.707.json) |
| Memory usage during image uploads | Repeated memory peaks above 500 MB while loading 10 images sequentially during property creation | [Memory chart screenshot](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/Memory%20before.png) |
| Network behavior offline/online | Multiple failed requests and closed sockets were detected while the device was offline, followed by successful reconnection requests once internet access was restored | [Network profiling screenshot](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/Network%20before.png) |

### 7.1.4 Implemented Micro-Optimization

The implemented micro-optimization strategy focused on reducing unnecessary rebuilds, memory allocations, and rendering overhead across the Android app. To achieve this, const widgets were added wherever values were static, including const EdgeInsets, const SizedBox, const Duration, and predefined lists to avoid repeated object creation. Deprecated withOpacity() calls were replaced with withValues(alpha:) for better precision and cleaner rendering behavior. In the image upload flow, RepaintBoundary was applied to each photo item and CachedNetworkImage was configured with memCacheWidth and memCacheHeight to reduce RAM usage during image display. In list-heavy screens, ListView.builder was used instead of ListView to allow lazy creation of elements. The codebase was also optimized by removing unnecessary print() statements and unused imports, separating listeners into dedicated methods, adding mounted checks in asynchronous operations, using Future.microtask where post-frame callbacks were unnecessary, and applying unawaited() for background cache operations. These optimizations improved UI smoothness, reduced memory pressure, minimized unnecessary rebuilds, and increased application stability during image-heavy interactions and frequent state updates.

### 7.1.5 Performance After Micro-Optimization

| Metric | Before | After | Difference | Evidence |
|---|---:|---:|---:|---|
| Authentication performance | Minor rendering spikes during login and registration transitions | Smoother transitions with fewer unnecessary rebuilds after applying const widgets and listener optimizations | Improved UI responsiveness | [Flutter DevTools performance traces after optimization](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/performance%20login%20after.json) |
| Home navigation and scrolling performance | Slight frame timing increases and heavier rebuild activity while scrolling through the home page | Smoother scrolling performance after implementing ListView.builder, RepaintBoundary, and selective rebuild optimizations | Reduced rendering overhead and improved frame stability | [Flutter DevTools home performance trace after optimization](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/performance%20home%20after.json) |
| Memory usage during image uploads | Repeated memory peaks above 500 MB while loading 10 images sequentially | More stable memory behavior with lower RAM pressure after implementing CachedNetworkImage and RepaintBoundary | Reduced memory consumption and smoother image rendering | [Memory chart after optimization](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/Memory%20after.png) |
| Network behavior offline/online | Multiple failed requests and closed sockets detected during offline mode | Faster and more stable recovery after reconnection with improved async handling and background operations | Improved network stability and reconnection handling | [Network profiling screenshot after optimization](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/Network%20after.png) |

### 7.1.6 Justification

The implemented optimizations improve the application by reducing unnecessary widget rebuilds, lowering memory allocations, and minimizing rendering overhead during intensive operations. The use of const widgets, lazy builders, RepaintBoundary, and selective listeners reduced the number of unnecessary UI updates, improving responsiveness during authentication, navigation, and home scrolling interactions. Image-related optimizations such as CachedNetworkImage and controlled cache sizing reduced RAM consumption and stabilized memory behavior while uploading multiple images. Additionally, removing unnecessary print() statements, improving async handling, and optimizing background operations helped increase application stability during offline and reconnection scenarios. The profiling results support these improvements because the post-optimization traces show smoother scrolling behavior, more stable memory usage patterns, reduced rendering spikes, and better recovery behavior after network interruptions.
</details>


## 7.2 iOS
<details>
<summary><b>(Summary)</b></summary>

# Micro-optimizaciones — Roomora iOS
 
## Feature analizada: Toggle de favoritos (estudiante)
 
El estudiante puede guardar o quitar una propiedad desde la pantalla principal o desde el detalle de un listing. El flujo:
 
1. Optimistic update en UI
2. Persistencia local con SwiftData (`SavedListing`)
3. Llamada a la API (`POST`/`DELETE /listings/:id/favorite`)
4. Cola offline (`PendingFavoriteOp`)
## Metodología
 
Instruments → Activity Monitor, iPhone físico con iOS 18.
Flujo: abrir app → tab **Activity** → scroll en la lista → togglear favorito 3 veces.
 
## Resultados
 
| Métrica | Antes (Run 1) | Después (Run 2) | Δ |
|---|---|---|---|
| CPU pico al cargar Activity tab | 47% | 38% | −9% |
| CPU Time acumulado (~10 s) | 1240 ms | 980 ms | −260 ms |
| Physical Memory Footprint (estable) | 142 MiB | 128 MiB | −14 MiB |
| # Threads en estabilización | 10 | 9 | — |
| Thermal State | Fair | Nominal | ok |


![](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/fotoali1.jpeg)

![](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/fotoali2.jpeg)


## Causas raíz
 
1. **`DateFormatter` / `ISO8601DateFormatter` por render** en `StudentHomeView.formatDate()` y `formatDateTime()`, llamados dentro de un `ForEach` → un objeto nuevo por celda visible durante el scroll. Estos formatters son costosos porque cargan locale, timezone y calendario al inicializarse.
2. **`JSONDecoder` nuevo** en cada acceso a la propiedad computada `SavedListing.listing` (una vez por tarjeta del grid).
3. **`JSONEncoder` nuevo** en el path de error de `toggleFavorite` al serializar el listing a `PendingFavoriteOp`.
4. **`ISO8601DateFormatter` nuevo** en `addLocalPendingApplication` e `init`.
5. **Doble iteración** sobre `pendingOps` en `mergeFavoritesFromServer` (dos `.filter { }.map { }` separados → dos arrays intermedios).
## Optimizaciones
 
### 1. Formatters estáticos en `StudentHomeView`
 
`Screens/StudentHome/StudentHomeView.swift`
 
```swift
// ANTES — 2 objetos nuevos por celda en cada render
private func formatDate(_ iso: String) -> String {
    let f = ISO8601DateFormatter()
    f.formatOptions = [.withInternetDateTime, .withFractionalSeconds]
    if let d = f.date(from: iso) {
        let df = DateFormatter()
        df.dateFormat = "MMM d"
        return df.string(from: d)
    }
    return String(iso.prefix(10))
}
 
// DESPUÉS — instancias compartidas para toda la vida de la vista
private static let isoParserFull: ISO8601DateFormatter = {
    let f = ISO8601DateFormatter()
    f.formatOptions = [.withInternetDateTime, .withFractionalSeconds]
    return f
}()
private static let shortDateFormatter: DateFormatter = {
    let f = DateFormatter(); f.dateFormat = "MMM d"; return f
}()
 
private func formatDate(_ iso: String) -> String {
    if let d = Self.isoParserFull.date(from: iso) {
        return Self.shortDateFormatter.string(from: d)
    }
    return String(iso.prefix(10))
}
```
 
### 2. `JSONDecoder.api` en `SavedListing.listing`
 
`Models/SavedListing.swift`
 
```swift
// ANTES
var listing: ListingResponse? {
    try? JSONDecoder().decode(ListingResponse.self, from: listingData)
}
 
// DESPUÉS — instancia estática ya existente en el proyecto
var listing: ListingResponse? {
    try? JSONDecoder.api.decode(ListingResponse.self, from: listingData)
}
```
 
### 3. Formatter y encoder estáticos en `StudentHomeViewModel`
 
`Screens/StudentHome/StudentHomeViewModel.swift`
 
```swift
// ANTES — nueva instancia en cada llamada
let now = ISO8601DateFormatter().string(from: Date())
let data = (try? JSONEncoder().encode(listing)) ?? Data()
 
// DESPUÉS
private static let isoFormatter = ISO8601DateFormatter()
private static let sharedEncoder = JSONEncoder()
 
let now = Self.isoFormatter.string(from: Date())
let data = (try? Self.sharedEncoder.encode(listing)) ?? Data()
```
 
### 4. Iteración única en `mergeFavoritesFromServer`
 
```swift
// ANTES — dos pasadas, dos arrays intermedios
let pendingAddIds    = Set(pendingOps.filter { $0.action == "add"    }.map { $0.listingId })
let pendingRemoveIds = Set(pendingOps.filter { $0.action == "remove" }.map { $0.listingId })
 
// DESPUÉS — un solo recorrido
var pendingAddIds    = Set<String>()
var pendingRemoveIds = Set<String>()
for op in pendingOps {
    if op.action == "add" { pendingAddIds.insert(op.listingId) }
    else { pendingRemoveIds.insert(op.listingId) }
}
```
 
## Observaciones
 
- Thermal State se mantuvo en **Nominal** durante toda la grabación de Run 2.
- La memoria se estabilizó más rápido → menos objetos de vida corta gestionados por ARC.
- La reducción de CPU Time es consistente con eliminar las inicializaciones repetidas de `DateFormatter`.
</details>

## 8. Eventual Connectivity Strategy 
<details>
<summary><b>(Summary)</b></summary>


### 8.1 Strategy Description

Roomora implements eventual connectivity using a combination of SwiftData persistent queues, `CacheService` (UserDefaults-backed JSON serialization), and `NWPathMonitor` for network state observation. When an action fails due to no network, it is queued locally and replayed automatically when connectivity returns — without requiring user intervention.

### 8.2 Functionalities Covered

| Functionality | Connectivity behavior | Evidence |
|---|---|---|
| Listing favorites | Toggle stored in SwiftData PendingFavoriteOp; replayed on reconnect; server state merged without overwriting pending ops | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Roommate likes | Like stored in SwiftData PendingLikeOp; card hidden immediately; flushed in order on reconnect | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Listing applications | Application stored in SwiftData PendingApplicationOp; synthetic pending card shown immediately; flushed on reconnect | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Profile edits | Pending save serialized to CacheService as PendingProfileSave; flushed on reconnect; "Saved locally" shown to user | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |

### 8.3 Online Behavior

API calls are made immediately. On success, local state is updated and any queued pending ops for that entity are cleared. The UI reflects server state after each successful operation.

### 8.4 Offline Behavior

Actions are applied optimistically to the UI immediately (card disappears, star fills, application card appears). The corresponding operation is persisted to SwiftData or CacheService. The user sees the result of their action without an error message, except for profile saves which show "Saved locally — will sync when back online."

### 8.5 Recovery Behavior

`NWPathMonitor` fires on each connectivity change. When status becomes `.satisfied`, pending queues are flushed in chronological order. Each op is attempted sequentially; if one fails, the flush stops and retries next time connectivity is restored. For favorites, server state is merged back after flush to reconcile any conflicts.
</details>


## 9. Local Storage Strategy 
<details>
<summary><b>(Summary)</b></summary>


### 9.1 Strategy Description

Roomora uses two complementary local storage mechanisms: SwiftData for structured, persistent operation queues that survive app restarts, and CacheService (UserDefaults-backed JSON) for lightweight read-through caching of API responses and pending profile saves.

### 9.2 Stored Data

| Data | Reason for storing it | Storage mechanism | Update rule | Evidence |
|---|---|---|---|---|
| SavedListing | Favorites must render offline without network | SwiftData | Replaced on server sync; pending adds/removes preserved | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| PendingFavoriteOp | Queue offline favorite toggles for later sync | SwiftData | Deleted on successful server sync | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| PendingLikeOp | Queue offline likes for later sync | SwiftData | Deleted on successful server sync | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| PendingApplicationOp | Queue offline applications for later sync | SwiftData | Deleted on successful server sync or 4xx rejection | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Listings cache | Feed available immediately on app launch | CacheService (UserDefaults) | Overwritten on each successful fetch | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Applications cache | Applications visible offline | CacheService (UserDefaults) | Overwritten on each successful fetch | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| PendingProfileSave | Queue offline profile edits | CacheService (UserDefaults) | Cleared on successful server push | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Geocoordinate cache | Avoid re-geocoding the same listing address | CacheService (UserDefaults) | Persistent; keyed by listing ID; never evicted | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |

### 9.3 Related Functionalities

| Functionality | Local storage usage |
|---|---|
| Listing feed | CacheService pre-populates feed on launch before network responds |
| Favorites | SwiftData SavedListing enables offline rendering; PendingFavoriteOp queues failed toggles |
| Roommate likes | PendingLikeOp queues failed likes; liked IDs cached to filter feed on launch |
| Applications | PendingApplicationOp queues failed submissions; synthetic cards shown immediately |
| Profile editing | PendingProfileSave queues failed saves; flushed on reconnect |
| Map view | Geocoordinate cache avoids redundant CLGeocoder calls per listing |
</details>


## 10. Multi-threading / Concurrency Strategy 
<details>
<summary><b>(Summary)</b></summary>


### 10.1 Strategy Description

Roomora uses Swift's structured concurrency (`async/await`, `Task`, `async let`) throughout. All network calls are `async throws` functions called from `@MainActor`-isolated ViewModels. Background work (image prefetch, pending op flush, chat polling) runs in detached `Task` instances and publishes results back to the main actor. `NWPathMonitor` callbacks are dispatched to a background queue and bridged back to `@MainActor` via `Task { @MainActor in }`.

### 10.2 Related Functionalities

| Functionality | Platform | Concurrency mechanism | Evidence |
|---|---|---|---|
| Chat polling | iOS | Cancellable `Task` loop sleeping 3 seconds between polls; cancelled on view dismiss via `vm.stop()` | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Feed load | iOS | `async let` parallel fetch of listings, roommates, applications, favorites, and matches | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Pending op flush | iOS | `NWPathMonitor` background callback → `Task { @MainActor }` → sequential async flush | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Image prefetch | iOS | `Task` launched from `loadListings` prefetches cover photo URLs concurrently | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Proximity geocoding | iOS | `Task` in `configure(with:)` geocodes each listing address concurrently via `GeocodingService` | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |

### 10.3 Code Evidence

```swift
// Parallel feed load — all 5 requests fire simultaneously
.task {
    async let listings: () = vm.loadListings()
    async let applications: () = vm.loadMyApplications()
    async let favorites: () = vm.loadFavorites()
    async let roommates: () = roommateVM.loadRoommates()
    async let matches: () = vm.loadMatches()
    _ = await (listings, applications, favorites, roommates, matches)
}

// Chat polling — cancellable background task
private func startPolling(clerk: Clerk) {
    pollingTask?.cancel()
    pollingTask = Task {
        while !Task.isCancelled {
            try? await Task.sleep(for: .seconds(3))
            guard !Task.isCancelled, let conversationId else { continue }
            let fresh = try await APIClient.shared.fetchMessages(
                clerk: clerk, conversationId: conversationId, after: messages.last?.id
            )
            if !fresh.isEmpty { messages.append(contentsOf: fresh) }
        }
    }
}
```

### 10.4 Justification

Using async let for parallel feed loading reduces startup time proportionally to the number of independent requests, 5 sequential requests at ~300ms each would take ~1.5s, in parallel they complete in ~300ms total. The chat polling task is cancellable and self-contained, preventing resource leaks when the chat sheet is dismissed. All UI mutations are confined to @MainActor, eliminating data races without explicit locking.
</details>


## 11. Caching Strategy
<details>
<summary><b>(Summary)</b></summary>


### 11.1 Strategy Description

Roomora uses a two-layer cache: an in-memory ImageMemoryCache (NSCache-backed) for decoded `UIImage` objects, and a disk-backed `CacheService` (UserDefaults JSON) for API response data. The image cache enables instant rendering of previously loaded avatars and listing photos. The data cache pre-populates feeds on app launch before the network responds.

### 11.2 Cached Data

| Data | Reason for caching | Cache duration or invalidation rule | Evidence |
|---|---|---|---|
| Listing cover photos and avatars | Avoid redundant network decodes on scroll and re-entry | In-memory (NSCache); evicted under memory pressure automatically | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Listings API response | Feed available instantly on app launch | UserDefaults JSON; overwritten on each successful fetch; capped at 50 items | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Applications API response | Applications visible on Activity tab without waiting | UserDefaults JSON; overwritten on each successful fetch | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Liked user IDs | Filter already-liked roommates from feed on launch | UserDefaults JSON; updated after each successful like | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| Geocoordinates | Avoid repeated CLGeocoder calls for same listing | UserDefaults JSON; keyed by listing ID; persistent | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |

### 11.3 Related Functionalities

| Functionality | Cache usage |
|---|---|
| Listing feed | Data cache pre-populates on launch; image cache renders photos instantly on scroll |
| Roommate feed | Liked IDs cache filters feed before network responds; avatar image cache avoids re-decode |
| Map view | Geocoordinate cache serves coordinates instantly for previously loaded listings |
| Favorites | SavedListing in SwiftData serves full listing JSON offline |

### 11.4 Justification

The two-layer approach separates concerns: NSCache handles image lifecycle automatically under memory pressure, while UserDefaults JSON provides explicit control over data freshness with simple overwrite-on-fetch semantics. Prefetching listing cover photo URLs during loadListings means images are in memory before the user scrolls to them, eliminating the common blank-then-pop visual artifact. The geocoordinate cache is persistent because addresses rarely change and CLGeocoder has rate limits, caching indefinitely is the correct policy here.

</details>


# Ethics Video
[Team's Ethics Video for Sprint 4](https://youtu.be/40s-6bN6qf8?si=hZG2no7t4diw7hLT)

# Analytics Dashboard
https://roomora-dashboard-w9gd.onrender.com/