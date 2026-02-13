# Micro Sprint 4

- [Problem](#problem)
- [Solution](#solution)
- [Analytics Persona](#analytics-persona)
- [PAS](#pas)
- [Context Canvas](#context-canvas)
- [Business Questions](#business-questions)
- [VD Map](#vd-map)

## Problem

Pet owners often struggle to keep track of their animals’ medical history, vaccinations, treatments, and routine care across multiple veterinarians, clinics, and formats (paper records, WhatsApp messages, scattered emails). This fragmentation makes it difficult to access critical information in emergencies, remember upcoming vaccines or deworming dates, and monitor long‑term health trends like weight changes or chronic conditions.

## Solution

The proposed solution is a centralized mobile platform that consolidates fragmented pet health data into a single, synchronized digital profile. By integrating a vaccination and medicine registry with multi-user support, the app eliminates reliance on physical records and ensures all caregivers have real-time access to a pet's medical history. The system utilizes automated notifications and NFC-enabled identification to streamline preventative care and improve emergency response, transforming scattered information into an actionable health management tool.

## Analytics Persona
![AnalyticsPersona](https://github.com/user-attachments/assets/ea277d8e-9e8d-46be-bf29-ad0f421cf853)

## PAS

| # | Problem | Current Alternatives | Proposed Solution |
| --- | --- | --- | --- |
| 1 | Animal medical records are spread across clinics, shelters, and campaigns | Physical documents, folders and separate spreadsheets | A centralized digital system to store animal health records |
| 2 | Animal health information is often incomplete or not updated | Manual updates and relying on owner memory | A shared platform where information can be updated in real time | 
| 3 | It is hard to verify if an animal has already been vaccinated | Asking owners or checking paper vaccination cards | Digital access to each animal’s vaccination history |
| 4 | Animals may receive the same treatment more than once during campaigns | Manually checking paper records | System alerts that help identify duplicated treatments |
| 5 | Public health resources are not always used efficiently | Decisions based on estimates and previous experience | Data based insights to prioritize zones and interventions |
| 6 | There is limited visibility of animal health risks by location | Anecdotal information and fragmented data | Aggregated dashboards showing health risks by area |
| 7 | Animal shelters have messy documents of medical reports of the animals | Manual classification and storage | Possibility to have multiple animals information shared by different people |
| 8 | Pet owners usually forget vaccination or medical control dates | Informal reminders on paper or calendar apps | Automatic notification system |
| 9 | In emergency situations, third parties don't have easy access to animal's information | Difficult research on information based on calling or veterinarian assistance | NFC identification that holds all the information needed |
| 10 | There is no clear tracking of chronic conditions over time | Isolated observation or unclear follow up | Time based weight, symptoms and treatment tracking |
| 11 | When multiple caregivers are involved, care coordinations become difficult | Informal communication between caregivers | Shared profiles with automatic update |
| 12 | New veterinarians requires repeating medical records building and exams | Medical records are recreated from scratch | Portable, standarized medical records |

## Context Canvas
![Context canvas](https://github.com/user-attachments/assets/9608b6f5-e7a7-4ef1-9483-30536742f812)


## Business Questions
### Type 1
- Is the average time of retrieving the pet’s information via the NFC functionality greater than the goal of 10ms?
    - If it is, then we need to change the app’s behavior because it impacts the app's quality as perceived by the users, and a quick retrieval is vital for emergencies.
    - If the time is less than the goal, then we are accomplishing our goal.

### Type 2
- How much time has passed since the last vet visit reported by the user?
    - It allows us to know if the app is being used regularly, and helps us profile the user and how often they use the app. 
    - In case the time is greater than 2 months, there is a need to create systems (such as a notification system) to encourage the user to use the app. 
- Is the topic being discussed by the user with the Chatbot a High Urgency topic?
    - If the answer is yes, the app will display a "Nearby Vet Map" or a "Call Vet" button. This improves the user's experience by showing them a path of action and provides the user with a way to solve their pet’s current issue.
- How many days have passed since the last medicine intake?
    - Depending on the medicine, it allows notifications depending on the type of medicine. For example, a dewormer must be taken every 3 to 6 months to ensure the health of the pet. But a recurrent medicine, such as insulin, must be consumed daily.
- Is the current status of essential vaccinations based on the pet's age and species up to date?
  - If the answer is no, send a notification to remember to take the pet to your pet for a checkup and to get their vaccine booster. 

### Type 3
- What is the most used feature for saving a pet’s information? 
    - This question tries to find out if the user tends to save their pet’s information more by typing it or by uploading documents. 
    - With this, the developers can make decisions about which option to prioritize. If the answer is typing information, complementary functions like voice dictation or improved forms can be added. Else, image to text recognition or similar function can be added. 
- How many clicks does it take the user to register a new data entry of the medical registry?
    - This question allows us to know how friendly the feature is, and if it's taking more than 4 clicks, we should evaluate the flow of the feature. 
- In the current market, what percentage of competitor apps offer "Telemedicine Integration" as a core feature?
    - If yes, prioritize adding this feature in the next roadmap to stay competitive. 
- For the apps that offer "Telemedicine Integration", how many clicks, on average, are required for the user to access the feature?
    - If we are going to implement the feature, we can consider using as many clicks as the average number, or fewer to stand out from the competition if the users are interested in using the feature.
- How many users have registered a vaccination event within 7 days of receiving the “Booster Required” notification?
    - It allows us to check the effectiveness of the notifications on the app. If the numbers are really low, then alternative methods for alerting the user can be thought of and implemented so the urgency is greater.


### Type 4

- Given that the revenue model is based on ads, what are the most prescribed medicines registered by users on the app?
    - This information can be sold to pet pharmacies so they know what locations need a restock, or they can run promotions addressing those medicines. 

### Type 5
- What are the screens in which our users spend the most time and are exposed to ads the longest?
    - The ad zones located in those screens can have a higher fee for advertisers, so our revenue increases, and we can show personalized ads to each user depending on the screens they spend the most time on. We improve our revenue and user experience.


## VD Map

<img width="1200" height="1368" alt="VD Map drawio" src="https://github.com/user-attachments/assets/b1d1cbc8-c2af-4b97-97d8-a746de07df0a" />


[VD Map in Drawio](https://drive.google.com/file/d/1pAAMDwyZIq5ZUxNEHMvkybS1WNKvQbom/view?usp=sharing)