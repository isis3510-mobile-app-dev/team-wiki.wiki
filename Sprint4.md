# Sprint 4

* [Value proposition](#Value-proposition)
* [Micro-optimization analysis](#Micro-optimization)
* [Functionalities and Design Details](#functionalities-and-design-details)
    * [Functionalities](#functionalities)
    * [Business Questions](#business-questions-implemented-for-sprint-4)
    * [Multi-threading/ Concurrency](#multi-threading-concurrency)
    * [Local Storage](#local-storage)
    * [Eventual Connectivity](#eventual-connectivity)
    * [Caching](#caching)

## Value Proposition

## Micro-optimization

### Flutter

### Kotlin

#### Scenario: Create Pet

##### Before Micro-optimization

- GPU Rendering Analysis:

![](https://github.com/user-attachments/assets/1cddabb9-2378-4a69-9353-9e16fcb1d426)

- Overdraw:

![](https://github.com/user-attachments/assets/d31db52c-2163-4f04-9cc7-4604db34c417)

- Memory Management

_Heap Dump _

![](https://github.com/user-attachments/assets/bff93965-ffc4-43d8-b7d0-7aedfb96beac)

_Live Telemetry_

![](https://github.com/user-attachments/assets/0a1b7a5b-7c79-4608-8d90-34373be41e72)

Garbage Collector

![](https://github.com/user-attachments/assets/c5fb7cd1-7658-4210-adcf-7588b9388400)

- Threading 

##### After Micro-optimization

## Functionalities and Design Details

### Functionalities 

Here is the final list of features implemented in both platforms in this sprint, classified according to the requirements:

#### a. Sensor-Based Functionalities

- **S2** NFC Identity Management: Implementation of NFC Tag Anchoring and Reading. This uses the phone's Near Field Communication sensor to link a physical tag to a digital profile or instantly retrieve pet data from it.

- **S3** Document Digitalization: Integration of the Camera/Storage sensors for the Document Upload feature. This allows users to scan or upload physical vaccination cards and medical certificates directly to the cloud.

#### b. Type 2 Question (Business/Behavioral)

- **S2** Veterinary Engagement Tracker: A proactive In-App Notification that answers the question: “How much time has passed since the last vet visit reported by the user?” This serves as a behavioral trigger to encourage regular check-ups and medical consistency.

#### c. Context-Aware Functionalities (CAS)

**S2** The application monitors the system’s UI context, user-defined schedules, or ambient light sensor levels to automatically toggle Dark Mode. Users can configure dark mode activation either by specific time ranges (for example, night hours) or dynamically through the device’s light sensor. This ensures the app remains accessible, comfortable, and easy to use during night-time emergencies or in low-light environments.

#### d. Smart Features

- **S2** Vaccination Schedule Analyzer: A logic layer that analyzes medical history and care patterns. It automatically cross-references the pet's age and past records to identify overdue or missing vaccines, providing the user with a prioritized list of health allerts.

#### e. User Authentication

- **S2** Secure Access Control: Implementation of the complete Log-in and Sign-up (Account Creation) flow. This ensures that sensitive medical records and pet data are securely tethered to a verified user identity, maintaining data privacy and ownership.

#### f. External Services & Backend Connectivity

- **S2** Pet Management System (CRUD): A complete set of endpoints to Create, Read, Update, and Delete pet profiles. This allows users to register new pets, update their basic info (weight, age, breed), and remove profiles if necessary, ensuring the digital record is always current.

- **S2** Vaccination Record (CRUD): Full management of the vaccines. Users can add new vaccines, view the history, update batch numbers or dates, and delete erroneous entries.

- **S2** Medical & Health Events (CRUD): A dedicated module to manage pet Events (such as surgeries, allergies, or specific symptoms). By allowing users to Create, Read, Update, and Delete these events, the app centralizes fragmented health information into a chronological timeline stored in MongoDB.

- **S4** Medication Management (CRUD): A dedicated module to manage pet medications and treatments. By allowing users to Create, Read, Update, and Delete medication records — including dosage, administration route and treatment duration, the app centralizes medication information and ensures that treatments are accurately tracked and easily accessible through a structured timeline stored in MongoDB.

#### g. Other
- **S4** Daily Medication Tracker: A daily monitoring feature that allows caregivers to track whether medications were administered on time. Users can log administrations through a simple daily interface. The tracker stores information locally for offline access and synchronizes automatically with the backend, helping maintain treatment consistency and improving adherence to prescribed medication schedules.

### Business Questions implemented for Sprint 4

1. **Type 3:** What is the ratio of exercises recorded live against the exercises logged manually. If the ratio is too low, it means most users are logging exercises manually, and that could indicate the the live recording does not provide a good user experience. Thus, live recording must be improved so users use the feature during their pet's exercise.
5. **Type 5:** What are the most frequently registered types of medications and administration routes on the app?
- This question allows us to identify which medication-related functionalities are the most relevant for users and which ones may require improvements or expansion. For example, if most registered medications are oral treatments, we could prioritize features such as dosage calculators, or simplified oral-treatment workflows, while less-used functionalities could be redesigned or deprecated. Additionally, aggregated and anonymized medication trends could provide valuable insights for veterinary companies and pet pharmacies, helping them identify which types of medications are most commonly used and potentially prioritize production or distribution strategies. This is considered a Type* question because it combines Type 3 with Type 4.

### Multi-threading/ Concurrency

**Flutter**

The Flutter team implemented concurrency mainly through asynchronous tasks, real-time listeners, and background processing when needed:

- Future: Used to run tasks without blocking the app, such as loading data from the API, reading local storage, handling files, uploading attachments, using cache, and retrying pending sync operations.
  - Used with async/await to keep the app responsive while loading pets, vaccines, events, medicines, profiles, and attachments.
  - Used with handlers to update the upload status when an attachment succeeds or fails.
  - Used with Future.wait to load several pieces of information at the same time, especially in Home, Records, Calendar, Pets, Vaccines, Events, Medicines, and Smart Alerts.

- Stream: Used for real-time updates such as authentication status, ambient light changes, and connectivity changes.

- Isolates: Used to process image attachments in the background before uploading them, so resizing and compression do not freeze the app.

**Kotlin**

To meet the technical requirements, we implemented multi-threading asynchronous strategies  using Kotlin Coroutines and Work Manager:

- Asynchronous Implementation: Applied multi-threading asynchronous strategies  by utilizing Coroutine Dispatchers to manage Input/Output and Main thread operations, ensuring the app remains responsive during data synchronization.

- I/O Strategy Execution: Developed strategies  for handling NFC synchronization and Home View data loading through asynchronous threads to prevent UI blocking.

- Background and Task Management: Implemented multi-threading  for managing image attachments and utilized Work Manager for scheduled reminders, ensuring efficient background execution and resource management

The following functions are covered using concurrency: 

- Sync pets, and vaccines CRUD operations made  offline: for this functionality we used nested coroutines in which there is a thread to synchronize the pets and vaccines information that was changed when the application was offline. This thread controls that the user doesn't notice the change, but ensures that the data is properly uploaded to the database. the nested coroutines are used to make the proccess faster as some of the update processes can be made at the same time so the syncing process is as fast as possible. 


- Sync user CRUD operations made  offline:for this functionality a coroutine with IO dispatcher was created. This coroutine is in charge of checking if there are any pending changes for the user made while the application was offline. If there are changes then it uses the thread to upload the changes to the database. For the user it is only allowed to change the user name and phone, the email update is not available as it requires a Firebase connection.

- Notifications: The notifications function uses a worker which periodically checks if there are new events or alerts that the user should be aware of. To do this, it uses a coroutine with a Input/Ouput dispatcher configured to fecth the updates of new alerts or events. 

- Save files: This functionality uses a coroutine in which if the user is online, it creates a request on main thread to upload to firebase. If it is offline, it uses a coroutine to save the files on local storage and cache so they are uploaded when the connection is restored. 

- Home page refresh: previously the home page took a lot of time to load, to fix this we used a coroutine which is in charge of fetching the information for the home page. After this, the main thread uses this information to load the screen which results in a reduced time of execution and combines 2 threads. One thread with and input output dispatcher which fetches the information and the main thread which loads everything. 

### Local Storage

**Flutter**

The local storage strategies used in the flutter app were:

- Local DB: The app uses a local SQLite database through sqflite to persist structured offline data. This is where the app stores records that need to behave like real application data, such as users, pets, events, vaccines, vaccination relations, medicines, and the sync queue used to retry pending operations when the device comes back online. It also keeps app metadata there, which helps the app remember internal state across sessions.

- Shared Preferences: The app uses SharedPreferences for small pieces of simple key-value data that do not need a full database. In this project, it is mainly used to save user preferences such as the selected theme and whether notifications are enabled. It is also used to cache file path references for locally stored assets, so the app can quickly recover them without downloading or recreating the files every time. This is a lightweight solution for settings and shortcuts, not for large or complex data.

- App-specific files: The app stores downloaded or generated files in the device’s application support directory, inside an app_specific folder. This is used for local copies of assets, attachments, and other files that should remain available across app launches but do not belong in the public storage area. After saving a file, the app records its path in SharedPreferences so it can find the file again later. This approach combines durable file storage with fast lookup, which is useful for offline access and reusable media.

**Kotlin**

The local storage strategies used were:

- Relational and Preference Data: Demonstrated the ability to implement strategies for managing local storage  by utilizing RoomDB for structured entities like Pets and Vaccines, while using SharedPreferences for theme settings and local file systems for profile imagery.

- Persistent Reminders and State: Applied strategies for managing local storage  through RoomDB for tracking events and reminders, alongside DataStore and SharedPreferences to manage app-wide configurations and persistent states.

- File Handling and Cached Insights: Fulfilled the requirement to implement strategies for managing local storage  by storing event and vaccine attachments as local files, leveraging Hive or Redis for efficient data access, and caching smart recommendations locally for immediate user feedback.

More precisely these are the strategies used for local storage:

- Relational database: used for pets, vaccines, users and events. This included the creation of entities, DAOs, a mapper to unifiy the data for the database, and use in the repositories to keep the data updated. 

- Files: used for storing the photos created on offline mode. 

- Shared preferences and DataStore: the preferences of the user regarding notifications and theme configuration are stored on shared preferences. This allows the application to keep this data on a key value format which makes it easier to access and use. 


### Eventual Connectivity

**Flutter**

The eventual connectivy strategies used where:

- Data fetching strategy (Expiration policy): On the first request, it fetches data from the server and stores the response in memory cache. After that, it serves the cached data as long as the TTL for that feature has not expired. Once the TTL is over, the next request refreshes the data from the server and updates the cache. If the network request fails, the app falls back to the last valid cached response, so the user still sees data instead of an error whenever a usable cache exists.
- Cache then network: The app first checks the in-memory cache and serves that data while it is still valid according to the TTL. When the cache expires, it refreshes the data from the network and updates the cache. If the network request fails, the app falls back to the generic offline strategy, which is the local database.
- Offline option for features: After authentication (that requires internet), all features remain available offline, using local storage, cached responses, and queued sync operations.

**Kotlin**

The eventual connectivy strategies used where:

- Protected Views & Resource Access: We established "Protected Views" across core modules—including Pets, Vaccines, Events, NFC, and User Profiles—ensuring that the interface remains functional and informative even without an active connection.

- On-Demand Fetching (Pull Strategy): To optimize data usage and ensure the user has control over synchronization, we utilized pull-based fetching strategies, where data is retrieved or refreshed upon explicit user demand.


### Caching

**Flutter**

The caching strategies used were:
- LRU cache: The app uses an in-memory LRU-style cache through ResponseCacheService. It stores recent API responses in a LinkedHashMap, and every time an entry is read it gets moved to the most recent position. When a new item is added, the cache automatically removes the oldest entries if it grows beyond 100 items. This is useful for frequently requested data because it reduces repeated network calls while keeping memory usage controlled.

- Image cache: The app uses a shared image cache manager through AppImageCacheManager. It is configured with a stale period of 7 days and a maximum of 200 cached objects, so downloaded images can be reused across screens instead of being fetched again every time. This cache is used by image widgets and providers across the app, which improves scrolling performance and reduces network usage for profile photos, pet images, and other remote assets.

**Kotlin**

The caching strategies used were:

- LRU Cache: We implemented an LRU Cache to manage application state and entity information. This strategy ensures that the most relevant data remains in memory while automatically evicting the least accessed items when reaching defined memory thresholds.


- By integrating Picasso and Coil, we implemented automated strategies for image caching. These tools were configured to handle background image compression and dual-layer caching (disk and memory), significantly reducing data consumption and improving the visual loading speed of pet profiles and event attachments. 

The LRU Cache is used on:
* User cache: to allow for a faster retrieval of data the user main data including name, email and phone is stored on a LRU structure configured with timeout to avoid blocking other operations. When getUser() is called, the cache is checked first. If the user exists there, it’s returned immediately. If not, the app falls back to the database or API, then stores the result in the LRU cache for future access.

* Vaccine catalog cache: this allows to retrieve the vaccine catalog quickly. As this information is crucial to add vaccines and doesn't change constantly it is a good strategy to have this information in cache as it is called everytime a vaccine is created. 

* Events cache: this allows to retrieve the event quickly, to reduce latency in the connection. This allows for a better user experience as it decreases waiting times to read the event of a pet.

Picasso and Coil are used for efficient image loading and caching within the application. Both libraries handle image downloading, memory and disk caching, and automatic image transformations such as resizing and compression. 

## Ethics Video
[Ethics Video]()