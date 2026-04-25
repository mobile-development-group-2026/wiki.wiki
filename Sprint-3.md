# Roomora Sprint 3 Implementation Report

<details>
<summary><b>📱 App Implementation iOS</b></summary>

[Link iOS repository](https://github.com/mobile-development-group-2026/swift)

## 1. Strategies Design (Andy, Juan David, Ali)
<details>
<summary><b>Explanation</b></summary>

The system is designed around an offline-first philosophy where user interactions are never blocked by connectivity issues. Instead of requiring immediate synchronization with the backend, the application allows users to perform actions locally and defers synchronization until connectivity is restored. This ensures a smooth and reliable user experience in mobile environments where network stability cannot be guaranteed.

The architecture separates user intent from network success. When a user performs an action such as favoriting a listing, applying to a property, or triggering a GPS proximity event, the app immediately reflects that action in the interface and persists it locally. The backend is then updated asynchronously, achieving eventual consistency. This design is appropriate because it prioritizes responsiveness and prevents data loss while still maintaining backend integrity.

</details>

## 2. Scenarios and Behavior (Andy, Juan David)
<details>
<summary><b>Explanation</b></summary>

The application implements multiple eventual connectivity strategies, each tailored to the nature of the user interaction and the type of data being handled. Although all of them follow the same principle of offline-first execution with delayed synchronization, their behavior differs depending on whether the operation is read-only, user-generated content, or passive data collection.

A first scenario occurs in data consumption flows such as loading listings or user profile information. When the user opens the app or navigates to the discover page, the system immediately injects cached data into the UI, allowing the interface to render without delay. This is followed by a background network request that refreshes the data silently. For example, when a student opens the app after previously browsing listings, the last cached listings appear instantly on screen, even without connectivity. If the device is online, the app then fetches fresh listings and replaces the cached data. This strategy ensures both fast startup performance and eventual consistency with backend data.

A second scenario corresponds to form-based interactions such as profile updates or listing creation. In these cases, the system uses continuous draft persistence combined with deferred execution. As the user types, all form fields are stored locally, ensuring that no progress is lost even if the app is closed or the device restarts. When the user attempts to submit while offline, the operation is serialized as a pending task and stored in a local queue. For example, if a landlord creates a new listing without internet, the entire listing, including title, price, and images, is saved locally and queued as a “create listing” operation. When connectivity is restored, the system reconstructs the request and sends it to the backend, completing the action without requiring user intervention.

A third scenario involves optimistic updates for user-driven interactions such as favorites. In this case, the system prioritizes immediate UI feedback. When a user toggles a favorite, the change is applied locally and reflected in the interface instantly. If the network request fails, the system records the action as a pending operation and retries it later. For example, if a student favorites a listing while offline, the listing is marked as favorited immediately, and a pending operation is stored. When the device reconnects, the system replays the action against the backend. During synchronization, the system reconciles local and server state carefully to avoid inconsistencies, ensuring that unresolved local actions are not overwritten by stale server responses.

A fourth scenario applies to application submissions, which are more critical than simple interactions. In this case, the system combines offline queueing with synthetic UI state. When a student applies to a listing without connectivity, the application is stored locally as a pending operation, and a synthetic application entry is injected into the UI with a “pending” status. This ensures that the user perceives the action as completed. Even if the app is restarted, the pending application is reconstructed from local storage and remains visible. Once connectivity returns, the system submits the application to the backend and replaces the synthetic entry with the real server response. This approach guarantees both durability and a seamless user experience.

A fifth scenario involves passive data collection through GPS proximity detection. Unlike explicit user actions, these events are generated automatically when the system detects that a user is near a listing. The app calculates distances locally and creates proximity events when certain conditions are met. These events are stored locally and accumulated over time. For example, when a student walks near a property, the app records a visit event even if there is no internet connection. Once connectivity is available, the system sends these events in bulk to the backend. This ensures that behavioral analytics data is not lost due to connectivity issues while avoiding unnecessary network usage.

Although the underlying principle of eventual connectivity is shared across both iOS and Android implementations, the specific mechanisms differ. The iOS implementation uses SwiftData for durable storage of pending operations and NWPathMonitor for detecting connectivity changes, while Android relies on SharedPreferences or Hive for persistence and a connectivity monitoring service to trigger synchronization. Despite these differences, both platforms implement the same logical model: local persistence of user intent, immediate UI feedback, and automatic background synchronization when connectivity is restored. This consistency across platforms ensures that the application behaves predictably regardless of the device, while allowing each platform to use its most appropriate native technologies.

</details>

## 3. Features in This Sprint (Juan David, Ali)
<details>
<summary><b>Explanation</b></summary>

This sprint delivers a complete user flow and the necessary infrastructure for analytics. The system includes authentication through Clerk and synchronization with the backend, enabling persistent user identities. A role-based onboarding process allows users to register as students or landlords and complete structured profiles.

Students can browse listings, view details, mark favorites, and apply to properties with optional scheduling preferences. Landlords can create listings, manage them, and review applications, including approving or denying them. The system also tracks listing views and integrates GPS-based proximity detection to capture real-world engagement with properties.

Additionally, caching mechanisms and offline persistence ensure that the application remains functional and responsive even without connectivity. These features collectively support both user experience and data collection for analytics.

</details>

## 4. Business Questions and Their Data Pipelines (Andy, Juan David, Ali)
<details>
<summary><b>Explanation</b></summary>

The first business question analyzes onboarding completion rates segmented by user role. The pipeline starts with authentication and user synchronization, followed by onboarding completion updates. The system then aggregates users by role and calculates the percentage of those who have completed onboarding, providing insight into user activation.

The second business question focuses on the conversion from favorites to applications. When a student favorites a listing, a record is created linking the user and the listing. When the same student applies, an application record is generated. By joining these datasets, the system calculates the percentage of favorites that result in applications, revealing user intent and listing effectiveness.

The third business question evaluates application approval rates and the impact of including a preferred viewing datetime. Applications store both status and optional scheduling data. As landlords review applications, their decisions are recorded. The system aggregates this data per listing and compares approval rates between applications with and without preferred visit times to identify patterns that improve outcomes.

The fourth business question uses GPS data to determine whether students physically approach listed properties. The system captures device location, compares it to listing coordinates, and generates proximity events when users enter a defined radius. These events are stored locally and synchronized later. However, the current radius must be corrected to ensure meaningful results.

The fifth business question analyzes which listing price ranges and property types produce the highest conversion from favorites to applications. By combining listing, favorite, and application data, the system groups listings by price and type and calculates conversion rates, enabling data-driven decisions for optimizing listings.

</details>

## 5. Eventual Connectivity Strategies Implementation (Andy, Juan David, Ali)
<details>
<summary><b>Explanation</b></summary>
This strategy is used for Action-Oriented Intent. It ensures that the user's desire to change the state of the system is captured regardless of the network environment.

* Favorites: Used to ensure the "Save" action is permanent. When a user stars a property, the app creates a PendingFavoriteOp. If the network is down, this operation sits in a queue. Upon reconnection, the app replays these operations to the backend in the exact order they were created.

* Applications: Used for the high-stakes process of property inquiry. Because applications involve significant data (schedules, bios), the app uses this strategy to prevent data loss. It creates a "synthetic" application locally so the user sees a "Pending" status in their Activity tab immediately, which is later swapped for a real server ID.

* Proximity Tracking: Used for background analytics. GPS events are often triggered in basements or high-density areas with poor signal. These are captured as local events and batch-uploaded only when a stable connection is confirmed.

<details>
<summary><b>Operational Behavior (Persistence + Sync)</b></summary>

The eventual connectivity model is tightly coupled with the persistence layer, ensuring that all user actions are durable and recoverable. Instead of treating offline mode as a failure state, the system treats it as a delayed execution scenario.

For favorites, the system applies changes locally first and records pending operations only when necessary. These operations are replayed in chronological order when connectivity is restored. During synchronization, the system performs reconciliation with the backend to ensure consistency while preserving unresolved local intent. This avoids conflicts such as reintroducing items that the user has removed locally but have not yet been synchronized.

Applications follow a similar but more advanced pattern. When a submission cannot be completed due to lack of connectivity, the system creates a persistent pending operation and injects a synthetic representation of the application into the UI. This ensures that the user perceives the action as completed. Even after an app restart, these synthetic entries are reconstructed from local storage, preserving continuity. Once connectivity returns, pending operations are flushed and replaced with real backend responses.

This model guarantees that no user action is lost, that the UI always reflects the user's intent, and that backend consistency is eventually achieved without requiring manual retries or user intervention.

</details>
</details>


## 6. Local Storage Management (Andy)

<details>
<summary><b>Explanation</b></summary>

The application uses a hybrid local storage strategy that adapts to the type of data being managed. Structured and persistent data, such as saved listings and pending operations, is handled using SwiftData, providing a reliable offline database.

</details>

<details>
This is used for Data Durability and Critical State. It is reserved for data that must survive if the phone restarts or if the OS tries to clear memory.

* SwiftData: Specifically used for the Transaction Queues. All PendingFavoriteOp and PendingApplicationOp objects are stored here. Because SwiftData is non-evictable, these queues are protected even if the user doesn't open the app for weeks.

* UserDefaults: Used for Session Routing. On app launch, the system must instantly decide whether to show the Login screen, the Onboarding screen, or the Dashboard. By storing the SyncResponse (User Profile) here, the app reads the onboarded flag synchronously, preventing a "flash" of the wrong screen.

</details>

## 7. Multithreading Strategy (Ali)
<details>
<summary><b>Explanation</b></summary>

The application uses asynchronous programming to ensure that network operations, local storage, and background processing do not block the UI. Both Flutter and iOS implementations rely on structured concurrency principles, allowing tasks to execute in parallel while maintaining a responsive interface.

UI updates are always executed on the main thread, while network calls, geolocation, and data processing are handled asynchronously. Connectivity monitoring and synchronization tasks run in the background and are triggered only when needed, ensuring efficient resource usage.

</details>

<details>
<summary><b>iOS Multithreading Implementation (Detailed)</b></summary>

The iOS implementation uses Swift Structured Concurrency to efficiently parallelize operations such as loading listings, fetching favorites, and geocoding addresses.

Key strategies include:

- `@MainActor` to guarantee UI-safe updates at compile time
- `async let` to run independent I/O operations in parallel (e.g., listings and favorites)
- `withTaskGroup` to dynamically parallelize geocoding tasks for multiple listings

This allows the system to reduce latency significantly. For example, instead of processing listings sequentially (which would scale linearly), geocoding tasks are executed concurrently, reducing total execution time to the slowest task.

The execution hierarchy ensures that:
- UI-related updates always run on the main thread
- Network and geocoding operations run on background threads
- All child tasks complete before returning results

This implementation avoids traditional thread management complexities such as locks, dispatch groups, and manual synchronization, relying instead on structured concurrency guarantees.

(See full technical breakdown in implementation file)

</details>

## 8. Cache Strategy (Andy)
<details>
<summary><b>Explanation</b></summary>

This is used for Performance and UI Responsiveness. It follows a "stale-while-revalidate" pattern to eliminate loading spinners.
* Disk Caching (CacheService): Used for Onboarding Drafts and Feed Data.
Onboarding: As you enter text for your bio or property rules, the app calls save() to write a Draft struct to disk. If you kill the app and return, restore() pulls that data back.
Feed: The "listings" key stores the top 50 properties so the Discover tab is never empty on launch.

* Map Caching: Used for Geographic Data. Geocoding (turning an address into a coordinate) is expensive and slow. The app uses the geocoords cache to store [id: Coord] pairs. Once an address is geocoded, it is never requested again, saving battery and API costs.

* Memory Caching (ImageMemoryCache): Used for Visual Fluidity. It stores listing photos in RAM. This is specifically used during scrolling so that as a user swipes through listings, the images are already "warmed up" and appear instantly without a download delay.
</details>

</details>

<details>
<summary><b>🤖 App Implementation Android</b></summary>

[Link Andorid repository](https://github.com/mobile-development-group-2026/flutter)

## 1. Eventual Connectivity Strategies Design (Nicole, Juan Esteban)
<details>
<summary><b>Explanation</b></summary>

The Roomora system is composed of a Flutter mobile application and a Rails API backend. The Flutter app follows an offline-first design for the parts of the application that are already implemented in the client, especially landlord profile editing and listing creation. The main idea is that the user should not lose progress when the device loses internet connection. Instead of depending completely on immediate backend responses, the app saves form data locally and creates pending synchronization tasks when an operation cannot be completed online.

The eventual connectivity strategy is implemented mainly through three services in Flutter: `ConnectivityService`, `OfflineQueueService`, and the view models that consume them, especially `ProfileViewModel` and `ListingViewModel`. `ConnectivityService` uses `connectivity_plus` to detect network status changes. `OfflineQueueService` stores pending tasks and drafts in SharedPreferences. The view models listen for connectivity changes and, when internet access returns, they try to synchronize pending operations with the Rails API.

The Rails API acts as the source of truth once synchronization succeeds. It exposes endpoints for authentication synchronization, profiles, listings, listing photos, favorites, applications, and GPS proximity events. The backend is organized around models such as `User`, `Listing`, `Favorite`, `Application`, and `ProximityEvent`, which are the main entities needed to support the business questions of this sprint.

</details>

## 2. Scenarios and Behavior (Nicole, Juan Esteban)
<details>
<summary><b>Explanation</b></summary>

When the user is online, the Flutter app communicates directly with the Rails API. Authentication is handled with Clerk, and after authentication the app calls the backend to synchronize the user through `/api/v1/auth/sync`. Once the user is loaded, the app decides whether to show onboarding or the main discover experience based on the `onboarded` value stored in the backend user profile.

For landlord profile editing, the app automatically saves form progress locally while the user types. The fields are stored as a profile draft in SharedPreferences. If the user submits the profile while online, the app sends the update to the backend using the profile endpoint, saves the returned profile locally, and clears the draft. If the request fails due to connectivity, the profile update is stored as a pending task in the offline queue. When internet connection returns, the app processes the queued profile update and removes it from local storage only after successful synchronization.

For listing creation, the behavior is similar. The listing form saves a local draft continuously, including title, description, rent, deposit, lease length, move-in date, selected amenities, house rules, property type, photos, and cover photo. When the landlord submits the listing online, the app creates the listing through the API, uploads photos, saves the result in the local Hive cache, and clears the draft. If the app cannot reach the backend, it stores a `Notesing` task in the offline queue. Once connectivity returns, the app recreates the listing request from the queued task, sends it to the backend, uploads the stored photo paths when possible, and removes the task after success.

For listing browsing, the app uses the API when online and falls back to cached listings when offline or when the request fails. The listing cache is stored using Hive and has a maximum age of 30 minutes. This means the user can still see previously loaded listing data without depending on a live network request.

For GPS and map behavior, the app requests location permissions, obtains the current device position, loads listings from the API, and filters listings based on distance from the user or the default campus location. The GPS module also has local saved listings and location alerts, allowing the app to notify or mark properties as visited when the student gets near a saved listing. However, the Flutter client does not currently send proximity events to the Rails `/proximity_events/bulk` endpoint, even though the backend endpoint and model exist.

</details>

## 3. Features in This Sprint (Nicole, Juan Esteban)
<details>
<summary><b>Explanation</b></summary>

This sprint implements the foundation of the Roomora Flutter app and connects it with the Rails API. The authentication flow includes sign in, sign up, email verification, Clerk authentication, and user session management. After email verification, the app synchronizes the user with the backend and stores the user profile in the session.

The onboarding flow is implemented through several view models and pages that collect user information depending on the user role. The backend supports this through user profiles, student profiles, landlord profiles, lifestyle profiles, and listing preference profiles. The user’s onboarding status is stored in the `onboarded` field of the `users` table.

The listing system is implemented through models, services, view models, and pages. Landlords can create property listings, select property types, add rent and deposit values, define lease information, choose amenities and house rules, and upload photos using the photo upload widget. Listings are sent to the Rails API and stored in the `listings` table, while listing photos are handled through the `listing_photos` endpoint and model.

The discover and map features allow users to browse properties and visualize listings geographically. The map view model connects to the location service, obtains the user’s location, loads listings from the backend, and filters them by distance. The GPS view model works with saved listings and location alerts to determine whether a student is near a saved property.

The sprint also includes connectivity services, local draft persistence, offline queue management, local listing cache, profile cache, image/photo selection, field validation, and synchronization feedback through progress streams. These implementation details support the offline-first behavior expected from the mobile application.

</details>

## 4. Business Questions and Their Data Pipelines (Juan Esteban)
<details>
<summary><b>Explanation</b></summary>

BQ1 asks what percentage of registered users have completed onboarding, segmented by role. The backend already supports this question through the `users` table, which stores `role` and `onboarded`. The data pipeline begins when a user signs up with Clerk and the Flutter app calls `/api/v1/auth/sync`. The Rails API creates or updates the user and stores the role. During onboarding, the app updates the user profile and eventually sets `onboarded` to true. The analytics calculation should group users by role and calculate the percentage of users where `onboarded = true` over the total number of registered users in each role.

BQ2 asks what percentage of students who favorited a listing went on to apply for it. The Rails API already has the necessary backend structure through the `favorites` and `applications` models. A favorite connects a user to a listing, and an application connects a student to a listing. The intended pipeline is that a student favorites a listing, the backend stores the event in `favorites`, and later, if the same student applies to the same listing, the backend stores that in `applications`. The conversion rate is calculated by joining favorites and applications using `user_id/student_id` and `listing_id`. However, in the Flutter code reviewed, the client-side favorite and application flows are not fully implemented yet, so the backend supports this BQ but the Flutter app still needs the UI and service methods to generate the data consistently.

BQ3 asks what the application approval rate is per listing and whether including a preferred viewing datetime increases the approval rate. The Rails API supports this through the `applications` table, which includes `listing_id`, `student_id`, `status`, `preferred_visit_at`, `student_notes`, `landlord_notes`, and `reviewed_at`. The pipeline begins when a student applies to a listing. The landlord later updates the application status to approved or denied. The approval rate is calculated per listing by dividing approved applications by total reviewed applications. To evaluate the impact of the preferred viewing datetime, applications should be split into two groups: those with `preferred_visit_at` and those without it. The approval rate of both groups can then be compared. Again, the backend supports this, but the Flutter client does not yet fully expose application submission and review flows.

BQ4 asks whether GPS tells if students get near a listed property. The Flutter app includes location services, a map view model, a GPS view model, saved listings, and location alerts. The app can get the current position, calculate distances, and detect whether the user is near saved listings. The Rails API also includes a `ProximityEvent` model and a `/api/v1/proximity_events/bulk` endpoint intended to receive GPS proximity events. The intended pipeline is that the mobile app detects proximity locally, creates an event with listing information, location, radius, and timestamp, and later sends those events to the backend. The backend stores them in `proximity_events`, and analytics can group them by sector, city, listing, or date. In the current Flutter code, the local GPS behavior exists, but the client-side synchronization to the backend proximity endpoint is not fully connected yet.

BQ5 asks which listing price ranges and property types have the highest favorites-to-application conversion rate. The backend can support this by combining `listings`, `favorites`, and `applications`. Listings provide `rent` and `property_type`, favorites provide the initial interest signal, and applications provide the stronger conversion signal. The data pipeline groups listings by price bucket and property type, then calculates how many favorites became applications for each segment. As with BQ2, the backend structure exists, but the Flutter client still needs complete favorite and application UI/service integration to reliably produce this data from Android users.

</details>

## 5. 3 Eventual Connectivity Strategies Implementation (Nicole, Juan Esteban)
<details>
<summary><b>Explanation</b></summary>

The first implemented eventual connectivity strategy is draft persistence. In both the profile and listing flows, the app automatically saves form data while the user edits. For profiles, fields such as name, email, phone, bio, and profile photo are saved as a draft in SharedPreferences. For listings, fields such as title, description, rent, deposit, lease length, move-in date, selected house rules, amenities, property type, photos, and cover photo are also saved locally. This ensures that partially completed work is not lost if the app is closed, restarted, or disconnected.

The second implemented strategy is the offline task queue. When a profile update or listing creation cannot be completed because of network failure, the operation is converted into a pending task and stored locally using `OfflineQueueService`. Each task includes an id, a type, the data needed to retry the operation, and a creation timestamp. The listing view model uses the `Notesing` task type, while the profile view model uses the `update_profile` task type. These tasks remain in local storage until synchronization succeeds.

The third implemented strategy is automatic synchronization after connectivity recovery. `ConnectivityService` listens to network changes using `connectivity_plus`. When the app detects that the device is online again and a token is available, the view models call their synchronization methods. Pending tasks are processed one by one. Successful tasks are removed from the queue, while failed tasks remain available for future retries. This creates eventual consistency between the Flutter client and the Rails backend.

</details>

## 6. Local Storage Management (Juan Esteban)
<details>
<summary><b>Explanation</b></summary>

The Flutter app uses situational local storage depending on the type of data. SharedPreferences is used for lightweight and persistent key-value storage. It stores pending tasks under the `pending_tasks` key, listing drafts under `listing_draft`, profile drafts under `profile_draft`, and cached landlord profile data under `landlord_profile`. This is appropriate for small JSON-encoded objects that need to survive app restarts.

Hive is used for listing cache management. The `ListingStorageService` opens a Hive box called `listings_cache` and stores cached listings, individual listing records, and a cache timestamp. This is better suited than SharedPreferences for structured listing data because listings are larger and may be accessed as collections or individual objects.

The app also uses in-memory storage for short-lived state inside view models. For example, selected photos, field errors, current listing state, landlord listings, current profile, and progress streams are kept in memory while the screen is active. This avoids unnecessary disk access while still allowing important data to be persisted when needed.

The Rails API uses PostgreSQL as the permanent source of truth. It stores users, profiles, listings, listing photos, favorites, applications, and proximity events. Therefore, the mobile app uses local storage as a temporary or cached layer, while the backend database remains the authoritative storage once synchronization succeeds.

</details>

## 7. Multithreading Strategy (Nicole, Juan Esteban)
<details>
<summary><b>Explanation</b></summary>

The Flutter app uses asynchronous programming rather than manual thread management. Network requests, local storage access, image selection, Hive operations, SharedPreferences operations, location access, and synchronization are handled using `Future`, `async`, and `await`. This keeps the UI responsive while heavier operations are executed asynchronously.

The app also uses reactive streams in the listing view model. `BehaviorSubject` from RxDart is used to expose progress messages and selected photo updates. This allows the UI to react to synchronization stages such as validation, server upload, photo upload, local caching, offline saving, and completion.

Connectivity monitoring runs continuously through the stream provided by `connectivity_plus`. View models subscribe to this stream and respond when network availability changes. This creates a situational background behavior: the app does not constantly synchronize blindly, but reacts when connectivity changes and when there is a current token available.

Location-related behavior is also asynchronous. The map and GPS view models request permissions, obtain device coordinates, load listings, and calculate distances without blocking the interface. This is appropriate because location services and network calls can be slow or delayed, especially on mobile devices.

</details>

## 8. Cache Strategy (Nicole)
<details>
<summary><b>Explanation</b></summary>

The cache strategy has two main layers: profile caching and listing caching. Profile data is stored using SharedPreferences and also kept in a small in-memory LRU-style cache inside `LocalStorageService`. The memory cache is limited to 10 items, which prevents unnecessary memory growth while still allowing fast access to recently used profile data.

Listings are cached using Hive through `ListingStorageService`. The service stores a full list of cached listings and a timestamp. Cached listings are considered valid for 30 minutes. If the app is offline or the network request fails, the listing view model attempts to load cached listings instead of showing an empty screen. This improves reliability and gives users access to previously loaded data.

The listing cache also supports individual listing storage, deletion, and full cache clearing. After a listing is successfully created online, the app saves it locally and updates the cached listing collection. This keeps the local cache aligned with recently created backend data.

The cache strategy is appropriate because listings are read frequently and can be expensive to reload every time, while profiles need fast access during session and profile screens. The combination of SharedPreferences, in-memory cache, and Hive allows the app to balance simplicity, speed, and persistence.

</details>

</details>

# Ethics Video
[Team's Ethics Video for Sprint 3](https://youtu.be/LIV12xBv6E4)

# Analytics Dashboard
https://roomora-dashboard-w9gd.onrender.com/