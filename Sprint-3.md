# Overview


--- 

# **1. Business Questions**

## **Type 1**
## **Type 3**
## **Type 4**

* What are the most in-demand skills among users in the app when creating an account at GrowHub?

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

---

# **2. Eventual Connectivity Strategies**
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


---

# **3. Local Storage Strategies**


---

# **4. Cache Strategies**

---
# **5. Multi-Threading Strategies**

---
# **6. Implemented Features**

* **Use of a phone sensor (GPS)**

We implemented location-based features using the device's GPS sensor. This is used to display the position of available events on a map, allowing users to view and navigate to event venues based on their current physical location.

* **Type 2 Question Answering (Recommendation System)**

The app recommends events to users based on their interests. These interests are inferred from the categories the user interacts with the most (e.g., events they attend, like, or explore), enabling personalized suggestions that go beyond simple keyword filtering.

* **Context-Aware Functionality – “Nearby Events”**

On the home screen, we integrated a “Nearby Events” section that dynamically shows events close to the user’s real-time location. This enhances user experience by providing context-relevant results based on where they are.

* **Smart Feature – Chatbot Integration**

A chatbot was integrated for users, where they can receive automated assistance, event recommendations, and answers to common questions within the app.

* **User Authentication**

Authentication was implemented through the Sign Up and Sign In flows. During Sign Up, form validation ensures email format, password matching, and user-type selection. Firebase Authentication handles the secure user creation and login process.

* **Use of External Services**

The map view uses the Google Maps API to display event locations interactively. This integration supports geolocation, map rendering, and marker placement for each event based on coordinates retrieved from Firestore.

* **Event Detail**

Implemented a fully responsive and data-driven event detail screen. This view fetches event data dynamically from Firebase Firestore based on the selected event name and displays comprehensive information including the event’s name, description, category, location, cost, date, skills involved, and speakers. The UI leverages Jetpack Compose with reusable components such as information chips, preview banners, and conditional sections. The implementation ensures the screen gracefully handles loading states and null values, offering a seamless and user-friendly experience.

* **Skills Preferences**
Implemented the interests selection screen, which allows users to choose up to three skills they are interested in during the registration process. This view is built using a dynamic grid layout that loads the available skills from Firebase Firestore. Users can tap on skill cards to select or deselect their interests, with visual feedback and selection state managed through Jetpack Compose’s stateful components. Selected skills are cached temporarily in memory (RegistrationCache) to support continuity in the multi-step registration flow. The final submission includes real-time validation of network availability, ensuring that user data is only sent to Firebase when a stable connection is present. This enhances UX by preventing data loss and improving user trust in the process.


---

# **7. Ethics Video**

You can click on the thumbnail below in order to be redirected to YouTube and watch the video. Alternatively, you may click on this [link](https://youtu.be/CJd4LI8_nd0) directly.

[![Ethics Video - Sprint 3]()

---

# **8. Contributions per Team Member**

1. **Daniela Camacho**


  - Final Deliverable

     
2. **Juan Manuel Jáuregui**

  - Final Deliverable




3. **María Camila Luna**

 3. **María Camila Luna**

   - **Final Deliverable**
     - **Strategies**
       - Local Storage
       - Cache
       - ECS
       - Multithreading
     - **Event Detail View**
       - Implemented the complete event detail screen using Jetpack Compose.
       - Retrieved and resolved Firestore references (category, location, skills, attendees).
       - Displayed event metadata including name, cost, description, image, date, and speaker.
       - Managed loading state and graceful UI fallback for null or incomplete data.

     - **Interests Selection View (Skills View)**
       - Developed the interactive skill selection screen as part of the registration flow.
       - Used `LazyVerticalGrid` for rendering dynamic skill cards.
       - Managed user selections with Compose state and visually reflected selection states.
       - Temporarily cached selected skills using `RegistrationCache` for continuity.
       - Added network validation before finalizing registration to prevent backend errors.

     - **Eventual Connectivity Strategy (ECS)**
       - **ECS1**: Offline event creation using `SharedPreferences` and background sync logic in `OfflineEventManager`.
       - **ECS2**: In-memory draft caching for registration forms using `RegistrationCache` (partial ECS).
       - **ECS3**: Defensive ECS tactic in the interests selection view that blocks submission when offline and provides user feedback.

     - **Login & Registration Flow Enhancements**
       - Integrated `SharedPreferences` to persist login state and credentials when "Remember Me" is active.
       - Added real-time internet checks to prevent login and registration when offline.
       - Helped structure `AuthViewModel` to manage user state, Firebase Auth, and Firestore writes.

     - **Connectivity Utilities**
       - Incorporated `NetworkUtils` for consistent online/offline detection throughout the app.

     - **Documentation & ECS Reporting**
       - Authored Markdown-based ECS tables for project wiki.
       - Described system behavior, storage types, caching, and justifications in structured ECS reports.
     - **Ethics Video**
       - Recorded the security ethical implications of our app

4. **Juana Morales**

  - Final Deliverable

     
5. **Nicolás Rincón**

  - Final Deliverable
    

6. **Andrés Felipe Pérez**
  
  - Final Deliverable

    


