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

    


