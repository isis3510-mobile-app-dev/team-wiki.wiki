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