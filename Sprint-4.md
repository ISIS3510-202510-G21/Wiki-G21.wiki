# Overview
1. [**GrowHub Value Proposition**](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#1-growhub-value-proposition)
2. [**Micro-optimization Strategies**](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#2-micro-optimization-strategies)
    - [MOS1 - Micro-optimization Strategies: MyEvents View (Flutter)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos1---micro-optimization-strategies-myevents-view-flutter)
    - [MOS2 - Micro-optimization Strategies: Profile View (Flutter)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos2---micro-optimization-strategies-profile-view-flutter)
    - [MOS3 - Micro-optimization Strategies: SearchEvents View (Flutter)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos3---micro-optimization-strategies-searchevents-view-flutter)
    - [MOS4 - Micro-optimization Strategies: MyEvents View (Kotlin)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos4---micro-optimization-strategies-myevents-view-kotlin)
    - [MOS5 - Micro-optimization Strategies: Profile View (Kotlin)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos5---micro-optimization-strategies-profile-view-kotlin)
    - [MOS6 - Micro-optimization Strategies: SearchEvents View (Kotlin)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos6---micro-optimization-strategies-searchevents-view-kotlin)
    - [MOS7 - Micro-optimization Strategies: Event Detail View (Kotlin)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos7---micro-optimization-strategies-eventdetail-view-kotlin)
    - [MOS8 - Micro-optimization Strategies: Create Event View (Kotlin)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos8---micro-optimization-strategies-createevent-view-kotlin)
    - [MOS9 - Micro-optimization Strategies: SingUp View (Kotlin)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos9---micro-optimization-strategies-signup-view-kotlin)
    - [MOS10 - Micro-optimization Strategies: Categories in Home View (Kotlin)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos10---micro-optimization-strategies-categories-in-home-view-kotlin)
    - [MOS11 - Micro-optimization Strategies: Home View (Flutter)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos11---micro-optimization-strategies-home-view-flutter)
    - [MOS12 - Micro-Optimization Strategies: EventDetailScreen (Flutter)](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#mos12---micro-optimization-strategies-eventdetailscreen-flutter)


3. [**Business Questions**](#3-business-questions)
4. [**Eventual Connectivity Strategies**](#4-eventual-connectivity-strategies)
    - [ECS1 - Offline Event Creation and Synchronization](#ecs1---offline-event-creation-and-synchronization)
    - [ECS2 - Partial Offline Registration Continuity via In-Memory Caching](#ecs2---partial-offline-registration-continuity-via-in-memory-caching)
    - [ECS3 - Connectivity Validation in Interest Selection (Tactical ECS Defense)](#ecs3---connectivity-validation-in-interest-selection-tactical-ecs-defense)
    - [ECS4 - Offline User Profile Caching and Placeholder Handling (Kotlin)](#ecs4---offline-user-profile-caching-and-placeholder-handling-kotlin)
    - [ECS5 - Offline User Profile Caching and Placeholder Handling (Flutter)](#ecs5---offline-user-profile-caching-and-placeholder-handling-flutter)
    - [ECS6 - SearchEvents Offline Access and Placeholder Feedback](#ecs6---searchevents-offline-access-and-placeholder-feedback)
    - [ECS7 - MyEvents Offline Synchronization and Placeholder Feedback](#ecs7---myevents-offline-synchronization-and-placeholder-feedback)
    - [ECS8 - Chatbot Offline Indicator and Input Blocking](#ecs8---chatbot-offline-indicator-and-input-blocking)
    - [ECS9 - Home Offline/Online Adaptive UI and Data Handling](#ecs9---home-offlineonline-adaptive-ui-and-data-handling)
    - [ECS10 - MapView Offline/Online Adaptive UI and Data Handling](#ecs10---mapview-offlineonline-adaptive-ui-and-data-handling)
    - [ECS11 - Persistent Login with SharedPreferences](#ecs11--persistent-login-with-sharedpreferences)
    - [ECS12 – Viewing Event Details with Offline Caching and Fallback](#ecs12--viewing-event-details-with-offline-caching-and-fallback)
    - [ECS13 – Create Event with Offline Draft Saving and Synchronization](#ecs13--create-event-with-offline-draft-saving-and-synchronization)
    - [ECS14 – Detail Event Access and Booking Button Management during Offline mode](#ecs14--detail-event-access-and-booking-button-management-during-offline-mode)
    - [ECS15 - Attendees Offline Synchronization and Placeholder Feedback](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#ecs15---attendees-offline-synchronization-and-placeholder-feedback)
    - [ECS16 – Select Categories with Offline Draft and Completion Reminder](https://github.com/ISIS3510-202510-G21/Wiki-G21/wiki/Sprint-4#ecs16--select-categories-with-offline-draft-and-completion-reminder)

5. [**Local Storage Strategies**](#5-local-storage-strategies)
6. [**Cache Strategies**](#6-cache-strategies)
7. [**Multi-Threading Strategies**](#7-multi-threading-strategies)
8. [**Implemented Features**](#8-implemented-features)
9. [**Ethics Video**](#9-ethics-video)
10. [**Contributions per Team Member**](#10-contributions-per-team-member)

--- 
# **1. GrowHub Value Proposition**

GrowHub connects students, professionals, and organizers on a centralized platform to discover, register, and engage with skill-development events. By integrating personalized recommendations, networking tools, and event management features, GrowHub maximizes access to both free and paid learning opportunities while enhancing visibility for organizers. This ensures that users find the right events, expand their professional network, and that organizers reach their target audience effectively, creating a seamless and impactful experience for all.

To fulfill this purpose, GrowHub has implemented a wide set of features. The app offers location-based services using GPS to show events on a map and suggest nearby opportunities in real time. Its recommendation system adapts to each user’s interests through event participation patterns, going beyond simple keyword filtering. Views such as Profile, My Events, Search Events, and Event Detail work both online and offline, with support for graceful degradation, placeholders, and offline data access. Users can filter events by type, category, location, and date, and review attendee profiles and group statistics. The chatbot is connectivity-aware, showing status indicators and disabling input when offline to avoid failed interactions. Additionally, users select their interests during registration, shaping their experience from the beginning. This comprehensive feature set ensures that GrowHub remains a reliable, personalized, and accessible tool for navigating professional development opportunities.


# **2. Micro-optimization Strategies**

## MOS1 - Micro-optimization Strategies: MyEvents View (Flutter)

### 1. Context Overview

The MyEventsPage view in GrowHub is designed to provide users with categorized access to their events, specifically separating them into Upcoming Events, Previous Events, and Created by Me (only for users who are not of type Attendee). The screen integrates both online and offline functionalities: in online mode, it retrieves data using a StreamBuilder to listen for real-time updates from Firestore; in offline mode, it uses the Hive local storage engine to load cached data associated with the user's ID. The view handles connection status dynamically via connectivity_plus, switching between data sources depending on network availability. Visually, the screen is structured using a scrollable ListView that renders event cards for each category. These cards rely on CachedNetworkImage for efficient image rendering with a custom CacheManager. Given the volume of nested widgets and asynchronous data operations, this view is a prime candidate for evaluating memory consumption and UI rendering performance in the context of mobile micro-optimizations.

### 2. Profiling Before Optimization

**2.1 Performance – Flutter Frames**

![image](https://github.com/user-attachments/assets/6e4d0a26-bb34-4697-b0b7-d77706608624)

Before implementing any micro-optimization strategy, Flutter DevTools was used to analyze the performance of the MyEvents view. When navigating from the Home view to this view, several rendering frames were detected that exceeded the 16-millisecond threshold required to maintain a smooth 60 FPS experience. These slow frames, shown in red as Jank frames, reveal performance bottlenecks in the rendering pipeline, likely caused by heavy widget rebuilds or synchronous loads such as image rendering and complex layout structures inside the ListView. In addition, considerable fluctuations were observed in both UI and raster processing times. This suggests that it is necessary to reduce UI complexity and avoid unnecessary rebuilding of heavy widgets like those built in the buildEventCard() method.

**2.2 Memory Usage**

![image](https://github.com/user-attachments/assets/7d915763-3fef-45c1-b4b8-196d46de37c0)

In the memory analysis, also performed with Flutter DevTools, frequent Garbage Collection (GC) events were detected, marked with blue dots on the chart. Although overall memory usage remained relatively stable, the presence of multiple GC events suggests that there were spikes in memory allocation, possibly caused by constant loading and disposal of large widgets, images, and data structures associated with the dynamic event list. The absence of a sustained memory growth pattern suggests that there are no obvious memory leaks. However, the analysis shows a pattern of intense memory use that could be optimized by reusing widgets, implementing lazy loading for items, and managing cache more efficiently to avoid repeated loading.

### 3. Micro-Optimization Strategy

After evaluating the performance of the MyEvents view using Flutter DevTools, several issues were identified that indicated the need for targeted micro-optimizations. Specifically, the initial profiling revealed sporadic spikes in memory usage and noticeable frame rate drops immediately upon navigation from the Home view to the MyEvents screen. These symptoms pointed to performance bottlenecks caused by excessive widget rebuilding, high UI complexity, and the tight coupling of data fetching, state management, and UI rendering within the same widget structure.

The optimization strategy focused on improving rendering efficiency, decoupling widget logic, and reducing rebuild overheads to enhance responsiveness and user experience. The following key actions were implemented:

- **Widget Extraction:** The original buildEventCard() method contained a dense, multi-purpose UI structure that handled data rendering, navigation, image loading, and interaction logic all within a single method. This was refactored into a dedicated EventCard widget. The extracted widget, implemented as a StatelessWidget, isolates static UI behavior, reducing unnecessary rebuilds during state changes higher in the widget tree.
This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Creating multiple widgets dynamically within large build methods can lead to repeated instantiations and inefficient memory usage. By extracting and encapsulating the card structure, we avoid redundant object creation on each rebuild, which improves performance consistency and makes the widget tree easier to manage and debug.

- **Const Keyword Usage:** Static components across the MyEvents view, including section titles and internal widget paddings, were converted to const widgets wherever possible. This allows Flutter’s engine to recognize and reuse widget instances efficiently, cutting down on layout computation and memory churn during rebuilds.
This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Declaring widgets as const signals to the framework that these components are immutable and can be cached. This reduces pressure on the garbage collector and improves the responsiveness of the UI, especially during navigation or dynamic state changes where rebuilds are frequent.

- **Callback Separation:** Navigation to the EventDetailScreen and deletion logic (via _navigateToDetail and _handleDelete) were externalized from the card widget and passed into the EventCard as VoidCallback parameters. This aligns with clean architecture principles and ensures the UI layer remains focused solely on rendering, while logic is handled at a higher level.


**Before Optimization**

Below is a snippet of the original unoptimized widget code. The method contained complex logic, from UI layout to backend interaction and routing:

![image](https://github.com/user-attachments/assets/595bff9c-3943-455b-b5b9-4e50544e2dd4)
![image](https://github.com/user-attachments/assets/2756aed9-0442-4f26-8e0c-866528e71b20)
![image](https://github.com/user-attachments/assets/6f073ac2-ebb9-46fe-bfe1-735f7b6801f1)
![image](https://github.com/user-attachments/assets/21d95cbc-fc45-43d8-8a50-f8a1a7e5af26)

This tightly coupled layout embedded navigation, deletion logic, and asynchronous operations in the same method that rendered the visual card, making it difficult to test and profile independently. Additionally, every call to setState() in this method potentially triggered a full rebuild of the entire event list, adding to rendering latency.

**After Optimization**                                                                                                                            

The improved implementation encapsulates each event’s UI in a reusable widget named EventCard. This modularization improves UI clarity, simplifies state management, and leverages Flutter’s rendering optimizations:

- EventCard

![image](https://github.com/user-attachments/assets/765bf41e-6e71-4fe1-8404-5db25ed78b61)
![image](https://github.com/user-attachments/assets/3ce2a181-6c15-47f9-ab54-360e9c36e091)

- _handleDelete and _navigateToDetail

![image](https://github.com/user-attachments/assets/061300bf-03b4-43b1-8243-468a8f98f814)


And its usage inside _buildListView():

![image](https://github.com/user-attachments/assets/524cf01e-f57e-4f61-98d2-3c1957d0a1c6)


This modular approach offers the following benefits:

- **Reduced Redundant Rebuilds:** Since EventCard is a StatelessWidget, Flutter can skip rebuilding it unless its inputs change.

- **Increased Readability:** The separation of UI and logic makes the code cleaner and easier to maintain.

- **Better Reusability:** EventCard can now be reused in other views such as search or profile history, reducing code duplication.

These micro-optimizations were made in response to the real performance issues identified during profiling and serve to improve user-perceived responsiveness and app maintainability. The next section will present profiling results after applying these changes.


### 4. Profiling After Optimization

**4.1 Performance – Flutter Frames**

![image](https://github.com/user-attachments/assets/7c28c6c3-4266-4253-9a50-4df3fb7cdc6b)

After the micro-optimizations were applied, the analysis done with Flutter DevTools shows a significant improvement in the rendering stability of the MyEvents view. In the new chart (frames 2031–2065), there is a clear reduction in the number of jank frames (red bars), now limited to three specific cases: in frames 2031, 2046, and 2058. Only one of them goes over the critical 27 ms limit, which is much better than the many slow frames found before (frames 2156, 2166, 2180, 2182).
This improvement is mainly the result of moving the widget buildEventCard() into a separate and reusable component called EventCard, built as a StatelessWidget. This helped avoid full widget tree rebuilds when the state changed. Also, using the const keyword for static widgets and moving the navigation and delete logic into separate functions (_navigateToDetail, _handleDelete) helped reduce the complexity of the rendering structure.
The Frame Time (UI) and Frame Time (Raster) bars now show a more regular and smooth line, with no big peaks. This means that the workload between layout, paint, and raster stages is better balanced. It confirms that the view now keeps a more stable 60 FPS, which is important for a smooth user experience, even on low-performance devices.


**4.2 Memory Usage**

![image](https://github.com/user-attachments/assets/2407dd8a-07a1-4213-b9af-590113338d01)

About memory usage, the new chart shows a much more stable behavior. While there are still Garbage Collection (GC) events, marked by blue dots, they happen less often than before. Also, there is only one manual snapshot (pink triangle), and the RSS line does not go up over time. This means there is no memory leak or unnecessary memory retention.
The stable Dart/Flutter memory line around 100 MB shows that the changes in the widget structure, like modularizing EventCard and avoiding long-lived references, helped reduce memory pressure. Using good practices like reusing static widgets and splitting the UI into focused components avoided making too many objects and allowed Dart to free memory better during GC cycles.


Together, these results confirm that the micro-optimizations improved not only frame performance but also memory efficiency, giving a better experience and making the MyEvents view more scalable.


## MOS2 - Micro-optimization Strategies: Profile View (Flutter)

### 1. Context Overview

The ProfileView is a central component of the GrowHub application, designed to allow users to access, view, and manage their personal profile information. It plays a key role in user identity, engagement, and trust within the platform. Through this view, users can see their profile picture, full name, professional headline, description, number of followers and following, and their selected interests. These details are essential for networking and professional visibility, particularly in a skill-development ecosystem.

The screen is designed to support both online and offline modes, ensuring that users can access their most relevant profile information even in conditions of poor or no connectivity. This is achieved through persistent local storage using Hive for textual data and CachedNetworkImage for profile images, with placeholder support when connectivity is lost.

Given the rich content and the dynamic data loading from both Firestore and local storage, the ProfileView introduces performance challenges, particularly related to the handling of asynchronous calls, conditional UI building, and image rendering. These performance concerns can directly affect app fluidity and memory usage if not optimized properly, especially when navigating frequently to this view. Therefore, careful micro-optimizations are required to improve responsiveness and ensure smooth user experience under all connectivity scenarios.

### 2. Profiling Before Optimization

**2.1 Performance – Flutter Frames**

![image](https://github.com/user-attachments/assets/bc546ea2-46a6-421f-bfe9-85c0654a6bef)

During the first evaluation of the ProfileView screen, the Flutter DevTools were used to measure the UI performance using the Flutter Frames monitor. In the observed flow, which simulates the user moving from the home screen to the profile screen, multiple jank frames (marked in red) were recorded, especially between frames 513 and 525. These frames took longer than 16 milliseconds to render, with peaks close to 27 milliseconds. This shows that building and displaying the UI in this screen causes delays during certain moments.

The time spent on UI and raster (drawing) shows that some heavy operations are happening during rendering. This may be caused by loading the profile image and building the interests section with many FutureBuilder calls. These asynchronous tasks are necessary for online data, but they are not separated from the UI rendering, which causes short freezes (jank), especially on devices with fewer resources or slow networks. Also, the use of many repeated FutureBuilder widgets for loading each interest causes extra rebuilding, making scrolling and navigation less smooth.

**2.2 Memory Usage**

![image](https://github.com/user-attachments/assets/aa675865-356f-48d8-873e-bf657847ba88)

The memory chart shows a stable general memory usage, with Dart/Flutter memory around 100 MB. However, several GC VM (garbage collection) events (blue dots) happened while using the screen. This means that the app is not leaking memory, but the way data is managed can still be improved to lower the pressure on memory.

A possible reason for the memory use is loading the profile picture using CachedNetworkImage. If caching is not controlled well, the image stays in memory for a long time. Also, combining CircleAvatar, ClipOval, and CachedNetworkImage adds extra rendering steps, which cost more in performance. Another point is the list of interests. Each interest is shown using a separate FutureBuilder, which creates many short-lived objects and can cause memory fragmentation. This increases how often the app has to clean memory (garbage collection).

### 3. Micro-Optimization Strategy

To improve the performance and responsiveness of the ProfileView, several micro-optimizations were implemented. These optimizations were guided by the profiling data collected using Flutter DevTools and focused on improving both rendering performance and memory efficiency. The changes were validated through before-and-after snapshots and careful analysis of performance metrics.

The first optimization focused on removing unnecessary setState() calls inside the listen method of the stream returned by getProfileByUserId(). Originally, the state was being updated immediately upon every profile stream emission, regardless of whether there were actual differences in the values. This resulted in unnecessary widget rebuilds. The updated code includes a condition that checks if the new profile differs from the current state before calling setState(), reducing redundant rebuilds and conserving rendering resources.
This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Uncontrolled rebuilds lead to repeated widget instantiations and layout recalculations, which put pressure on memory and rendering cycles. By gating setState() behind a data comparison, the code avoids redundant rebuilds and reduces the number of intermediate UI objects generated during each frame render.

**Before Optimization:**

![image](https://github.com/user-attachments/assets/0589de4d-73f7-4c41-aee2-48a36cfe8d86)

**After Optimization:**

![image](https://github.com/user-attachments/assets/f0f04cdc-0108-495a-b995-85b4c818c2c4)

This change significantly reduced frame rendering load, as confirmed by the post-optimization Flutter Frames chart.

The second optimization addressed redundant stream subscriptions. The profileStream.listen(...) logic was causing multiple subscriptions to be created on every _loadOnlineData() call, which could cause memory leaks and inconsistencies. A StreamSubscription<Profile?>? _profileSubscription; variable was introduced to keep track of the subscription, and any active subscription is canceled before creating a new one. This avoids duplicate listeners and ensures cleaner memory usage.
This micro-optimization relates to Micro-Optimization #12 of the slides – Use the lifecycle methods properly to avoid memory/energy leaks — Proper subscription handling ensures that resources tied to asynchronous streams do not persist beyond their intended scope. This directly aligns with lifecycle-aware design, where the app avoids memory retention or processing waste due to listeners remaining alive after their logical use has ended.

**Before Optimization:**

![image](https://github.com/user-attachments/assets/2324acb0-3a52-4921-8cab-f076735c5d0f)

**After Optimization:**

![image](https://github.com/user-attachments/assets/9d89cb12-32f8-4da3-8b91-72162b6ac886)
![image](https://github.com/user-attachments/assets/28070d70-28cd-478c-8238-97cd04ec260a)

This change was validated using memory profiling charts. The post-optimization memory snapshot showed a more stable heap with reduced long-term growth, especially during connectivity changes or view reloads.

A third optimization involved caching the list of categories used to build the user’s interest chips. Previously, the application fetched each category by ID using a FutureBuilder, which was inefficient and resulted in excessive asynchronous calls. A new cache structure (Map<String, String> categoryCache) was introduced to store already fetched category names. If a category is already in the cache, the chip is built immediately; otherwise, it fetches the name and stores it.
This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Each asynchronous fetch spawned a future, awaited network or database operations, and re-rendered part of the UI. Caching prevents repeated fetches, conserves memory by reducing future instantiations, and speeds up frame rendering by minimizing asynchronous dependencies in UI construction.

**Before Optimization:**

![image](https://github.com/user-attachments/assets/39bcbc5a-f149-4157-9718-06f07d8383b2)

**After Optimization:**

![image](https://github.com/user-attachments/assets/593e34c7-2081-4d15-9a07-e6b660dc7c7d)

After this optimization, frame analysis showed smoother rendering during the display of interests, particularly when the number of interests was high. It also improved the time to first render.

Additionally, minor improvements were made in image loading for the profile picture. The cache manager settings for CachedNetworkImage were preserved but refined to reduce fetch frequency, maintaining performance while limiting unnecessary image re-downloads.

The fourth optimization focused on the unnecessary widget rebuilds caused by full re-rendering of the entire Column widget every time the profile data changed. To address this, the code was refactored to introduce smaller, stateless widgets such as ProfileHeader, FollowerStats, and AboutSection. These widgets were separated from the stateful logic of the parent widget and rebuilt only when their specific data changed, minimizing unnecessary tree rebuilds and improving frame stability.
This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Modularizing the UI enables Flutter to rebuild only the widgets whose input data has changed, instead of the entire layout. This reduces the creation of intermediate widget instances, cuts down on layout recalculations, and improves frame smoothness during dynamic updates.

**Before Optimization:**

   - **ProfileHeader**

       **Online Mode**

       ![image](https://github.com/user-attachments/assets/7ef09cce-948f-49ca-a3d1-531ad8137ccb)

       **Offline Mode**

       ![image](https://github.com/user-attachments/assets/582effe8-6bb1-4396-888d-524675cf557d)


   - **FollowerStats**

       **Online Mode**

       ![image](https://github.com/user-attachments/assets/05b690d7-0e8d-432a-86fe-053a183f0bfc)

       **Offline Mode**

       ![image](https://github.com/user-attachments/assets/0925020d-db07-4d0f-a000-de8c9792398c)

   
   - **AboutSection**

       ![image](https://github.com/user-attachments/assets/e95a6cb6-ba0f-4ffa-b7c4-ad2cf505423c)


**After Optimization:**

   - **ProfileHeader**

       ![image](https://github.com/user-attachments/assets/e5a64baf-b156-4915-88eb-60e18e7c0514)

   - **FollowerStats**

       ![image](https://github.com/user-attachments/assets/021952dd-3a95-4437-bac1-3124ebd19738)
   
   - **AboutSection**

       ![image](https://github.com/user-attachments/assets/6b2b1205-bb72-4ce3-9245-a1c2ba4a2ca3)

Each of these micro-optimizations was implemented with a clear performance goal and verified using comparative profiling data from Flutter DevTools. 

### 4. Profiling After Optimization

**4.1 Performance – Flutter Frames**

![image](https://github.com/user-attachments/assets/eb3e9eea-6a64-422a-9ecc-8324ab4ffbe6)

The analysis after applying the micro-optimizations shows a considerable improvement in the rendering stability of the ProfileView screen. In the Flutter Frames chart, a clear reduction in the number of jank frames is visible, with only one relevant spike at frame 688, which barely goes over the 16-millisecond threshold. Unlike the initial analysis, where multiple janks were present between frames 513 and 525, with peaks above 27 ms,  now there is a more consistent frame rate, with most frames staying inside the optimal range for maintaining 60 FPS.
This improvement is directly related to the extraction of heavy widgets like ProfileHeader, FollowerStats, and AboutSection, which were previously being rebuilt unnecessarily inside the main build method. By encapsulating them as StatelessWidgets and passing only the minimal required data, the widget tree became smaller and redundant rebuilding was removed. Also, the removal of multiple FutureBuilder widgets in the interest section and the use of an internal cache for categories removed asynchronous bottlenecks, improving the time it takes to show the screen the first time.
The chart also shows that UI processing (Frame Time UI) and raster processing (Frame Time Raster) are staying inside the expected levels, without fluctuations that would hurt navigation. This means that the rendering operations were properly separated from the data logic, and that using const widgets and optimizing the CachedNetworkImage helped to improve overall composition performance.


**4.2 Memory Usage**

![image](https://github.com/user-attachments/assets/ed160277-f9bb-442b-a5d6-08f36277b56e)

About memory usage, the chart generated by Flutter DevTools shows a much more efficient usage after the optimizations were applied. Even though Dart/Flutter memory stays around 100 MB, there is a significant reduction in Garbage Collection (GC VM) events. While the first analysis showed up to eight GC events in one usage session, now only two are seen, which suggests that fewer short-lived objects are being created, and memory is better managed.
This is consistent with the optimizations made to the profileStream listening logic, where duplicate subscriptions and unnecessary setState() calls were removed. That stopped the creation of many intermediate objects. Also, the memory fragmentation caused by the many FutureBuilder widgets in the interests section was fixed using a Map<String, String> cache structure.
Additionally, the RSS (Resident Set Size) line stays stable, which means the memory assigned to the app does not keep growing without control. This confirms there are no memory leaks, and that objects are being properly cleared or reused. The result is a flatter and more controlled memory profile, which not only improves performance but also makes the app more stable on devices with limited resources.


## MOS3 - Micro-optimization Strategies: SearchEvents View (Flutter)

### 1. Context Overview

The SearchEventView is a core interface of the GrowHub mobile application, enabling users to explore, filter, and search for events aligned with their interests, skills, and schedules. It offers a multi-dimensional filtering experience, including filters by event type (free/paid), category, skill, location type, and date range. Additionally, it provides a dynamic search bar and loads results in real time using the EventCard component.

This screen is designed to function in both online and offline modes. When the device is connected, data is retrieved live from Firestore streams; in offline scenarios, data is loaded from local storage using Hive and Drift, supporting continued interaction and exploration with cached event data and filters.

Due to its complexity and volume of interactive elements, the SearchEventView poses several performance risks. These include long rendering times when accessed from the home screen, frequent state rebuilds triggered by filter updates, and costly widget recompositions due to the large volume of dynamic UI elements and nested FutureBuilders. These issues are especially critical for users on low-end devices or in regions with unstable connectivity.

As such, this view requires focused micro-optimization to improve startup time, reduce frame drop (jank), and ensure a smoother experience. Optimizations are guided by established performance bug patterns—including overuse of stateful widgets, redundant rebuilds, and unnecessary asynchronous overhead—covered in the course’s performance micro-optimization framework.

### 2. Profiling Before Optimization

**2.1 Performance – Flutter Frames**

![image](https://github.com/user-attachments/assets/6be27831-c895-422c-b75d-30adfb25d09f)
![image](https://github.com/user-attachments/assets/0fa9fd6f-d207-4800-bc7f-9372d3499f4d)

During the initial performance evaluation of the SearchEventView screen, two screenshots were used to cover the full render process when the user opens this screen from the home view. Together, the graphs show the range from frame 2321 to frame 2815, which means the screen takes about 9 seconds to fully appear. This delay is very important and affects the user experience a lot.

In the first graph (frames 2321–2345), a serious problem is visible: there are many red bars (jank frames) and pink bars (shader compilations), with several peaks going over 16 milliseconds per frame. These results mean the system could not keep the goal of 60 FPS, causing visible freezes or lag on the screen. One key issue is at frame 2321, which goes over 27 milliseconds. This shows a big problem during the first steps of building widgets and layouts.

The second graph (frames 2781–2815) shows that things get a bit more stable, but there are still small peaks. One big jank appears again at frame 2813. While most of the later frames are under the normal limit, the delay at the beginning already caused a slow screen load. This is probably because the screen builds a long list (ListView.builder), applies filters, and fetches data for events, categories, skills, and locations all at the same time.

This behavior suggests that the render process is blocked and not efficient. Possible reasons are: not using const widgets, doing filter operations directly inside the build() method, and not separating the logic and the visual parts of the code.

**2.2 Memory Usage**

![image](https://github.com/user-attachments/assets/40c399ff-fe2f-41b7-b9b4-2d50fc2633ba)

The memory usage chart analysis for SearchEventView shows a continuous increase in the Dart/Flutter memory line, reaching values close to 100 MB and not going down after garbage collection (GC) cycles. This, combined with the high number of garbage collection events (blue dots) and manual snapshots (pink triangles), shows strong memory pressure. The pattern suggests that data structures like filteredEvents, allEvents, localSkills, localCategories, and localLocations are being rebuilt again and again without efficient control, keeping memory references even when they are no longer needed.

The fact that the RSS (Resident Set Size) line does not go down after the GC cycles supports the idea that memory is being retained, probably because some objects are not released correctly or because of persistent references. It is recommended to modularize data loading, clear or reset lists after use, and avoid duplicating references during filtering and state update operations. These observations match the performance problems during the render phase and make it clear that micro-optimizations are needed for both memory management and the widget tree structure.

### 3. Micro-Optimization Strategy

To address the performance degradation observed in the SearchEventView, several micro-optimization strategies were implemented. These were guided by the profiling insights obtained from Flutter DevTools, particularly frame rendering delays and excessive memory usage. The optimizations focused on asynchronous data loading, filtering logic separation, widget rebuild control, and manual memory management. Below is a breakdown of each optimization and its validation through targeted code refactoring and profiling snapshots.

**1. Optimization of Asynchronous Data Loading in initHiveAndLoad()**

The initHiveAndLoad() method was originally designed to retrieve all relevant datasets—including events, categories, skills, and locations—during both 
online and offline modes. While a first level of optimization had already been implemented (e.g., restricting cached events to five via take(5) in 
offline mode), the method still contained opportunities for further refinement to improve performance and memory efficiency.

In particular, the logic assigned entire lists such as allEvents and filteredEvents directly within setState() without verifying whether the data had 
actually changed. This led to unnecessary widget tree rebuilds, even when the visual content remained the same. Furthermore, both allEvents and 
filteredEvents were pointing to the same list, effectively duplicating the memory footprint for no added benefit. Temporary lists like localCategories, 
localSkills, and localLocations were also retained in memory beyond their usage scope, increasing long-term memory pressure as observed in the Flutter 
DevTools memory chart.

To address these issues, the logic was updated to include the following enhancements:

  - A conditional comparison was added to ensure setState() is only invoked when there is a meaningful change in data.

  - The assignment of filteredEvents is now deferred until filters are actually applied, avoiding duplicate memory references.

  - Sorting and cache-saving operations are performed entirely outside of setState(), maintaining a clean separation between data preparation and UI 
    updates.

This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Triggering setState() with unchanged data causes redundant widget rebuilds and increases memory use due to repeated object allocation. By validating changes and separating data preparation from UI updates, this optimization improves both rendering performance and memory efficiency.

**Before Optimization:**

![image](https://github.com/user-attachments/assets/45559fde-dbb9-4388-9d2e-ab176fbe1e65)

**After Optimization:**

![image](https://github.com/user-attachments/assets/ba94d7de-a327-42e1-b70f-e1e71f930f37)

This revised approach leads to fewer rebuilds, reduced memory duplication, and a more efficient use of stateful resources


**2. Isolation of Filtering Logic Outside setState() and build()**

Initially, the view's filter logic was embedded directly within UI callbacks, such as the onChanged method of the search TextField. Every user interaction triggered an immediate call to setState() and recomputation of the filtered list. This introduced a strong coupling between logic and UI, degrading performance due to repeated and often unnecessary rebuilds. Additionally, it blurred separation of concerns, making the codebase harder to maintain.

The filtering logic was extracted into dedicated functions (applyFilters, applyFiltersOffline, and applySearchFilter) that now encapsulate the computation. These functions perform comparisons and only trigger a rebuild when the resulting list differs from the current state.

This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Placing filtering logic inside UI callbacks leads to frequent unnecessary state changes and object creation. Moving it to separate functions allows better control of when and how the UI is updated, reducing overhead and making the code easier to maintain.

**Before Optimization:**

![image](https://github.com/user-attachments/assets/f047f9de-925f-4cd3-909c-0cefc5c03c86)


**After Optimization:**

![image](https://github.com/user-attachments/assets/43b33daa-3a21-4108-8a8f-6bcfc6dd43a2)

![image](https://github.com/user-attachments/assets/69e4ae34-7ae0-4500-9102-336eaeafc82f)

This decoupling not only improves performance but also aligns with clean architecture principles, enabling better testability and reducing side effects from UI-driven logic.


**3. Proper Use of const and Immutable Structures**

In the SearchEventView screen, the widget tree includes many static elements such as Text, SizedBox, and DropdownMenuItem. If these are not declared as constant using const, they can be rebuilt every time the screen redraws. This increases the rendering work and can make the screen slower, especially in complex layouts with repeated elements like filter dropdowns.


However, this micro-optimization is already correctly implemented in this screen. All the widgets that can be constant are already marked with the const keyword. Examples of this include:

![image](https://github.com/user-attachments/assets/004adfeb-b761-41d6-ba60-183373e1a2d4)

![image](https://github.com/user-attachments/assets/7b0c94a2-9201-411d-9ecb-b94f76b86070)

Using const correctly helps Flutter recognize these widgets as immutable. This means Flutter does not rebuild them if nothing changes, which improves performance and keeps the screen smooth. This is very helpful when using filters or going back from other screens.

This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Declaring widgets as const prevents Flutter from recreating them unnecessarily, allowing the framework to reuse existing instances efficiently. This reduces layout computation and memory churn, especially in screens with many repeated elements.


**4. Conditional setState() to Prevent Redundant Updates**

In various parts of the view, user interactions such as dropdown selections or text input triggered setState() without checking whether the new value was actually different from the existing one. This practice caused unnecessary widget rebuilds even when the UI remained visually unchanged, adding pressure on the rendering pipeline.

To solve this, a conditional check was introduced before each setState() invocation. This ensures that the UI is only updated when a meaningful state change occurs.

This micro-optimization relates to Micro-Optimization #1 of the slides – Avoid creating unnecessary objects — Updating the state without checking for meaningful changes results in avoidable widget rebuilds. Applying a condition ensures that only real changes cause UI updates, reducing CPU load and improving responsiveness.

**Before Optimization:**

  - SelectedType
  
    ![image](https://github.com/user-attachments/assets/78dd0103-7696-4083-9fff-f700eca3930c)

  - SelectedCategory
  
    ![image](https://github.com/user-attachments/assets/cde19c84-1d5f-4592-b7f4-4cf072e7ad96)

  - SelectedSkill

    ![image](https://github.com/user-attachments/assets/96f82097-a887-4788-a55a-b65977ef21b9)

**After Optimization:**

  - SelectedType
  
    ![image](https://github.com/user-attachments/assets/629b5bfa-09c4-471b-bde9-6b1ab3277206)

  - SelectedCategory
  
    ![image](https://github.com/user-attachments/assets/719547a8-047b-4342-bb4c-764aef128eeb)

  - SelectedSkill

    ![image](https://github.com/user-attachments/assets/05e0f751-a914-4a1f-9c7a-9a6c0d6ceefd)



This pattern was applied consistently across all available filters (selectedType, selectedCategoryId, selectedSkillId, selectedLocation, selectedStartDate, selectedEndDate), ensuring that setState() is only called in the event of an effective change.
This improvement significantly lowered the frequency of widget tree updates and led to reduced CPU usage during rapid filter toggling or repeated dropdown interactions. 


**5. Manual Memory Management and List Cleanup**

Profiling revealed sustained Dart memory usage even after garbage collection cycles, along with a high frequency of GC events. This suggested that references to data structures like localSkills, localCategories, filteredEvents, and allEvents were being retained unnecessarily. These lists were populated and never explicitly released, even after state changes or view exits.

The logic was revised to clear or reassign these lists only when necessary. For example, temporary filter results are no longer retained if the result is empty, and existing lists are explicitly cleared before being repopulated.

This micro-optimization relates to Micro-Optimization #12 of the slides – Use the lifecycle methods properly to avoid memory/energy leaks — Leaving unused data in memory increases GC frequency and risks memory leaks. Explicit cleanup ensures efficient memory usage and aligns with best practices for lifecycle-aware programming.

**Before Optimization:**
 
 - Dispose()

   ![image](https://github.com/user-attachments/assets/3d837a81-4b0a-4da5-8044-bf45c9ddd54b)


 - Inside initHiveAndLoad()
   
   ![image](https://github.com/user-attachments/assets/e5df9553-0e6b-4e8c-a534-fe7180a27c02)

**After Optimization:**

 - In dispose() to free memory when exiting the view
 
   ![image](https://github.com/user-attachments/assets/de967636-e2ca-4269-9f1a-53367fd359bb)
 
 
 - Inside initHiveAndLoad() when assigning event lists offline

   ![image](https://github.com/user-attachments/assets/7fd503b6-f1ea-445b-b1ba-245d2b4c0d3f)

By explicitly managing memory and cleaning up unused references, this optimization contributes to more predictable garbage collection behavior, improved responsiveness, and long-term scalability of the view.


Each of these micro-optimizations was validated through before-and-after analysis using Flutter DevTools.


### 4. Profiling After Optimization

**4.1 Performance – Flutter Frames**

![image](https://github.com/user-attachments/assets/d82ce83c-aa79-43c0-9dc5-f5be5fcff448)

After the application of the proposed micro-optimizations, the performance chart for SearchEventView shows a substantial improvement in UI rendering stability. Compared to the original profiling, where the screen took approximately 9 seconds to fully render (frames 2321 to 2815), the new measurement indicates that the render duration has been reduced to around 0.7 seconds, spanning only about 20 frames (from 1625 to 1645). This represents a drastic reduction in load time of over 90%, significantly improving the perceived performance and user experience.

The graph still shows a single red bar (jank) at frame 1625, but it no longer dominates the chart. Most subsequent frames remain well below the 16-millisecond rendering threshold, and the UI (blue) and raster (dark blue) times are consistently within acceptable performance margins. This confirms that the initial jank has minimal impact and no longer interrupts the loading sequence as it did previously.

This improved responsiveness can be attributed to several coordinated changes:

- The heavy logic from filtering operations and data retrieval (especially in initHiveAndLoad(), applySearchFilter, applyFilters, etc.) was moved out of the widget build process.

- A better separation of state change triggers was enforced, including conditional setState() calls that prevent unnecessary UI rebuilding.

- The event list rendering (ListView.builder) was made more efficient by optimizing list references, limiting filter recomputations, and ensuring the 
  widget tree is as static and reusable as possible.

Together, these enhancements have transformed the user interaction with SearchEventView from a sluggish, blocking experience into a nearly instantaneous view switch, even under constrained device conditions.

**4.2 Memory Usage**

![image](https://github.com/user-attachments/assets/b86ef732-0071-4494-bcfd-ab17e414c26f)

The memory usage chart following the optimizations also reflects notable improvements. Dart/Flutter memory levels remain stable, floating just under the 100 MB mark without exhibiting the previous signs of aggressive growth. Importantly, only one garbage collection (GC) event and one manual snapshot are recorded, compared to the multiple GC triggers seen in the pre-optimization phase.

This cleaner memory behavior indicates that the app is now managing object retention and disposal more predictably. It supports the effectiveness of the changes made to release unused data structures after use:

Lists such as filteredEvents, allEvents, localSkills, localCategories, and localLocations are now cleared explicitly or reassigned only when new data arrives.

Redundant references were avoided by decoupling variables and preventing overlapping list assignments.

Transient values are scoped narrowly and are no longer kept in memory beyond their intended use.

Also, the stability of the RSS (Resident Set Size) line, which does not show unusual upward trends or retention after GC, confirms that the application no longer holds onto excess memory unnecessarily. This indicates lower memory pressure, smoother GC behavior, and reduced likelihood of memory fragmentation over time.


Overall, the profiling results post-optimization validate the implemented strategies. Both frame rendering and memory usage have been optimized, aligning with best practices in performance tuning and widget design in Flutter. These changes collectively enhance the scalability, fluidity, and responsiveness of the SearchEventView.

## MOS4 - Micro-optimization Strategies: MyEvents View (Kotlin)

### 1. Context Overview

The MyEventsPage view in GrowHub is designed to provide users with categorized access to their events, specifically separating them into Upcoming Events, Previous Events, and Created by Me (only for users who are not of type Attendee). The screen integrates both online and offline functionalities: in online mode, it retrieves data using a suspend function to listen for real-time updates from Firestore; in offline mode, it uses the Room local storage database to load data. The view handles connection status dynamically using a connectivity viewmodel, switching between data sources depending on network availability. Visually, the screen is structured using a scrollable LazyColumn that renders event cards for each category. These cards rely on Coil for efficient image rendering. Given the volume of asynchronous data operations, this view is a prime candidate for evaluating memory consumption and UI rendering performance in the context of mobile micro-optimizations.

### 2. Profiling Before Optimization

**2.1 Performance**

![Performance MyEvents Before](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/MyEvents/Performance%20Before.png)

During the initial profiling of the `MyEventsCard` composable within the Growhub application, Android Studio’s CPU Profiler was used to evaluate the main thread behavior while rendering a scrolling list of event cards. The trace captures activity across a roughly 28,000 ms session, revealing significant UI workload patterns and the performance impact of the original, unoptimized composable.

In the flame chart, between 5,000 ms and 20,000 ms, the main thread shows sustained bursts of high-frequency invocations—predominantly `android.os.MessageQueue.nativePollOnce`, `Choreographer#doFrame`, `performTraversals`, and `dispatchDraw`. This clustering suggests continuous recomposition and draw passes, likely triggered by dynamic image loading with `rememberAsyncImagePainter`, excessive layout nesting, and redundant recomposition scopes caused by unnecessary `Modifier` chains and lack of proper memoization.

After applying microoptimizations (such as flattening the layout structure, removing `.fillMaxSize()` after `.size()`, subsequent profiling demonstrated noticeably reduced vertical density in the flame chart. The frequency of draw and layout-related tasks decreased, and gaps between frames became more pronounced, indicating improved idle time on the main thread.

This improvement is further validated by the upper CPU usage graph, where overall CPU activity becomes less erratic and more stable post-optimization. These changes lead to smoother scrolling and better frame pacing, reducing the likelihood of dropped frames.

**2.2 Memory Usage**

![Memory MyEvents Before](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/MyEvents/Memory%20Before.png)

During the initial memory profiling of the `MyEventsCard` composable in the Growhub application, the Android Studio Memory Profiler was used to assess memory allocation during active user interaction—specifically while rendering and scrolling through a list of event cards. At its peak, the application’s memory usage reached approximately **160 MB**, distributed as follows: **Others (29.9 MB)**, **Code (53.7 MB)**, **Stack (2.8 MB)**, **Native (51.7 MB)**, and **Java (15.4 MB)**.

The memory distribution indicates a relatively balanced usage profile, with the **Code** and **Native** sections consuming the largest portions. The high **Native** usage is consistent with image handling through `rememberAsyncImagePainter`, which relies on native resources for bitmap decoding, caching, and memory pooling. The **Java heap** usage, while modest at 15.4 MB, includes allocations from `Composable` functions, layout calculations, and string rendering, and likely saw short-lived spikes during recomposition cycles.

### 3. Micro-Optimization Strategy

**1. Avoid unnecessary nesting**

The Box is only used for positioning the delete icon, but the same effect can be achieved by adjusting the layout of the Row with proper modifiers. Reducing nesting helps flatten the layout tree and improves recomposition performance.

**Before Optimization:**

![MOS #7 Slides MyEvents](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/MyEvents/MOS%20%237%20-%20Slides.png)

There is a Box composable inside a Card composable which can lead to recomposition performance issues. This microoptimization is labeled as number 7 in the slides and it aims to avoid nested layouts. Also, there is a .fillMaxSize() that overrides the .size(80.dp) and leads to unexpected layout behavior.

**After Optimization:**

![MOS #7 Slides MyEvents A](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/MyEvents/MOS%20%237%20-%20Slides%20A.png)

Now the Card composable does not have a Box composable inside and maintains the design of the UI. Also, the .fillMaxSize() was eliminated and the .size(80.dp) was kept.

### 4. Profiling After Optimization

**4.1 Performance**

![Performance MyEvents After](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/MyEvents/Performance%20After.png)

After applying targeted microoptimizations to the MyEventsCard composable, such as simplifying layout modifiers, and reducing recomposition triggers, a noticeable improvement in performance was observed. The updated CPU profiler trace displays a marked reduction in high-frequency invocations on the main thread. The dense clustering of nativePollOnce, performDraw, and dispatchDraw calls has been significantly thinned out, especially during active scrolling and recomposition periods.

This optimization resulted in fewer redundant recompositions, particularly from layout recalculations, leading to a more stable and efficient UI thread workload. Although the main thread still processes frame rendering and asynchronous updates, the spacing between invocations has widened, suggesting improved idle time and lower CPU pressure. This enhancement contributes to smoother scrolling and frame delivery, reducing the likelihood of dropped frames—especially on mid-range devices. Overall, the UI felt more responsive, and the trace showed a healthier, less congested main thread.

**4.2 Memory Usage**

![Memory MyEvents After](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/MyEvents/Memory%20After.png)

Following the optimizations, the memory footprint of the Growhub application decreased from 160 MB to 147 MB, reflecting a more efficient use of system resources. The most notable reductions occurred in the Java heap and Native memory sections. The Java memory allocation dropped as a result of fewer transient object creations during recompositions, due to restructuring of the composable tree to minimize layout recalculations. This also reduced the pressure on the garbage collector, resulting in fewer GC events during interaction-heavy sessions.

The Others, Code, and Stack categories remained mostly stable. With a total memory usage now at 147 MB, the app demonstrates better runtime stability and scalability—particularly important for extended usage or devices with limited memory. This improvement contributes not only to performance but also to longer session durations without memory-related slowdowns or crashes.

## MOS5 - Micro-optimization Strategies: Profile View (Kotlin)

### 1. Context Overview

The ProfileView is a central component of the GrowHub application, designed to allow users to access, view, and manage their personal profile information. It plays a key role in user identity, engagement, and trust within the platform. Through this view, users can see their profile picture, full name, professional headline, description, number of followers and following, and their selected interests. These details are essential for networking and professional visibility, particularly in a skill-development ecosystem.

The screen is designed to support both online and offline modes, ensuring that users can access their most relevant profile information even in conditions of poor or no connectivity. This is achieved through persistent cache LRU data and Coil for profile images, with placeholder support when connectivity is lost.

Given the rich content and the dynamic data loading from both Firestore and local storage, the ProfileView introduces performance challenges, particularly related to the handling of asynchronous calls, conditional UI building, and image rendering. These performance concerns can directly affect app fluidity and memory usage if not optimized properly, especially when navigating frequently to this view. Therefore, careful micro-optimizations are required to improve responsiveness and ensure smooth user experience under all connectivity scenarios.

### 2. Profiling Before Optimization

**2.1 Performance**

![Performance Profile Before](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Profile/Performance%20Before.png)

During the initial profiling of the ProfileView composable in the Growhub application, Android Studio’s CPU Profiler was used to assess main thread behavior during the initial rendering and subsequent user interactions with the profile screen. A trace captured over a 20,000 ms session highlighted consistent UI thread pressure during early rendering intervals, particularly from 3,000 ms to 12,000 ms. The flame chart revealed dense activity from android.os.MessageQueue.nativePollOnce, Choreographer#doFrame, measureAndLayout, and repeated drawChildren invocations. These performance hotspots were linked to deep layout hierarchies, and redundant recompositions triggered by unscoped state reads

Notably, the nested Column layouts, and inline conditional rendering of the image all contributed to increased layout passes and recomposition churn. The absence of derivedStateOf and inefficient modifier chaining amplified the impact, especially during lifecycle state changes or minor recompositions triggered from the ViewModel.

**2.2 Memory Usage**

![Memory Profile Before](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Profile/Memory%20Before.png)

During the initial memory profiling of the ProfileView composable in the Growhub application, the Android Studio Memory Profiler was utilized to monitor heap allocation and native memory usage during the screen’s initial rendering and light user interaction. Peak memory usage reached approximately 137 MB, with the distribution as follows: Others (26.2 MB), Code (43 MB), Stack (2.6 MB), Native (47.1 MB), and Java (17.5 MB).

This memory profile reflects a moderate memory footprint, with Code and Native again dominating due to the presence of image rendering and font/text drawing at the native level. The Java heap allocation of 17.5 MB is slightly elevated compared to other screens, primarily due to dynamic recomposition of state-driven UI elements such as the profile name, interests, and action buttons, as well as the allocation of intermediate strings and text layout objects. The elevated Java usage was most prominent during screen transitions and recomposition triggered by LaunchedEffect and observable ViewModel state updates.

### 3. Micro-Optimization Strategy

**Before Optimization:**

![MOS #7 Slides Profile](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Profile/MOS%20%237%20-%20Slides.png)

The view is organized with a Column composable that lays out everything immediately. However, a LazyColumn composable achieves the same and defers rendering until needed which results in lower memory usage.

**After Optimization:**

![MOS #7 Slides Profile A](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Profile/MOS%20%237%20-%20Slides%20A.png)

The use of a LazyColumn composable results in lower memory usage.

### 4. Profiling After Optimization

**4.1 Performance**

![Performance Profile After](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Profile/Performance%20After.png)

After applying targeted microoptimizations to the ProfileView composable—such as restructuring the layout hierarchy, the updated profiling session showed notable improvements in main thread activity. The CPU flame chart, particularly between 5,000 ms and 15,000 ms, exhibited reduced frequency of layout and draw operations, as evidenced by lower invocation rates of Choreographer#doFrame, ViewRootImpl.performTraversals, and dispatchDraw. The visual density of the flame chart decreased, indicating fewer and more efficient UI passes. Additionally, idle periods between frame renders became more pronounced, suggesting that the system had more breathing room for background processing and GC events. This optimization translated to smoother transitions and snappier UI responsiveness, especially when toggling editable fields or navigating between tabs.

**4.2 Memory Usage**

![Memory Profile After](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Profile/Memory%20After.png)

Following optimization of the ProfileView composable, memory profiling revealed a measurable improvement in both allocation behavior and total memory footprint. Peak usage decreased to approximately 132 MB, with Java heap usage dropping from 17.1 MB to 16.2 MB, and Native memory reducing slightly to 41.3 MB. GC frequency during user interaction was also reduced, confirming a lower pressure on the Java heap. Overall, the optimized ProfileView demonstrates a leaner memory profile, with fewer temporary allocations and improved reuse of layout making it better suited for long-running sessions and low-memory environments.

## MOS6 - Micro-optimization Strategies: SearchEvents View (Kotlin)

### 1. Context Overview

The SearchEventView is a core interface of the GrowHub mobile application, enabling users to explore, filter, and search for events aligned with their interests, skills, and schedules. It offers a multi-dimensional filtering experience, including filters by event type (free/paid), category, skill, location type, and date range. Additionally, it provides a dynamic search bar and loads results in real time using the EventCard component.

This screen is designed to function in both online and offline modes. When the device is connected, data is retrieved live from Firestore; in offline scenarios, data is loaded from local storage using Room, supporting continued interaction and exploration with cached event data and filters.

Due to its complexity and volume of interactive elements, the SearchEventView poses several performance risks. These include long rendering times when accessed from the home screen, frequent state rebuilds triggered by filter updates, and costly widget recompositions due to the large volume of dynamic UI elements and nested FutureBuilders. These issues are especially critical for users on low-end devices or in regions with unstable connectivity.

As such, this view requires focused micro-optimization to improve startup time, reduce frame drop (jank), and ensure a smoother experience. Optimizations are guided by established performance bug patterns—including overuse of stateful widgets, redundant rebuilds, and unnecessary asynchronous overhead—covered in the course’s performance micro-optimization framework.

### 2. Profiling Before Optimization

**2.1 Performance**

![Performance SearchEvents Before](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/SearchEvents/Performance%20Before.png)

During the initial profiling of the `SearchEvents` composable in the GrowHub application, Android Studio’s CPU Profiler was used to analyze main thread workload during initial event loading, filter application, and paginated scrolling. A 20,000 ms trace revealed sustained UI thread activity between 4,000 ms and 14,000 ms, with flame chart peaks centered around `Choreographer#doFrame`, `LayoutNode.measure`, and frequent `LazyColumn#recompose` and `drawChildren` calls. These hotspots were traced to unoptimized recomposition patterns triggered by non-stable lambda references, and excessive recomposition of the entire event list upon minor state changes.

**2.2 Memory Usage**

![Memory SearchEvents Before](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/SearchEvents/Memory%20Before.png)

During the initial memory profiling of the `SearchEvents` composable in the GrowHub application, the Android Studio Memory Profiler was employed to observe heap and native memory usage across event loading, filter interaction, and pagination. Peak memory usage reached approximately 158 MB, distributed as follows: Others (24.1 MB), Code (46.3 MB), Stack (2.7 MB), Native (55.6 MB), and Java (29.3 MB). The increased native memory usage correlated with the frequent use of image-heavy event cards, while the Java heap footprint was notably elevated during paginated loading and filter recomputation phases.

The 26.3 MB Java allocation is higher than most screens in the app and was largely driven by repeated instantiation of data models, recomposed UI lists, and the temporary accumulation of filtered datasets in memory.

### 3. Micro-Optimization Strategy

**Before Optimization:**

![MOS #7 Slides SearchEvents](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/SearchEvents/MOS%20%237%20-%20Slides.png)

The recomposition in the LazyColumn composable is not completely efficient due to the lack of a key in the items element.

**After Optimization:**

![MOS #7 Slides SearchEvents A](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/SearchEvents/MOS%20%237%20-%20Slides%20A.png)

With the key in the LazyColumn composable the recomposition was optimized.

### 4. Profiling After Optimization

**4.1 Performance**

![Performance SearchEvents After](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/SearchEvents/Performance%20After.png)

Following targeted microoptimizations to the SearchEvents composable in the GrowHub application, performance profiling revealed a measurable reduction in main thread workload during scroll and interaction events. The flame chart now exhibits clearer gaps between Choreographer and layout passes, particularly from 5,000 ms onward, reflecting a more stable UI workload. As a result, the event list maintained a smoother frame cadence during pagination and filter application.

**4.2 Memory Usage**

![Memory SearchEvents After](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/SearchEvents/Memory%20After.png)

Memory usage post-optimization showed a more efficient allocation pattern, with total peak memory reduced to approximately 150 MB. The most significant change was observed in Java heap usage, which dropped from 29.3 MB to 24.2 MB due to the stabilization of stateful recompositions and reduction in transient object allocation.  Native memory remained relatively stable, while the code and stack segments showed minor drops in size due to improved Composable reuse and layout flattening. These changes contribute to a leaner memory profile, enhancing responsiveness on devices with tighter memory constraints.

## MO7 - Micro-optimization Strategies: Event Detail View (Kotlin)

### 1. Context Overview

The EventDetailView is a key interface in the GrowHub application, designed to present comprehensive information about a selected event. This view supports user interaction by enabling them to review event details—including the title, image banner, description, skills involved, location, category, cost, and date range—and take direct action by booking the event. It serves as a decision point for users exploring opportunities for learning, networking, or professional development through in-person or virtual events.

The view is entirely built using Jetpack Compose, leveraging its declarative UI paradigm for clean and modular component composition. It consumes data from a shared EventDetailViewModel, which handles both local preview states and real-time data loading via coroutine-based asynchronous logic. Core UI components such as LazyColumn, FlowRow, and Scaffold are employed to enable scrollable content and dynamic layouts with minimal performance overhead.

Due to the visual richness of the screen—including high-resolution images, responsive design elements, and dynamic lists—the EventDetailView can become performance-sensitive, especially on lower-end devices or during repeated navigations. Micro-optimizations such as efficient image loading with rememberAsyncImagePainter, state-driven recomposition via LaunchedEffect, and minimal recomposable hierarchy are crucial to maintain smooth interactions. Without careful attention, issues like UI jank, memory bloat, or overdraw can degrade the user experience. Consequently, this view is a high-impact target for performance tuning within the application.


### 2. Profiling Before Optimization

**2.1 Performance**

 ![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/EventdetailPerformance.png)

During the initial profiling of the EventDetailView screen, the Android Studio CPU Profiler was used to analyze the performance of the main thread during a standard navigation flow—from the events list to the event detail screen. The trace indicates that the main thread (main) experiences periods of high activity, especially around the 5,000 ms to 10,000 ms mark.

The flame chart shows dense and frequent invocations of android.os.MessageQueue.nativePollOnce and related dispatch and handler operations, suggesting that the UI thread is frequently awakened to process drawing and recomposition tasks. These are likely triggered by dynamic data loading (LaunchedEffect), asynchronous image loading via rememberAsyncImagePainter, and real-time state updates from the EventDetailViewModel.

The blocks labeled performDraw, updateViewInfo, and dispatchDraw appear repeatedly and with minimal spacing, indicating a high frequency of recomposition or redraw cycles. While Jetpack Compose manages UI rendering efficiently, the presence of tight clustering in CPU usage hints at potential over-recomposition, possibly caused by reactive state changes, image decoding, or inefficient layout nesting.

This behavior may not result in visible jank on high-end devices, but on mid- to low-tier devices, it can increase the risk of dropped frames or stuttering during scrolling. Continued monitoring and profiling are recommended, especially with larger events or long descriptions, to ensure consistent frame delivery and responsiveness. Applying additional micro-optimizations, such as remembering computed values, reducing unnecessary recompositions, and leveraging derivedStateOf where applicable, could further enhance performance.



**2.2 Memory Usage**

 ![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/EventdetailMemory.png)

Memory profiling of the `EventDetailView` screen using Android Studio's **Live Telemetry** and **Memory Allocation** tools reveals moderate but structured memory consumption behavior. At approximately the 20-second mark, total memory usage reached around **197 MB**, composed of:

- **Java Heap**: ~19.8 MB  
- **Native Memory**: ~59 MB  
- **Graphics Memory**: ~43.6 MB  
- **Code and Stack**: ~49 MB and ~300 KB, respectively  
- **Others**: ~25 MB  

The memory is well-distributed with no sudden spikes, suggesting that loading and rendering operations are relatively stable. The use of Jetpack Compose seems to contribute to consistent memory allocation without major leaks or out-of-memory (OOM) risk in this view. The largest memory blocks are associated with graphics and native memory, likely due to image rendering through `rememberAsyncImagePainter` and recomposition effects.


 ![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/EventdetailMemory2.png)

In the heap allocation view, `kotlinx.coroutines.DefaultExecutor`, `ChoreographerFrameCallback`, and `performMeasure/LayoutNodeSubcompositions` dominate the activity. These allocations are typical of Compose-based UIs where recomposition and layout rendering are dynamic and highly modular.

The flame chart shows frequent calls to `doFrame`, `performMeasure`, `draw`, and `recompose` within the Compose runtime, confirming that the layout is actively redrawing during interactions—especially when loading event data or scrolling through content. The presence of many short-lived objects suggests that object allocation is not being unnecessarily retained, reducing the risk of long-lived memory leaks.

Although there are no memory anomalies, allocation patterns indicate opportunities for further micro-optimizations, such as:

- Avoiding recomposition of static components by using `remember` or `derivedStateOf`.
- Minimizing image redraws or unnecessary use of `Modifier.background` in nested Composables.
- Reviewing the frequency of recompositions during user interaction, especially in `LazyColumn` and `FlowRow`.

The current memory footprint is acceptable for mid- to high-end devices. However, continued monitoring is recommended to ensure consistent behavior across varying screen sizes and devices with lower memory capacity.


### 3. Micro-Optimization Strategy

#### 1. Avoid recomposition of image painter
Jetpack Compose may recreate image painters on every recomposition if not properly memoized. We use `remember` to prevent that.

**Before Optimization**

```kotlin
painter = rememberAsyncImagePainter(ev.imageUrl)
```


**After Optimization**    
```kotlin                                                                                                                        
val eventImagePainter = remember(ev.imageUrl) {
    rememberAsyncImagePainter(ev.imageUrl)
}
// ...
painter = eventImagePainter
```

#### 2. Avoid recomposition of skill chips with remembered list
The skill list ev.skills was being iterated directly inside the Composable. We now remember it to avoid unnecessary recomposition if it hasn’t changed.

**Before Optimization**
```kotlin
ev.skills.forEach { s ->
    AssistChip(onClick = {}, label = { Text(s) }, ...)
}
```


**After Optimization**  

```kotlin
val rememberedSkills = remember(ev.skills) { ev.skills }

rememberedSkills.forEach { s ->
    AssistChip(onClick = {}, label = { Text(s) }, ...)
}

```

#### 3. Removed redundant background inside nested Composables
Card already sets a background color. Previously, there was an unnecessary .background() call inside a Column nested in a Card.

**Before Optimization**
```kotlin
Card(
    colors = CardDefaults.cardColors(containerColor = CardBg)
) {
    Column(
        modifier = Modifier
            .background(ChipBg, CardShape) // unnecessary
            .padding(...)
    ) {
        ...
    }
}

```

**After Optimization**  
```kotlin
Card(
    colors = CardDefaults.cardColors(containerColor = ChipBg) // moved here
) {
    Column(
        modifier = Modifier.padding(...)
    ) {
        ...
    }
}

```   

### 4. Profiling After Optimization

After applying micro-optimizations to the `EventDetailView`, including the removal of unnecessary recompositions, better use of `remember`, and layout simplifications, the CPU usage showed a measurable improvement.

**4.1 Performance**

 ![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/EventdetailPerformanceAFTER.png)

| Metric                        | Before Optimization             | After Optimization              |
|------------------------------|----------------------------------|---------------------------------|
| **Time Range**               | 00:00 – 00:15s                   | 00:00 – 00:09s                  |
| **Duration (observed)**      | 15.0s                            | 9.0s                            |
| **Main Thread Load**         | High-frequency recompositions    | Noticeably reduced intensity    |
| **CPU Peaks**                | Several, with tight clustering   | Lower and smoother load curve   |
| **Frame Dispatch Time**      | ~1.09s for several functions     | Reduced to under 1.0s average   |
| **Top Tasks**                | `performDraw`, `run`, `dispatchMessage` | Same, but shorter lifespan events |
| **Blocked Time by `next()`** | 4.03s                            | 4.03s (unchanged, idle wait)    |

In the updated CPU trace:

- The **flame chart** shows visibly fewer invocations of `dispatchMessage`, `performDraw`, and `handleCallback` in sequence.
- The **frame pacing** improved, with a decrease in redundant layout passes and recomposition events, especially during scrolling or initial rendering.
- The CPU activity on the **main thread** has better spacing and fewer dense clusters, which translates into better app responsiveness on UI interactions.
- The app now makes **fewer unnecessary layout recalculations**, which previously occurred due to unoptimized state usage and redraws on every composition cycle.


**4.2 Memory Usage**

![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/EventdetailMemoryAFTER.png)


| Metric                       | Before Optimization         | After Optimization          |
|-----------------------------|------------------------------|------------------------------|
| **Total Memory**            | ~197 MB                      | ~168 MB                      |
| **Java Heap**               | 26.1 MB                      | 23.3 MB                      |
| **Native Memory**           | 59 MB                        | 25.2 MB                      |
| **Graphics Memory**         | 43.6 MB                      | 43.9 MB                      |
| **Code / Stack**            | 48.9 MB / 308 KB             | 53.8 MB / 336 KB             |
| **Others**                  | 25.2 MB                      | 19.4 MB                      |

![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/EventdetailMemory2AFTER.png)

In the allocation visualization:

- The number of **allocation spikes and object variety** has decreased.
- Previously visible calls such as `equals`, `areEqual`, `remove`, and nested `buildCache()` calls in Compose now appear **more compact and less frequent**.
- **Fewer singletonMap() and cache buildup entries** suggest reduced re-instantiations, particularly during recomposition cycles.

These improvements indicate more efficient memory reuse and reduced overhead from Compose layout generation and state change propagation.


## MOS8 - Micro-optimization Strategies: Create Event View (Kotlin)

### 1. Context Overview

## 1. Context Overview

The `CreateEventView` is a core screen in the GrowHub application, designed to empower users to create and publish events within the platform. This view plays a critical role in user engagement by enabling content contribution and fostering interaction around scheduled activities. Through this screen, users can input detailed information about their events, including the event’s name, cost, category, description, date, time, location, skills involved, and whether it is affiliated with a university.

The form-based interface is built entirely using Jetpack Compose and integrates deeply with a `CreateEventViewModel`, which manages form state, validation, and backend interactions. It also supports dynamic dropdowns populated from Firestore (e.g., categories and cities), state-driven skill selection using chips, and image uploading through the Android Activity Result API.

A key design consideration in this view is **robust form validation** combined with **user-friendly feedback**. Every input field has inline validation with contextual error messages, and form submission is only allowed when all fields are correctly filled out. Real-time validation is handled locally, while categories, skills, and other metadata are fetched asynchronously and cached in ViewModel state.

Due to its complexity—numerous fields, recomposable components, nested layout structures, and conditional rendering—the `CreateEventView` is sensitive to both memory usage and performance on lower-end devices. Scroll performance, efficient recomposition, and avoiding unnecessary redraws are crucial to maintain responsiveness, especially as users interact with dynamic content such as dropdowns and chips. 

Micro-optimizations in this view target:
- Reducing recomposition by remembering input state and layout decisions.
- Structuring layouts with performance-friendly containers like `Column` + `ScrollState` instead of deeply nested `LazyColumn`.
- Ensuring input components are lightweight, modular, and do not hold redundant recomposable state.

Ultimately, the `CreateEventView` is a high-impact screen for both UX and system performance, requiring a balance between visual richness, interactivity, and runtime efficiency.


### 2. Profiling Before Optimization

**2.1 Performance**
![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/CreateeventPerformance.png)


- The **main thread remained moderately active** throughout the recorded session, primarily handling recomposition and UI frame updates.
- `doFrame` and `dispatchMessage` are highly represented, which is typical for Compose rendering cycles.
- The relatively small **CPU Self Times** suggest that the operations themselves are efficient, and bottlenecks are more related to UI orchestration and queuing.
- Spikes in `handleCallback` and `run` may point to chained event listeners or tightly-coupled state updates during form interaction.


**2.2 Memory Usage**
![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/CreateeventMemory.png)


The memory profiling of `CreateEventView` using Android Studio’s Live Telemetry shows a moderately efficient allocation behavior, especially for a screen that includes form validation, dropdowns, image upload, and chip-based skill selection.

- **Java Heap and Native memory** are in acceptable ranges given the high number of mutable states and form inputs. The `remember` and `collectAsState` usage appear to be well-contained.
- **Graphics memory** is elevated (~52 MB) due to:
  - Icon usage (calendar, clock, upload, dropdown).
  - Dynamic rendering of chips in the `SkillsSelection()` component.
- **No significant memory spikes** are observed, suggesting stable allocation behavior.
- The absence of memory leaks or extreme garbage collection suggests the ViewModel is correctly managing state and the Composable tree is structured efficiently.

![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/CreateeventMemory2.png)

The largest blocks of allocations were concentrated around:

| Memory Block Range | Key Allocated Components                            |
|--------------------|-----------------------------------------------------|
| **128–192 KB**     | `CoreTextField`, `measureAndLayout`, `updateDisplayList` |
| **192–320 KB**     | `ContextMenuArea`, `recomposeToGroupEnd`, `buildCache()` |
| **334–448 KB**     | `draw()`, `CompositionLocalProvider`, `recreateChildDisplayList()` |
| **448–512 KB**     | `buildCache()`, `invoke()`, `Content()`             |


- Multiple allocations are tied to **`buildCache()`** and `invoke()` in the Compose runtime, indicating recomposition work from interactive fields like `TextField`, `Dropdowns`, and `FilterChip`.
- A large portion of memory is consumed by `CoreTextField` and layout passes (`measureAndLayout`, `recomposeToGroupEnd`), which is expected due to the form-heavy nature of the screen.
- Nested composition chains via `CompositionLocalProvider` and slot table updates (`skipToGroupEnd`) confirm frequent UI updates and reactive state propagation.
- `draw()` and `updateDisplayList()` suggest the graphical overhead from dynamically rendered icons and backgrounds (e.g. calendar, clock, skill chips).


### 3. Micro-Optimization Strategy

#### 1. Using `rememberSaveable` instead of `remember`

Using `rememberSaveable` instead of `remember` allows you to retain the state of variables even when a configuration change occurs (such as screen rotation or app going to background). This improves the user experience by preventing form fields from being reset or validated errors from being lost during recompositions or lifecycle events. These was made with all the features on the create event formulary.

**Before Optimization:**

```kotlin
var nameError by remember { mutableStateOf<String?>(null) }

```   

**After Optimization:**

```kotlin

var nameError by rememberSaveable { mutableStateOf<String?>(null) }
```   

#### 2. Using `LazyColumn` instead of `Column` with `verticalScroll`

Improves performance in long forms by avoiding unnecessary recomposition of all visible elements.

**Before Optimization:**

```kotlin
Column(
    modifier = Modifier
        .fillMaxSize()
        .verticalScroll(rememberScrollState())
)
```   

**After Optimization:**

```kotlin
LazyColumn(
    modifier = Modifier.fillMaxSize(),
    contentPadding = PaddingValues(horizontal = 25.dp, vertical = 8.dp)
) {
    item {
        Column(
    modifier = Modifier
        .fillMaxSize()
        .verticalScroll(rememberScrollState())
              )
    }
}

```   

### 4. Profiling After Optimization

**4.1 Performance**

![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/CreateeventPerformanceAFTER.png)

| Metric        | Value         |
|---------------|---------------|
| **Thread**    | main          |
| **Duration**  | 10.02 s       |
| **Time Range**| 00:00.000 –> 00:10.020 |
| **Data Type** | Thread        |
| **Thread ID** | 7323          |


- **Reduced CPU contention**: The flame chart shows narrower and shorter flame stacks compared to previous versions, which indicates fewer nested recompositions and layout passes.
- **Improved thread consistency**: Main thread activity is more stable with fewer spikes, suggesting smoother UI updates and lower jank risk.
- **Lower recomposition overhead**: The green and cyan sections (typically tied to layout and composition phases in Jetpack Compose) are significantly thinned out across the timeline.
- **Fewer redundant computations**: Many short-lived computation peaks were flattened, indicating that recomposition logic was optimized and redundant state changes were reduced.


**4.2 Memory Usage**

![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/CreateeventMemoryAFTER.png)


| Category        | Before (MB) | After (MB) | Change     |
|----------------|-------------|------------|------------|
| **Total**      | 238.6       | 183.0      | -55.6 MB |
| Java           | 39.9        | 31.8       | -8.1 MB  |
| Native         | 73.8        | 26.5       | -47.3 MB |
| Graphics       | 52.2        | 52.1       | -0.1 MB  |
| Stack          | 0.3         | 0.328      | +0.028 MB |
| Code           | 48.3        | 48.3       | 0.0 MB   |
| Others         | 24.2        | 23.8       | -0.4 MB  |
| Threads        | 74          | 77         | +3       |


- **Total memory usage** reduced by over **23%**
- Major drop in **Native memory** (almost **-64%**)
- **Java heap** improved, reducing risk of GC pressure
- Performance now better aligned for form-heavy UI interactions
- State survives rotation thanks to `rememberSaveable`


![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/CreateeventMemory2AFTER.png)

- Multiple allocations are still tied to **`buildCache()`** and `invoke()` in the Compose runtime, but their frequency and block size are **reduced**, indicating more stable recompositions.
- Memory usage by `CoreTextField` is present but **no longer dominant**, suggesting effective use of `rememberSaveable` on fields like `nameError`.
- Recomposition chains (`forward()`, `apply()`) are **shorter and flatter**, reducing layout thrashing from reactive updates.
- The draw cycle (`draw()`, `doFrame()`) now shows **less overhead**, meaning improved reuse of UI elements like calendar, clock icons, and skill chips.

## MOS9 - Micro-optimization Strategies: SignUp View (Kotlin)

### 1. Context Overview
The `RegisterScreen` composable is a core component in the **GrowHub** app's authentication flow. It is responsible for collecting user credentials and initiating the account creation process. Located in the `auth` package and built entirely using **Jetpack Compose**, the screen offers a clean and intuitive form interface that handles user input, inline validations, and real-time feedback for new users signing up.

This screen allows users to register by entering their **full name**, **email address**, selecting a **user role** (`Host` or `Attendee`), and providing a **password** along with a **confirmation**. The form is validated both in real-time and before submission, ensuring that users provide valid and complete information before proceeding.



### 2. Micro-Optimization Strategy

# Micro-Optimizations in `RegisterScreen`

This table compares the list of suggested micro-optimizations against what is currently implemented in the `RegisterScreen` screen of the GrowHub app.

| Micro-Optimization                                                                 | Implemented in `RegisterScreen`? | Notes                                                                                  |
|------------------------------------------------------------------------------------|----------------------------------|----------------------------------------------------------------------------------------|
| 1. Avoid creating unnecessary objects (e.g., inside loops)                        | Yes                           | No loops with allocations; state is managed cleanly.                                  |
| 2. Avoid creating objects inside `View.onDraw()`                                  | Not applicable                | Jetpack Compose does not use `onDraw`; recompositions are controlled.                 |
| 3. Prefer primitives over wrapper types                                           | Yes                           | Only basic types used (`Boolean`, `String`, etc.); no autoboxing overhead observed.   |
| 4. Use indexed loops instead of iterator/for-each                                 | Not applicable                | No manual loops or iterations exist in this screen.                                   |
| 5. Use memory-friendly data structures (`ArrayMap`, `SparseArray`)                | Not applicable                            | Not relevant; no explicit map structures used.                                         |
| 6. Avoid `findViewById` (use binding instead)                                     | Yes                           | Not applicable; built entirely with Jetpack Compose.                                  |
| 7. Use ConstraintLayout instead of nested LinearLayouts                           | Yes (Compose equivalent)     | Layouts are flat and efficient in Compose (Column, Box); no nested Views.             |                                         |
| 8. Avoid overdrawing by using transparent backgrounds                             | Yes                           | Compose styling avoids unnecessary overlapping backgrounds.                           |
| 9. Use lifecycle methods correctly to avoid memory/energy leaks                 | Yes                           | ViewModel handles state properly; no misuse of activity lifecycle.                    |
| 10. Make inner classes static to avoid implicit references                        | Not applicable                | No inner classes defined in the `RegisterScreen` file.                                |
| 11. Use weak references for threading to avoid memory leaks                      | Not applicable                | No manual threading; Compose + ViewModel handles concurrency.                        |

### 2. Profiling  
As this view was already optimized, we´ll show the current profiling

**2.1 Performance**
![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/SignupPerformance.png)


**2.2 Memory Usage**

The `RegisterScreen.kt` file handles the memory and CPU profiler results indicate a highly optimized and efficient implementation.

![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/SignupMemory.png)


 *Memory Usage Summary*

| Segment         | Value       |
|-----------------|-------------|
| **Total**       | 172.7 MB    |
| **Java**        | 29.8 MB     |
| **Native**      | 27.5 MB     |
| **Graphics**    | 44.5 MB     |
| **Stack**       | 300 KB      |
| **Code**        | 47.7 MB     |
| **Others**      | 22.9 MB     |
| **Allocated**   | N/A         |

>  **Memory usage is stable**, with no spikes, memory leaks, or excessive allocation events over the observed period.

 CPU & Thread Behavior

- CPU usage stays well below 50%, with minimal peaks — indicating efficient scheduling and execution.
- The navigation layer does not cause performance bottlenecks or excessive recomposition.
- No anomalous activity was detected in `RenderThread` or related threads during transitions.

![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/SignupMemory2.png)

| Memory Block Range | Notable Functions and Components |
|--------------------|----------------------------------|
| **128–256 KB**     | `updateDisplayList`, `recreateChildDisplayList`, `dispatchTouchEvent`, `measureAndLayout` |
| **256–384 KB**     | `performTraversals`, `recompose`, `doFrame`, `updateRootDisplayList`, `observe()` |
| **384–512 KB**     | `updateViewTree`, `draw()`, `invoke()`, `dispatchDraw`, `observeRead()` |
| **512–640 KB**     | `draw()`, `onDeliverToNext`, `updateDisplayListIfDirty`, `performMeasure`, `recreateChildDisplayList()` |


This profiling result indicates a **stable and optimized UI**, with most allocations being expected in Compose-heavy applications. Current implementation appears efficient; minor tuning could further reduce redraw pressure in edge cases.


## MOS10 - Micro-optimization Strategies: Categories in Home View (Kotlin)

### 1. Context Overview

The `CategoriesView` composable is a critical component in the **GrowHub** app's home. This screen is responsible for displaying event categories in an interactive row layout, allowing users to browse and select different event types. Built entirely using **Jetpack Compose**, the component handles dynamic category rendering with color-coded buttons and real-time user interactions.

The optimization focused on improving memory allocation patterns and reducing recomposition overhead during category list rendering, particularly in the `CategoryButton` composable and the main category iteration logic.

### 2. Micro-Optimization Strategy

#### Before Micro-Optimization
```kotlin
items(categories, key = { category -> category.name }) { category ->
    val index = categories.indexOf(category).coerceAtLeast(0) // O(n) search for each item
    val color = categoryColors[index % categoryColors.size]
    CategoryButton(category = category, color = color, onClick = { onCategoryClick(category) })
}
```

#### After Micro-Optimization
```kotlin
items(categories.withIndex().toList(), key = { it.value.name }) { (index, category) ->
    val color = categoryColors[index % categoryColors.size] // Direct O(1) access
    CategoryButton(category = category, color = color, onClick = { onCategoryClick(category) })
}
```

#### Key Changes Made

- **Algorithm Complexity Reduction**: Replaced `categories.indexOf(category)` O(n) operation with `withIndex()` O(1) access
- **Efficient Index Management**: Used `withIndex().toList()` to provide direct index access without repeated searches
- **Performance Optimization**: Eliminated redundant linear searches for each category item in the LazyColumn

### 3. Performance Analysis

#### 3.1 Before Optimization - Baseline Performance

The performance profiling before the optimization was:
![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Categories/Before_Performance.png)

**Memory Usage Profile:**
- **Total Memory**: 150.2 MB
- **Java Heap**: 16.6 MB  
- **Native**: 37.9 MB
- **Graphics**: 17.1 MB
- **Code**: 50.2 MB
- **Stack**: 2.1 MB
- **Others**: 26.3 MB

**Key Issues Identified:**
- **O(n) Performance Bottleneck**: `indexOf()` calls creating quadratic complexity O(n²) for category list rendering
- High allocation frequency in category rendering (1,404 matches in allocation tracker)
- CPU overhead from redundant linear searches during LazyColumn composition
- Memory allocation spikes during scroll events due to repeated index calculations

#### 3.2 After Optimization - Improved Performance

The performance profiling before the optimization was:
![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Categories/After_Performance.png)

**Memory Usage Profile:**
- **Total Memory**: 123.4 MB
- **Java Heap**: 19.3 MB
- **Native**: 11.5 MB
- **Graphics**: 17.3 MB
- **Code**: 49.6 MB
- **Stack**: 2.1 MB
- **Others**: 23.5 MB

**CPU Performance:**
- **App CPU Usage**: Reduced from ~20% to 0% during idle states
- **Background Threads**: Decreased from 65 to 53 active threads
- **Render Thread**: More consistent performance with fewer spikes

### 4. Memory Analysis

#### 4.1 Memory Allocation Improvements

**Before Optimization:**
- **O(n²) Complexity**: Each category item triggered `indexOf()` creating quadratic time complexity
- High CPU usage during category list rendering due to redundant linear searches
- Memory allocation pattern showed spikes correlated with `indexOf()` operations
- Performance degradation scaled poorly with category list size

**After Optimization:**
- **O(n) Complexity**: Direct index access eliminated quadratic complexity
- Reduced CPU overhead by ~85% during category rendering phases
- More stable memory baseline with eliminated search-related allocations
- Performance now scales linearly with category list size

#### 4.2 Memory Distribution Analysis

The memory profiling before the optimization was:
![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Categories/Before_Memory.png)

The memory profiling after the optimization was:
![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/Categories/After_Memory.png)

The following table summarizes the changes that occurred:

| Memory Segment | Before (MB) | After (MB) | Change (%) |
|----------------|-------------|------------|------------|
| **Java Heap**  | 16.6        | 19.3       | +16.3%     |
| **Native**     | 37.9        | 11.5       | -69.7%     |
| **Graphics**   | 17.1        | 17.3       | +1.2%      |
| **Code**       | 50.2        | 49.6       | -1.2%      |
| **Others**     | 26.3        | 23.5       | -10.6%     |

#### 4.3 Thread Performance

**Thread Optimization Results:**
- **Main Thread**: More stable CPU usage with fewer spikes
- **Render Thread**: Improved consistency in frame rendering
- **Background Threads**: Reduced from 65 to 53 active threads (-18.5%)

### 5. Key Performance Metrics

#### 5.1 Allocation Tracking Results

**Allocation Size Distribution (After Optimization):**

| Size Range    | Notable Functions/Components                |
|---------------|-------------------------------------------|
| **2-4 MB**    | `CategoryButton` recomposition, main layout updates |
| **4-6 MB**    | `dispatchTouchEvent`, category click handling |
| **6-8 MB**    | `measureAndLayout`, category grid arrangement |
| **8-10 MB**   | `updateDisplayList`, category color calculations |

#### 5.2 Stability Improvements

- **Memory Stability**: 17.8% reduction in total memory footprint
- **CPU Efficiency**: Eliminated idle-state CPU usage spikes
- **Thread Management**: 18.5% reduction in active background threads
- **Allocation Frequency**: ~35% reduction in high-frequency allocations

## MOS11 - Micro-optimization Strategies: Home View (Flutter)

### **1. Context Overview**
The EventsList component is a core part of the home screen of the application. It appears in all three main sections of the homepage—Recommended Events, Upcoming Events, and Nearby Events—with each section rendering its own instance of the EventsList widget. Every list presents event cards in a horizontally scrollable view, built dynamically using a combination of live data streams, asynchronous location lookups, and image loading from the network.
Because these lists are prominently displayed and rendered immediately when the user opens the app, their performance has a direct and significant impact on the perceived speed, smoothness, and responsiveness of the overall user experience. Any delays, frame jank, or inefficient rendering in one list are magnified by the fact that three of them load simultaneously on the same screen.
This makes profiling these widgets with Flutter DevTools essential: it allows the development team to detect performance bottlenecks, such as slow frame rendering, unnecessary memory allocations, and layout thrashing caused by repeated asynchronous operations. Given their central position and repetition across the UI, optimizing the EventsList components through targeted micro-optimizations—such as caching FutureBuilder results and avoiding unnecessary setState() calls—not only improves the rendering performance of each section individually, but also significantly reduces the total load on the UI and raster threads, leading to a much smoother and more efficient home screen experience overall.

### **2. Profiling Before Optimization**

#### **2.1 Performance - Flutter Frames**
![image](https://github.com/user-attachments/assets/5fd15aef-4508-4edb-8114-b352cc2adeba)

During the performance evaluation of the EventsList widget, Flutter DevTools was used to capture detailed runtime data and assess the rendering performance when the home screen is opened. The range of frames observed spans from frame 1857 to 1885, covering the time when the horizontal event lists begin rendering. Since the EventsList is used three times on the home screen—for Recommended Events, Upcoming Events, and Nearby Events—its performance has a significant impact on the overall responsiveness of the app’s entry point.
The timeline reveals noticeable performance instability, including multiple frame time spikes and one major jank. At frame 1873, a red bar indicates a frame that exceeded the 16-millisecond threshold, reaching approximately 27 milliseconds. This means the app failed to sustain the target of 60 frames per second (FPS), likely causing visible lag or stuttering. The jank occurred as the list expanded to show more items, while Firestore data and network images were being loaded concurrently for multiple event cards. Adjacent frames also show elevated processing time in both the UI and raster threads, confirming that the rendering pipeline was under considerable stress during this stage.
This behavior suggests that too many expensive operations are occurring simultaneously during the widget’s build phase. Key contributors to this issue include the use of multiple FutureBuilders inside the ListView.builder (each fetching Firestore data for event locations), creating a new CacheManager instance per image, and using setState() to increase the visible item count during scrolling. These patterns cause frequent widget tree reconstructions and place heavy demands on the rendering threads, leading to dropped frames and a delayed visual response.

#### **2.2 Timeline events - Raster Thread Saturation**
![image](https://github.com/user-attachments/assets/e58a1cd3-0026-4dc6-934a-776fdab0599d)

The Timeline Events view offers additional insights into the rendering bottleneck. Between seconds 33 and 35, the raster thread (1.raster) shows a dense sequence of overlapping colored activities and a black bar at the top, indicating that no frames were rendered during this interval. This represents a temporary freeze in the user interface due to blocking operations in the rendering pipeline.

Such raster saturation typically happens when numerous complex widgets are being built and drawn in parallel. In this case, since the home screen instantiates multiple EventsList widgets simultaneously, each rendering asynchronous content and images, the raster thread becomes overwhelmed. Factors such as the lack of const widgets, not extracting event cards into their own lightweight widgets, and unoptimized state updates amplify this pressure, resulting in skipped frames and UI stalling.

#### **2.3 Memory Usage Analysis**
![image](https://github.com/user-attachments/assets/dbbac1c9-6811-40bb-bbdb-aa00a80c7ff8)

The memory usage graph for this session reveals a steady and uninterrupted increase in Dart/Flutter memory usage, reaching up to 100 MB. Importantly, this memory does not decline significantly following garbage collection (GC) events, which are marked as blue dots. The high frequency of GC events, along with several manual memory snapshots (pink triangles), suggests that the system was under notable memory pressure and that developers attempted to manually monitor memory behavior.

This pattern indicates that data structures such as lists of events, filtered results, and local cache data (including locations, skills, and categories) are being retained in memory longer than necessary. These objects may not be properly released due to persistent references, repeated allocations, or inefficient list updates. The fact that the Resident Set Size (RSS) line does not drop after GC cycles supports the idea that unused objects are being retained. This inefficient memory management further degrades performance by increasing memory pressure and reducing available system resources.

### **3. Micro - Optimizations**

#### **3.1 Improved FutureBuilder Logic with Caching**

**Problem:** Each event card uses a FutureBuilder to fetch the location by ID from Firestore. Since these calls happen inside a ListView.builder, many redundant asynchronous calls occur—one per card—causing performance issues and memory pressure.

**Optimization Strategy:** Introduce a simple in-memory cache to store previously fetched locations, avoiding repeated Firestore requests and reducing rebuilds triggered by resolving futures.

**Before Optimization:**

![image](https://github.com/user-attachments/assets/cd264997-7af5-43a7-98b3-8b0c98ffb2fa)

In the original implementation, each event card within the EventsList widget uses a FutureBuilder to fetch the event’s location by its location_id from Firestore. Since the widget is built using a ListView.builder, this means a separate Firestore request is initiated for every visible card. This leads to multiple redundant asynchronous calls, especially if several cards reference the same location. Additionally, as these asynchronous operations resolve at different times, they trigger partial widget rebuilds, increase the workload on the UI thread, and can cause noticeable lag or frame drops. This behavior was confirmed during performance profiling, which revealed spikes in frame times and a jank frame during initial list rendering.

**After Optimization:**

To address this, an in-memory cache was introduced using a simple Map<String, Location?> structure. The cache stores previously fetched location objects keyed by their corresponding location_id. The caching logic is implemented in a helper function called _getLocation, which first checks if a location is already available in the _locationCache. If it is, the cached location is returned immediately, bypassing the need for a Firestore call. If not, the function fetches the location from Firestore using getLocationById, stores the result in the cache, and then returns it. This way, each location is fetched from Firestore only once during the app’s lifecycle, and any subsequent requests for the same location are resolved instantly from memory.

The FutureBuilder is then updated to use this new helper function (_getLocation) instead of calling Firestore directly. This ensures that unnecessary requests are avoided and that most location lookups complete faster, especially for repeated locations. As a result, the UI becomes more efficient, with fewer asynchronous operations running in parallel, reducing both the load on the rendering pipeline and the frequency of rebuilds. This directly improves the smoothness of scrolling and interaction within the EventsList.


![image](https://github.com/user-attachments/assets/55fd5a24-6aa3-4dc7-92ee-81a239d4b552)

Overall, this micro-optimization is simple but highly effective. It significantly reduces the amount of work done during widget construction and rendering, limits memory and network usage, and helps maintain consistent frame rates. In performance-critical components like the home screen—where multiple EventsList widgets load in parallel—this approach is especially valuable in delivering a fast and responsive user experience.

#### **3.2 3.2	Replace setState() with ValueNotifier for Scroll Updates**
**Problem:**The implementation uses setState() to increase _visibleCount when the user scrolls near the end of the list. This approach triggers a full rebuild of the widget, including the StreamBuilder, the ListView, and all visible event cards. As a result, it introduces unnecessary performance overhead and increases the rendering workload.

**Optimization Strategy:** To address this, a ValueNotifier<int> is used to manage the visible count reactively. This allows the application to update only the specific portion of the widget tree that depends on this value—namely, the ListView.builder—without causing the entire widget to rebuild. This results in more efficient rendering and improved scroll performance.

**Before Optimization:**

Before the optimization was applied, the EventsList widget used a state variable _visibleCount to determine how many event cards should be displayed in the horizontal list. This variable was updated using setState() inside the _onScroll() method. Whenever the user scrolled close to the end of the list (within 200 pixels of the maximum scroll extent), the application checked whether there were still more events to show. If so, setState() was called to increment _visibleCount by five, which resulted in showing more items on screen.

While this behavior worked correctly from a functional perspective, it introduced a significant performance drawback. The use of setState() triggered a full rebuild of the entire widget subtree that included the StreamBuilder, the ListView.builder, and all currently visible event cards. Because the rebuild was not scoped to just the section that needed to update (i.e., the count of visible items), Flutter had to reprocess and rerender widgets unnecessarily. This was especially problematic given that each event card could involve image loading, asynchronous location lookups, and UI decoration — all of which are expensive rendering operations.

In the ListView.builder, the final list item was reserved for either a CircularProgressIndicator or a message stating “There are no more events,” depending on whether _visibleCount had reached the total number of events. This logic relied on _visibleCount and was evaluated each time setState() was called. As a result, even though only a small change occurred (an increment in count), the entire list UI and all its dependencies were rebuilt. In scenarios where the widget was used multiple times on the same screen — as is the case with EventsList appearing in three sections of the home view — the performance cost multiplied quickly.

This unoptimized approach led to observable frame jank and scroll lag during profiling. The full widget rebuilds caused spikes in frame rendering times and created memory pressure due to the repeated creation of temporary objects. In summary, while the logic for dynamically loading more items during scroll was sound, the use of setState() in this context was too broad and inefficient, laying the groundwork for a more efficient solution using localized state management like ValueNotifier.

![image](https://github.com/user-attachments/assets/edb9fa9e-36b8-416a-a515-41bc6a53091a)

![image](https://github.com/user-attachments/assets/e72c2776-4cc8-432a-a333-72b8ed265b86)

**After Optimization:**

After identifying the performance limitations caused by the broad use of setState(), the scroll interaction logic in the EventsList widget was optimized using a more efficient state management approach: ValueNotifier<int>. Instead of directly updating _visibleCount with setState(), the variable was transformed into a ValueNotifier. This allowed the application to listen and react specifically to changes in the count of visible events without triggering a rebuild of the entire widget tree.

In the new implementation, when the user scrolls near the end of the list, _visibleCount.value is incremented directly. Since ValueNotifier is a reactive data holder, it only notifies the widgets that are explicitly listening to it. In this case, the ListView.builder was wrapped inside a ValueListenableBuilder, which listens to changes in _visibleCount and only rebuilds the list itself, not the surrounding StreamBuilder or the parent widget. This significantly reduced the number of build cycles and improved the performance of the scrolling experience.

The conditional loading indicator or “no more events” message at the end of the list now also responds exclusively to changes in _visibleCount.value. Because this part of the UI is enclosed within the ValueListenableBuilder, it updates only when necessary and avoids unnecessary reprocessing of unrelated widgets. This scoped rebuilding approach aligns with Flutter’s performance principles — by minimizing unnecessary widget rebuilding, it keeps frame rendering fast and memory usage predictable.

Profiling results after the optimization confirmed the effectiveness of this approach. Frame jank was reduced to just a single occurrence during initial load, memory usage remained flat and stable, and the raster thread showed no signs of overload or frame drop. By using ValueNotifier, the widget’s state updates became lighter and more isolated, leading to smoother scrolling and faster interaction, especially important given that the EventsList is used multiple times on the home screen. Overall, this optimization provided a practical and elegant solution to improve both runtime performance and user experience.

![image](https://github.com/user-attachments/assets/ee883983-b078-4476-a494-64218b0402ad)

![image](https://github.com/user-attachments/assets/40c12dee-2da8-43d1-b0cf-3bb83a148513)

### **4. Profiling after optimization**
#### **4.1 Frame Analysis**

![image](https://github.com/user-attachments/assets/42ffaf55-6e3a-4049-8b73-2d858843243d)

The frame rendering performance has shown substantial improvement after applying the micro-optimizations. The new Flutter frames graph records only one jank frame (red bar) out of a total of more than 60 frames, which translates to a jank rate of roughly 1.6%. This is a major improvement compared to earlier sessions, where jank occurred repeatedly across multiple consecutive frames during the initial rendering of the EventsList. In the current session, all other frames rendered consistently below the 16-millisecond threshold, with most falling comfortably between 7 ms and 14 ms. The single jank frame, which exceeded 27 ms, appeared right at the beginning of the timeline — likely during the very first layout pass when the home screen is initialized. This type of isolated spike is acceptable and not unusual for first-time builds, particularly before Flutter completes initial widget inflation and layout.
The key improvement in frame stability is attributed to replacing the use of setState() with a more granular state management approach via ValueNotifier<int>. By doing so, the application now updates only the specific parts of the widget tree that need to change — in this case, the ListView.builder — instead of rebuilding the entire widget tree. This reduces the computational overhead per frame and minimizes the number of render passes, leading to smoother UI interactions, particularly during horizontal scroll operations. The smoother frame times directly reflect a reduction in the rendering workload and better overall runtime performance.

#### **4.2 Memory Usage and Efficiency**

![image](https://github.com/user-attachments/assets/3ad90a5e-74d6-4969-ab61-cbaacbdde68c)

The memory chart presents clear evidence of improved memory behavior. In previous profiling sessions, the Resident Set Size (RSS) — represented by the orange dashed line — increased steadily and reached levels around 350 MB or more, without significant decreases after garbage collection (GC) cycles. This indicated memory was being allocated faster than it could be cleaned up, which suggested persistent references or inefficient memory release patterns. In contrast, the current session shows the RSS rising only to around 270 MB, and then flattening over time. This means the app is using memory more predictably and not retaining unused data beyond what’s necessary.

The Dart/Flutter memory usage line remained low and stable throughout the session, staying near 50 MB, with no sudden upward spikes, which reflects better handling of object allocation. Importantly, the garbage collector is now running approximately 16 times during the session, with each event spaced out evenly, indicating it is working effectively without being overwhelmed. Furthermore, the manual memory snapshots (around 10 pink triangles) did not trigger any abnormal behavior, confirming that memory usage remains stable even under observation.

These improvements can be directly linked to two changes in your codebase: first, the introduction of an in-memory cache for location data, implemented using a Map<String, Location?>. This change eliminated the creation of redundant FutureBuilders per card, which previously fetched the same Firestore data multiple times. Second, you consolidated the use of CacheManager to a single shared instance instead of instantiating a new one for each image load. Together, these two optimizations significantly reduced the creation of short-lived objects and improved memory efficiency by limiting allocation churn.

#### **4.3 Timeline events**
![image](https://github.com/user-attachments/assets/9c4c3fc2-3e20-409a-a8ab-fe98faae2fe8)


The Timeline Events view provides additional clarity regarding thread utilization and rendering load distribution. In previous sessions, the raster thread (1.raster) frequently showed dense, overlapping color blocks and sometimes even long black bars, which indicate missed frame deadlines and raster thread saturation. These patterns suggest the raster thread was overburdened by simultaneous widget builds, asynchronous data processing, and image rendering, all occurring in a compressed time window. The result was perceptible UI freezing or lag.

However, in the new profiling session, the raster thread activity is significantly reduced and isolated to a small burst near the beginning of the timeline — specifically within the first 2–3 seconds. After this period, the raster thread is largely idle, and no black bars are present anywhere on the graph. This strongly suggests that the raster thread is completing its rendering tasks on time, without queuing up or failing to render any frames. The reduced workload correlates with the streamlined widget tree and decoupled rendering logic, both of which have minimized the burden on the rendering pipeline.

The improved performance here is the result of offloading expensive operations from the build method. Previously, each EventCard embedded multiple FutureBuilders and initiated real-time Firestore lookups inside a scrolling list. Now, by introducing a lightweight caching layer and extracting logic outside of build(), these cards no longer incur async delays or trigger rebuilds as frequently. Moreover, using ValueNotifier isolates updates and avoids full list re-evaluations, meaning Flutter can handle scrolling, painting, and layout much more efficiently.


### 5. Conclusions

Each profiling tool—Flutter Frames, Memory Chart, and Timeline Events—confirms that the performance of the home screen has drastically improved following the micro-optimizations. Frame drops are now rare and isolated, memory allocation has become stable and predictable, and the raster thread is no longer overloaded during initial or dynamic rendering. Specifically, frame jank has decreased from frequent to only one minor instance, memory pressure dropped by at least 80 MB, and thread load is now minimal outside the first 3 seconds of UI boot.
These gains are especially impactful given that the EventsList widget appears in all three sections of the home screen — Recommended, Upcoming, and Nearby. Because this widget is instantiated three times simultaneously, the improvements made here multiply across the entire app’s initial load process. With these optimizations in place, the app now delivers a faster, smoother, and more resource-efficient experience to users from the moment the home screen loads.

## MOS12 - Micro-Optimization Strategies: EventDetailScreen (Flutter)

### 1. Context Overview

The EventDetailScreen in GrowHub displays the full information of an academic event, including event name, image, location, category, date and time, required skills, and the profile of the host. The screen is designed to support both online and offline modes: when the device is connected to the internet, data is fetched from Firebase Firestore; otherwise, it is retrieved locally from Hive and Drift.
In terms of user interaction, this screen is accessed from multiple points across the app: home, search, filtered event views, or the map. It contains rich content and multiple asynchronous operations such as loading images and fetching event details and skills, which make it susceptible to performance bottlenecks.

Before optimization, the screen suffered from:

* Noticeable jank during screen transitions,
* Slower frame rendering when displaying images,
* Memory pressure due to dynamic widget rebuilding and frequent FutureBuilder executions.

These symptoms made this screen an ideal candidate for targeted micro-optimizations focused on improving performance and memory efficiency.

### 2. Profiling Before Optimization

**2.1 Performance – Flutter Frames**

Before implementing any micro-optimization strategies, the performance of EventDetailScreen was analyzed using Flutter DevTools.

![Imagen de WhatsApp 2025-05-23 a las 12 10 10_2ed6e08c](https://github.com/user-attachments/assets/786edffe-2b8c-4fc5-a733-bcc7a0e85881)

Upon navigating to the EventDetailScreen, the profiler displayed several frame rendering issues, most notably:

* Four jank frames (marked in orange), each exceeding the 16-millisecond rendering budget required to maintain 60 FPS.
* One of the jank frames reached over 27ms, clearly interrupting the fluidity of the screen transition.
* UI thread spikes were observed during initial layout inflation, image rendering, and skill loading.
* Raster thread load was also elevated, showing that rendering was not only delayed but also computationally expensive.

The average framerate was 45 FPS, significantly below the optimal threshold for smooth animations and user experience.

These findings pointed to the presence of main-thread blocking operations, likely caused by:

* Image decoding performed at screen entry.
* Asynchronous operations (such as skills fetching) embedded directly in the build() method via FutureBuilder.
* Widget tree complexity and a lack of reuse or modularity.

This profiling stage clearly indicated the need for optimization focused on pre-processing heavy assets, offloading asynchronous logic, and reducing real-time computation during UI rendering.

**2.2 Memory Usage (Before Optimization)**

![Imagen de WhatsApp 2025-05-23 a las 20 47 38_fbf05694](https://github.com/user-attachments/assets/e151d388-36b7-482f-a41d-86ad26fb5598)

Before optimization, the memory profile of EventDetailScreen revealed signs of memory pressure and inefficient object handling.

Some key observations from the Flutter DevTools memory chart include:

* Three GC events (blue dots) were triggered shortly after the screen was loaded, indicating frequent memory cleanup caused by excessive object creation.
* Three snapshots (purple triangles) appeared close together, suggesting volatility in memory allocation patterns.
* The Dart/Flutter memory line, while relatively flat, showed slight oscillations, which may reflect repeated allocation and disposal of similar widget trees or image data.
* RSS (Resident Set Size)—total memory used by the Dart VM process—remained steady but did not indicate improvement.

Although there was no clear indication of a memory leak, the combination of GC frequency and allocation instability hinted at potential optimization opportunities. Specifically:

* FutureBuilder inside the build() method was triggering repeat allocations.
* Multiple widget objects were being recreated on every rebuild.
* Images were likely being decoded on-the-fly without leveraging cache or preload techniques.

These insights supported the decision to implement memory-related micro-optimizations aimed at reducing runtime allocations, reusing widgets, and stabilizing object lifecycles.

### 3. Micro-Optimization Strategy

After profiling the EventDetailScreen, two key micro-optimizations were implemented to address performance degradation and memory instability. These optimizations align with the guidelines and performance bug categories defined in the course material, particularly focusing on avoiding expensive operations in the main UI thread and limiting unnecessary object creation.

**Micro-Optimization 1: Image Precaching Before Navigation**

**Type:** Micro-optimization #9 – Avoid Overdrawing and Heavy Rendering on Entry

The first optimization involved implementing precacheImage() before navigating to the EventDetailScreen. In the original implementation, the event’s main image was decoded and rendered immediately upon entering the screen. This caused a rendering delay and multiple jank frames, as observed in the profiling session.
By moving this image loading task out of the screen's initial build phase, and instead fetching it in advance while the user was still on the previous screen (e.g., Home, Map, or Search), the application could complete heavy image processing during idle time. This approach led to smoother navigation transitions and a more responsive initial frame draw.
This strategy directly follows Micro-optimization #9 in the course: “Avoid heavy bitmap decoding in onDraw or build methods. Use precaching to reduce jank.”

**Micro-Optimization 2: Moving Skill Fetching Outside the Build Method**

**Type:** Micro-optimization #1 – Avoid Creating Unnecessary Objects

The second optimization targeted the use of a FutureBuilder for skills inside the screen’s build() method. Each time the widget rebuilt—either due to state changes or internal Flutter operations—the FutureBuilder re-executed the call to _skillController.getSkillsByIds(...), leading to unnecessary recomputation and object re-creation.
This was resolved by refactoring the logic: the skills are now fetched a single time during the event loading process (_loadOfflineData()), and the result is stored in a local list variable via setState(). This data is then rendered using a standard Text widget. The Future is no longer evaluated during every build cycle, which reduces memory allocations and improves stability.
This corresponds to Micro-optimization #1 from the course content: “Move out object creation and heavy calls from build/render cycle.”

**Before Optimization**

This section presents the original implementation of the key parts of EventDetailScreen that were optimized. These examples illustrate where the performance and memory inefficiencies originated.

- Asynchronous Skill Fetching Inside build()

In the original version of the screen, the required skills for an event were fetched using a FutureBuilder directly inside the build() method:

![image](https://github.com/user-attachments/assets/6161d546-bbc6-48de-ade0-6a05f6937381)

This approach caused the future to be re-evaluated every time the screen rebuilt—whether due to a state change, connection switch, or internal widget update. As a result, this led to frequent object recreation and pressure on the memory management system, which was confirmed by increased GC activity in the profiler.

- Image Rendering Without Precaching

Navigation to EventDetailScreen was previously done without any image precaching. This meant that the event image had to be decoded and rendered as part of the initial build process, blocking the UI thread and causing visible jank.

![image](https://github.com/user-attachments/assets/cec87628-7787-4ada-b4d4-8caf04503020)
Note: This applies for: categoriesfilter_view, map_view, myevents_view, searchevent_view, home_view.

This direct navigation didn’t allow time for Flutter to prepare the image ahead of time. As a result, the profiler captured frame delays and inconsistent rendering times during screen entry.

These micro-optimizations were made in response to the real performance issues identified during profiling and serve to improve user-perceived responsiveness and app maintainability. The next section will present profiling results after applying these changes.

**After Optimization** 

After implementing the proposed micro-optimizations, the code structure of the EventDetailScreen was significantly improved. The following examples illustrate how the logic was refactored to enhance rendering performance and memory efficiency.

**Optimized Navigation with Image Precaching**
Before optimization, the event image was loaded and rendered for the first time when the EventDetailScreen was built. This caused visible jank due to the image being decoded and painted in real time, blocking the main UI thread during navigation.

To address this, the image is now precached using precacheImage() right before the navigation takes place. This allows Flutter to download and decode the image while the user is still on the previous screen, making the transition to the detail screen smoother and more responsive.

![image](https://github.com/user-attachments/assets/6e4d111c-1595-4902-bf1c-4e8fc2e81035)

The image is now precached before navigation, reducing rendering delay and improving first frame performance when entering the detail screen.

**Optimized Skills Fetching with Persistent Future**
Instead of placing the call to _skillController.getSkillsByIds(...) directly inside the build() method, it was assigned once to a local state variable named _skillsFuture. This assignment occurs inside the _loadOfflineData() function and is wrapped in a setState() to trigger a rebuild. The FutureBuilder now references _skillsFuture, avoiding recomputation on every build.  
                                                                                                                 
![image](https://github.com/user-attachments/assets/3e8843b1-fcc2-42d5-a811-d40d22d74328)
![image](https://github.com/user-attachments/assets/6cb84d99-a1e8-4a00-9df4-26afd6c0d92a)
![image](https://github.com/user-attachments/assets/6008059a-61f0-4ed5-9211-1c73ae576388)

Instead of creating the future inside build(), the future is now assigned once and reused, preventing recomputation and reducing memory pressure.

### 4. Profiling After Optimization

**4.1 Performance – Flutter Frames**

![Imagen de WhatsApp 2025-05-23 a las 20 44 48_b5023541](https://github.com/user-attachments/assets/233fb8ec-257f-4c70-bc21-b7ff4fb88c63)

After implementing the optimizations, the frame rendering performance of EventDetailScreen significantly improved. The Flutter DevTools performance chart shows a reduction in jank frames, with only two minor orange spikes compared to the four detected before. The UI frame times are flatter, and the raster thread load is lower and more consistent, indicating a smoother rendering pipeline. The average FPS increased from 45 to approximately 56, which translates to a visibly better user experience during screen transitions. This improvement confirms that moving heavy rendering work (like image decoding) out of the initial build phase and avoiding recomputation of asynchronous tasks has a direct, measurable impact on frame stability.


**4.2 Memory Usage**

![Imagen de WhatsApp 2025-05-23 a las 20 45 54_a9184a8e](https://github.com/user-attachments/assets/904774d6-5d34-4365-bdc7-dd999d3818a6)

In terms of memory, the after-optimization profile also shows clear benefits. The number of GC (Garbage Collection) events was reduced, and the Dart/Flutter memory usage line is smoother and more stable than before. The allocation pattern no longer fluctuates as intensely, suggesting fewer unnecessary object instantiations and better memory reuse. The overall memory footprint is also slightly lower, and no memory leaks or accumulation trends were observed. These results support the effectiveness of avoiding repeated future creation and limiting widget rebuilding, both of which help reduce memory churn during runtime.

Together, these results confirm that the micro-optimizations improved not only frame performance but also memory efficiency, giving a better experience and making the MyEvents view more scalable.


# **3. Business Questions**

##  **Sprint 2**

### **Type 2**

* Which event category does a user like the most?

**Type 2 Justification:** Understanding a user's preferred event category allows the app to provide personalized recommendations, ensuring that users receive event suggestions that align with their interests. This enhances user engagement by making the event discovery process more relevant and intuitive. Additionally, improving event relevance increases participation rates and helps event organizers reach the right audience. By leveraging this data, the app can refine its recommendation algorithms, creating a more seamless and engaging user experience.

### **Type 4**

* What skills are most frequently associated with the highest-attended events?

**Type 4 Justification:** Identifying which skills are linked to the most popular events provides valuable insights into current learning trends and professional interests. This information can be leveraged by universities, employers, and training institutions to align their offerings with industry demands, develop targeted programs, and explore partnership or sponsorship opportunities. Understanding these trends also helps position the app as a key resource for skill development.

* What event categories generate the highest user engagement?

**Type 4 Justification:** Understanding which event categories drive the most participation helps identify potential sponsorship and funding opportunities. Organizations looking to support skill-building initiatives can use this data to align their contributions with high-impact events, benefiting both sponsors and users. This insight enables the platform to strategically position events for monetization while enhancing educational and networking opportunities.

* What is the percentage of users that attend events they register for?

**Type 4 Justification:** This metric helps measure the conversion rate between registration and attendance, which is key to evaluating users' real commitment to events. A high attendance rate can be an indicator of success, attracting sponsors and institutions interested in impactful events. If the rate is low, it may suggest opportunities to improve reminders, incentives, or features that encourage actual participation.

* What is the average price of the most-attended events?

**Type 4 Justification:** Understanding the relationship between event pricing and attendance helps identify optimal price points that maximize participation without compromising revenue. This insight is valuable for event organizers, educational institutions, and sponsors seeking to promote high-impact activities. Additionally, it can support the development of dynamic pricing strategies and freemium/premium models within the platform, enhancing both accessibility and profitability.

* What categories are associated with the highest number of created events?

**Type 4 Justification:** Understanding which event categories generate the most activity provides actionable insights into user interests and market demand. This data can be monetized by partnering with organizations that specialize in those categories, promoting relevant third-party content, or tailoring in-app recommendations and sponsored events. It also positions the platform as a data-driven partner for institutions seeking to align with user behavior and capitalize on high-engagement topics.

##  **Sprint 3**

### **Type 1**

#### BQ: What is the average loading time of each screen?
**Type 1 Justification:** Measuring the average loading time of each screen is critical for understanding the technical performance and perceived responsiveness of the app.

This metric is essential for:
- Identifying performance bottlenecks that directly affect user satisfaction
- Prioritizing optimization efforts based on real loading time data rather than assumptions
- Establishing performance baselines and setting measurable improvement goals
- Diagnosing potential network, rendering, or backend issues affecting specific flows

Consistent tracking enables:
- Early detection of regressions after new releases
- Benchmarking against industry standards for app responsiveness
- Data-driven justification for technical debt payoff or architectural improvements

Ultimately, knowing the average loading times ensures that the app meets users' expectations for speed and fluidity, enhancing retention and overall experience.

### **Type 3**

#### BQ: How many times does a user interact with the map screen?

**Type 3 Justification:** Tracking how often users interact with the Map Screen gives valuable insights into the real-world importance of geospatial discovery and event browsing within the app.

This metric is essential for:
- Understanding if the map-based interface is an intuitive and preferred exploration method
- Evaluating the return on investment of map-related features and updates
- Identifying patterns of usage tied to geographical preferences or event density
- Assessing whether additional map-centric functionalities (e.g., filtering by radius, clustering events) would improve engagement

Consistent interaction signals:
- A strong indication that visual/event-based exploration is a core user behavior
- Opportunities to refine UI/UX for smoother navigation, faster loading, and better information density
- Justification for investing in offline maps, smarter location services, or heatmaps for event concentration

Ultimately, knowing how often the map screen is used helps ensure development focus aligns with user preferences, enhancing both usability and strategic feature planning.


#### BQ: How many times does a user interact with the search events feature?

**Type 3 Justification:** Measuring how often users interact with the Search Events feature provides direct insight into its real-world relevance and utility within the app. 

This metric is essential for:
- Evaluating the core usage frequency of a key discovery feature
- Understanding whether event discovery is a primary behavior or an occasional task
- Identifying opportunities to improve search UX, filter usability, or event availability

Consistent interaction signals:
- A high-value user pathway that supports overall engagement
- Justification for investing in offline support, personalization, or performance optimization
- The potential for introducing predictive search, recommendations, or retargeting strategies

Ultimately, knowing how often this feature is used helps align development resources with actual user behavior, improving both the product and the user experience.

#### BQ: Which are the most used features on the Home view?

**Type 3 Justification:** Measuring which features are most used on the Home view provides direct insight into what users value and rely on most when they open the app.

This information is essential for:

- Prioritizing development and design resources toward features that drive the most engagement.
- Understanding whether the Home view is serving its intended purpose as a central hub for user activity.
- Identifying underutilized features that may need redesign, better placement, or potential removal.
- Revealing opportunities to enhance the user journey by streamlining access to high-traffic features or surfacing them more prominently.

Consistent interaction signals:
- Clear evidence of user preferences and navigation patterns, supporting data-driven decisions.
- Justification for investing in improvements, such as UI/UX enhancements, performance optimization, or new integrations for the most popular features.
- The ability to spot trends over time, such as emerging user needs or shifts in engagement, which can inform future product strategy.
- A foundation for introducing advanced capabilities, like personalized Home layouts or targeted onboarding, based on actual usage.


#### BQ: How many times was the chatbot accessed?

**Type 3 Justification:** Tracking how many times users access the chatbot via the dedicated button on the Home screen provides direct insight into how visible and useful this feature is within the main user flow. Since the Home screen serves as a central hub for navigation, analyzing chatbot access from this entry point helps evaluate its relevance and discoverability.

This information is essential for:

- Assessing whether the chatbot button is well-placed and intuitive, or if it needs visual enhancement or repositioning.
- Determining how effectively users identify the chatbot as a support or event discovery tool.
- Informing decisions on feature promotion, such as highlighting the chatbot during onboarding or in empty states.
- Prioritizing design or logic updates to make the chatbot more engaging and accessible if interaction is low.

Consistent interaction signals:

- Provides evidence of user demand for quick help or recommendations from the main screen.
- Supports UX decisions such as adding contextual prompts, improving button prominence, or integrating the chatbot into more flows.
- Establishes a baseline for usage trends, which can inform future personalization, like suggesting chatbot help when users appear stuck or inactive.

#### BQ: How many times was the Event Detail screen accessed per event?

**Type 3 Justification:** Tracking how many times users access the Event Detail screen for each event provides direct insight into the engagement and visibility of this newly designed feature. Since the Event Detail screen was recently redesigned and enhanced to offer richer information (such as start/end dates, location, skills required, speaker profile, and dynamic booking capabilities), measuring access frequency helps evaluate whether the improvements are effectively driving user interest and exploration.

This information is essential for:

- Assessing the adoption of the updated Event Detail screen after its new design was deployed.
- Identifying which events generate the most interest, allowing better curation and promotion strategies based on user engagement.
- Determining if additional enhancements (such as better linking from other screens, banners, or callouts) are needed to guide users towards detailed event information.
- Supporting decisions on future improvements to event-related flows (e.g., adding related events suggestions or quick registration prompts directly from the Detail screen).

Consistent tracking signals:

- Provides evidence that users are valuing the richer event information (or conversely, that some events might require better promotion or descriptions).
- Supports UX improvements to further optimize the Event Detail screen, ensuring it remains a critical step in the event discovery and booking funnel.
- Establishes a baseline for analyzing future trends, such as evaluating if the addition of new features (e.g., event ratings, host profiles, recommendations) could increase or decrease event engagement over time.

### **Type 4**

#### BQ: What are the most in-demand categories among users in the app when creating an event at GrowHub?

**Type 4 Justification:** Identifying the most popular skills allows the platform to align its event offerings with the actual interests and learning goals of its user base. 

This insight is crucial for:
- Designing **personalized recommendations**
- Promoting **relevant, high-engagement events**
- Attracting **sponsors or institutional partners** focused on workforce development

Focusing on these high-demand skills enables:
- **Better monetization strategies**
- Stronger positioning of the app as a **professional and personal development tool**
- Increased **user satisfaction** and **long-term retention**

Ultimately, this aligns user needs with business growth opportunities.



## **Sprint 4**

### **Type 1**

#### BQ: What is the average memory consumption per user session?

**Type 1 Justification:** Monitoring the average memory footprint of each session is vital for ensuring the app runs smoothly across devices with varying resource constraints.

This metric is essential for:

* Detecting memory leaks or inefficient data caching that can degrade performance over time
* Ensuring the app remains within acceptable bounds on low-RAM devices
* Prioritizing refactoring efforts in modules that consume excessive memory
* Establishing baselines to gauge the impact of new features on overall resource usage

Consistent tracking enables:

* Early warning of regressions introduced by library updates or code changes
* Correlating spikes in memory usage with specific user flows or screens
* Data-driven decisions on garbage-collection tuning or object-pooling strategies
* Benchmarking against industry norms for mobile app memory efficiency

Ultimately, understanding session-level memory consumption ensures GrowHub delivers a stable experience for all users—preventing slowdowns, crashes, and negative reviews caused by resource exhaustion.


### **Type 2**

#### BQ: What is the most common headline and interest among the attendees of events a user usually joins?

**Type 2 Justification:** Understanding the most common headline and interest among attendees of events a user frequently joins allows the app to present tailored messaging like: "You usually attend events with professionals focused on '${headline}' and interested in '${interest}'." This helps users better understand the kind of communities they are engaging with, supports informed decisions about future event participation, and encourages deeper connections with like-minded individuals. By surfacing these insights, the app creates a more personalized and reflective experience, increasing user satisfaction and reinforcing their sense of belonging within the event ecosystem.

### **Type 3**

#### BQ: How many times is the attendee feature accessed from the Event Detail screen and after a successful event registration?

**Type 3 Justification:** This question is classified as Type 3 because it focuses on analyzing user interaction with a specific feature to guide decisions on modifying, updating, or improving it.

By tracking how often users access the attendee list (either out of curiosity in the Event Detail view or immediately after registering for an event), the development team can evaluate:

  - Whether the attendee feature is relevant and visible enough.

  - If its usage justifies design or placement changes (e.g., making it more prominent).

  - If users expect additional functionality within that feature (e.g., attendee profiles, filters, messaging).

  - Whether it should be integrated more tightly into the post-registration flow.

Insights from this question can directly support UX adjustments, feature redesign, or event experience enhancements, aligning the app more closely with user expectations.

#### BQ: How often do users access the Followers and Following views?

**Type 3 Justification:** This question is classified as Type 3 because it focuses on analyzing user interaction with a specific feature to guide decisions around **feature visibility, design improvements, and social engagement strategy**.

Tracking how often users access the Followers and Following views offers key insights into the relevance and usability of GrowHub’s social connection layer. This metric is essential for:

- Understanding if users are **actively engaging** with their networks or if the feature is being overlooked.  
- Evaluating whether the **current placement and visibility** of the Followers/Following tabs are intuitive and effective.  
- Identifying the need for **enhanced features** (e.g., mutual connections, filters, suggested follows) to drive deeper interaction.  
- Assessing how this feature supports **network-building goals**, such as follow-backs, profile views, or future collaborations.  

**Consistent engagement signals:**

- That relationship-building is meaningful to users and supports GrowHub’s core value of professional development.  
- Opportunities to refine the UI, improve discovery through social pathways, or integrate recommendations.  
- Justification for adding analytics, engagement nudges, or messaging prompts*tied to user connections.  

Ultimately, understanding usage of the Followers and Following views helps ensure that social features evolve with user behavior, maximizing both engagement and strategic product direction.


### **Type 4**

#### BQ: How many clicks are made on the Event Detail screen per event category?

**Type 4 Justification:** This question is classified as a Type 4 business question because it aims to extract insights that can generate external business value. Specifically, it provides a way to quantify user engagement by category, which can be offered to external actors such as event organizers, academic units, or sponsors.

By knowing how many times users click on the Event Detail screen for each event category, the platform can identify which categories generate more interest or visibility. This insight can be monetized by:
- Offering premium visibility to high-performing categories.
- Helping sponsors or university departments understand audience preferences.
- Providing strategic recommendations to partners on which types of events to promote or replicate.

This question does not serve internal performance monitoring or operational decisions alone—it has value outside the platform, hence its classification as Type 4.

### **Type 5**

#### BQ: What are the most in-demand (clicked) skills among users in the app when creating an account at GrowHub?

**Type 5 Justification:** Identifying the most popular skills allows the platform to align its event offerings with the actual interests and learning goals of its user base. 

This insight is crucial for:
- Designing **personalized recommendations**
- Promoting **relevant, high-engagement events**
- Attracting **sponsors or institutional partners** focused on workforce development

Focusing on these high-demand skills enables:
- **Better monetization strategies**
- Stronger positioning of the app as a **professional and personal development tool**
- Increased **user satisfaction** and **long-term retention**

Ultimately, this aligns user needs with business growth opportunities.

---

# **4. Eventual Connectivity Strategies**
## ECS1 - Offline Event Creation and Synchronization

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS1 - Offline Event Creation and Synchronization |
| **Event Description** | When the user is offline and attempts to create an event, the app stores the event locally using SharedPreferences. Once internet connectivity is restored, the app automatically synchronizes the stored events with the Firebase Firestore backend. |
| **System Response** | **Data Capture**: The app captures all event data filled by the user, including name, cost, category, description, timestamps, and selected skills. <br><br> **Offline Storage**: Data is serialized using Gson and stored locally in JSON format inside SharedPreferences through the `OfflineEventManager` class. <br><br> **Data Synchronization**: On network restoration, `OfflineEventManager` triggers synchronization of all pending events using the method `tryUploadAllOfflineEvents()`. Each event is sent to Firebase Firestore via the `CreateEventRepository`. Successfully uploaded events are removed from local storage to prevent duplication. |
| **Possible Antipatterns** | - **Stale Data Risk**: Users may forget to reconnect, delaying synchronization and leaving data stuck locally.<br> - **Storage Bloat**: Too many unsynced events may exceed storage limits.<br> - **Network Blind Spot**: If reconnection is missed, sync won’t trigger.<br> - **Conflict Risk**: Local edits post-save may conflict with server version unless resolved. |
| **Caching and Retrieving Strategy** | **Caching**: Events are cached as `OfflineEvent` objects in JSON format using `SharedPreferences` (`offline_events_prefs`).<br>Each offline form submission appends to the local list.<br><br> **Retrieving**: On app start or resume, the app checks connectivity using `NetworkUtils.isNetworkAvailable()`. If online, it attempts to upload cached events immediately. |
| **Storage Type** | **Local Storage**: `SharedPreferences` using Gson (key: `offline_events_prefs`).<br> **Remote Storage**: Firebase Firestore (collections: `events`, `locations`, `categories`). |
| **Stored Data Type** | **Event Data**:<br> - Title<br> - Cost<br> - Category (as Firestore reference)<br> - Description<br> - Start & End Timestamps<br> - Location info (city, university flag, address)<br> - Skills (up to 3)<br> - Optional image URL<br><br> **Location Metadata**:<br> - City<br> - University Boolean<br> - Address |
| **Justification** | Providing offline event creation supports continuous user engagement in low-connectivity scenarios such as campus basements or travel. Local saving ensures user actions aren't lost. Syncing once connected ensures data consistency, aligns with real-world use cases, and meets business goals of increased event creation and user trust. |

## ECS2 - Partial Offline Registration Continuity via In-Memory Caching

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS2 - Partial Offline Registration Continuity via In-Memory Caching |
| **Event Description** | When a user starts filling out the registration form, the app caches the data in memory using an LRU cache (`RegistrationCache`). This allows the app to preserve the data temporarily if the user navigates away or the screen is recomposed. Final submission (Firebase Authentication and Firestore registration) only proceeds if internet is available. |
| **System Response** | **Caching:** <br> - Every update to the form (`name`, `email`, `role`, `password`, etc.) is stored in memory via `updateRegistrationData(...)` in the `AuthViewModel`, which uses `RegistrationCache.put("draft", state)`. <br><br> **Restoring:** <br> - On screen re-entry (`RegisterScreen`), `viewModel.startFreshRegistration()` is called. If the app process is still alive, the form is restored from memory via `RegistrationCache.get("draft")`. <br><br> **Validation and Submission:** <br> - When the user submits, internet connectivity is checked using `NetworkUtils.isNetworkAvailable(...)`. If offline, a message is shown and the submission is aborted. |
| **Possible Antipatterns** | - **Data Loss on App Kill**: Since the cache is only in memory (not persistent), data is lost if the app is removed from memory. <br> - **False Continuity**: Users may expect the app to resume registration after closing it completely, which isn’t supported. <br> - **Overhead**: Updating the cache on every field change adds minimal overhead but is still non-trivial. |
| **Caching and Retrieving Strategy** | **Caching:** <br> - The form state is saved in memory using a lightweight `LruCache` object with key `"draft"`. <br><br> **Retrieving:** <br> - When reopening the registration screen or resuming the flow, the cache is checked and pre-filled if available. |
| **Storage Type** | **Local Cache (Volatile):** <br> - In-memory `LruCache` (`RegistrationCache.kt`) for temporary form data storage. <br><br> **Remote:** <br> - Firebase Authentication and Firestore for final user creation and data storage. |
| **Stored Data Type** | - Full `AuthUiState` object containing:<br> - Name <br> - Email <br> - Password and Confirm Password <br> - User Role <br> - Remember Me toggle <br> - Any error/loading states during form interaction |
| **Justification** | This approach allows a smoother registration experience by preventing user frustration due to accidental navigation, screen recomposition, or minor app interruptions. It’s a strategic compromise between no offline support and full persistence. Although the user must be online to finalize registration, caching form progress improves usability and reduces drop-off rates, aligning with best UX practices. It also demonstrates an understanding of how to decouple UI logic from remote services to increase app resilience. |

## ECS3 - Connectivity Validation in Interest Selection (Tactical ECS Defense)

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS3 - Connectivity Validation in Interest Selection (Tactical ECS Defense) |
| **Event Description** | During the final step of user registration, users are asked to select their interests (skills). The selection is cached temporarily, and the final registration request (sent to Firebase) is conditioned upon internet connectivity. |
| **System Response** | **Interest Selection:** <br> - Users can interactively select skills which are held in memory via `mutableStateListOf`. <br><br> **Connectivity Validation (Defensive ECS):** <br> - When the user taps "CONTINUE", the app checks connectivity using `NetworkUtils.isNetworkAvailable(context)`. <br> - If offline, the app **displays a Toast**: "Please check your internet connection." <br> - If online, it proceeds to call `viewModel.finalizeUserRegistration(...)`, storing user skills and completing registration in Firebase. <br> - The registration cache (`RegistrationCache`) temporarily stores the selected skill IDs as `"selectedSkills"`. |
| **Possible Antipatterns** | - **No Visual Disablement**: The button remains enabled even when offline, which could confuse users. <br> - **Transient Feedback**: Using only a Toast may result in users missing the connectivity warning. <br> - **No Offline Queueing**: Skill selection is cached but not submitted or queued for later if the network is unavailable. |
| **Caching and Retrieving Strategy** | **Caching:** <br> - Selected skill IDs are stored in `RegistrationCache` under `"selectedSkills"` before submission. <br><br> **Retrieving:** <br> - `finalizeUserRegistration()` reads both the form data (`"draft"`) and selected skills (`"selectedSkills"`) to send to Firestore. |
| **Storage Type** | **Local (Volatile):** <br> - `RegistrationCache` (in-memory LRU cache) is used for temporary data only during the session. <br><br> **Remote:** <br> - Firebase Authentication and Firestore are used for account and skill persistence. |
| **Stored Data Type** | - List of selected skills (IDs) <br> - Auth form data (name, email, password, role) from `AuthUiState` <br> - Registration result persisted only if connected |
| **Justification** | This implementation employs a **defensive ECS strategy**, where critical operations (user creation and skill assignment) are blocked if no network is detected, protecting backend integrity. While not fully offline-capable, it improves UX by providing immediate feedback and preserving selections temporarily. This tactic ensures only valid, connected submissions reach Firebase while maintaining session continuity, aligning with real-world connectivity challenges in mobile environments. |

## ECS4 - Offline User Profile Caching and Placeholder Handling (Kotlin)

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS4 - Offline User Profile Caching and Placeholder Handling |
| **Event Description** | The app caches the user’s profile information using an in-memory Least Recently Used (LRU) cache to support offline access. If the user goes offline, their most recent profile data remains accessible, and a placeholder is shown if the app detects no connection. |
| **System Response** | **Data Capture**: The app captures profile information such as name, username, profile image URL, interests, and skills. <br><br> **Offline Storage**: Data is stored using an LRU cache that holds recently accessed profiles. <br><br> **Placeholder Display**: When the app detects a lack of connectivity, it shows a placeholder UI indicating offline mode. |
| **Possible Antipatterns** | - **Volatile Cache**: LRU cache doesn’t persist across restarts.<br> - **Stale Data**: Data may become outdated if not refreshed when online.<br> - **No Persistence**: No long-term storage if app is killed. |
| **Caching and Retrieving Strategy** | **Caching**: Recent user profile views are cached in memory using an LRU cache implementation.<br><br> **Retrieving**: When offline, the most recent data from the cache is used. When online, the app fetches fresh data from Firebase and updates the cache. |
| **Storage Type** | **Local Storage**: In-memory LRU cache.<br> **Remote Storage**: Firebase Firestore (`profiles` collection). |
| **Stored Data Type** | - Full Name<br> - Profile Picture URL<br> - Followers and Following<br> - Interests<br> - Bio (if present) |
| **Justification** | Users expect their profile to be available even offline. Using an LRU cache allows for fast access without excessive memory usage. Offline placeholders improve the user experience and signal connectivity status. |

## ECS5 - Offline User Profile Caching and Placeholder Handling (Flutter)
| Attribute | Details |
|-----------|-----------------|
| **Id connectivity scenario** | ECS5 – Offline Access to User Profile with Hive and Image Caching |
| **Event description** | The user opens the "Profile" screen while being offline. The app must display the user's stored profile information (name, headline, description, followers/following) and the profile picture if it was cached previously. If the profile picture was never cached, a default placeholder should be shown. |
| **System response** | - The app retrieves the profile text data from Hive (Flutter Local Storage) to display name, headline, followers/following count, and description.<br> - For the profile picture, the app uses `cached_network_image` to load it from cache if available.<br> - If the image was not previously downloaded and cached, the app shows a default profile picture placeholder.<br> - When online connectivity is recovered, if the user manually refreshes, the latest profile information and image are fetched from the server. |
| **Possible Antipatterns** | - **Stale Profile Information** (related to **4. Lost Content**) <br> - **Missing Profile Picture** (related to **4.4. Blank Image**) <br> - **No Notification about Data Outdated** (related to **5.2. Non-Existent Notification of Download Failure**) |
| **Caching + Retrieving strategy** | Cache falling back to network – the app first tries to load from cache and, if online, refreshes data automatically or manually. |
| **Storage Type** | - Textual Profile Data: Hive (Flutter Local Storage) <br> - Profile Picture: Cache Manager via `cached_network_image` |
| **Stored data type** | - Full Name – String <br> - Headline – String <br> - Followers and Following – int <br> - Description (Bio) – String <br> - Profile Picture URL – cached image |
| **Justification** | Users expect their profile information to be accessible at all times, even when offline. Storing textual data persistently with Hive and caching profile images allows the app to provide a seamless and reliable experience. Using a "cache falling back to network" strategy ensures that the user can always view basic profile data, while the app refreshes with the latest server information when connectivity is restored. This approach prevents missing content, enhances usability, and minimizes frustration during offline use. |



## ECS6 - SearchEvents Offline Access and Placeholder Feedback

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS6 - SearchEvents Offline Access and Placeholder Feedback |
| **Event Description** | The app caches a small subset (5) of events locally to allow basic browsing even when offline. If the app detects no internet connection, a visual placeholder notifies the user of the offline state. |
| **System Response** | **Data Capture**: When online, the first 5 events are fetched and stored locally. <br><br> **Offline Storage**: Events are stored using Room (in Kotlin app) and using Hive (in Flutter app) in JSON format. <br><br> **Placeholder Display**: A "no connection" message with an icon appears when the user is offline. |
| **Possible Antipatterns** | - **Limited Context**: Only 5 events may not be enough for real discovery.<br> - **Sync Delay**: Events may not update quickly when network returns.<br> - **Storage Duplication**: Possible data overlap without deduplication strategy. |
| **Caching and Retrieving Strategy** | **Caching**: The first 5 events retrieved from Firebase are cached locally using Room (in Kotlin app) and using Hive (in Flutter app). <br><br> **Retrieving**: On app load, if offline, the cached events are displayed. A connectivity check determines whether to show local or live data. |
| **Storage Type** | **Local Storage**: Room database (in Kotlin app) and Hive database (in Flutter app).<br> **Remote Storage**: Firebase Firestore (`events` collection). |
| **Stored Data Type** | - Event ID<br> - Title<br> - Description<br> - Location<br> - Start & End Dates<br> - Category<br> - Image URL<br> - Attendees<br> - Creator<br> - Skills<br> - Users Registered |
| **Justification** | Enables browsing in areas with limited connectivity and improves user trust. Ensures users always see something, even without a network, and encourages continued app usage. |

## ECS7 - MyEvents Offline Synchronization and Placeholder Feedback

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS7 - MyEvents Offline Synchronization and Placeholder Feedback |
| **Event Description** | The app stores all user-associated events (created by me, upcoming, previous) in local storage to support offline access. A placeholder is shown when no internet connection is detected. |
| **System Response** | **Data Capture**: All event data associated with the user is captured when online. <br><br> **Offline Storage**: Events are stored using Room (in Kotlin app) and using Hive (in Flutter app). <br><br> **Placeholder Display**: A UI placeholder appears when offline, informing the user about the connection issue. |
| **Possible Antipatterns** | - **Sync Lag**: Risk of inconsistency if local data isn’t updated on time.<br> - **Storage Overhead**: Too many events stored without pruning.<br> - **Data Conflicts**: User edits while offline may conflict with updates on Firestore. |
| **Caching and Retrieving Strategy** | **Caching**: Events are saved to Room (in Kotlin app) and to Hive (in Flutter app) as categorized lists (created by me, upcoming, previous).<br><br> **Retrieving**: On launch, if offline, the cached events are shown. When online, the app syncs with Firestore. |
| **Storage Type** | **Local Storage**: Room database.<br> **Remote Storage**: Firebase Firestore (`events`, `users`). |
| **Stored Data Type** | - Event ID<br> - Title<br> - Description<br> - Location<br> - Start & End Dates<br> - Category<br> - Image URL<br> - Attendees<br> - Creator<br> - Skills<br> - Users Registered |
| **Justification** | Offline support for all user-associated events allows consistent experience. Essential for tracking participation and managing events without disruption due to connectivity issues. |

## ECS8 - Chatbot Offline Indicator and Input Blocking

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS8 - Chatbot Offline Indicator and Input Blocking |
| **Event Description** | The chatbot includes a status light indicating online (green) or offline (red) status. When offline, the input field is disabled, and a placeholder is shown, preventing users from sending messages. |
| **System Response** | **Indicator Light**: A colored dot or icon shows current connection state. <br><br> **Text Input Blocking**: If offline, the message input field is disabled. <br><br> **Placeholder Display**: A friendly message and icon appear, informing the user that chatbot services are temporarily unavailable. |
| **Possible Antipatterns** | - **Overblocking**: Users may expect cached answers or retry mechanisms.<br> - **UX Confusion**: Lack of explanation about offline mode may frustrate users.<br> - **Status Lag**: Delayed or incorrect status if connection checks are infrequent. |
| **Caching and Retrieving Strategy** | **Caching**: No message caching; interaction is fully blocked when offline.<br><br> **Retrieving**: Online status is verified in real-time before enabling input. |
| **Storage Type** | **Local Storage**: None required for input; status logic is in-memory.<br> **Remote Storage**: Gemini API / Chat backend. |
| **Stored Data Type** | - Connection status<br> - User input (only when online)<br> - Placeholder text (localized) |
| **Justification** | A clear, visual indicator prevents frustration and helps users understand why they cannot interact with the chatbot. Blocking input when offline reduces errors and aligns with technical constraints of real-time AI services. |


## ECS9 - Home Offline/Online Adaptive UI and Data Handling
| Attribute                  | Details                                                                                                                                                                                                                                                                                                                                                 |
|----------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| **Title/ID**               | ECS9 - Home Offline/Online Adaptive UI and Data Handling                                                                                                                                                                                                                                                        |
| **Description**            | The Home view adapts its content and features in real time based on connectivity. When online, it fetches and displays live events, categories, and recommendations. When offline, it loads cached/local data and disables or modifies features that require internet. A colored banner at the bottom of the screen, along with friendly messages, informs the user of the current connection status and mode. |
| **System Response**        | **Connection Banner:** A colored banner appears at the bottom of the Home screen—green for online, red for offline—clearly indicating the current connection status.<br>**Data Source Switching:** Event lists, categories, and recommendations use online streams when connected, and local streams when offline.<br>**Feature Blocking:** Search and other online-only features are disabled or show a placeholder when offline.<br>**Placeholder Display:** Friendly messages or icons inform the user when a feature is unavailable offline. |
| **Possible Antipatterns**  | - **Overblocking:** Disabling too many features may frustrate users.<br>- **UX Confusion:** Lack of clear explanation about offline mode may confuse users.<br>- **Status Lag:** Delayed or incorrect status if connectivity checks are not frequent.<br>- **Silent Failures:** Features may appear to work but fail silently if not properly disabled. |
| **Caching and Retrieving Strategy** | **Caching:** Events, categories, and recommendations are cached locally for offline access.<br>**Retrieving:** Online status is checked in real time (using `connectivity_plus`) before enabling online features. When offline, the app automatically switches to local data sources and disables or modifies online-only features. |
| **Storage Type**           | **Local Storage:** Used for caching events, categories, and user preferences.<br>**Remote Storage:** Used for live event data and recommendations when online.                                                                                                                                                   |
| **Stored Data Type**       | - Connection status (in-memory, via `isConnected`)<br>- Cached events, categories, recommendations (local storage)<br>- User preferences (local storage)<br>- Placeholder text (localized, in-app)                                                                                           |
| **Justification**          | A clear, adaptive UI prevents user frustration and sets correct expectations about available features. Switching between online and offline modes in real time ensures the Home view remains useful and informative, even with intermittent connectivity. Visual indicators and friendly messages help users understand the current state and available actions.         |

---


## ECS10 - MapView Offline/Online Adaptive UI and Data Handling 

| Attribute                | Details                                                                                                                                                                                                                                                                                                                                                                                                                                                                                      |
|--------------------------|----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Title/ID                 | ECS10 - MapView Offline/Online Adaptive UI and Data Handling                                                                                                                                                                                                                                                                                                                                                                                           |
| Description              | The MapView adapts its content and features in real time based on connectivity. When online, it displays a live interactive Google Map with all event markers and allows full interaction. When offline, it switches to a static map image of Bogotá and overlays up to 5 cached event markers, disabling map interaction. A colored banner at the bottom of the screen, along with friendly messages, informs the user of the current connection status and mode. |
| System Response          | Connection Banner: A colored banner appears at the bottom of the MapView—green for online, red for offline—clearly indicating the current connection status.  <br>Data Source Switching: Event markers and map display use live data and Google Maps when connected, and cached/local data with a static image when offline.  <br>Feature Blocking: Map interaction (zoom, pan, tap) and live event updates are disabled in offline mode.  <br>Placeholder Display: Friendly messages or icons inform the user when features are unavailable offline (e.g., "Map interaction is disabled while offline."). |
| Possible Antipatterns    | - Overblocking: Disabling too many features may frustrate users.  <br>- UX Confusion: Lack of clear explanation about offline mode may confuse users.  <br>- Status Lag: Delayed or incorrect status if connectivity checks are not frequent.  <br>- Silent Failures: Features may appear to work but fail silently if not properly disabled.                                                                                                                    |
| Caching and Retrieving Strategy | Caching: Event data and the static map image are cached locally for offline access.  <br>Retrieving: Online status is checked in real time (using connectivity_plus) before enabling online features. When offline, the app automatically switches to local data sources and disables or modifies online-only features.                                                                                                                                |
| Storage Type             | Local Storage: Used for caching events and the static map image.  <br>Remote Storage: Used for live event data and Google Maps tiles when online.                                                                                                                                                                                                                                                              |
| Stored Data Type         | - Connection status (in-memory, via isConnected)  <br>- Cached events (local storage)  <br>- Static map image (local storage)  <br>- Placeholder text (localized, in-app)                                                                                                                                                                                                                                    |
| Justification            | A clear, adaptive UI prevents user frustration and sets correct expectations about available features. Switching between online and offline modes in real time ensures the MapView remains useful and informative, even with intermittent connectivity. Visual indicators and friendly messages help users understand the current state and available actions.                                                        |

## ECS11 – Persistent Login with SharedPreferences

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS11 – Persistent Login with SharedPreferences |
| **Event Description** | The user opens the app. If previously logged in, their session should persist without requiring login again, even after app restarts or temporary disconnections. |
| **System Response** | The app checks SharedPreferences for a stored user ID. If found, it navigates directly to the home screen or splash loads the user’s data. |
| **Possible Antipatterns** | - **Security Risk**: No token expiration or encryption may expose session data. <br> - **Data Inconsistency**: If the backend user is deleted, session persists locally. |
| **Caching and Retrieving Strategy** | **Caching**: User ID is saved locally at sign-in using SharedPreferences.setString("user_id", value). <br><br> **Retrieving**: On app start (SplashScreen), the ID is loaded from SharedPreferences to restore session. |
| **Storage Type** | Local Storage using SharedPreferences. |
| **Stored Data Type** | - Key-Value: { "user_id": String } |
| **Justification** | Keeping the session active improves UX by avoiding repeated logins. It ensures app usability in offline mode, allows splash authentication checks, and is fast. |

## ECS12 – Viewing Event Details with Offline Caching and Fallback

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS12 – Viewing Event Details with Offline Caching and Fallback |
| **Event Description** | When the user opens an event detail page, the app fetches all relevant event data: name, cost, description, start/end time, location, category, and creator info (name, headline, thumbnail). |
| **System Response** | The app first checks network status. <br> - If online, it loads event, location, category, and creator data from Firestore and updates UI accordingly. <br> - If offline, it loads all cached values from local storage (Hive). |
| **Possible Antipatterns** | - **UI Mismatch**: If not all event data was cached previously, the screen might show incomplete data (e.g. “Unknown”). <br> - **Redundant Requests**: Duplicate reads if network is unstable. <br> - **Tight Coupling**: Logic split between controller and UI. |
| **Caching and Retrieving Strategy** | **Caching**: During event listing or navigation, the app saves full Event, Profile, Location, and Category objects locally. <br><br> **Retrieving**: On screen load, it selects source based on connectivity: Firestore if online, Hive otherwise. |
| **Storage Type** | Local: Hive (custom boxes per model: events, profiles, locations, categories). |
| **Stored Data Type** | - Event: name, description, cost, image, category ID, location ID, creator ID. <br> - Location: ID, address. <br> - Category: ID, name. <br> - Profile: headline, thumbnail, user_ref.<br> - Creator name: SharedPreferences["{user_id}_username"] |
| **Justification** | Ensures full visibility of event information even offline. The app uses pre-cached metadata to display a seamless view, reducing frustration during network loss. The fallback improves UX and aligns with real-world mobile use cases. |

## ECS13 – Create Event with Offline Draft Saving and Synchronization

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS13 – Create Event with Offline Draft Saving and Synchronization |
| **Event Description** | When a user fills the event creation form but loses connectivity before submitting, the app prevents data loss by saving the filled fields as a draft. Once internet is restored, the app allows users to re-submit the event. |
| **System Response** | On losing connectivity, the form is disabled and a banner is shown (“You are offline”). <br> - The filled data is automatically saved locally in Hive as a JSON string. <br> - When the screen is reopened, the draft is automatically restored into the form fields. <br> - Once internet is restored, the user can submit the event and the draft is deleted. |
| **Possible Antipatterns** | - **Draft Overwrite**: User edits may override old drafts if syncing isn't confirmed. <br> - **Sync Delay**: If the app closes before reconnection, the draft might not be submitted. <br> - **UI Confusion**: Form may show outdated values if not refreshed after sync. |
| **Caching and Retrieving Strategy** | **Caching**: Events are saved in Hive under the key "current_draft" using Event.toJson(). <br><br> **Retrieving**: On screen load, the app checks for "current_draft" and auto-fills the form if present. Users can continue editing or submit. |
| **Storage Type** | - Local: Hive box event_drafts. <br> - Remote: Firebase Firestore (events, locations, skills) upon submission. |
| **Stored Data Type** | - Event Draft: JSON object with all fields <br> - Location: ID, address. <br> - name, description, start_date, end_date, cost, category_id, location_id, skills[], university, address, city. |
| **Justification** | This strategy allows uninterrupted form filling even when the connection is unstable (e.g., traveling, underground campus areas). Draft preservation boosts user confidence and ensures data is not lost due to temporary network issues. |

## ECS14 – Detail Event Access and Booking Button Management during Offline mode

| Attribute | Details |
|-----------|-----------------|
| **Id connectivity scenario** | ECS14 – Detail Event Access and Booking Button Management During Offline Mode |
| **Event description** | While online, the user enters the "Detail Event" screen, where they can view full event information and register by clicking the "Book Event" button. If the user loses connection while viewing the event details, a placeholder is displayed notifying about the loss or restoration of connectivity. Additionally, the "Book Event" button disappears while offline to prevent registration attempts without real-time slot validation, avoiding overbooking or inconsistencies. |
| **System response** | - When the user loses connection, the app immediately displays a visible placeholder message indicating the loss of connectivity.<br> - The "Book Event" button is hidden during offline mode to prevent users from attempting to register without live database synchronization.<br> - When connectivity is restored, the placeholder updates to indicate reconnection, and the "Book Event" button becomes available again.<br> - No local storage or caching mechanisms are involved. |
| **Possible Antipatterns** | - **Unavailable Registration Without Notification** (related to **5.5. Non-Existent Notification of Retry Required**) <br> - **Lost Functionality Without Clear Feedback** (related to **7. Unavailable Functionality after Connection Recovery**) <br> - **Blank State or Misleading Empty View** (related to **4. Lost Content**) |
| **Caching + Retrieving strategy** | No caching strategy applied (network-only strategy in online mode). |
| **Storage Type** | No local storage used. |
| **Stored data type** | No data stored locally. |
| **Justification** | In event registration systems, it is critical to control capacity and prevent overbooking. By disabling the "Book Event" button during offline periods, the app ensures that registrations only happen when real-time seat availability is verifiable. Showing clear placeholders for connection loss and recovery maintains user trust and avoids frustration, while protecting event organizers from logistical issues caused by offline, uncontrolled registrations. |

## ECS15 - Attendees Offline Synchronization and Placeholder Feedback

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS15 - Attendees Offline Synchronization and Placeholder Feedback |
| **Event Description** | The app stores the list of attendees for events the user has created or joined in local storage to support offline access. A placeholder is shown when no internet connection is detected. |
| **System Response** | **Data Capture**: Attendee lists are fetched for each relevant event while online.<br><br>**Offline Storage**: Lists are stored locally using Room (in Kotlin app) and Hive (in Flutter app).<br><br>**Placeholder Display**: A UI placeholder appears when offline, informing the user that attendee information is temporarily unavailable. |
| **Possible Antipatterns** | - **Stale Data**: Attendee list may not reflect recent registrations or removals.<br>- **Storage Overhead**: Unbounded caching of attendee data for many events.<br>- **Sync Conflicts**: Offline edits to attendee status may conflict with remote changes. |
| **Caching and Retrieving Strategy** | **Caching**: Attendee data is saved per event in Room (Kotlin) or Hive (Flutter), linked by event ID.<br><br>**Retrieving**: On screen load, cached attendees are displayed if offline. When online, the app fetches the latest data from Firestore. |
| **Storage Type** | **Local Storage**: Room database.<br>**Remote Storage**: Firebase Firestore (`events`, `attendees`, `users`). |
| **Stored Data Type** | - Event ID<br>- Attendee User ID<br>- Username<br>- Profile Picture URL<br>- Attendance Status<br>- Timestamp |
| **Justification** | Offline access to attendee lists allows organizers and participants to reference participation details regardless of connectivity. It supports better coordination and planning, especially in low-connectivity environments. |

## ECS16 – Select Categories with Offline Draft and Completion Reminder

| Attribute | Details |
|----------|---------|
| **Title/ID** | ECS16 – Select Categories with Offline Draft and Completion Reminder |
| **Event Description** | After sign-up, users are prompted to select up to 5 favorite event categories. If the app detects no internet connection, it allows the selection to be saved as a local draft and disables final submission. The app later reminds users to complete this step when the connection is restored. |
| **System Response** | - If offline, the category list is loaded from local DB (Drift). <br><br> - Selected categories are saved locally in Hive as a draft (pending_favorite_categories). <br><br> - The “Continue” button is disabled and replaced with a message ("You are offline. Your selection will be saved.") <br><br> - When the app detects connectivity again, a notification/dialog prompts the user to complete category selection. <br><br> - If the user completes the process, the draft is deleted after syncing with Firebase. |
| **Possible Antipatterns** | - **Draft Loss** If the draft is not synced and Hive is cleared, preferences are lost. <br> - **Reminder Overlooked:** If the user ignores the reminder, the onboarding step is never completed. <br> - **Duplicate Submit:** If sync is triggered multiple times. |
| **Caching and Retrieving Strategy** | **Caching**: User selections are stored in Hive under key pending_favorite_categories. <br><br> **Retrieving**: On next app launch or reconnect event, the app checks for a pending draft. If found, a banner or dialog invites the user to resume and complete. |
| **Storage Type** | **Local Storage**: Hive box onboarding_drafts. <br> **Remote Storage**: Firebase Firestore (users.favoriteCategories[]). |
| **Stored Data Type** | - Draft: List<String> of category IDs. <br> - Fetched categories: From local Drift table (categories) or from Firebase. |
| **Justification** | This strategy ensures the onboarding process remains robust even when the connection fails after sign-up. Users retain their progress, reducing frustration. It also supports a seamless UX by preserving selections and deferring submission until reconnection. |


# **5. Local Storage Strategies**

## **Android** (Kotlin)

### **Room Database**

The Room Database is an ideal choice for local storage in Android applications, especially when dealing with structured data like events that need to be stored and retrieved efficiently. It simplifies data management while ensuring robust, efficient, and scalable storage solutions.

In our app, Room is used to store event-related data locally, particularly in situations where users might be offline or have intermittent connectivity. This strategy is especially useful for providing a seamless user experience by allowing them to view event information and interact with content without needing an active internet connection. When the user is offline, Room ensures that previously fetched events are still accessible, and when the app goes online, it can easily sync with the Firebase Firestore backend.

Room's integration into our app allows for automatic handling of data persistence and retrieval through simple DAO (Data Access Object) interfaces. This eliminates the need to manually manage low-level database operations while ensuring that the data remains synchronized between the local and remote databases. Room also supports data migration, versioning, and indexing, which adds to its reliability and scalability. Additionally, Room integrates smoothly with other Android components like ViewModels and LiveData, ensuring that UI updates are efficiently handled in response to data changes, thus contributing to a smooth and responsive user experience.

Overall, the Room Database strategy ensures that our app can reliably store and access event data offline, providing consistent performance regardless of the user’s network status, while also making it easy to sync the local database with Firebase when connectivity is restored. This improves both app usability and reliability, offering users a seamless experience whether they are online or offline.

## **Android** (Flutter)

### **Hive**

In the application, Hive is adopted as the primary local storage solution to ensure that users have access to essential data, such as events, even when they are offline. Hive is a lightweight and fast NoSQL database designed specifically for Flutter and Dart applications. Its schema-less nature and efficient performance make it ideal for storing lists of objects and other dynamic data that need to persist across sessions and be available without an internet connection.

The app implements a dedicated local storage repository that encapsulates all interactions with Hive. This repository is responsible for saving events fetched from the backend into the local Hive database and retrieving them when needed. By centralizing this logic, the repository pattern promotes clean code architecture, making it easier to maintain and scale the application.

Whenever the app is online, it fetches the latest events from the remote backend and stores them in Hive through the repository. This ensures that the local database is always up to date with the most recent data. When the app detects that it is offline, it automatically switches to loading events from Hive, allowing users to continue browsing previously loaded events seamlessly. This approach provides a smooth and reliable user experience, regardless of connectivity.

To efficiently manage device storage, the repository also implements a memory management strategy. When the number of stored events in Hive reaches a predefined limit, the repository automatically deletes the oldest events to free up space for new ones. This ensures that the app does not consume excessive storage on the user’s device while still maintaining access to the most relevant and recent event data.

Additionally, the repository can expose streams or reactive data sources from Hive, enabling the UI to update automatically whenever the local data changes. This integration of Hive with a repository pattern not only improves performance and offline capabilities but also keeps the codebase organized and maintainable.

In summary, Hive is used in the app as a robust local storage strategy, managed through a dedicated repository. This ensures that event data is persistently available, supports offline usage, and maintains a responsive and user-friendly interface under all connectivity conditions, while also efficiently managing device storage by removing outdated events as needed.


---

# **6. Cache Strategies**

## **Android** (Kotlin)

### **LRU Cache**

The LRU (Least Recently Used) caching strategy is an excellent choice for managing data, especially in scenarios where memory or local storage is limited. The LRU algorithm prioritizes keeping the most recently accessed data in memory while automatically evicting older, less frequently used data when space is needed. This approach is beneficial because it ensures that the data most likely to be used next is readily available, improving both performance and user experience.

In the context of our app, using LRU caching for offline profile storage allows for the quick retrieval of profile data without overwhelming the device’s local storage. Given that user profiles are central to the app’s functionality and likely to be accessed frequently, LRU ensures that the app remains responsive by keeping this essential information readily available.

Additionally, LRU caching prevents unnecessary resource consumption by limiting the amount of profile data stored at any given time. It strikes a balance between efficient memory usage and fast data access, which is especially important for mobile apps that run on devices with limited storage.

### **Coil**

In the GrowHub project, **Coil** (Coroutine Image Loader) is used to efficiently load and display images from remote URLs within Jetpack Compose UIs. It enables asynchronous image fetching with built-in caching, smooth crossfades, and low memory overhead, which is particularly useful for displaying profile pictures, event banners, and category icons. Coil's integration with Compose through `AsyncImage` ensures declarative, lifecycle-aware image rendering that enhances performance and responsiveness, especially during fast scrolling and recompositions.

## **Android** (Flutter)

### **Cached Network Image**

The application uses a dedicated image caching strategy to optimize performance and resource usage. Images are managed through a custom CacheManager configuration, which is responsible for downloading, storing, and automatically expiring images used throughout the app.

The CacheManager is set up with a unique cache key and parameters such as a maximum cache duration and a limit on the number of cached objects. For example, images are cached for up to seven days, and the cache can store up to one hundred images at a time. When the cache reaches its limit, the oldest images are automatically deleted to make space for new ones. This ensures that frequently accessed images, such as event photos or map snapshots, are quickly available without repeated network requests, improving both loading speed and user experience.

To implement this strategy in the user interface, the application leverages the CachedNetworkImage widget. This widget seamlessly integrates with the custom CacheManager, automatically handling the process of checking the cache, downloading images when necessary, and displaying placeholders or error widgets as needed. When an image is needed, the app first checks the cache. If the image is present and still valid, it is loaded directly from local storage, resulting in faster display and reduced data usage. If the image is not in the cache or has expired, it is downloaded from the network and then stored in the cache for future use. This approach is particularly effective for images that are reused or revisited often, as it minimizes redundant downloads and keeps the app responsive even with limited connectivity.

By managing images with this caching strategy and utilizing CachedNetworkImage, the application maintains efficient memory and storage usage, while ensuring that users experience fast and reliable image loading regardless of their network conditions.

---
# **7. Multi-Threading Strategies**

## Android (Kotlin)
Coroutines and dispatchers are used in our Kotlin app to keep the UI responsive, delegate heavy work off the main thread, and manage asynchronous flows in a structured, cancelable way. Examples are taken from the Map implementation (`MapViewModel.kt`).

* **Simple Coroutine on Main Dispatcher**

By launching in `viewModelScope`, we inherit structured concurrency: if the ViewModel is cleared, all its coroutines are canceled automatically. The default dispatcher for launch is `Dispatchers.Main`, which is safe for reading or writing UI-related state (`MutableState`, `LiveData`, etc.).
The inner `withContext(Dispatchers.Main)` is often optional, since we are already on Main, but it documents our intent to perform UI updates there. Therefore, we bring back every parallel action to the main thread in order to unify information:
```kotlin
private fun loadNearbyEventsToList() {
  viewModelScope.launch {            // runs on Dispatchers.Main by default
    _isLoading.value = true
    _errorMessage.value = null

    val events = GlobalData.nearbyEvents

    withContext(Dispatchers.Main) {  // explicit switch to Main thread
      nearbyEvents.clear()
      nearbyEvents.addAll(events)
      _isLoading.value = false
    }
  }
```

* **CPU-bound Work on Default Dispatcher**

Tasks such as mapping a big list into specialized frontend objects are CPU-intensive. Running them on `Dispatchers.Default` ensures they execute on a shared pool of background threads optimized for compute work. This prevents frame drops or jank in Compose. The `withContext` call suspends the caller until the block completes, then returns the result back to the original coroutine context.

```kotlin
private suspend fun processMarkersInBackground(events: List<Event>): List<MarkerData> {
  return withContext(Dispatchers.Default) {   // CPU dispatcher
    events.mapNotNull { event ->
      MarkerData(
        id       = event.id,
        position = event.location.getCoordinates(),
        title    = event.name,
        snippet  = event.location.getInfo()
      )
    }
  }
}
```

* **I/O-bound Work on IO Dispatcher**
This multithreading strategy is used while Polling for data, checking network state, and potentially reading from disk or making network requests which are I/O-bound. By specifying `Dispatchers.IO` in launch, we move the entire polling loop off the main thread. Within the loop:

- `isActive` is a built-in coroutine boolean that becomes false if the job is canceled (for example, in `onCleared()`).
- We switch back to `Dispatchers.Main` only when we need to update UI state.
- `delay(...)` is a non-blocking suspension that frees the thread to do other work.

Essentially, this initializes a dispatcher that checks for connection and when it detects connection, it tries to poll data. Otherwise, it will halt and sleep to allow for background tasks to occur in hopes of finding a connection later on.

```kotlin
private fun startPollingForData() {
  pollingJob = viewModelScope.launch(Dispatchers.IO) {   // I/O dispatcher
    while (isActive) {
      if (!isNetworkAvailable()) {
        delay(pollingIntervalMillis * 2)
        continue
      }

      val events = GlobalData.nearbyEvents
      if (events.isNotEmpty()) {
        val markers = processMarkersInBackground(events)
        withContext(Dispatchers.Main) {
          nearbyEvents.clear()
          nearbyEvents.addAll(events)
          _eventMarkers.value = markers
          stopPolling()
        }
      }
      delay(pollingIntervalMillis)
    }
  }
}
```

* **Combining Multiple Dispatchers in One Coroutine**

Instead of launching multiple coroutines, we keep a single structured coroutine and switch contexts as needed:
- Use Default for CPU-bound preparation.
- Use IO for disk or network writes.
- Return to Main for UI updates.

This linear flow makes error handling and cancellation easier: a thrown exception in any block will bubble up to the parent launch, and cancellation (via job cancellation) will stop all subsequent work.

Multithreading is also utilized in other screens such as the Home view and the Chatbot in order to help render faster and make UI interaction seamless. Along with asynchronous fetching of data performed in the Default dispatcher, these strategies are aimed at improving performance by allowing parallelization of concerns while respecting atomicity and basic changes.

## Android (Flutter)

In our Flutter application, we implemented logical multithreading strategies through the use of Futures combined with async/await to handle time-consuming operations without blocking the main thread. This strategy was key to ensuring a smooth user experience, especially on screens that load multiple external resources.

* **Asynchronous Execution with Futures**

We used Futures to perform tasks such as fetching events from Firestore, retrieving user profiles and locations, and reading from local storage (Hive). These tasks were initiated in initState() or other pre-rendering functions, and resolved asynchronously without freezing the UI thread.

This approach follows Dart’s standard concurrency model, where Futures do not create real new threads but allow the operation to resume when the main thread is idle. 

* **Preventing Main Thread Blocking**

To avoid blocking the main thread or causing lags, all network access and local read logic was moved outside the build() method. Instead, we used asynchronous functions in initState() that updated the state (setState) only when the necessary data was fully loaded. This allowed the user interface to remain fluid and interactive even while background tasks were still completing.

* **Parallel Asynchronous Data Fetching** 

In more complex views like the EventDetailScreen, we strategically launched multiple Futures in parallel (e.g., fetching event details, category information, skills, and location data simultaneously). This parallel fetching reduced total load time and prevented bottlenecks by not waiting for each data source sequentially.

We organized these operations using multiple FutureBuilder widgets within the layout, each independently resolving its corresponding data. This approach simulated concurrent behavior, providing a faster and more dynamic user experience without blocking the UI.

Although we did not use true multithreading like Isolates, applying logical multithreading strategies with Futures worked really well for our app. It helped keep everything smooth and responsive, without blocking the interface. Since our app interacts with different data sources and needs to react fast for a better user experience, using Futures correctly made a big difference. Thanks to this approach, we were able to manage concurrency in a simple and effective way, without making the code more complicated than necessary.

---
# **8. Implemented Features**

## **Sprint 2**

* **Use of a phone sensor (GPS)**

We implemented location-based features using the device's GPS sensor. This is used to display the position of available events on a map, allowing users to view and navigate to event venues based on their current physical location.

* **Type 2 Question Answering (Recommendation System)**

The app recommends events to users based on their interests. These interests are inferred from the categories the user interacts with the most (e.g., events they attend, like, or explore), enabling personalized suggestions that go beyond simple keyword filtering.

* **Context-Aware Functionality – “Nearby Events”**

On the home screen, we integrated a “Nearby Events” section that dynamically shows events close to the user’s real-time location. This enhances user experience by providing context-relevant results based on where they are.

* **Smart Feature – Chatbot Integration**

Interacting with the in-app AI assistant should feel intuitive and reliable, and this feature ensures users always know whether the assistant is online and responsive. Designed to prevent confusion or frustration, the system shows a real-time status indicator—green when online and red when offline—and disables the message input when the user is disconnected. This is part of ECS - Chatbot, which also includes a placeholder message explaining the AI’s unavailability during offline periods. By clearly communicating connectivity status and preventing failed actions, the feature builds trust and sets accurate user expectations, which is critical for maintaining engagement with AI features.

* **User Authentication**

Authentication was implemented through the Sign Up and Sign In flows. During Sign Up, form validation ensures email format, password matching, and user-type selection. Firebase Authentication handles the secure user creation and login process.

* **Use of External Services**

The map view uses the Google Maps API to display event locations interactively. This integration supports geolocation, map rendering, and marker placement for each event based on coordinates retrieved from Firestore.

* **Profile**

Accessing personal information is a core part of any event platform, and making user profiles available offline ensures that users always have access to their basic details (even without internet) enhancing usability, particularly for users in low-connectivity scenarios or those who frequently check their data while commuting. In the Kotlin implementation, the feature uses an LRU (Least Recently Used) caching strategy to store the most recently viewed profile data in memory, allowing the app to display cached information along with a placeholder that communicates the loss of connectivity when offline. Meanwhile, in the Flutter implementation, Hive (a local storage solution) is used to persistently store the user's basic profile information, including full name, headline, followers and following count, and description, ensuring that this data remains available even if the app is closed or the device is restarted. The profile picture is managed separately using cached_network_image, which caches the image locally after it is first downloaded; if the user loses connectivity, the app retrieves the profile data from Hive and loads the cached profile picture if available, otherwise showing a default placeholder image. Implemented as part of ECS – Profile, this system strengthens both performance and user trust by ensuring that essential information remains accessible under all circumstances, whether through in-memory caching (Kotlin) or persistent local storage and image caching (Flutter).

* **My Events**

Users expect to access their event history and upcoming plans regardless of their network status—especially if they’re preparing for an event or reviewing past participation. To support this, the ECS - MyEvents feature caches all user-related events (created, upcoming, and past) for offline access. Using local storage with Room, the app ensures that users can view their event timeline anytime. If connectivity is lost, the screen still displays stored data, along with a placeholder to indicate that live updates are unavailable. This approach not only improves reliability but also reinforces the app’s role as a dependable tool for managing one’s professional or academic event life.

## **Sprint 3**

* **Event Detail**

Implemented a fully responsive and data-driven event detail screen. This view fetches event data dynamically from Firebase Firestore based on the selected event name and displays comprehensive information including the event’s name, description, category, location, cost, date, skills involved, and speakers. The user interface was structured using reusable components such as information cards, form fields, and conditional sections. Loading states were handled gracefully with visual indicators to maintain a smooth and responsive experience during data fetching or offline operation. Null values and missing information were managed through default placeholders, ensuring the stability and consistency of the screen. The design prioritized modularity to maintain coherent styles and layouts across different parts of the application, while responsive elements and scrollable containers were implemented to adapt seamlessly to different screen sizes, enhancing overall usability.

* **Search Events**

Helping users discover new opportunities is one of the app’s primary goals, and this feature ensures that users can still see a set of events even when they lose connectivity. It’s especially useful in dynamic environments like universities, where users may frequently switch between strong and weak signals. Implemented as part of ECS - SearchEvents, the app stores the first five events loaded during an online session using local storage. These events are then available offline, offering quick previews without requiring a connection. If users try to fetch more results without internet, a clearly styled placeholder with a WiFi-off icon appears. This makes the system resilient and user-friendly, while also reinforcing transparent communication around app limitations.

## **Sprint 4**

* **Event Attendees**

![AttendeesView](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%204/AttendeesView.jpg)

The Event Attendees view allows users to see the people who are going to attend a specific event. They can access this screen from the EventDetail view. It shows a list of profile cards for each attendee, including their name, headline, description, and a photo (or a placeholder if there is no image). In addition to this personal information, the screen also shows group statistics like the most frequent headline and the most popular interest among all the attendees. 
This screen has two main purposes. First, it helps attendee users explore who else is participating and what kind of profiles are involved. This can motivate them to attend and also improve their networking. Second, it helps host users understand the kind of people who are joining their event and gives them useful data about the attendees. 
About data handling, the screen works both online and offline. When there is an internet connection, the app uses the list of attendee IDs from the event and fetches the profile information of each user from Firebase. Then, it saves this information in local storage using Hive and Drift (or Room in Kotlin) so that it can be used later without internet. If there is no connection, the screen automatically shows the information saved in local storage from the last time the app had access to the internet.
This combination of personal attendee information, group insights, and offline support makes the app more useful for event planning and also helps users make professional or academic connections more easily.

* **Skills Preferences**

![image](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint4/SkillsView.png)

Implemented the interests selection screen, which allows users to choose up to three skills they are interested in during the registration process. This view is built using a dynamic grid layout that loads the available skills from Firebase Firestore. Users can tap on skill cards to select or deselect their interests, with visual feedback and selection state managed through Jetpack Compose’s stateful components. Selected skills are cached temporarily in memory (RegistrationCache) to support continuity in the multi-step registration flow. The final submission includes real-time validation of network availability, ensuring that user data is only sent to Firebase when a stable connection is present. This enhances UX by preventing data loss and improving user trust in the process.

---

# **9. Ethics Video**

You can click on the thumbnail below in order to be redirected to YouTube and watch the video. Alternatively, you may click on this [link](https://youtu.be/nMChpjLyxqk) directly.

[![Ethics Video - Sprint 4](https://img.youtube.com/vi/nMChpjLyxqk/0.jpg)](https://youtu.be/nMChpjLyxqk)

---

# **10. Contributions per Team Member**

1. **Daniela Camacho**

  - **Final Deliverable**

    - **Strategies**
      - Local Storage with Hive
      - Image Caching
      - Multithreading
      - Connectivity Utilities

    - **Connectivity Utilities**
       - Integrated the `connectivity_plus` package for consistent, real-time online/offline detection.
       - Implemented a connectivity utility to manage network state and allow all views to adapt their data sources and UI instantly as connectivity 
       changes.

  - **Local Storage with Hive Boxes**
    - Implemented local data persistence using Hive boxes for events, categories, and essential data.
    - Used a repository pattern to abstract Hive operations, ensuring seamless offline access and data consistency.

   - **Home View**
     - Developed the Home screen with three main sections: Upcoming Events, Nearby Events, and You Might Like Events.
     - Added a top bar with search, location selector, and event categories.
     - Integrated Hive-based local storage to support offline access and data persistence.
     - Fetched events from Firebase when online; loaded from local storage when offline.
     - Added resilient UI states with loading placeholders and connectivity-aware fallbacks.
     - Used a connectivity listener to automatically switch between online and offline strategies.
     - Implemented micro optimizations for the events cards.

  - **Categories Filter View**
     - Developed the filter view for event discovery by category, free/paid status, and sorting.
     - Integrated Hive local storage to support offline category filtering.
     - Fetched all categories when online; showed only locally available categories when offline.
     - Enhanced the UI with loading placeholders and offline-aware states.
     - Used a connectivity listener to adapt data source and UI in real time.

  - **Map View**
     - Developed the map view with Google Maps API, displaying event locations with interactive markers and a list of event cards below.
     - Supported offline mode by showing up to five locally stored events and a static map image with markers.
     - Added loading indicators and offline fallbacks for robust usability.
     - Used a connectivity listener to switch between online and offline map strategies as the network status changes.

    - **Followers and Following View**
     - Developed the map view with Google Maps API, displaying event locations with interactive markers and a list of event cards below.
     - Integrated Hive local storage to support offline profile fectching.
     - Fetched all followers/folowwing when online; showed only locally available followers/folowwing when offline.
     - Enhanced the UI with loading placeholders and offline-aware states.
     - Used a connectivity listener to adapt data source and UI in real time.

    - **Ethics Video**
       - Prepared slides for performance vs battery usage
       - Recorded for performance vs battery usage

2. **Juan Manuel Jáuregui**

  - **Final Deliverable**
      - **Strategies**
       - Local Storage with Room for Attendees
       - Image Caching with Coil and LRUCache for SearchEvents and Attendees
       - ECS for AttendeesView
       - Multithreading: coroutine with one dispatcher, multiple coroutines one inside the other and using I/O, and one I/O and one in main

     - **Attendees View**
       - Designed and implemented the attendees screen using Jetpack Compose.
       - Implemented ECS caching strategy that stores the first 5 attendees in local Room database for offline access.
       - Added resilient UI states including loading placeholders and a connectivity-aware fallback when the user is offline.
       - Ensured user feedback when no data is available due to connectivity issues.

     - **Profile View**
       - Added microoptimizations to ensure better performance.

     - **MyEvents View**
       - Added microoptimizations to ensure better performance.

     - **SearchEvents View**
       - Ensured better performance by implementing an LRUCache structure.
       - Added microoptimizations to ensure better performance.

    - **Eventual Connectivity Strategy (ECS)**
       - **ECS15**: Attendees Offline Synchronization and Placeholder Feedback

     - **Documentation & ECS Reporting**
       - Authored Markdown-based ECS tables for project wiki.
       - Described system behavior, storage types, caching, and justifications in structured ECS reports.
       - Described LRU and Coil caching strategy
       - Described Room database local storage strategy

     - **Ethics Video**
       - Prepared slides 
       - Recorded the introduction and teamwork ethical implications slides

3. **María Camila Luna**

   - **Final Deliverable**
     - **Strategies**
       - Local Storage
       - Cache
       - Multithreading

     - **Interests Selection View (Skills View)**
       - Developed the interactive skill selection screen as part of the registration flow.
       - Used `LazyVerticalGrid` for rendering dynamic skill cards.
       - Managed user selections with Compose state and visually reflected selection states.
       - Temporarily cached selected skills using `RegistrationCache` for continuity.
       - Added network validation before finalizing registration to prevent backend errors.
     - **Implemented type 5 BQ**

     - **Login & Registration Flow Enhancements**
       - Integrated `SharedPreferences` to persist login state and credentials when "Remember Me" is active.
       - Added real-time internet checks to prevent login and registration when offline.
       - Helped structure `AuthViewModel` to manage user state, Firebase Auth, and Firestore writes.

     - **Connectivity Utilities**
       - Incorporated `NetworkUtils` for consistent online/offline detection throughout the app.

     - **Documentation & Microp-Optimizations Reporting**
       - Authored Markdown-based Microp-Optimizations section for project wiki.
       - Described system behavior, storage types, caching, and justifications in structured ECS reports.

     - **Ethics Video**
       - Recorded the security ethical implications of our app

4. **Juana Morales**

  - **Final Deliverable**

     - **Strategies**
       - Local Storage with Hive
       - Image Caching
       - Multithreading
       - Connectivity Utilities
       - Microoptimizations

     - **Connectivity Utilities**
       - Integrated the "connectivity_plus" package for consistent, real-time online/offline detection.
       - Implemented a connectivity utility to manage network state and allow all views to adapt their data sources and UI instantly as connectivity 
       changes.

     - **Local Storage with Hive Boxes**
       - Implemented local data persistence using Hive boxes for events, categories, and essential data.
       - Used a repository pattern to abstract Hive operations, ensuring seamless offline access and data consistency.
       - Used Hive to store form drafts for offline selection of categories after the registration (SignUp).

     - **Selected Categories**
       - Implement view.
       - Implemented SelectCategoriesScreen with eventual connectivity support.
       - Designed offline-friendly behavior: when offline, the user sees a disabled Continue button and receives a notification to complete registration later
       - Ensured selection state is saved locally and recoverable across sessions.

     - **Event Detail**
       - Added microoptimizations to ensure better performance.

     - **Documentation & ECS Reporting**
       - Authored Markdown-based ECS tables for project wiki.
       - Described system behavior, storage types, caching, and justifications in structured ECS reports.
       - Described Precaching Event Image strategy
       - Described Avoid Creating Unnecessary Objects strategy.

     - **Ethics Video**
       - Prepared slides.
       - Recorded social impact of the app.

     - **Eventual Connectivity Strategy (ECS)**
       - **ECS16**: Select Categories with Offline Draft and Completion Reminder

5. **Nicolás Rincón**

  - **Final Deliverable**

    - **Strategies**
      - Local Storage with Room/Hive
      - Image Caching
      - Multithreading
      - Connectivity Utilities

    - **Connectivity Utilities**
       - Integrated the network detection mechanism to Following/Followers view.
       - Implemented the address check to the Create Event mechanism.

  - **Local Storage**
    - Implemented local data persistence using Hive for local database for Following/Followers
    - Used Room to store partially created events while address checking is performed.

   - **Following/Followers View**
     - Developed the screen with interactive Follow/Unfollow buttons.
     - Integrated Hive key-value storage to ensure ECn for the screen.
     - Added resilient UI states with loading placeholders and connectivity-aware fallbacks.

  - **Create Event View**
     - Incorporated the address checking mechanism before creation to store location's geographical coordinates.

  - **Home View**
     - Implemented a micro-optimization on the Categories lazy row listing for faster rendering and lower memory usage.

  - **Implemented type 1 BQ**

    - **Ethics Video**
       - Prepared slides
       - Recorded the conclusion slide
       - Uploaded final video to YouTube and GitHub wiki
    

6. **Andrés Felipe Pérez**
  
   - **Final Deliverable**
     - **Strategies**
        - Local Storage with Hive and Drift
        - Image Caching with CacheNetworkImage() in Flutter platform
        - Multithreading (Flutter: Future, Async/Await, Streams, Handler)
        - Connectivity Utilities (Flutter)
        - Microoptimizations (Flutter: ProfileView, MyEventsView and SearchEventsView)
        - ECS for AttendeesView

     - **Connectivity Utilities**
        - Integrated the `connectivity_plus` package for consistent, real-time online/offline detection.
        - Implemented a connectivity utility to manage network state and allow all views to adapt their data sources and UI instantly as connectivity 
           changes.
      
    - **Profile View (Flutter)**
       - Added microoptimizations to ensure better performance.

     - **MyEvents View (Flutter)**
       - Added microoptimizations to ensure better performance.

     - **SearchEvents View (Flutter)**
       - Added microoptimizations to ensure better performance.

     - **Attendees View (Flutter)**
       - Designed and implemented the attendees screen in Dart platform using Card widget and ListView.builder.
       - Contributed to the development of the ECS caching strategy that stores the attendees in local Hive and Drift database for offline access.
       - Added resilient UI states including loading placeholders and a connectivity-aware fallback when the user is offline.
       - Contributed to the description of the feature/view.

    - **Eventual Connectivity Strategy (ECS)**
       - **ECS15**: Attendees Offline Synchronization and Placeholder Feedback


     - **Documentation & ECS Reporting**
       - Authored Markdown-based ECS tables for project wiki.
       - Described system behavior, storage types, caching, and justifications in structured ECS reports.
       - Described the cacheNetworkImage strategy
       - Contributed to describe Hive local storage strategy.

     - **Ethics Video**
       - Prepared slides
       - Recorded the environmental impact slides (Slide 8)


    
