
## Index
- [Business Questions](#business-questions)
- [Analytics Pipeline](#analytics-pipeline)
- [Architectural Design](#architectural-design)
    - [Database Schemas](#database-schemas)
- [Implemented Features](#implemented-features)
- [Ethics Reflection Video](#ethics-reflection)

## Business Questions
### Type 1
**1. Is the average time of retrieving the pet’s information via the NFC functionality greater than the goal of 10ms?**

If it is, then we need to change the app’s behavior because it impacts the app's quality as perceived by the users, and a quick retrieval is vital for emergencies.
If the time is less than the goal, then we are accomplishing our goal.

**2. Is the average latency for synchronizing pet profiles with the cloud server greater than 1.5 seconds on a standard internet connection?**

If it is, the data payload must be compressed or the sync logic changed to an incremental model. If it is less, the network communication is performing as intended.

### Type 2
**1. How much time has passed since the last vet visit reported by the user?**

It allows us to know if the app is being used regularly, and helps us profile the user and how often they use the app.
In case the time is greater than 2 months, there is a need to create systems (such as a notification system) to encourage the user to use the app.

**4. Is the current status of essential vaccinations based on the pet's age and species up to date?**

If the answer is no, send a notification to remember to take the pet to your vet for a checkup and to get their vaccine booster.

### Type 3
**2. How many clicks does it take the user to register a new data entry in the medical registry?**

This question allows us to know how friendly the feature is, and if it's taking more than 4 clicks, we should evaluate the flow of the feature.


### Type 4

**1. What are the screens on which our users spend the most time?**

Knowing in what screens our users spend the most time on, can be use to later on sell the space to advertisers at a higher fee. We can show personalized ads to each user depending on the screens they spend the most time on. As it is how do we benefit from data, this is a type 4 question. 


## Analytics Pipeline
![](https://github.com/user-attachments/assets/3afd72d1-41a0-4903-9cc3-0ec8b6919659)

This data analytics pipeline utilizes a classic ETL (Extract, Transform, Load) approach to process raw data from your MongoDB database into actionable insights within Power BI. To ensure optimal application performance and prevent lag for end-users, the connection is established via a MongoDB ODBC driver pointing specifically to a read-only secondary node replica set. This foundational step seamlessly moves critical Logs/Performance, UserInteractions, and SessionData JSON documents from the operational database to the staging area without disrupting the primary application services.

Once the data is ingested, Power BI's Power Query engine performs transformations to specifically address the business questions. Performance metrics are calculated by averaging timestamps to monitor the crucial 10ms NFC response goal and the 1.5s cloud synchronization limit (Type 1). Simultaneously, usability is assessed by counting user interaction events within medical registry sessions to verify if users complete the flow within the targeted four clicks (Type 3). Finally, screen time and monetization potential (Type 5) are determined by aggregating session durations per screen.

The pipeline culminates in an interactive Power BI dashboard designed to provide immediate visual feedback for efficient decision-making. Gauges and line charts monitor system performance thresholds, providing alerts if the 10ms NFC goal is missed, while histograms track the complexity of user registration flows to ensure a friendly experience. Furthermore, prioritized bar charts highlight top screens by user engagement, directly guiding ad pricing strategies. This comprehensive analytics stack effectively transforms fragmented operational data into key performance indicators, supporting your goal of centralizing pet health information into a highly efficient, user-centric digital ecosystem.

## Architectural Design
![Architecture](https://github.com/user-attachments/assets/430dcc0a-4954-4408-8477-2fd3a39a675f)

The system is build across two main platforms, an Android client written in Kotlin/Dart and a Django backend served over REST, connected through Firebase for authentication and file storage. 

**Architectural Style - Client–Server**

The system is divided into two independent sides connected through a REST API. The Android client handles everything the user sees and touches. The Django server handles data storage, business rules, and security. Neither side needs to know how the other works internally, they only agree on the shape of the HTTP requests and JSON responses exchanged between them.

This separation was chosen for two reasons. First, it keeps responsibilities clean: the client is responsible for user experience and the server is responsible for data integrity. Second, it makes the system easier to extend, a web client or a third mobile app could be added later by consuming the same API without changing a single line of backend code.


**Architectural Pattern - MVVM**

The client follows the Model–View–ViewModel pattern throughout. Screens written in Jetpack Compose subscribe to a StateFlow exposed by a ViewModel. When the user performs an action, the screen sends an event down to the ViewModel, which updates its internal state. The new state flows back up and the screen re-renders automatically.
This pattern was chosen because Jetpack Compose is a reactive framework, it is designed to redraw the UI in response to state changes, not to method calls. MVVM matches that model exactly. A secondary benefit is testability: ViewModels can be tested by asserting on their state without running a UI or a real server.

**Architectural Pattern - N-Tier**

The flutter client also follows an N-Tier pattern itself, as it divides the application's functionality into different abstraction layers that are responsible of different tasks. When the client uses some feature it involves several layers that work together. The presentation layer handles the user interface and user interactions, while a separate core layer manages data models, business logic, and network communication. An additional application layer coordinates configuration and navigation across the app. This separation ensures that each layer operates independently, improving maintainability, scalability, and allowing changes in one layer (such as the UI) without significantly affecting others.

**Architectural Pattern - Service Layer**

The Django backend extends the standard MVT structure with an explicit Service layer inserted between Views and Models. Views are responsible only for parsing the incoming request and returning a JSON response, while all business logic, like including ownership validation, date normalisation, and the smart vaccination algorithm, lives exclusively in functions under api/services/. This separation was chosen because it keeps HTTP concerns entirely decoupled from business rules, and because service functions such as analyze_pet_vaccines can be called directly in unit tests without spinning up a server or constructing a request object, keeping the test suite fast and focused.

**Design Patterns**

_**MVT**_

Django organises the backend into three layers. Models define the data schema and handle database interaction through the ORM. Views receive HTTP requests, call into the service layer, and return JSON responses. Templates, in a standard Django project, generate HTML, but in this API-only project they are replaced by serializers that convert model instances to dictionaries.

A fourth layer, Services, was added between Views and Models. Views parse the incoming JSON, call a service function, and return the result. All business logic lives in the service layer: ownership checks, date normalisation, the smart vaccination algorithm. This means business rules can be unit-tested by calling service functions directly, without any HTTP setup.


_**Repository**_

ViewModels do not call the network directly. Instead, they call a Repository, which is an abstraction over the data source. Each Repository implements an interface (for example, INfcRepository), so the ViewModel only depends on the interface, not on the concrete Retrofit implementation.

_**Singleton**_

All repositories are created once and stored in RepositoryProvider, an object. Because objects are initialized exactly once per process, every ViewModel in the application shares the same repository instances and the same configured HTTP client.
The alternative, creating a new repository every time a ViewModel needs one, would be wasteful because each repository carries a Retrofit client, an OkHttp connection pool, and an auth interceptor. Sharing one set of these across the app is both more efficient and ensures consistent behaviour.

The Flutter client centralises authentication access behind a single shared service instance, AuthService, where a private constructor (AuthService._()), a private static field (_instance), and a factory constructor (factory AuthService() => _instance) guarantee that every caller receives the same concrete object, while the caller only expresses the dependency by requesting AuthService() and does not know whether a new object was created or an existing one was reused; the same Singleton structure is repeated for other services such as event_service, nfc_service and response_cache_service.dart. This pattern was chosen because the alternative, creating service objects inline in each page or passing separate instances manually across the widget tree, would duplicate stateful dependencies (for example authentication/session and cache coordination), increase the risk of inconsistent behavior between screens, and make global lifecycle concerns like sign-out cleanup and shared resource reuse harder to enforce uniformly across the codebase.

_**Observer**_

Screen time is tracked by attaching a single listener to the NavController at login. The ScreenTimeTracker is notified automatically every time the user navigates to a new screen. It records when the user arrived, computes how long they stayed when they leave, and posts the result to the backend in a background coroutine.
The Observer pattern was chosen here because the alternative, having each screen manually report itself, would scatter telemetry logic across dozens of Composables and make it easy to miss a screen or introduce inconsistencies. With one observer attached to navigation, no screen needs to know that it is being measured.

_**Decorator**_

Django view functions are wrapped with Python decorators that enforce authentication and authorisation. @firebase_required verifies the Firebase JWT token on the incoming request and loads the corresponding user. @is_pet_owner checks that the loaded user actually owns the pet referenced in the URL. If either check fails, the decorator returns an error immediately and the view function never runs.
Stacking decorators means concerns are separated cleanly. The view function contains only its core logic. Auth and ownership are applied as layers around it and can be added, removed, or reordered without touching the view.

_**Factory Method**_

The Flutter client centralises all page construction in a single factory method, Routes.onGenerateRoute in lib/app/routes.dart, which receives a RouteSettings object containing the target route name and arguments and returns the appropriate concrete Route, handling argument validation, type checking, and fallback logic internally through specialised private builders such as buildPetDetailRoute and buildAddPetRoute. The caller, MaterialApp, only knows it will receive a Route but it has no knowledge of which page is constructed or how its arguments are interpreted. This pattern was chosen because the alternative, constructing MaterialPageRoute instances inline at every call site, would scatter argument-parsing logic across the entire codebase and make it difficult to apply consistent transitions or change a page's construction rules without touching every screen that navigates to it.

### Database Schemas

The database is a NoSQL document database hosted on a MongoDB cluster. It is divided into two main sections: the business entities models and the app telemetry and analytics models.

#### Business Entities Models

<img width="835" height="705" alt="image" src="https://github.com/user-attachments/assets/f38b0b5b-1d32-482d-838a-33a8f5286a64" />


#### App Telemetry Models

<img width="956" height="511" alt="image" src="https://github.com/user-attachments/assets/93463114-34f2-423e-bfea-b3a78ad9ff78" />


## Implemented Features
Here is the final list of features implemented in both platforms in this sprint, classified according to the requirements:

### a. Sensor-Based Functionalities

- NFC Identity Management: Implementation of NFC Tag Anchoring and Reading. This uses the phone's Near Field Communication sensor to link a physical tag to a digital profile or instantly retrieve pet data from it.

- Document Digitalization: Integration of the Camera/Storage sensors for the Document Upload feature. This allows users to scan or upload physical vaccination cards and medical certificates directly to the cloud.

### b. Type 2 Question (Business/Behavioral)

- Veterinary Engagement Tracker: A proactive In-App Notification that answers the question: “How much time has passed since the last vet visit reported by the user?” This serves as a behavioral trigger to encourage regular check-ups and medical consistency.

### c. Context-Aware Functionalities (CAS)

- Visual Environment Adaptation (Dark Mode): The application monitors the system's UI context or ambient light levels to automatically toggle Dark Mode. This ensures the app is accessible and comfortable to use during night-time emergencies or in low-light environments.

### d. Smart Features

- Vaccination Schedule Analyzer: A logic layer that analyzes medical history and care patterns. It automatically cross-references the pet's age and past records to identify overdue or missing vaccines, providing the user with a prioritized list of health allerts.

### e. User Authentication

- Secure Access Control: Implementation of the complete Log-in and Sign-up (Account Creation) flow. This ensures that sensitive medical records and pet data are securely tethered to a verified user identity, maintaining data privacy and ownership.

### f. External Services & Backend Connectivity

- Pet Management System (CRUD): A complete set of endpoints to Create, Read, Update, and Delete pet profiles. This allows users to register new pets, update their basic info (weight, age, breed), and remove profiles if necessary, ensuring the digital record is always current.

- Vaccination Record (CRUD): Full management of the vaccines. Users can add new vaccines, view the history, update batch numbers or dates, and delete erroneous entries.

- Medical & Health Events (CRUD): A dedicated module to manage pet Events (such as surgeries, allergies, or specific symptoms). By allowing users to Create, Read, Update, and Delete these events, the app centralizes fragmented health information into a chronological timeline stored in MongoDB.

## Ethics Reflection

- [Video](https://youtu.be/39553P16rvY)

## Kotlin and Flutter App Release 

- **Kotlin**:  [Release Kotlin](https://github.com/isis3510-mobile-app-dev/KotlinApp/releases/tag/v1.0)
- **Flutter**: [Release Flutter](https://github.com/isis3510-mobile-app-dev/flutter_frontend/releases/tag/V1.0)

## Analytics Dashboard
- **Kotlin**: [Kotlin Analytics Dashboard](https://uniandes-my.sharepoint.com/:u:/g/personal/l_murciac_uniandes_edu_co/IQBAk9_Q2v56Q4Anls2BddTcAa4xtiyv_bSd07_-9zWQnOk?e=dMGAmH)
- **Flutter**: [Flutter Analytics Dashboard](https://uniandes-my.sharepoint.com/:u:/g/personal/lm_munoz23_uniandes_edu_co/IQD5tTot2sNxTYXyRWX-912MAdMLxof-3YndY255AY5dgAw?e=sC6TBz)

## Backend 

- **Backend**: https://github.com/isis3510-mobile-app-dev/backend