## 1. Sprint 4 General Information

[Android Repository](https://github.com/mobile-development-group-2026/flutter)


[iOS Repository](https://github.com/mobile-development-group-2026/swift)


---

## 2. Value Proposition

Roomora delivers value by addressing the fragmented, unsafe, and high-pressure process students face when searching for off-campus housing and compatible roommates. The platform centralizes what previously required navigating multiple disconnected tools social media groups, general rental sites, and informal interviews into a single verified, student-oriented experience designed to be used intensively during a short critical period and then discarded, without generating artificial long-term dependency. For students, the app provides free access to apartment listings with map based search and lifestyle filters, a mutual like and matching system that surfaces compatible roommates based on sleep schedule, cleanliness, budget, and university, a detailed profile page for informed decision-making before committing to any interaction, and a real-time chat between matched users all backed by an offline-first architecture that queues actions when connectivity is unavailable and syncs automatically when the network returns. For landlords, the platform reduces vacancy time by offering direct visibility to a verified student audience alongside application management tools that remove operational complexity. The freemium model, free browsing with a one-time 30 day unlock for unlimited roommate interactions, and paid listing boosts for landlords, monetizes the platform at the moment of highest user intent without subscriptions or long-term commitments. Crucially, demand renews naturally each semester as new student cohorts enter the housing market, enabling cyclic growth without requiring artificial user retention, and platform analytics including conversion funnels, application approval rates, and proximity-based engagement data provide continuous feedback to improve matching quality and demonstrate measurable value to both sides of the marketplace.

### 2.1 App Value Proposition

`Write the value proposition of the app here.`

### 2.2 Implemented Features Supporting the Value Proposition

| Sprint | Feature | Description | How it supports the value proposition |
|---|---|---|---|
| Sprint 2 | `Feature name` | `Description` | `Justification` |
| Sprint 3 | `Feature name` | `Description` | `Justification` |
| Sprint 4 | `Feature name` | `Description` | `Justification` |

### 2.3 Implemented Business Questions Supporting the Value Proposition

| Sprint | Business Question | Data used | How it supports the value proposition |
|---|---|---|---|
| Sprint 2 | `BQ` | `Data` | `Justification` |
| Sprint 3 | `BQ` | `Data` | `Justification` |
| Sprint 4 | `BQ` | `Data` | `Justification` |

### 2.4 Proposed Revenue Model

`Describe the proposed revenue model here.`

### 2.5 Collected Data Used

| Data source | Data collected | Purpose |
|---|---|---|
| `Source` | `Data` | `Purpose` |
| `Source` | `Data` | `Purpose` |

---

## 3. Functionalities Implemented by Sprint

> Requirement: List all the features delivered in this sprint, including those already implemented in Sprint 2, and differentiate which functionalities correspond to Sprint 2, Sprint 3, and Sprint 4.



### 3.1 Sprint 2 Functionalities

| ID | Functionality | Description | Platform | Status | Evidence |
|---|---|---|---|---|---|
| S2-F1 | `Name` | `Description` | `Platform` | `Implemented / Improved` | `Link or screenshot` |
| S2-F2 | `Name` | `Description` | `Platform` | `Implemented / Improved` | `Link or screenshot` |

### 3.2 Sprint 3 Functionalities

| ID | Functionality | Description | Platform | Status | Evidence |
|---|---|---|---|---|---|
| S3-F1 | `Name` | `Description` | `Platform` | `Implemented / Improved` | `Link or screenshot` |
| S3-F2 | `Name` | `Description` | `Platform` | `Implemented / Improved` | `Link or screenshot` |

### 3.3 Sprint 4 Functionalities

| ID | Functionality | Description | Platform | Status | Evidence |
|---|---|---|---|---|---|
| S4-F1 | `Name` | `Description` | `Platform` | `Implemented` | `Link or screenshot` |
| S4-F2 | `Name` | `Description` | `Platform` | `Implemented` | `Link or screenshot` |

---

## 4. Sprint 4 New Features

> Requirement: Implement X new features in the app. These features must be different from the already implemented features in Sprint 2 and Sprint 3.

### 4.1 New Features Summary

| ID | Feature | Owner | Platform | Description | Related requirement | Evidence |
|---|---|---|---|---|---|---|
| S4-NF1 | `Feature name` | `Team member` | `Platform` | `Description` | `Concurrency / Local Storage / Caching / Eventual Connectivity` | `Link` |
| S4-NF2 | `Feature name` | `Team member` | `Platform` | `Description` | `Concurrency / Local Storage / Caching / Eventual Connectivity` | `Link` |


---

## 5. Sprint 4 New Views

> Requirement: Implement X views in total. These views must be different from the ones implemented in Sprint 2. In total means that views in platform A plus platform B equal X.

| ID | View | Owner | Platform | Related functionality | Different from Sprint 2? | Evidence |
|---|---|---|---|---|---|---|
| S4-V1 | `View name` | `Team member` | `Platform` | `Functionality` | Yes | `Link or screenshot` |
| S4-V2 | `View name` | `Team member` | `Platform` | `Functionality` | Yes | `Link or screenshot` |



---

## 6. Business Questions by Sprint

> Requirement: Specify the BQs for this sprint and differentiate which BQs correspond to Sprint 2, Sprint 3, and Sprint 4.



### 6.1 Sprint 2 Business Questions

| ID | Business Question | Type | Data used | Status | Evidence |
|---|---|---|---|---|---|
| S2-BQ1 | `Question` | `Type` | `Data` | `Implemented` | `Link` |
| S2-BQ2 | `Question` | `Type` | `Data` | `Implemented` | `Link` |

### 6.2 Sprint 3 Business Questions

| ID | Business Question | Type | Data used | Status | Evidence |
|---|---|---|---|---|---|
| S3-BQ1 | `Question` | `Type` | `Data` | `Implemented` | `Link` |
| S3-BQ2 | `Question` | `Type` | `Data` | `Implemented` | `Link` |

### 6.3 Sprint 4 Business Questions

> Requirement: Sprint 4 BQs must be different from the BQs from Sprint 2 and Sprint 3.

| ID | Business Question | Type | Data used | Owner | Status | Evidence |
|---|---|---|---|---|---|---|
| S4-BQ1 | `Question` | `Type` | `Data` | `Team member` | `Implemented` | `Link` |
| S4-BQ2 | `Question` | `Type` | `Data` | `Team member` | `Implemented` | `Link` |

---
## 7 Micro-Optimization Strategy
## 7.1 Android

> Requirement: Design, implement, and justify micro-optimization strategies within the app. First evaluate the performance using the profiling tool before the implementation, then implement the optimization, and finally use the profiling tool again to test the modified features.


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

`The implemented micro-optimization strategy focused on reducing unnecessary rebuilds, memory allocations, and rendering overhead across the Android app. To achieve this, const widgets were added wherever values were static, including const EdgeInsets, const SizedBox, const Duration, and predefined lists to avoid repeated object creation. Deprecated withOpacity() calls were replaced with withValues(alpha:) for better precision and cleaner rendering behavior. In the image upload flow, RepaintBoundary was applied to each photo item and CachedNetworkImage was configured with memCacheWidth and memCacheHeight to reduce RAM usage during image display. In list-heavy screens, ListView.builder was used instead of ListView to allow lazy creation of elements. The codebase was also optimized by removing unnecessary print() statements and unused imports, separating listeners into dedicated methods, adding mounted checks in asynchronous operations, using Future.microtask where post-frame callbacks were unnecessary, and applying unawaited() for background cache operations. These optimizations improved UI smoothness, reduced memory pressure, minimized unnecessary rebuilds, and increased application stability during image-heavy interactions and frequent state updates.`

### 7.1.5 Performance After Micro-Optimization

| Metric | Before | After | Difference | Evidence |
|---|---:|---:|---:|---|
| Authentication performance | Minor rendering spikes during login and registration transitions | Smoother transitions with fewer unnecessary rebuilds after applying const widgets and listener optimizations | Improved UI responsiveness | [Flutter DevTools performance traces after optimization](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/performance%20login%20after.json) |
| Home navigation and scrolling performance | Slight frame timing increases and heavier rebuild activity while scrolling through the home page | Smoother scrolling performance after implementing ListView.builder, RepaintBoundary, and selective rebuild optimizations | Reduced rendering overhead and improved frame stability | [Flutter DevTools home performance trace after optimization](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/performance%20home%20after.json) |
| Memory usage during image uploads | Repeated memory peaks above 500 MB while loading 10 images sequentially | More stable memory behavior with lower RAM pressure after implementing CachedNetworkImage and RepaintBoundary | Reduced memory consumption and smoother image rendering | [Memory chart after optimization](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/Memory%20after.png) |
| Network behavior offline/online | Multiple failed requests and closed sockets detected during offline mode | Faster and more stable recovery after reconnection with improved async handling and background operations | Improved network stability and reconnection handling | [Network profiling screenshot after optimization](https://github.com/mobile-development-group-2026/wiki/blob/main/sprint-4/Profiling%20Android/Network%20after.png) |

### 7.1.6 Justification

`The implemented optimizations improve the application by reducing unnecessary widget rebuilds, lowering memory allocations, and minimizing rendering overhead during intensive operations. The use of const widgets, lazy builders, RepaintBoundary, and selective listeners reduced the number of unnecessary UI updates, improving responsiveness during authentication, navigation, and home scrolling interactions. Image-related optimizations such as CachedNetworkImage and controlled cache sizing reduced RAM consumption and stabilized memory behavior while uploading multiple images. Additionally, removing unnecessary print() statements, improving async handling, and optimizing background operations helped increase application stability during offline and reconnection scenarios. The profiling results support these improvements because the post-optimization traces show smoother scrolling behavior, more stable memory usage patterns, reduced rendering spikes, and better recovery behavior after network interruptions.`

---

## 7.2 iOS

> Requirement: Design, implement, and justify micro-optimization strategies within the app. First evaluate the performance using the profiling tool before the implementation, then implement the optimization, and finally use the profiling tool again to test the modified features.


### 7.2.1 Selected Feature or Functionality

| Field | Description |
|---|---|
| Feature / Functionality | `Name` |
| Platform | `Platform` |
| Owner | `Team member` |
| Optimization goal | `Goal` |

### 7.2.2 Profiling Tool

| Platform | Profiling tool used |
|---|---|
| Platform A | `Tool name` |
| Platform B | `Tool name` |

### 7.2.3 Performance Before Micro-Optimization

| Metric | Before optimization result | Evidence |
|---|---|---|
| `Metric 1` | `Result` | `Screenshot / link` |
| `Metric 2` | `Result` | `Screenshot / link` |
| `Metric 3` | `Result` | `Screenshot / link` |

### 7.2.4 Code Before Micro-Optimization

```text
Paste code snippet before optimization here.
```

### 7.2.5 Implemented Micro-Optimization

`Describe the implemented micro-optimization strategy here.`

### 7.2.6 Code After Micro-Optimization

```text
Paste code snippet after optimization here.
```

### 7.2.7 Performance After Micro-Optimization

| Metric | Before | After | Difference | Evidence |
|---|---:|---:|---:|---|
| `Metric 1` | `Value` | `Value` | `Difference` | `Screenshot / link` |
| `Metric 2` | `Value` | `Value` | `Difference` | `Screenshot / link` |
| `Metric 3` | `Value` | `Value` | `Difference` | `Screenshot / link` |

### 7.2.8 Justification

`Explain why the optimization improves the app and how the profiling results support the improvement.`

---
## 8. Eventual Connectivity Strategy

> Requirement: Specify the eventual connectivity strategy or strategies.


### 8.1 Strategy Description

`Describe the eventual connectivity strategy here.`

### 8.2 Functionalities Covered

| Functionality | Connectivity behavior | Evidence |
|---|---|---|
| `Functionality` | `Behavior when online/offline` | `Link or screenshot` |
| `Functionality` | `Behavior when online/offline` | `Link or screenshot` |

### 8.3 Online Behavior

`Describe what the app does when the device has connection.`

### 8.4 Offline Behavior

`Describe what the app does when the device has no connection.`

### 8.5 Recovery Behavior

`Describe what the app does when connection is restored.`

---

## 9. Local Storage Strategy

> Requirement: Specify the local storage strategy or strategies.


### 9.1 Strategy Description

`Describe the local storage strategy here.`

### 9.2 Stored Data

| Data | Reason for storing it | Storage mechanism | Update rule | Evidence |
|---|---|---|---|---|
| `Data` | `Reason` | `Mechanism` | `Rule` | `Link` |
| `Data` | `Reason` | `Mechanism` | `Rule` | `Link` |

### 9.3 Related Functionalities

| Functionality | Local storage usage |
|---|---|
| `Functionality` | `Usage` |
| `Functionality` | `Usage` |

---

## 10. Multi-threading / Concurrency Strategy

> Requirement: Specify the multi-threading strategy or strategies. If selected as the required strategy, at least one new feature must implement it per mobile app, and this functionality must exist in both platforms.


### 10.1 Strategy Description

`Describe the multi-threading or concurrency strategy here.`

### 10.2 Related Functionalities

| Functionality | Platform | Concurrency mechanism | Evidence |
|---|---|---|---|
| `Functionality` | `Platform` | `Mechanism` | `Link` |
| `Functionality` | `Platform` | `Mechanism` | `Link` |

### 10.3 Code Evidence

```text
Paste code snippet showing the concurrency or asynchronous strategy here.
```

### 10.4 Justification

`Explain why this strategy avoids blocking the app and improves responsiveness.`

---

## 11. Caching Strategy

> Requirement: Specify the caching strategy or strategies.

### 11.1 Strategy Description

`Describe the caching strategy here.`

### 11.2 Cached Data

| Data | Reason for caching | Cache duration or invalidation rule | Evidence |
|---|---|---|---|
| `Data` | `Reason` | `Rule` | `Link` |
| `Data` | `Reason` | `Rule` | `Link` |

### 11.3 Related Functionalities

| Functionality | Cache usage |
|---|---|
| `Functionality` | `Usage` |
| `Functionality` | `Usage` |

### 11.4 Justification

`Explain how caching improves the app.`

---

# Ethics Video
[Team's Ethics Video for Sprint 4](https://youtu.be/40s-6bN6qf8?si=hZG2no7t4diw7hLT)
