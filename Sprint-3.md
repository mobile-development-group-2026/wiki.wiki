# App Implementation iOS

## 1. Eventual Connectivity Strategies Design
<details>
<summary><b>Explanation</b></summary>

The system is designed around an offline-first philosophy where user interactions are never blocked by connectivity issues. Instead of requiring immediate synchronization with the backend, the application allows users to perform actions locally and defers synchronization until connectivity is restored. This ensures a smooth and reliable user experience in mobile environments where network stability cannot be guaranteed.

The architecture separates user intent from network success. When a user performs an action such as favoriting a listing, applying to a property, or triggering a GPS proximity event, the app immediately reflects that action in the interface and persists it locally. The backend is then updated asynchronously, achieving eventual consistency. This design is appropriate because it prioritizes responsiveness and prevents data loss while still maintaining backend integrity.

</details>

## 2. Scenarios and Behavior
<details>
<summary><b>Explanation</b></summary>

The application adapts its behavior based on connectivity while maintaining a consistent user experience. When the device is online, actions are executed normally, with immediate communication to the backend. However, when offline or when network requests fail, the system switches to a deferred execution model.

For example, when a user favorites a listing without connectivity, the UI updates instantly and the action is stored locally. The same applies to applications, where the user sees the application as submitted even if it has not yet reached the backend. GPS proximity events are captured in the background regardless of connectivity and stored locally. Once the network becomes available, all pending operations are synchronized automatically. This ensures that the user experience remains uninterrupted and consistent across all scenarios.

</details>

## 3. Features in This Sprint
<details>
<summary><b>Explanation</b></summary>

This sprint delivers a complete user flow and the necessary infrastructure for analytics. The system includes authentication through Clerk and synchronization with the backend, enabling persistent user identities. A role-based onboarding process allows users to register as students or landlords and complete structured profiles.

Students can browse listings, view details, mark favorites, and apply to properties with optional scheduling preferences. Landlords can create listings, manage them, and review applications, including approving or denying them. The system also tracks listing views and integrates GPS-based proximity detection to capture real-world engagement with properties.

Additionally, caching mechanisms and offline persistence ensure that the application remains functional and responsive even without connectivity. These features collectively support both user experience and data collection for analytics.

</details>

## 4. Business Questions and Their Pipelines
<details>
<summary><b>Explanation</b></summary>

The first business question analyzes onboarding completion rates segmented by user role. The pipeline starts with authentication and user synchronization, followed by onboarding completion updates. The system then aggregates users by role and calculates the percentage of those who have completed onboarding, providing insight into user activation.

The second business question focuses on the conversion from favorites to applications. When a student favorites a listing, a record is created linking the user and the listing. When the same student applies, an application record is generated. By joining these datasets, the system calculates the percentage of favorites that result in applications, revealing user intent and listing effectiveness.

The third business question evaluates application approval rates and the impact of including a preferred viewing datetime. Applications store both status and optional scheduling data. As landlords review applications, their decisions are recorded. The system aggregates this data per listing and compares approval rates between applications with and without preferred visit times to identify patterns that improve outcomes.

The fourth business question uses GPS data to determine whether students physically approach listed properties. The system captures device location, compares it to listing coordinates, and generates proximity events when users enter a defined radius. These events are stored locally and synchronized later. However, the current radius must be corrected to ensure meaningful results.

The fifth business question analyzes which listing price ranges and property types produce the highest conversion from favorites to applications. By combining listing, favorite, and application data, the system groups listings by price and type and calculates conversion rates, enabling data-driven decisions for optimizing listings.

</details>

## 5. 3 Eventual Connectivity Strategies Implementation
<details>
<summary><b>Explanation</b></summary>

The application implements three main eventual connectivity strategies. The first applies to favorites, where user actions are stored locally and synchronized later if network requests fail. This ensures instant feedback for frequent interactions.

The second applies to applications, which are critical business events. If an application cannot be sent immediately, it is stored locally with all required data and later synchronized with the backend, while the UI reflects the action instantly.

The third applies to GPS proximity events. These are generated passively in the background when users approach listings and are stored locally before being sent in bulk once connectivity is restored.

These strategies ensure reliability, data consistency, and a seamless user experience.

</details>

## 6. Global or Situational Local Storage Management
<details>
<summary><b>Explanation</b></summary>

The application uses a hybrid local storage strategy that adapts to the type of data being managed. Structured and persistent data, such as saved listings and pending operations, is handled using SwiftData, providing a reliable offline database.

Lightweight data, such as cached user profiles and proximity events, is stored in UserDefaults for quick access. Additionally, disk-based caching is used for listings and applications, allowing the app to load meaningful data instantly even without network access.

In-memory caching is used for images, ensuring smooth performance and efficient resource usage. This combination of storage mechanisms allows the system to remain fast, consistent, and resilient.

</details>

## 7. Global or Situational Multithreading Strategy
<details>
<summary><b>Explanation</b></summary>

The multithreading strategy is designed to maintain responsiveness while handling background operations efficiently. The application uses Swift’s async/await model to perform network requests and data processing asynchronously, preventing UI blocking.

UI updates are managed using `@MainActor`, ensuring thread safety and consistency. Background tasks are used for operations such as image prefetching, geocoding, and synchronization of pending actions. Task groups allow multiple operations to run concurrently, improving performance when handling collections of data.

Connectivity monitoring runs on background threads and automatically triggers synchronization processes. This approach ensures that the application remains responsive while efficiently managing complex operations.

</details>

## 8. Cache Strategy
<details>
<summary><b>Explanation</b></summary>

The caching strategy follows a stale-while-revalidate approach, where cached data is displayed immediately and refreshed in the background. User profiles, listings, and applications are cached locally, allowing the app to function smoothly even without connectivity.

Images are cached both in memory and on disk, reducing load times and improving the browsing experience. Backend components also cache authentication keys to reduce repeated processing overhead.

Overall, caching improves performance, reduces network dependency, and enhances the reliability of the application.

</details>