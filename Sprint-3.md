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

### Attribute | Details
--- | ---
**Title/ID** | ECS1 - Offline Event Creation and Synchronization
**Event Description** | When the user is offline and attempts to create an event, the app stores the event locally using SharedPreferences. Once internet connectivity is restored, the app automatically synchronizes the stored events with the Firebase Firestore backend.
**System Response** | - **Data Capture:**<br>  - The app captures all event data filled by the user, including name, cost, category, description, timestamps, and selected skills.<br><br>- **Offline Storage:**<br>  - Data is serialized using Gson and stored locally in JSON format inside SharedPreferences through the `OfflineEventManager` class.<br><br>- **Data Synchronization:**<br>  - On network restoration, `OfflineEventManager` triggers synchronization of all pending events using the method `tryUploadAllOfflineEvents()`.<br>  - Each event is sent to Firebase Firestore via the `CreateEventRepository`. Successfully uploaded events are removed from local storage to prevent duplication.
**Possible Antipatterns** | - **Stale Data Risk:** Users may forget to reconnect, delaying synchronization and leaving the data stuck locally.<br>- **Storage Bloat:** Accumulating too many events without sync may exhaust SharedPreferences space.<br>- **Network Blind Spot:** If reconnection isn't detected properly, synchronization might not trigger promptly.<br>- **Conflict Risk:** If a user attempts to edit an event offline after saving it, changes may be lost or overwritten unless further conflict resolution is implemented.
**Caching and Retrieving Strategy** | - **Caching:**<br>  - Event data is cached as `OfflineEvent` objects serialized into JSON.<br>  - Each form submission without internet connection results in an appended local JSON object in `offline_events_prefs`.<br><br>- **Retrieving:**<br>  - Upon app start or resume, network status is checked using `NetworkUtils.isNetworkAvailable()`.<br>  - If online, the app attempts to upload all cached events automatically.
**Storage Type** | - **Local Storage:**<br>  - SharedPreferences (`offline_events_prefs`) using Gson serialization for temporary event caching.<br><br>- **Remote Storage:**<br>  - Firebase Firestore, where events are persisted as structured documents across `events`, `locations`, and `categories` collections.
**Stored Data Type** | - **Event Data:**<br>  - Title<br>  - Cost<br>  - Category (as Firestore reference)<br>  - Description<br>  - Start & End Timestamps<br>  - Location info (city, university flag, address)<br>  - Skills (up to 3)<br>  - Optional image URL<br><br>- **Location Metadata:**<br>  - City<br>  - University Boolean<br>  - Address details
**Justification** | Providing offline event creation supports continuous user engagement even in low-connectivity scenarios such as campus basements or during travel. Users can confidently use the app knowing that their actions won’t be lost. Storing data locally and synchronizing when the network is available ensures reliability and seamless operation, enhancing the platform’s credibility and resilience. This approach adheres to real-world user behavior and aligns with business goals of increasing event participation and ensuring platform usability regardless of environmental limitations. Offline-first design improves user trust and minimizes friction in critical user flows, such as event creation — a core feature of the GrowHub platform.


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

  - Final Deliverable


4. **Juana Morales**

  - Final Deliverable

     
5. **Nicolás Rincón**

  - Final Deliverable
    

6. **Andrés Felipe Pérez**
  
  - Final Deliverable

    


