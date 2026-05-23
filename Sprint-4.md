## 1. Sprint 4 General Information

[Android Repository](https://github.com/mobile-development-group-2026/flutter)


[iOS Repository](https://github.com/mobile-development-group-2026/swift)


---

## 2. Value Proposition



### 2.1 App Value Proposition

Roomora connects university students seeking housing and roommates through a single mobile platform. Students who need a place can browse verified listings, apply directly, and find compatible roommates based on lifestyle preferences. Students who already have a place can find vetted roommates. Unlike generic rental platforms, Roomora uses lifestyle compatibility scoring, mutual matching, and in-app messaging to reduce the friction and uncertainty of finding someone you actually want to live with.

### 2.2 Implemented Features Supporting the Value Proposition

| Sprint | Feature | Description | How it supports the value proposition |
|---|---|---|---|
Sprint 2 | GPS Integration | Sends an in-app alert when a student is physically near a saved listing they haven't visited | Encourages spontaneous property visits, reducing the gap between digital browsing and real-world decision-making
Sprint 2 | Listing Management & Publication | Landlords can create listings with rent, deposit, lease length, move-in date, photos and house rules | Ensures students have complete, structured information to make informed applications, replacing fragmented landlord communication
Sprint 2 | Offline Browsing | Caches listings locally and queues user actions when connection is poor or unavailable | Ensures continuity of the housing search regardless of connectivity, critical for students browsing on the go
Sprint 2 | Filter Relaxation | Suggests loosening specific filters when few matches are found | Prevents dead ends in the search experience and keeps students engaged without requiring manual trial and error
Sprint 2 | Email/Password Authentication | Users register and log in with email and password, selecting a role (Student or Landlord) at signup | Establishes verified identity as the foundation of trust between students and landlords on the platform
Sprint 2 | Map & Location Services | Displays all available listings as pins on a map with a tappable detail card | Gives students spatial context relative to campus, addressing the problem of evaluating neighborhood proximity across fragmented platforms
| Sprint 3 | `Feature name` | `Description` | `Justification` |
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

---

## 3. Functionalities Implemented by Sprint

> Requirement: List all the features delivered in this sprint, including those already implemented in Sprint 2, and differentiate which functionalities correspond to Sprint 2, Sprint 3, and Sprint 4.


## 3.1 Sprint 4 Functionalities 

| ID | Functionality | Description | Platform | Status | Evidence |
|---|---|---|---|---|---|
| S4-F1 | Roommate Feed | Students browse roommate cards filtered by housing situation; havePlace users see needPlace students and vice versa | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-F2 | Like & Match System | Heart button on roommate card queues a like with offline support; mutual likes trigger a match and a Lottie match animation | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-F3 | Activity Tab — Matches & Applications | Unified activity screen showing matches for all users and applications for needPlace users | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-F4 | In-App Chat | Matched students can open a chat sheet from the match card; messages polled every 3 seconds with optimistic send | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-F5 | Profile Editing | Students can edit all onboarding preferences (profile, lifestyle, situation) from the Profile tab with dirty-state detection and offline queue | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-F6 | Feed Filters | Roommate and listing feeds support local filters (sleep schedule, cleanliness, university, move-in month, price, bedrooms, property type) applied only on tap of Apply | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-F7 | Roommate Profile View | Tapping a roommate card opens the full profile sheet; Contact button only shown to matched users | iOS | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |

---
## 4.1 New Features Summary 

| ID | Feature | Owner | Platform | Description | Related requirement | Evidence |
|---|---|---|---|---|---|---|
| S4-NF1 | Like & Match System with Eventual Connectivity | Andy Ortiz | iOS | Likes are queued locally via SwiftData PendingLikeOp when offline and flushed automatically on network restore via NWPathMonitor | Eventual Connectivity + Local Storage | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-NF2 | In-App Chat with Polling Concurrency | Andy Ortiz | iOS | Chat polls for new messages every 3 seconds using a cancellable async Task; send is optimistic with local state rollback on failure | Concurrency | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-NF3 | Profile Editing with Offline Queue | Juan David Ortiz | iOS | Profile saves are persisted to CacheService when offline and flushed on reconnect via NWPathMonitor; dirty-state detection disables Save until a change is made | Eventual Connectivity + Local Storage | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-NF4 | Feed Filters with Local Filtering | Andy Ortiz | iOS | Draft/applied filter pattern; filters computed locally over cached feed data without additional network calls | Caching | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-NF5 | Lottie Match Animation | Andy Ortiz | iOS | Full-screen Lottie animation plays on mutual match detection; heart burst animation plays on like tap | — | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |

---

## 5. Sprint 4 New Views (iOS)

| ID | View | Owner | Platform | Related functionality | Different from Sprint 2? | Evidence |
|---|---|---|---|---|---|---|
| S4-V1 | RoommateListView | Andy Ortiz | iOS | Roommate feed with like button, match overlay, and profile sheet | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-V2 | MatchAnimationScreen | Andy Ortiz | iOS | Full-screen Lottie match celebration shown on mutual like | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-V3 | ChatView | Andy Ortiz | iOS | Polling-based in-app messaging between matched students | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-V4 | MyProfileView | Juan David Ortiz | iOS | Editable student profile screen with lifestyle, housing, and bio sections | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-V5 | RoommateFilterSheet / ListingFilterSheet | Andy Ortiz | iOS | Bottom sheets for applying lifestyle and housing filters to the feed | Yes | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |

---

## 6.3 Sprint 4 Business Questions (iOS)

| ID | Business Question | Type | Data used | Owner | Status | Evidence |
|---|---|---|---|---|---|---|
| S4-BQ1 | What is the mutual match rate — i.e., what percentage of likes result in a mutual match? | Type 3 | likes, matches tables | Andy Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-BQ2 | What is the average time between a match being created and the first message being sent? | Type 2 | matches.created_at, messages.created_at | Andy Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-BQ3 | Which lifestyle tags are most common among users who successfully match? | Type* | lifestyle_profiles, matches | Andy Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-BQ4 | How many messages does the average matched pair exchange before the conversation goes silent (no messages for 7+ days)? | Type 3 | messages, conversations tables | Andy Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |
| S4-BQ5 | What percentage of users who edit their profile after onboarding receive more likes in the following 7 days compared to the 7 days before? | Type* | users, likes, student_profiles, lifestyle_profiles | Juan David Ortiz | Implemented | [iOS Repo](https://github.com/mobile-development-group-2026/swift) |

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
