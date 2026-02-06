# Micro Sprint 3

- [Brainstorming Process](#brainstorming-process)
- [Decision Process](#decision-process)
- [Empathy Maps](#empathy-maps)
- [Personas](#personas)
- [Solution](#solution)

## Brainstorming Process

**Short problem description for reference:** There is a lot of fragmentation in the information related to a pet's health. Given that an animal's medical history, vaccinations, treatments, and routine care can be spread across different information channels, it is important to have a centralized platform that helps store and manage everything in one single place for the pet owners or veterinarians to use. 

The six members of the group joined a Zoom meeting for the brainstorming process. We used Miro as our tool because it allows for collaborative work on the same board and offers different tools, options, and templates for jotting down ideas and organizing them. Importantly, we worked as a team during the whole brainstorming session, without delegating or dividing tasks between us, as hearing and discussing ideas among all of us enhances idea generation. 

The first part of the session was dedicated to the *diverge* and *converge* phases of the Ideate step of the Design Thinking process. We assigned a space on the board to write all the ideas that came to our minds without judging them, to diverge and think about all the possible features and options our solution could have.

<img width="800" height="364" alt="image" src="https://github.com/user-attachments/assets/4cce686d-a0ef-4658-bebb-70104f60ac74" />

## MoSCoW Method

After we wrote down all the ideas we could think of, the *converge* phase began, for which we used the help of the MoSCoW method. This method describes a framework to prioritize requirements in agile development. This way, the MoSCoW method divides requirements into four categories: **M**ust have, **S**hould have, **Co**uld have, and **W**on't have:

* Must Have (M): Critical, non-negotiable features. The project fails, or is not viable, without these.
* Should Have (S): Important, high-value, but not vital for the current time-boxed delivery.
* Could Have (Co): features that improve user experience but have minimal impact if left out.
* Won't Have (W): Items agreed to be out of scope for this specific release or timeline, often deferred for future development.

As the team is comprised of 6 members, we need to implement at least 12 features, so we decided that in the Must Have category we would place all the feature ideas that would be the most crucial for the users, and in Should Have, the ideas that we could use as replacements if the course requires us to pivot and change our main features for the deliverable requirements. Using these four categories, we avoid selecting ideas because they sound easy, fun, or challenging, and instead select them based on what the project really needs to succeed, with our potential users in mind.

<img width="700" height="402" alt="image" src="https://github.com/user-attachments/assets/31bf587a-59e4-41e4-af8a-4ac79b5686e9" />

These were the main feature ideas selected from the process:

1. User authentication
2. Include a vaccination registry
3. The owner registers their pets.
4. Upload and index medical records.
5. NFC Tags for pet identification.
6. Multiple pets per owner, and multiple owners per pet.
7. Supports domestic pets (dogs, cats).
8. Allow the owner to report the pet as lost.
9. Medicine registry.
10. Include contact information in NFC tag features to identify the pet and the owner's contact information.
11. Calendar events for vaccination for vaccine booster or deworming events.
12. PDF generation for printable information.
13. Contact the nearest or preferred veterinary clinic.
14. Connect the DB with the vet clinic's DB for the pet's EHR record access.

[Brainstorm Board](https://miro.com/app/board/uXjVGJUp8qY=/?share_link_id=79521324721)

## Decision Process

This process was done with the brainstorming process described in the previous section. The main problem can be divided into various smaller problems, focused on different scenarios; for example, the EHR management inside the veterinary clinic is a problem that can be considered different from the pet's information fragmentation suffered by the pet's owner. Additionally, a different problem is encountered in the scenario where the pet gets lost, and there is no easy way of finding it. During the *diverge* phase, we wrote down features applicable to the solution of any of the specific problems, and we thought about useful ideas for the veterinarians, the owners, or daycare organizations. This way we diverged both on feature ideas but also on the problems faced by the different personas and users (refer to the figures and evidence included in the [Brainstorming](#brainstorming-process) section).

Afterwards, during our discussion in the *converge* phase, we concluded that we could reach more users if we focused on an idea with features tailored towards pet owners. When creating our empathy maps, we observed that there could be a bigger impact if pet owners could organize their information, as not only they would benefit, but sometimes veterinarians can also benefit from having a customer base of pet owners with organized medical records of their pets. This was the main driving force that made us prioritize pet-owner-based feature ideas, instead of veterinarian-based feature ideas. Following this conclusion, we used the MoSCoW method to choose the app idea for the semester as described in the [section above](#moscow-method).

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




## Personas
### Healthcare Employee in Animal Sanity Campaigns
<img width="1700" height="1636" alt="Persona-gn24_1" src="https://github.com/user-attachments/assets/425661b5-5ca1-4975-916f-29acbfbe7e43" />

### Responsible Pet Owner
<img width="1700" height="1636" alt="Persona2" src="https://github.com/user-attachments/assets/93e749e7-43d1-4e4c-a400-ed9bd0e55144" />

### Veterinarian
![UserPersonaVet](https://github.com/user-attachments/assets/8d2b7996-8aa2-4c67-86c9-f35fa9b76f45)

## Solution

The proposed solution is a mobile application designed to consolidate fragmented pet health data into a single, accessible digital ecosystem. By moving away from physical records and scattered digital messages, the app will be used as a single source of truth for a pet's medical history.

The solution addresses the problem through data centralization and automated scheduling. By allowing owners to digitize medical records, register vaccinations, and utilize NFC technology for quick identification, the app ensures that critical information is available instantly, whether during a routine check-up or an emergency.

### Targeted Users

* **Pet Owners and Caregivers**: Individuals managing health schedules for one or more animals.
* **Pet Parents of debilitated or chronic patients**: Users needing to track long-term health trends, medications, vaccinations, and vet visits.

### Core Features
* **Pet and Vaccine Registry**: Provides a digital ledger of all pets and their immunization history.

* **Medical & Medicine Registry:** Centralizes surgeries, allergies, and current prescriptions to prevent medication errors.

* **NFC Tag Integration:** Allows for instant access to a pet's profile or contact info via a physical tag, useful if a pet is lost or in an emergency.

* **Multi-User Support:** Ensures all caregivers are synchronized, preventing double-dosing of medicine or missed appointments.