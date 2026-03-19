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



## Architectural Design

## Implemented Features