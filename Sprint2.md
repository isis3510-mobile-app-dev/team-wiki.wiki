# Sprint 2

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

**2. Is the current status of essential vaccinations based on the pet's age and species up to date?**

If the answer is no, send a notification to remember to take the pet to your vet for a checkup and to get their vaccine booster.

### Type 3
**1. What is the most used feature for saving a pet’s information?**

This question tries to find out if the user tends to save their pet’s information more by typing it or by uploading documents.
With this, the developers can make decisions about which option to prioritize. If the answer is typing information, complementary functions like voice dictation or improved forms can be added. Otherwise, image-to-text recognition or a similar function can be added.


### Type 5

**1. What are the screens on which our users spend the most time and are exposed to ads the longest?**

The ad zones located in those screens can have a higher fee for advertisers, so our revenue increases, and we can show personalized ads to each user depending on the screens they spend the most time on. We improve our revenue and user experience, this makes this question a Type 2 and Type 4 question.

## Analytics Pipeline



## Architectural Design