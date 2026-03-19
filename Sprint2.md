# Sprint 2

## Index
- [Business Questions](#business-questions)
- [Analytics Pipeline](#analytics-pipeline)
- [Architectural Design](#architectural-design)
- [Implemented Features](#implemented-features)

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


### Type 5

**1. What are the screens on which our users spend the most time and are exposed to ads the longest?**

The ad zones located in those screens can have a higher fee for advertisers, so our revenue increases, and we can show personalized ads to each user depending on the screens they spend the most time on. We improve our revenue and user experience, this makes this question a Type 2 and Type 4 question.

## Analytics Pipeline
<img width="2816" height="1536" alt="pipeline diagram" src="https://github.com/user-attachments/assets/3afd72d1-41a0-4903-9cc3-0ec8b6919659" />

This data analytics pipeline utilizes a classic ETL (Extract, Transform, Load) approach to process raw data from your MongoDB database into actionable insights within Power BI. To ensure optimal application performance and prevent lag for end-users, the connection is established via a MongoDB ODBC driver pointing specifically to a read-only secondary node replica set. This foundational step seamlessly moves critical Logs/Performance, UserInteractions, and SessionData JSON documents from the operational database to the staging area without disrupting the primary application services.

Once the data is ingested, Power BI's Power Query engine performs transformations to specifically address the business questions. Performance metrics are calculated by averaging timestamps to monitor the crucial 10ms NFC response goal and the 1.5s cloud synchronization limit (Type 1). Simultaneously, usability is assessed by counting user interaction events within medical registry sessions to verify if users complete the flow within the targeted four clicks (Type 3). Finally, screen time and monetization potential (Type 5) are determined by aggregating session durations per screen.

The pipeline culminates in an interactive Power BI dashboard designed to provide immediate visual feedback for efficient decision-making. Gauges and line charts monitor system performance thresholds, providing alerts if the 10ms NFC goal is missed, while histograms track the complexity of user registration flows to ensure a friendly experience. Furthermore, prioritized bar charts highlight top screens by user engagement, directly guiding ad pricing strategies. This comprehensive analytics stack effectively transforms fragmented operational data into key performance indicators, supporting your goal of centralizing pet health information into a highly efficient, user-centric digital ecosystem.


## Architectural Design

## Implemented Features