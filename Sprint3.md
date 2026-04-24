# Sprint 3

* [Eventual Connectivity](#eventual-connectivity)
* [Business Questions](#business-questions)
* [Functionalities and Design Details](#functionalities-and-design-details)
    * [Functionalities](#functionalities)
    * [Business Questions](#business-questions-implemented-for-sprint-3)
    * [Multi-threading/ Concurrency](#multi-threading-concurrency)
    * [Local Storage](#local-storage)
    * [Eventual Connectivity](#eventual-connectivity)
    * [Caching](#caching)


## Eventual Connectivity

The application follows an online-first architecture with integrated strategies for eventual connectivity to ensure a reliable user experience in unstable network environments

We opted for a Pull-on-Demand strategy combined with Protected Views across all core modules (Pets, Vaccines, Events, NFC, and Profiles). This approach ensures data integrity by preventing synchronization conflicts. By allowing updates only when the device is online, we eliminate the complexity of resolving local-to-cloud merge conflicts while still providing read-only access to critical information through local RoomDB.


|Scenario | Application Behavior|
-- | --|
Stable Online Connection | The app enables full functionality, allowing users to perform all the tasks without interferences.
Complete Offline State | The app enters Protected View mode for Pets, Vaccines, Events, NFC, and Profiles, allowing users to view cached data while disabling update features to maintain data consistency.
Intermittent Connectivity | The system restricts document modifications to online-only status, ensuring that synchronization only occurs when a reliable connection is detected to prevent data corruption.
User-Initiated Refresh | Using a pull strategy, the app attempts to synchronize the latest data from the analytic pipeline only when the user explicitly requests any task while online.


## Business Questions 

### Type 1
-  Is the average time for loading cached pet profiles grater than our goal of 200ms?
-  Is the average latency of uploading vaccine or event attachments in online mode greater than our 2 seconds goal?

### Type 3
- What percentage of created events include all optional fields? 

This question allows us to identify what fields are the most important for the user when creating an event. If a lot of the optional fields are unused they may be unecessary and the event creation process can be simplified, which can improve the functionality and lead to a better user experience. 

- What is the most frequently uploaded file format within vaccines and events?

This question helps us identify which file format requires optimization to ensure the long-term scalability of this feature.

- Does the average weekly frequency of “Weight Log” entries justify developing a “Exercise Tracker”?

### Type 4
- Which pet is more commonly registered in the app between dogs and cats?
It gives helpful information for targeting consumers for ads or services that are specialized  in an specific specie. 

## Functionalities and Design Details

### Functionalities 

Here is the final list of features implemented in both platforms in this sprint, classified according to the requirements:

#### a. Sensor-Based Functionalities

- NFC Identity Management: Implementation of NFC Tag Anchoring and Reading. This uses the phone's Near Field Communication sensor to link a physical tag to a digital profile or instantly retrieve pet data from it.

- Document Digitalization: Integration of the Camera/Storage sensors for the Document Upload feature. This allows users to scan or upload physical vaccination cards and medical certificates directly to the cloud.

#### b. Type 2 Question (Business/Behavioral)

- Veterinary Engagement Tracker: A proactive In-App Notification that answers the question: “How much time has passed since the last vet visit reported by the user?” This serves as a behavioral trigger to encourage regular check-ups and medical consistency.

#### c. Context-Aware Functionalities (CAS)

- Visual Environment Adaptation (Dark Mode): The application monitors the system's UI context or ambient light levels to automatically toggle Dark Mode. This ensures the app is accessible and comfortable to use during night-time emergencies or in low-light environments.

#### d. Smart Features

- Vaccination Schedule Analyzer: A logic layer that analyzes medical history and care patterns. It automatically cross-references the pet's age and past records to identify overdue or missing vaccines, providing the user with a prioritized list of health allerts.

#### e. User Authentication

- Secure Access Control: Implementation of the complete Log-in and Sign-up (Account Creation) flow. This ensures that sensitive medical records and pet data are securely tethered to a verified user identity, maintaining data privacy and ownership.

#### f. External Services & Backend Connectivity

- Pet Management System (CRUD): A complete set of endpoints to Create, Read, Update, and Delete pet profiles. This allows users to register new pets, update their basic info (weight, age, breed), and remove profiles if necessary, ensuring the digital record is always current.

- Vaccination Record (CRUD): Full management of the vaccines. Users can add new vaccines, view the history, update batch numbers or dates, and delete erroneous entries.

- Medical & Health Events (CRUD): A dedicated module to manage pet Events (such as surgeries, allergies, or specific symptoms). By allowing users to Create, Read, Update, and Delete these events, the app centralizes fragmented health information into a chronological timeline stored in MongoDB.

### Business Questions implemented for Sprint 3

The Business Questions implemented are the 6 questions introduced in the section [Business Questions](#business-questions)

### Multi-threading/ Concurrency

**Flutter**

**Kotlin**

To meet the technical requirements, we implemented multi-threading asynchronous strategies  using Kotlin Coroutines and Work Manager:

- Asynchronous Implementation: Applied multi-threading asynchronous strategies  by utilizing Coroutine Dispatchers to manage Input/Output and Main thread operations, ensuring the app remains responsive during data synchronization.

- I/O Strategy Execution: Developed strategies  for handling NFC synchronization and Home View data loading through asynchronous threads to prevent UI blocking.

- Background and Task Management: Implemented multi-threading  for managing image attachments and utilized Work Manager for scheduled reminders, ensuring efficient background execution and resource management

### Local Storage

**Flutter**

**Kotlin**

The local storage strategies used were:

- Relational and Preference Data: Demonstrated the ability to implement strategies for managing local storage  by utilizing RoomDB for structured entities like Pets and Vaccines, while using SharedPreferences for theme settings and local file systems for profile imagery.

- Persistent Reminders and State: Applied strategies for managing local storage  through RoomDB for tracking events and reminders, alongside DataStore and SharedPreferences to manage app-wide configurations and persistent states.

- File Handling and Cached Insights: Fulfilled the requirement to implement strategies for managing local storage  by storing event and vaccine attachments as local files, leveraging Hive or Redis for efficient data access, and caching smart recommendations locally for immediate user feedback.

### Eventual Connectivity

**Flutter**

**Kotlin**

The eventual connectivy strategies used where:

- Protected Views & Resource Access: We established "Protected Views" across core modules—including Pets, Vaccines, Events, NFC, and User Profiles—ensuring that the interface remains functional and informative even without an active connection.

- On-Demand Fetching (Pull Strategy): To optimize data usage and ensure the user has control over synchronization, we utilized pull-based fetching strategies, where data is retrieved or refreshed upon explicit user demand.

### Caching

**Flutter**

**Kotlin**

The caching strategies used were:

- LRU Cache: We implemented an LRU Cache to manage application state and entity information. This strategy ensures that the most relevant data remains in memory while automatically evicting the least accessed items when reaching defined memory thresholds.

- By integrating Picasso and Coil, we implemented automated strategies for image caching. These tools were configured to handle background image compression and dual-layer caching (disk and memory), significantly reducing data consumption and improving the visual loading speed of pet profiles and event attachments. 