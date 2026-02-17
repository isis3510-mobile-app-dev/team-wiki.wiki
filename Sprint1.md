# Sprint 1

- [Problem](#problem)
- [Solution](#solution)
    - [Revenue Model](#revenue-model)
    - [Value Proposal](#value-proposal)
- [PAS](#pas)
- [Context Canvas](#context-canvas)
- [Personas](#personas)
    - [Prospective Personas](#prospective-personas)
    - [Analytics Persona](#analytics-persona)
- [Empathy Maps](#empathy-maps)
- [Business Questions](#business-questions)
- [VD Map](#vd-map)
- [Functional Scenarios](#functional-scenarios)
- [Quality Scenarios](#quality-scenarios)

## Problem

Pet owners often struggle to keep track of their animals’ medical history, vaccinations, treatments, and routine care across multiple veterinarians, clinics, and formats (paper records, WhatsApp messages, scattered emails). This fragmentation makes it difficult to access critical information in emergencies, remember upcoming vaccines or deworming dates, and monitor long‑term health trends like weight changes or chronic conditions.

## Solution

The proposed solution is a mobile app that centralizes fragmented pet health data into a single, synchronized digital profile. By integrating a vaccination and medicine registry with multi-user support, the app eliminates reliance on physical records and ensures all caregivers have real-time access to a pet's medical history. The system utilizes automated notifications and NFC-enabled identification to streamline preventative care and improve emergency response, transforming scattered information into an actionable health management tool.

### Core Features
* **Pet and Vaccine Registry**: Provides a digital ledger of all pets and their immunization history.

* **Medical & Medicine Registry:** Centralizes surgeries, allergies, and current prescriptions to prevent medication errors.

* **NFC Tag Integration:** Allows for instant access to a pet's profile or contact info via a physical tag, useful if a pet is lost or in an emergency.

* **Multi-User Support:** Ensures all caregivers are synchronized, preventing double-dosing of medicine or missed appointments.

### Revenue Model

The proposed revenue model for this app is freemium. Under this model the user can access some basic features but needs to pay a subscription to access all features and remove ads. This model is considered for the solution as it gives the user the ability to use the application without any initial cost. This could help the application gain traction and visibility as it is discovered by the general public. While this model also motivates users to unlock more specialized features to have an even better experience. 

The ads that are going to be used in the free app are oriented to pets and their cares to make them less intrusive but allows the developers to make contact with different pet related companies. Finally, to ensure that the users are still engaged with the solution, some key features are maintained in both versions. 

The features that are included in the basic plan are:

* Add 1 pet per profile.
* Register medical records and medication for that pet.
* Use the NFC tag integration feature.
* Receive notifications about registered appointments, medicine intake and vaccines. 
* Upload up to 10 documents. 

While the subscription unlocks the following features:

* Add multiples pets to the app.
* Associate multiple owner profiles with different pets. 
* Access the integratred chatbot for personalized help and tips regarding your pet.
* Receive smart notifications and reminders of check-ups, vaccines and more depending on the age, breed and health needs of your pet. 
* Upload an unlimited number of documents. 
* Remove all ads. 


### Value Proposal

This app is the all-in-one solution for managing and storing your pet's information. While other apps focus on just storing information, or reporting a pet as lost, this solution integrates multiple options to give the users the best experience possible. The core functionalities of the app allow it to properly store the information in multiple ways to make it easier for the user, get specialized help by using the chatbot, report your pet as lost and get their data using an NFC tag, and track all appointments, medications and cares the pet has received. With this, the application is perfect for those who need a simple solution that to the daily problem of managing all the information associated with a pet in an orderly, easy to read, and innovative way. 

## PAS

## Context Canvas
![Context canvas](https://github.com/user-attachments/assets/9608b6f5-e7a7-4ef1-9483-30536742f812)

## Personas

### Analytics Persona
#### Healthcare Employee in Animal Sanity Campaigns
![Heathcare Employee](https://github.com/user-attachments/assets/425661b5-5ca1-4975-916f-29acbfbe7e43)

#### Responsible Pet Owner
![Pet Owner](https://github.com/user-attachments/assets/f17be181-3379-4d37-a136-f746fef99545)


#### Veterinarian
![UserPersonaVet](https://github.com/user-attachments/assets/8d2b7996-8aa2-4c67-86c9-f35fa9b76f45)

### Prospective Personas

## Empathy Maps

### Pet Owner
<img width="650" height="850" alt="Empathy map pet owner" src="https://github.com/user-attachments/assets/888765c1-b85f-4854-ae28-7abd115a83e0" />

### Veterinarian
<img width="633" height="836" alt="Empathy map vet" src="https://github.com/user-attachments/assets/29cb71a6-4023-4d06-9728-3b44d04fb8d6" />

### Worker on a shelter
<img width="633" height="836" alt="Empathy map shelter" src="https://github.com/user-attachments/assets/b1e16a60-b028-4ba2-a71f-c8ced9b43f39" />

### Civilian scared of dogs
<img width="633" height="836" alt="image" src="https://github.com/user-attachments/assets/0925d7cb-888e-41f2-b252-fa21cc82555e" />

### Employee in Animal Sanity Campaigns
<img width="611" height="830" alt="image" src="https://github.com/user-attachments/assets/ab70191a-8c3c-4e63-9260-681917c1b7f7" />


## Business Questions

### Type 1

1. Is the average time of retrieving the pet’s information via the NFC functionality greater than the goal of 10ms?
    - If it is, then we need to change the app’s behavior because it impacts the app's quality as perceived by the users, and a quick retrieval is vital for emergencies.
    - If the time is less than the goal, then we are accomplishing our goal.

2. Is the average latency for synchronizing pet profiles with the cloud server greater than 1.5 seconds on a standard internet connection?
    - If it is, the data payload must be compressed or the sync logic changed to an incremental model. If it is less, the network communication is performing as intended.

### Type 2

1. How much time has passed since the last vet visit reported by the user?
    - It allows us to know if the app is being used regularly, and helps us profile the user and how often they use the app. 
    - In case the time is greater than 2 months, there is a need to create systems (such as a notification system) to encourage the user to use the app.
 
2. Is the topic being discussed by the user with the Chatbot a High Urgency topic?
    - If the answer is yes, the app will display a "Nearby Vet Map" or a "Call Vet" button. This improves the user's experience by showing them a path of action and provides the user with a way to solve their pet’s current issue.

3. How many days have passed since the last medicine intake?
    - Depending on the medicine, it allows notifications depending on the type of medicine. For example, a dewormer must be taken every 3 to 6 months to ensure the health of the pet. But a recurrent medicine, such as insulin, must be consumed daily.

4. Is the current status of essential vaccinations based on the pet's age and species up to date?
   - If the answer is no, send a notification to remember to take the pet to your vet for a checkup and to get their vaccine booster. 

### Type 3

1. What is the most used feature for saving a pet’s information? 
    - This question tries to find out if the user tends to save their pet’s information more by typing it or by uploading documents. 
    - With this, the developers can make decisions about which option to prioritize. If the answer is typing information, complementary functions like voice dictation or improved forms can be added. Otherwise, image-to-text recognition or a similar function can be added.

2. How many clicks does it take the user to register a new data entry in the medical registry?
    - This question allows us to know how friendly the feature is, and if it's taking more than 4 clicks, we should evaluate the flow of the feature.

3. In the current market, what percentage of competitor apps offer "Telemedicine Integration" as a core feature?
    - If yes, prioritize adding this feature in the next roadmap to stay competitive.

4. For the apps that offer "Telemedicine Integration", how many clicks, on average, are required for the user to access the feature?
    - If we are going to implement the feature, we can consider using as many clicks as the average number, or fewer, to stand out from the competition if the users are interested in using the feature.

5. How many users have registered a vaccination event within 7 days of receiving the “Booster Required” notification?
    - It allows us to check the effectiveness of the notifications on the app. If the numbers are really low, then alternative methods for alerting the user can be thought of and implemented, so the urgency is greater.

### Type 4

1. Given that the app collects clinical data from registered pets, what are the most prescribed medicines registered by users on the app?
    - This information can be sold to pet pharmacies so they know what locations need a restock, or they can run promotions addressing those medicines. 

2. What are the percentages of emergency reports (via chat, logged event, or emergency button clicks) by pet breed?
    - This information reveals the pet breeds and pet health profiles that suffer the most emergencies, which is information that can be sold to pet insurance companies and veterinary clinics, so they can adjust their insurance pricing or stock proper materials and supplies, respectively. 

### Type 5

1. What are the screens on which our users spend the most time and are exposed to ads the longest?
    - The ad zones located in those screens can have a higher fee for advertisers, so our revenue increases, and we can show personalized ads to each user depending on the screens they spend the most time on. We improve our revenue and user experience.

2. Does the high frequency of uploading PDFs (more than 10 per year) correlate with a high user retention rate, and would limiting free storage to 5 documents increase subscription upgrades to the premium tier without increasing the app's churn rate?
    - The question evaluates the use and value of a feature. If the feature is not being used as much, it can be changed and improved. When the feature has high usage, then the data collected from our users can be used to consider generating value from it within our monetization strategy. 

## VD Map

FALTA PEGAR LA IMAGEN CON EL VD MAP EXTENDIDO

[VD Map in Drawio](https://drive.google.com/file/d/1pAAMDwyZIq5ZUxNEHMvkybS1WNKvQbom/view?usp=sharing)

## Functional Scenarios

Scenario | User Action | System Response | Execution Context
-- | -- | -- | --
FS1 – Pet owner reviews and updates pet medical history | Maria, a pet owner, opens the app, selects one of her pets, reviews its medical history, and uploads a new vaccination document after a vet visit. | The system displays the pet profile and medical records, validates the uploaded document, stores it securely, and updates the pet’s medical history. | Maria is authenticated as the pet owner; the pet profile already exists; network connectivity is available; internal state is updated with a new medical record.
FS2 – Health worker registers vaccination during a campaign | Camila, a health worker, scans a pet’s NFC tag during a vaccination campaign and enters new vaccination information. | The system retrieves the pet profile, validates the vaccination data, and stores the new vaccination record in the system. | Camila is authenticated with health-worker permissions; the pet is already registered; connectivity may be limited; internal state updates the pet’s vaccination status.

## Quality Scenarios
| Element | Quality Scenario 1 | Quality Scenario 2 |
|-------|-------------------|-------------------|
| **Scenario name** | Loss of internet connection during medical data upload | Offline emergency identification of an unknown pet |
| **Quality attributes** | Resilience, availability | Availability, reliability |
| **App status and context** | The mobile app is uploading medical records and vaccination data to the remote backend service. | A person finds a pet and scans its NFC tag using the mobile app to access emergency information. |
| **Changes in the context** | The user moves to an area with poor network coverage and the internet connection is lost. | The pet does not belong to the user and there is no prior information stored locally. Additionally, there is no internet connection available. |
| **System reaction** | The app stores the data locally, notifies the user about the connection issue, and schedules the upload to be retried automatically when connectivity is restored. | The app displays the minimal emergency information stored in the NFC tag (pet name and owner contact) and informs the user that full medical records are unavailable due to connectivity limitations. |
