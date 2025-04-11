# Overview

1. [Business Questions](#1-business-questions)
2. [Analytics Pipeline](#2-analytics-pipeline)
3. [Architectural Design](#3-architectural-design)
4. [Implemented Features](#4-implemented-features)
5. [Ethics Video](#5-ethics-video)
6. [Contributions per Team Member](#6-contributions-per-team-member)

--- 

# **1. Business Questions**

## **Type 2**

* Which event category does a user like the most?

**Type 2 Justification:** Understanding a user's preferred event category allows the app to provide personalized recommendations, ensuring that users receive event suggestions that align with their interests. This enhances user engagement by making the event discovery process more relevant and intuitive. Additionally, improving event relevance increases participation rates and helps event organizers reach the right audience. By leveraging this data, the app can refine its recommendation algorithms, creating a more seamless and engaging user experience.

## **Type 4**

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


---

# **2. Analytics Engine and Pipeline**

## **2.1 Analytics Engine**

For our backend analytics engine we chose a Firestore Database from Google´s Firebase. 

![Firestore](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint%202/Firestore.jpg)

Firestore is a NoSQL document database designed for scalable, real-time applications. It offers real-time synchronization, offline support, and seamless integration with other Firebase services, making it a great choice for capturing and processing analytics data. The real-time synchronization ensures that analytics data is stored and updated as users interact with an application. This capability is useful for tracking feature usage, user behavior, and engagement trends without delays. This is very useful to answer some business questions listed above. Additionally, Firestore automatically scales based on usage, accommodating both small-scale applications and large user bases without requiring infrastructure maintenance.  

In one hand, Firestore integrates with other Firebase tools, enhancing its functionality for analytics pipelines. It integrates with Firebase Authentication and associates analytics data with authenticated users. On the other hand, Firestore supports structured queries and automatic indexing, enabling efficient filtering and retrieval of analytics data. Some examples of this feature are: identifying most-used app features, analyzing user retention and drop-off points and detecting low-engagement areas in the app.

To sum up, Firestore is a powerful backend option for real-time, scalable, and event-driven analytics pipelines in our mobile application. The strategy used to create the analytics engine was to link the Firebase project (Kotlin and Dart) to be able to use the Firebase SDK inside the coding environments. Also, a Firestore database was created to store the data as collections and documents. This is really important to retrieve the necessary information to improve the mobile application. 

Here is the list of the created collections:

![Firestore Database](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint%202/Firestore%20Database.png)

## **2.2 Analytics Pipeline**
![Pipeline](https://github.com/user-attachments/assets/c0899f03-6954-454d-971c-d4acc4a5e5af)
This analytical pipeline is designed to extract, process, and analyze data from Firebase Firestore to answer key business questions and generate valuable insights through Power BI. Below is a step-by-step breakdown of how the pipeline works:

**Step 1: Data Extraction (data_loader.py)**
- The pipeline starts by extracting raw data from Firebase Firestore, which contains collections of structured documents.
- The script data_loader.py connects to Firebase, retrieves all collections, and converts them into a structured Python dictionary.
- This step ensures that the pipeline captures the latest data while maintaining document IDs for relationships.

**Step 2: Data Transformation (BQ/)**
- After extraction, the data is processed in the BQ/ directory using specialized Python scripts.
- The transformations are mean to answer the business question through the transformation of data. These transformations clean, aggregate, and structure the data for meaningful insigh.

**Step 3: Data Export to CSV (exporter_csv.py)**
- Once the data is processed, the results are exported as CSV files using exporter_csv.py.
- The CSV files are stored in the csv_output/ directory for easy access.
- The script ensures that:
    - Data is properly formatted for analysis.
    - CSV files are structured for smooth integration with Power BI.

**Step 4: Data Visualization (Power BI)**

The CSV files are loaded into Power BI to create interactive dashboards with the answer of the businnes questions. 

---

# **3. Architectural Design**

## **3.1 Architectural Diagrams**

In this section we will present the architectural diagrams, which are part of the design process of the software components of the application. The following diagramas will be presented in detail:

* Deployment and Context Diagram
* Components Diagram
* Class Diagram

### **3.1.1 Deployment and Context Diagram**
![Deployment Diagram](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint%202/Deployment_Diagram.png)

This deployment diagram illustrates the high-level architecture of the Analytics Engine system, detailing the main components, their responsibilities, and the communication flows between them:

1. Mobile Client
- **Android Application**
  - Developed in Kotlin and Flutter.
  - Communicates with backend services via secure network protocols (HTTPS).

2. Firebase Backend Services
- **Firestore**
  - A NoSQL document database that stores dynamic application data (e.g., events, user profiles, categories).
  - Supports real-time data synchronization, ensuring the mobile client receives updates immediately.
- **Firebase Authentication**
  - Handles user authentication, including sign-in, sign-up, and token management.
  - Secures access to Firebase resources and ensures that only authorized users can interact with the system.

3. Third-Party Services
- **Google Maps Platform**
  - Integrates mapping functionalities such as geolocation and map display.
- **IP-API (for Kotlin app)**
  - Other services may be integrated to provide extra functionalities (e.g., external data sources, analytics, etc.).

**Communication and Data Flow**

1. **User Interaction**
   - Users interact with the application, which runs on their mobile devices.
   - The UI captures user input and triggers relevant actions (e.g., event queries, registration).

2. **Backend Communication**
   - The app communicates with Firebase backend services over HTTPS.
   - Firestore is used for data retrieval and storage, while Firebase Authentication manages user credentials and secure access.

3. **Third-Party Integration**
   - When location data or mapping functionalities are required, the Android app makes API calls to Google Maps.
   - Responses from external services are then integrated into the app to enhance user experience.


### **3.1.2 Components Diagram (Kotlin)**

![Components Diagram](https://github.com/ISIS3510-202510-G21/Wiki-G21/blob/main/Sprint%202%20/Sprint%202/Components%20Architecture.jpeg)

The component diagram illustrates how various components interact and communicate. The system follows a multi-layered (tiered) architectural style, ensuring a clear separation of concerns by dividing functionalities into distinct layers. This approach enhances maintainability, scalability, and testability while ensuring modularity. The project adopts the Model-View-ViewModel (MVVM) architectural pattern, which is well-suited for modern mobile application development. Three primary packages were designed:  

- Models: Define the core data structures and business logic.  
- ViewModels: Act as an intermediary between the UI and business logic, processing and preparing data for display.  
- Views: Represent the user interface components responsible for rendering data and capturing user interactions.  

The architectural layers are:

* The Presentation Layer comprises Views and ViewModels. This layer is responsible for:  
  - Rendering data on the device’s screen.  
  - Handling user interactions and responding to UI events.  
  - Processing and formatting data before displaying it.  
  - Ensuring a reactive UI experience using data-binding techniques.  

* The Business Layer consists of Models and Services that handle:  
  - Data retrieval and storage logic.  
  - Processing of business rules before passing data to the Presentation Layer.  
  - Service implementations for data persistence and network communication.  
  - This layer also contains Facades, which abstract underlying complexities and serve as entry points for the Presentation Layer to interact with business logic in a controlled manner.  

* The External Services Layer that handles API calls and third-party services like Firebase.  

* The Mobile Device Layer that interacts with the device’s native capabilities, such as GPS.  

Each of these layers has a dedicated Facade to ensure a controlled and structured communication flow between them and the rest of the application.

### **3.1.3 Components Diagram (Dart)**
![Components Diagram drawio](https://github.com/user-attachments/assets/3e296303-6164-40c9-80eb-794a5917b2de)

The application follows a layered architecture aligned with software engineering best practices. The system is modularized into clearly defined layers, enabling high cohesion within modules and low coupling between them. This promotes maintainability, testability, and scalability.

**Layers and components**

**Presentation Layer** 
This layer handles the user interface and interactions. Each screen (for example, SignUpView, HomeView, MapView) communicates with its corresponding controller in the Business Layer. The controllers abstract business logic and expose clean methods to the views.

**Business Layer (Controllers & Repositories)** 
Controllers act as the bridge between views and repositories. They orchestrate use cases and manage application logic. Repositories encapsulate access to data sources, offering a consistent interface for CRUD operations.

Example:
EventController → EventRepository → EventDAO
ProfileController → ProfileRepository → ProfileDAO

This enforces the Single Responsibility Principle and prepares the app for easier feature growth or backend changes.

**Data Access Layer** This layer communicates directly with the backend through a centralized FirestoreService. It uses the DAO (Data Access Object) pattern to isolate Firestore-specific logic and ensures that business logic stays unaffected by database changes.
FirestoreService is implemented as a Singleton, ensuring a single instance manages all access to the Firestore database efficiently.

**Domain Model Layer** This defines the core data structures (Event, User, Profile, Location, Category, Interest) used across the app. It enforces type safety and consistent data handling.

**Observer Mechanism** The app uses Streams, ChangeNotifier, and the Provider package to implement the Observer Pattern. This enables real-time updates between UI and data sources, especially for Firestore-based streams.

**Mobile Device Layer** Includes integration with native GPS sensors to provide location-aware functionality such as "Nearby Events".

**External Services Layer**

Integrates with third-party services:
* Firebase Authentication & Firestore (via Firebase API) for backend operations
* Google Maps API for location visualization

**Analytics Engine** All relevant user actions and data flows are tracked and reported through Firebase Analytics, allowing for insights into user behavior and system performance.


### **3.1.4 Class Diagram**
![moviles - clases](https://github.com/user-attachments/assets/345d7bc2-53e7-4edc-b80d-9da2fb3793b2)

**Entities and Relationships**

**1. User**

  **Attributes:**

  - email

  - name

  - user_type

  **Relationships:**

  - 1-to-1 with Profile (each user has one profile).

  - Many-to-many with User (followers and following).

  - Many-to-many with Event (attendees - users register for events).

  - Many-to-many with Event (recommendations - users receive event suggestions).

  - Many-to-many with Interest (users can have multiple interests).

**2. Profile**

**Attributes:**

  - id

  - description

  - headline

**Relationships:**

  - 1-to-1 with User (each user has one profile).

**3. Event**

  **Attributes:**

  - id

  - name

  - description

  - startDate

  - endDate

  - image

  - users_registered

  - cost

  **Relationships:**

  - Many-to-one with Category (each event belongs to one category).

  - Many-to-one with Location (each event takes place at one location).

  - Many-to-many with User (attendees - users register for events).

  - Many-to-many with User (recommendations - events are recommended to users).

**4. Category**

  **Attributes:**

  - id

  - name

  **Relationships:**

  - One-to-many with Event (each category has multiple events).

**5. Location**

  **Attributes:**

  - id

  - address

  - city

  - details

  - university

  **Relationships:**

  - One-to-many with Event (each event has a specific location).
**6. Interest**

  **Attributes:**

  - id

  - name

  **Relationships:**

  - Many-to-many with User (users can have multiple interests).

**Summary of Key Relationships**
- Users can follow other users.

- Users register for events (attendees).

- Users receive event recommendations.

- Events belong to a category and take place at a specific location.

- User interests influence event recommendations.

This structure allows users to explore events, follow others, and receive personalized recommendations, creating a dynamic event management system.

---

## **3.2 Architectural Styles**

### **3.2.1 Multi-tier Architectural Style**

As explained before, our application connects to various external services so it is important to have layers that manage correctly these interactions. For that reason, by separating architectural components between layers, it is easier to divide responsiblities and improve performance. 

The architectural layers are:

* The Presentation Layer comprises Views and ViewModels. This layer is responsible for:  
  - Rendering data on the device’s screen.  
  - Handling user interactions and responding to UI events.  
  - Processing and formatting data before displaying it.  
  - Ensuring a reactive UI experience using data-binding techniques.  

* The Business Layer consists of Models and Services that handle:  
  - Data retrieval and storage logic.  
  - Processing of business rules before passing data to the Presentation Layer.  
  - Service implementations for data persistence and network communication.  
  - This layer also contains Facades, which abstract underlying complexities and serve as entry points for the Presentation Layer to interact with business logic in a controlled manner.  

* The External Services Layer that handles API calls and third-party services like Firebase.  

* The Mobile Device Layer that interacts with the device’s native capabilities, such as GPS.

### **3.2.2 Pipes and Filters Architectural Style**

Since Firestore provides a vast amount of data on users, sessions, bugs, crashes, and other analytics, we recognized the need for a structured approach to manage and refine this information. Not all components require the full dataset, and in many cases, data must be filtered, processed, or reformatted to generate meaningful insights. To address this, we implemented a Filter component that acts as an intermediary between Firestore and the application’s logic, ensuring that only relevant and structured data reaches the components that request it. This approach prevents individual components from handling raw data processing, promoting modularity, efficiency, and maintainability.  

To achieve this, our component and class diagrams include a dedicated Firebase Data Processor, responsible for filtering and processing data retrieved from Firestore. This component prepares and optimizes the data before passing it to the Facade, which encapsulates the logic for backend interactions. By centralizing data filtering within the Firebase Data Processor, we ensure a cleaner architecture, reduced redundancy, and a more efficient flow of analytics data throughout the application.

---

## **3.3 Architectural Patterns**

We decided to implement these architectural patterns to solve particular situations:

* **Kotlin:** Model-View-ViewModel (MVVM)
* **Flutter:** Model-View-Controller (MVC)

### **3.3.1 Model-View-ViewModel (MVVM)**

The Model-View-ViewModel (MVVM) architectural pattern was chosen for the application due to its ability to separate concerns, improve code maintainability, and enhance scalability. Given that the application handles real-time data from Firestore, user interactions, and multiple business logic components, MVVM provides a structured and modular way to manage these responsibilities effectively. MVVM divides the application into three distinct layers:

- Model: Handles data logic, including Firestore interactions and backend services.
- ViewModel: Acts as an intermediary, preparing data for the UI while maintaining state and logic.
- View: The UI layer, responsible for rendering data and capturing user interactions.

This separation makes it easier to modify or extend parts of the application without affecting others.

### **3.3.2 Model-View-Controller (MVC)**

The Model-View-Controller (MVC) architectural pattern was adopted to promote a clear separation of concerns, simplify code maintenance, simplify development workflows, and improve maintainability. The MVC structure supports modular development by organizing the app into three distinct but connected layers:

- Model: Encapsulates the business logic and data structure of the application. It includes Dart classes like Event, User, and Profile, which define the core entities and provide fromMap() and toMap() methods to handle data serialization for Firestore communication. This layer is free of UI logic, ensuring data consistency across the application.
- View: The View layer is responsible for displaying data and capturing user interactions. It is built using Flutter widgets, including screens like SignUpScreen, ProfilePage, and CreateEventScreen. Views are intentionally kept “dumb”, they don’t contain business logic but instead rely on controllers to perform actions and retrieve data.
- Controller: The Controller acts as the intermediary between the View and the Model layers. It handles user inputs, prepares data for display, and delegates business operations to the appropriate repository or DAO. For example, EventController receives the Event object from the view and passes it to the repository for persistence.

This pattern improves modularity and testability.

---

## **3.4 Design Patterns**

We decided to implement these type of design patterns to solve certain issues within our application:

- Structural Design Patterns
- Behavioral Design Patterns
- Creational Design Patterns

### **3.4.1 Structural Design Patterns**

#### **Facade**

Among all the structural design patterns we decided to implement the Facade pattern. This pattern was implemented in the application to simplify interactions between different architectural layers and reduce complexity when accessing backend services and data processing components. Given that the application retrieves and processes a large volume of data from Firestore the Facade pattern provides a unified interface for handling these operations efficiently. In the diagrams presented above, the Facade pattern can be seen in these cases:

- **Firebase Services Facade**: This facade acts as an intermediary between the application and Firestore, handling all interactions related to data retrieval, updates, and real-time synchronization. It abstracts the complexity of Firestore queries, ensuring that ViewModels and other components receive structured and filtered data without directly interacting with Firestore. This improves code maintainability, reduces redundancy, and centralizes error handling and caching strategies.  

- **External Services Facade**: This facade manages communication with third-party APIs and external data sources, ensuring that the application interacts with these services through a unified and consistent interface. It encapsulates API calls, authentication mechanisms, and response processing, simplifying the integration of payment gateways, geolocation services, or external analytics tools. By using this facade, the system remains loosely coupled, making it easier to replace or extend external services in the future.

#### **Data Access Object (DAO)**

The Data Access Object (DAO) pattern was adopted to encapsulate and standardize all interactions with the Firestore database. Each major collection in Firestore — such as events, users, profiles, locations, and categories — has a corresponding DAO class that provides dedicated methods for common operations:

- Insertion and updates: Methods like insertEvent(), updateUser(), or insertProfile() handle document creation and modification.
- Queries: Methods like getUsersStream() or getLocationById() retrieve data, often in the form of real-time Streams for use in reactive UI components.
- Abstraction: DAOs isolate Firestore logic from business rules, ensuring that data-handling code is not scattered throughout the app.

This pattern enhances maintainability and reusability by consolidating Firestore operations in a single point of responsibility for each data entity. Changes to database logic (for example, query optimization or field restructuring) can be made within the DAO without affecting the rest of the application.

#### **Repository Pattern**

The Repository design pattern was implemented to abstract and manage the interaction between the app's business logic and the Firestore database. In particular, the `CreateEventRepository` class encapsulates all responsibilities related to the creation of new events.

- **Encapsulation of Firestore logic:** Instead of placing Firestore calls directly within ViewModels or Composables, the repository centralizes data handling, exposing a clean API to the rest of the application.
- **Separation of concerns:** UI components delegate the creation of events to the `CreateEventRepository`, which ensures that presentation logic remains independent from data access logic.
- **Reusability and maintainability:** Changes to the way events are saved (e.g., updating field formats or changing Firestore structure) only require updates inside the repository, without affecting other layers of the app.
- **Testability:** The repository layer can be easily mocked or replaced with fake implementations, making unit testing of the ViewModel and UI logic much simpler.

**In our project,** the `CreateEventRepository` is used to handle all Firestore interactions for the event creation flow. When the user fills out the event form in the UI (`CreateEventView`) and submits it, the `CreateEventViewModel` gathers and validates the input data, then delegates the creation process to the repository by calling its `createEvent()` method.

The repository builds the data object, handles default values (e.g., for the image URL), and executes the `add()` operation to store the new event in the `events` Firestore collection. This separation keeps the UI and ViewModel clean and focused on state management and user interaction, while the repository is responsible for all data persistence logic.


### **3.4.2 Behavioral Design Patterns**

#### **Observer pattern**

Among all the behavioral design patterns, we decided to implement the Observer pattern. This pattern is very useful for improving the connection between Views and ViewModels, ensuring that UI components react automatically to changes in underlying data without requiring direct coupling. In our application, the ViewModel exposes observable data streams using LiveData or StateFlow, allowing Views to automatically update when data changes. This ensures a reactive UI, improving performance and reducing the need for manual refreshes.

The Observer pattern is applied through the use of Firestore’s real-time data streams and Flutter’s StreamBuilder widget. This pattern is particularly effective in applications where data changes frequently and needs to be reflected immediately in the UI.

In this project, we implemented Observer like this:

- FirestoreService exposes methods like getCollectionStream(), which return Stream<List<Map<String, dynamic>>>. These are consumed by DAO classes and transformed into model objects.
- The View uses StreamBuilder to listen to these streams and rebuild the UI whenever new data arrives. For instance, the category dropdown in CreateEventScreen uses a StreamBuilder to display the list of categories from Firestore in real time.
- As a benefit, any changes in the Firestore database — such as a new category being added — are automatically reflected in the app’s UI without needing manual refreshes or additional logic.
This results in a reactive, efficient, and real-time application experience, leveraging Firestore's native capabilities and Flutter's reactive widget tree.

### **3.4.3 Creational Design Patterns**

#### **Singleton pattern**

The Singleton pattern is applied in the FirestoreService class, which acts as the centralized access point for all Firestore operations. The Singleton ensures that there is only one instance of FirestoreService throughout the lifecycle of the application.

We implemented the Singleton pattern in this component to ensure the following advantages:

- Shared state and configuration: The same Firestore instance and configuration are used across all DAO classes and controllers, ensuring consistent behavior.
- Reduced memory overhead: Since only one instance is created and reused, there is no redundant object instantiation.
- Centralized logic: All common Firestore utility methods (like addDocument(), getCollectionStream(), or updateDocument()) are defined in one place, promoting clean code and reducing duplication.

The Singleton pattern supports the project’s goal of modularity by offering a single, reliable interface for data access that can be used safely across the application.

### **Builder pattern**

The Map Screen view (at least for Kotlin) is implemented using the Builder pattern. In this approach, the view is constructed by progressively combining smaller, specialized composable components into a more complex and complete UI.

The reason for the usage of this pattern was to ensure:
- **Modularity:** By decomposing the UI into smaller, focused components, the code becomes more modular. Each component can be developed, tested, and maintained independently.

- **Flexibility:** The Builder pattern allows for incremental construction of the UI. Developers can easily add, remove, or modify individual components without having to redesign the entire screen.

- **Readability and Maintainability:** The clear structure achieved through composing smaller building blocks leads to more readable and maintainable code. It is easier for new team members to understand how the view is constructed and where to make adjustments.

- **Scalability:** As the application evolves, the Builder pattern supports the addition of new features or modifications to the layout without causing major disruptions to the overall architecture. This makes the UI scalable and adaptable to future requirements.

- **Encapsulation of Complexity:** Complex UI behaviors (like handling permissions, location updates, and map interactions) are encapsulated within individual components. This encapsulation minimizes the risk of bugs and reduces the overall complexity of the codebase.

---

# **4. Implemented Features**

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

# **5. Ethics Video**

You can click on the thumbnail below in order to be redirected to YouTube and watch the video. Alternatively, you may click on this [link](https://youtu.be/CJd4LI8_nd0) directly.

[![Ethics Video - Sprint 2](https://img.youtube.com/vi/CJd4LI8_nd0/0.jpg)](https://youtu.be/CJd4LI8_nd0)

---

# **6. Contributions per Team Member**

1. **Daniela Camacho**
  - MS6 & MS7

     - Definition of Value Proposal
     - Figma design of: Create Event, User Home, Host Home screens

  - Final Deliverable

     - Implemented home view (dart)
     - Implemented map view (dart)
     - Base of analytics pipeline
     - Answer BQ type 4 on analytics pipeline
     - Contributed making class diagram 
     - Contributed making components diagram (dart)
     - Contributed making navigations patterns (dart)
     - Participated in Ethics Video (Security & Missinformation Risks)
     - Contributed on the definition of architectural and design patterns
     - Contributed on the of implementation of MVC
     - Implementation of singleton pattern

2. **Juan Manuel Jáuregui**
- MS6 & MS7

     - Definition of Icons and Images
     - Figma design of: User Profile & MyEvent screens

  - Final Deliverable

- Implemented the ProfileView
- Implemented MyEventsView
- Implemented Firebase Integration with ProfileView, MyEventsView and HomeView
- Implemented Type 2 Feature with Firebase Integration
- Implemented MVVM pattern 
- Implemented Facade pattern
- Implemented Observer pattern
- Implemented Pipe and Filter style
- Implemented Business Question 4 in the analytics repository
-  Wrote analytics engine rationale in the Wiki
- Created the components diagram for Kotlin with rationale
- Wrote Architectural Styles rationale in the Wiki
- Wrote Architectural Patterns rationale in the Wiki
- Participated in the ethics Video with the slides of introduction and teamwork ethics.


3. **María Camila Luna**
- Redacted BQ type 4 with its respective rationale
 - Explained the structural design pattern repository and its rationale
 - Contributed to the construction of the Class Diagram
 - Configuration of Authetication on Firebase and its respective connection with the project
 - Implementation of the signin view and its connection with Firebase
 - Implementation of the signup view and its connection with Firebase
 - Implementation of create event and its connection with Firebase
 - Implementation of structural design pattern for the createEvent view
 - Implementation of MVVM structure


4. **Juana Morales**
  - MS6 & MS7

     - Definition of Colour Palette
     - Figma design of: User Profile & Event Search screens

  - Final Deliverable

     - Implemented Sign Up View
     - Implemented Sign In View
     - Implemented Create Event View
     - Implemented Authentication
     - Creation Firestore Database
     - Contributed making Diagram Class
     - Contributed making Components Diagram
     - Contributed making navigation patterns (programmed app)
     - Answer BQ Type 4 on Analytics Pipeline
     - Database Connection with screens (sign up, sign in, create event)
     - Participation in ethics video (Social Impact)
     - Contributed in arquitectural and design patterns definition
     - Implemented observer pattern
     - Contributed in the development of MVC pattern
     - Contributed in the list of features (wiki)

5. **Nicolás Rincón**
  - MS6 and MS7
     - Added table with mockups
     - Contributed to Figma navigation

  - Final Deliverable
     - Implemented Home Screen view in Kotlin app
     - Implemented Map Screen view in Kotlin app with Builder pattern
     - Created GCP project to host the Google Maps service
     - Connected the map with phone GPS permissions for Kotlin app
     - Implemented the connection to IP-API to obtain location for Kotlin app
     - Created the filter for Nearby Events in map view for Kotlin app
     - Implemented BQ "What event categories generate the highest user engagement?" in Analytics Engine
     - Added Deployment Diagram to Wiki
     - Added Ethics Video to Wiki
     - Added description for Builder pattern usage in Wiki

6. **Andrés Felipe Pérez**
  - MS6 & MS7

     - Definition of navigational patterns
     - Figma design of: Filters and ChatBot screens

  - Final Deliverable

     - Implement the ProfileView
     - Implement the MyEventsView
    -  Implement the ChatBotView
     - Answer Business Question Type 2 in Analytics Pipeline
     - Participated in the Ethics Video ( Environmental Impact )
     - Contribute in the Components Diagram (Dart)
     - Contributed in architectural and design patterns definition
     - Contributed in implementation of DAO pattern


