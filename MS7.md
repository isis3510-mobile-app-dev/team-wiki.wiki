# Micro Sprint 7

- [Smart features and CAS value proposition](#smart-features-and-cas-value-proposition)
- [Colour palette and its rational](#color-palette)
- [Fonts](#fonts)
- [Icons](#icons)
- [Images and Illustrations](#images-and-illustrations)
- [UI Prototype](#ui-prototype)
- [Navigational patterns](#navigational-patterns)

## Smart features and CAS value proposition

## Color Palette

We follow standard Android practices by using Material Design. This ensures the app feels familiar to Android users and is easy to navigate. Material Design gives us a clear set of rules to follow while still letting us personalize the look of the app.

To convey better our idea we decided to use the following Color Palette.

![color palette](https://github.com/user-attachments/assets/bff1f0b6-507c-4860-90b2-c08691c17376) 

This color palette follows the essenctial color guidelines, where there are a  maximum of five colors, three of which serve as accents. Mint Cream (#F6FCFB) serves as the base color, it provides a clean, open background for the entire app, but giving the app identity. Carbon Black (#191C1C) acts as the contrast color, it makes sure all text and icons are easy to read on any screen. The three accent colors, Pearl Aqua (#9FF2E2), Blue Spruce (#006A60), and White (#FFFFFF), form the brand identity.

We chose to use green adjacent colors, based on the color psychology. Green is widely associated with health, balance, and natural wellbeing, the same values our app stands for. This family of colors helps communicate harmony and growth, while also presenting a calm, soothing, and balanced environment that puts pet owners at ease.

It is worth noting that additional colors appear throughout the interface for specific functional purposes, such as icons, reminders, and health status warnings. However, these colors do not belong to the main set because they have a specific job to do, like telling the user what’s happening, instead of just being part of the design.

## Fonts

To make the app easily readable for the user the font Roboto was selected. This is a font which is stylish yet simple, giving the app a nice look without making it hard to read. The font can be seen on the following image.

![Roboto](https://github.com/user-attachments/assets/37e18246-8562-4b56-bbeb-fda33d754e47)

The specific styles that are used change depending the intentionality of the text. The uses can be divided into: titles, subtitles, button labels and regular text. The title font is Roboto Bold with sizes between 22-26px. The purpose of this style is to draw attention and stablish the hierachy of the screens, in which this text denotes important information. This style is used on the on-boarding screens to quickly catch the users eye, on the sign-in screen to showcase the app's name and on the other screen to show the title of the current screen. Some examples are displayed on the following image. In this image the orange squares are used to wrap the examples. It is also important to note that as this font denotes the first hierarchy it is most often used on the top part of the screens. 

![roboto bold](https://github.com/user-attachments/assets/3fef0b93-a579-421a-a630-d0b4545156e1)
 
Moving along, the subtitles use Roboto Semibold in sizes ranging from 12-16px. This style denotes the second level of hierarchy in the application, in doing so it is use for subtitles so the user can easily understand the sections of the application without much though. Some examples of the use of this font can be found on the main page to divide the section of pets and active events, on the screen of health record to delimiter the current section and filter and on the user profile to organize the different functions related to the account in logical modules. On the following image are shown examples of this style surrounded by orange boxes. 

![roboto semibold](https://github.com/user-attachments/assets/9b108eca-57d3-4842-920b-69e117d79aff)

The button labels are next on the style definition. To gather the user attention and make them easily readable without feeling overbearing the main buttons use Roboto Medium in sizes 14-16px. Some of the screens in which this style can be found include the sing in and sign up screen, in which the buttons of Sign In and Create Account use this font. Other examples include the screens of pet, vaccines and event creation in which the buttons that are used to move between step use this font, and finally, this font is used on the buttons for filtering include in the health records screen. The use of a distintive font for certain important buttons is considered important as it gives relevance to them, makes them more visually pleasing and helps the user understand the distribution of each screen. The next figure presents examples of this font inside the app. 

![roboto medium](https://github.com/user-attachments/assets/cfcb54c8-0414-45a5-be5c-1ed52e592a4e)

 
The final level of hierarchy is for the regular text which uses Roboto Regular with sizes ranging from 12 to 15 px. This font is used for text that doesn't require boldness, includes longer information or requires a smaller size. It can be seen on the information of the multiple pet cards, the label inside the buttons on the forms for adding vaccines, pets and events, and on description inside the profile view. The example of this hierarchy is shown on the following picture. 

![roboto regular](https://github.com/user-attachments/assets/835b1573-3f0d-4bc4-b07e-492f0e54201d)


## Icons

Icons are an essential part of the user interface because they allow users to quickly understand actions, categories, and system states without needing to read long text descriptions. In our application, icons help simplify navigation and make the interface more intuitive, especially when users need to access information quickly.

The icon system follows a minimal and consistent visual style inspired by Material Design guidelines. All icons share similar characteristics such as rounded shapes, consistent stroke thickness, and a simple outline style. Maintaining this visual consistency helps users recognize patterns across the application and improves the overall usability of the interface. To keep the interface organized and easy to understand, the icons used in the application were grouped into different functional categories according to their purpose.

**Brand Icons**

<img width="226" height="113" alt="Logos" src="https://github.com/user-attachments/assets/91173e2c-e3f7-41a4-ae8a-bf5253842d69" />

These icons represent the identity of the application. The primary logo appears in the onboarding and authentication screens, while a secondary version of the logo is used in contexts where a lighter visual element is more appropriate.

**Communication Icons**

<img width="284" height="90" alt="SocialMedia" src="https://github.com/user-attachments/assets/1bdf8ab6-dc49-4df9-b1e3-a4171225ff1e" />

Some icons represent communication channels that allow users to interact with external services or contact pet owners. These include icons for Google authentication, SMS, phone calls, and sharing information. They are mainly used in situations where a lost pet needs to be reported or when contact information must be shared quickly.

**Pet Information Icons**

<img width="407" height="94" alt="PetRelated" src="https://github.com/user-attachments/assets/d22152c6-1411-4d5a-859e-0f5839da58fc" />

This group of icons represents attributes related to pets, such as species (dog or cat), age, weight, and gender. These icons appear in the pet registration forms and pet profiles to visually support the information entered by the user and make it easier to identify different characteristics of each pet.

**Status Icons**

<img width="367" height="185" alt="Status" src="https://github.com/user-attachments/assets/17cef014-f761-4dda-bb17-f40c2844fbb6" />


Status icons communicate the current state of different actions or health-related events. For example, green icons represent successful actions or completed tasks, yellow icons indicate warnings or pending actions, and blue icons represent scheduled events. Notification icons are also used to alert users about reminders or important updates related to their pets.

**Event Type Icons**

<img width="299" height="101" alt="EventType" src="https://github.com/user-attachments/assets/22081143-9488-4b3b-896f-8f981f0cdca4" />


These icons represent different types of veterinary events within the application, such as vet check-ups, emergencies, or dental visits. They are mainly used in the calendar and event sections, helping users quickly recognize the type of appointment associated with each event.

**Settings Icons**

<img width="551" height="139" alt="Settings" src="https://github.com/user-attachments/assets/cf6ce36c-0b0b-44d5-9fc9-0d2ee8c58aaf" />


The settings section includes icons that represent different configuration options, such as profile settings, email, phone, notifications, dark mode, offline mode, and sign out. These icons help organize the settings menu and allow users to quickly find the option they need.

**Navigation Icons**

<img width="740" height="204" alt="Features and Tabs" src="https://github.com/user-attachments/assets/f9cbb29f-6951-4693-9560-93a39770d3b1" />


Finally, navigation icons are used for the main sections of the application. These icons appear in the bottom navigation bar and represent the core functionalities of the app, including Home, Pets, Records, Calendar, Profile, NFC scanning, Lost mode, and Vaccine registry. Using recognizable icons for navigation allows users to move through the application efficiently and understand the purpose of each section at a glance.

## Images and Illustrations

Images and illustrations are used in the application to support visual communication and make the interface more engaging for the user. While icons are mainly used to represent actions or categories, illustrations help explain concepts, introduce features, and create a more friendly experience for pet owners interacting with the app.

The illustrations follow a simple and clean visual style that matches the overall color palette of the application. Rounded shapes, soft gradients, and pet-related visuals reinforce the idea of care, safety, and wellbeing, which are core values of the application.

Illustrations are mainly used in three contexts within the interface.

<img width="1200" alt="illustrations" src="https://github.com/user-attachments/assets/9c02a873-55d4-4105-ae7c-9cc4e4502fa1" />

**Onboarding and Welcome Screens**

Illustrations appear in the first screens that users see when opening the application. These visuals help introduce the purpose of the app in a more approachable way. For example, pet illustrations are used to represent the process of registering a pet or managing its medical information. This helps create an emotional connection with the user and makes the onboarding process feel more friendly and intuitive.

**Feature Explanation**

Some illustrations are used to visually explain specific features of the application. For example, the NFC illustration helps users understand how the NFC tag system works and how it can be used to identify a lost pet or access important information quickly. Instead of relying only on text, the illustration communicates the idea in a more immediate and understandable way.

**Health and Event Visualization**

Illustrations are also used to represent health-related information, such as vaccination timelines or event status indicators. These visuals allow users to quickly understand the state of a vaccine or medical event (completed, pending, or overdue) without needing to read detailed descriptions.

Overall, the use of illustrations helps make the application feel more approachable and easier to understand. By combining functional icons with supportive illustrations, the interface becomes clearer, more visually appealing, and better suited for everyday use by pet owners.

## UI Prototype

## Navigational Patterns
PetCare follows a modern, highly structured Android navigational framework. It prioritizes quick access to urgent health data while maintaining a flat hierarchy. Here are the primary navigational patterns our app has:

**1. Primary Navigation: Bottom Navigation Bar**

The app uses a persistent Bottom Navigation Bar as the top-level navigation strategy. This allows users to switch between the five core funtions of the app with a single tap:

- Home: A dashboard overview of alerts and active events.

- Pets: A management list of all animals in the user's care.

- Records: A centralized repository for medical history and vaccines.

- Calendar: A chronological view of appointments and tasks.

- Profile: Personal settings and account management.

<img width="442" height="66" alt="image" src="https://github.com/user-attachments/assets/37d30bf3-b3c4-4143-bd24-aec757d543d8" />


**2. Hub-and-Spoke Pattern**

The Home Dashboard acts as the "Hub." From here, the user is directed to specific detailed screens via high-priority widgets:

Overdue Alerts: Tapping the yellow "Overdue Vaccines" banner navigates the user directly to the information related to the pending vaccine.

Active Events: Tapping a specific "Vet Check-up" card leads to the Calendar entry with the appointment info.

<img width="427" height="237" alt="image" src="https://github.com/user-attachments/assets/3ad0451d-a122-45a1-9821-a2231174e3d6" />


**3. Toggled Segmented Control (Top Tabs)**

Within various screens, the app uses segmented tabs to filter content without changing the global context:

**NFC Screen:** Switches between "Read Tag" and "Write Tag."

**Pets Screen:** Filters the list by "All Pets," "Healthy," "Vaccine Due," or "Lost."

**Records Screen:** Filters by "All," "Vaccines," or "Events."

<img width="427" height="136" alt="image" src="https://github.com/user-attachments/assets/f8f81ad1-4f58-4ccb-a057-04febcc8b913" />
<img width="390" height="136" alt="image" src="https://github.com/user-attachments/assets/bd43c8e2-d728-47b8-bf4b-6936fc1ca749" />
<img width="370" height="136" alt="image" src="https://github.com/user-attachments/assets/c6f952ff-c95d-4b79-b7ed-84b5098a3865" />

**4. Nested/Hierarchical Drill-down**

The app uses standard List-to-Detail navigation:
- On the Pets screen, each pet card has a chevron (>) indicating a drill-down into that specific pet's full profile.

<img width="266" height="120" alt="image" src="https://github.com/user-attachments/assets/abf1916e-63cb-488c-bba8-b77daf87706b" />


**5. Global Shortcuts (Utility Navigation)**
At the top right of the Home screen, two specific icons provide "Fast-Track" navigation:

- NFC Icon: Instant access to the scanner (crucial for emergency context).

- In app Notification Bell: Centralized access to all system and health alerts.

<img width="128" height="63" alt="image" src="https://github.com/user-attachments/assets/03f7e15e-d8e5-4585-8e5e-e24a0b58ad9f" />