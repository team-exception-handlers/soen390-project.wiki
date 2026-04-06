## **1. Introduction**
The Campus Guide mobile application for Concordia University, aims to help users in navigating both the Loyola, and Sir George Williams (SGW) campuses by integrating outdoor and indoor navigation, class-to-class directions, and nearby points of interest. By providing context-aware navigation, this application seeks to improve campus accessibility, reduce travel uncertainty, and enable users to explore both campuses with ease.

## **2. Requirements**
See Github Projects: https://github.com/orgs/team-exception-handlers/projects/2

## **3. Release Planning**
### Sprint 1 Summary
This sprint’s primary focus was on getting the project started by researching different technologies and initializing the project for use in the coming weeks. We began by setting up the GitHub repository, workflow scripts, and the wiki. We then took time to research the different personas who would use the app (such as students and teachers), decide which tasks would be tackled in the next sprint, and design possible app mockups for Sprint 2.

One challenge we faced was deciding whether the app should require users to create accounts or allow them to remain fully anonymous. Ultimately, we decided that the app would operate in guest mode by default, while still giving users the option to create an account to save their settings and import class schedules if desired.

We also spent time designing domain models and component diagrams to determine the most suitable architecture for the project, and also explored different frameworks and technologies that could support the development of our mobile application. Another challenge arose here, as some group members preferred using a game engine such as Unity or Unreal Engine to render the 3D components of the app, while others advocated for more traditional technologies like React Native or Flutter. In the end, the team reached a compromise and agreed on using React Native alongside the three.js renderer. This combination provides the stable and low-risk structure of React Native, while three.js enables visually engaging 3D navigation of Concordia’s different floors.

<img width="640" height="505" alt="Sprint 1" src="https://github.com/user-attachments/assets/173599cc-f410-49e7-abc2-811ac24bfb1b" />

**Retrospective:** https://github.com/team-exception-handlers/soen390-project/discussions/324



### Sprint 2 Summary
This sprint focused on implementing the core features of the interactive campus map, including campus switching and displaying building visualization and information. The main objectives were to allow users to view both SGW and Loyola campus maps, track their location, interact with buildings, and access relevant building information.

Features were implemented through pull requests, with team members reviewing code and providing feedback. Unit tests were written, and some time was spent exploring automated system and UI testing. Additionally, an end-to-end test was also implemented for one completed user story (https://github.com/team-exception-handlers/soen390-project/pull/346).

Several challenges were encountered during the sprint. Rendering building shapes for different campuses required extra data preparation and styling, and location tracking was also challenging due to permission handling and inconsistent accuracy. Additionally, maintaining consistent behaviour between iOS and Android required extra testing and small platform-specific adjustments.

No user stories were removed from the planned coverage, and it was ensured that the main user-facing functionality remained stable and functional. 
Overall, the sprint successfully delivered the key user-facing features for EPIC 01, allowing users to navigate both campuses, interact with buildings, and view building-specific information. 


| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US-1.1   | 5           | DONE   |
| US-1.2   | 9           | DONE   |
| US-1.3   | 5           | DONE   |
| US-1.4   | 9           | DONE   |
| US-1.5   | 8           | DONE   |
| **Total**| **36**      | **36** |

<img width="640" height="508" alt="Sprint 2" src="https://github.com/user-attachments/assets/98c51e1e-b4c5-4395-9980-43022146a4c2" />


### Sprint 3 Summary
This sprint was mainly focused on building the core routing and directions experience for the campus navigation app. Our goal was to let users choose a start and destination building, generate directions between SGW and Loyola, and support multiple transportation options, including public transit and the Concordia shuttle.

All features were developed through pull requests with peer reviews and feedback from the team. We also wrote unit tests for the completed user stories and spent time testing the routing flow end-to-end to make sure the main user experience worked smoothly. The Transitous API was integrated to handle route generation and transportation modes.

We ran into a few challenges during the sprint. Integrating Transitous and making sure routes worked correctly across two campuses took extra time to configure and test. Handling multiple transportation modes added complexity to the UI and routing logic. The shuttle feature also required time-aware logic to match real schedules. Another unexpected challenge was getting metro lines to display in the correct colours, which required additional mapping and styling work to keep the map consistent and readable.

Overall, the sprint was successful and delivered the main routing functionality. Users can now search for buildings, generate directions between campuses, and choose how they want to travel, which brings us much closer to a complete navigation experience.


| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US-2.1   |    6        | DONE   | 
| US-2.2   |    7        | DONE   | 
| US-2.3   |    10       | DONE   | 
| US-2.4   |    8        | DONE   |
| US-2.5   |    6        | DONE   |
| US-2.6   |    14        | DONE   |
| **Total**| **51**      | **51** |

<img width="640" height="511" alt="sprint 3" src="https://github.com/user-attachments/assets/2557acde-6536-47c7-921e-312e235cbc29" />

### Sprint 4 Summary
This sprint was mainly focused on implementing features that connect our app with the user’s schedule and help them navigate to their next class. Our goal was to integrate Google Calendar, allow users to select between multiple calendars, and use upcoming events to determine the location of the next class. From there, we worked on generating directions so users can easily navigate to that classroom.

All features were developed through pull requests with peer reviews and team feedback. We also added unit tests for the implemented features and worked on fixing security warnings reported by SonarQube to improve code quality. In addition, we created UI mockups for the user stories planned for the next release and began preparing the Release 2 presentation for the instructor.

During the sprint, we faced a few challenges. Integrating Google Calendar and correctly retrieving events from different calendars required additional setup and testing. Additionally, our E2E Maestro Tests were running into unexpected problems when running on our PRs.

Overall, the sprint was successful and delivered the main schedule-based navigation functionality. Users can now connect their Google Calendar, select which calendar to use, and the system can identify the location of their next class and generate directions to help them get there. This brings the app closer to providing a seamless campus navigation experience tied directly to a student’s schedule.

| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US-3.1   | 6           | DONE   |
| US-3.2   | 4           | DONE   |
| US-3.3   | 5           | DONE   |
| US-3.4   | 10          | DONE   |
| US-4.1   | 7           | DONE   |
| **Total**| **32**      | **32** |

<img width="652" height="492" alt="Sprint 4" src="https://github.com/user-attachments/assets/dbb877ed-f319-41a9-aa6e-7f534d12f488" />

### Sprint 5 Summary
This sprint was mainly focused on implementing features that enhance indoor navigation within the app. Our goal was to display the shortest path directions to a destination, support accessible routing for students with disabilities, highlight key indoor points of interest such as washrooms, water fountains, stairs, elevators, and floors, and enable directions between rooms across different floors.

All features were developed through pull requests with peer reviews and team feedback. We also wrote unit tests for the newly implemented features and added automated end-to-end tests, both documented on the wiki. We addressed technical debt and security warnings flagged by SonarQube to maintain code quality, and conducted full-scale usability testing by recording user sessions and analyzing the data to find opportunities to improve the UI experience.

During the sprint, we faced a few challenges. Coordinating the actual classroom coordinates for the points of interest feature required additional follow-up, and the cross-floor directions feature had some flaws in implementation for the escalators between floors. 

Overall, the sprint was successful and delivered the core indoor navigation functionality. Users can now receive shortest path directions, follow accessible routes, view points of interest on each floor, and navigate between rooms on different floors. We also planned Sprint 6 by adding remaining user stories from the backlog and conducted our Sprint 5 Retrospective, including acceptance testing with our product owner. This brings the app significantly closer to providing a complete and accessible campus navigation experience.

| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US-4.2   | 9           | DONE   |
| US-4.3   | 8           | DONE   |
| US-4.4   | 8           | DONE   |
| US-4.5   | 9           | DONE   |
| **Total**| **34**      | **34** |

<img width="630" height="488" alt="Sprint 5" src="https://github.com/user-attachments/assets/b4f382a9-b9c5-4c45-b5fa-46bb511a4b0b" />

### Sprint 6 Summary
Sprint 6 was about bringing outdoor navigation and closing any remaining issues before the final release. We focused on generating outdoor routes to points of interest, filtering and sorting POI search results, and supporting cross-campus and cross-building navigation. The big highlight was completing the Outdoor Points of Interest epic which let users find the nearest outdoor POIs within a range and get directions to them.

We kept up our usual workflow of pull requests and peer reviews, created E2E tests for the remaining user stories, and resolved all the SonarQube warnings that were left. We also refactored a chunk of the code into logic components, which was overdue and made things a lot cleaner.

One of the trickier parts was finishing up acceptance testing for indoor features carried over from Sprint 5 while simultaneously pushing forward on outdoor work and managing both at once took some coordination. We also made UI improvements based on feedback from our Sprint 5 usability testing sessions.

By the end of the sprint, users can explore outdoor POIs, get cross-campus directions, and filter search results, thus rounding out the indoor navigation we built in earlier sprints. The app now covers the full campus navigation.

| Story ID | Planned USP | Status |
|----------|-------------|--------|
| US-5.1   | 7           | DONE   |
| US-5.2   | 6           | DONE   |
| **Total**| **13**      | **13** |

<img width="642" height="485" alt="Sprint 6" src="https://github.com/user-attachments/assets/cbbb31c6-5466-4fd6-809f-2db60f9f2778" />

## **4. Architecture**
### 4.1 - Overview of the Architecture
The application is being developed with microservices as the target architecture, as it provides strong flexibility when planning for sprint backlogs. Each planned feature (calendar imports, indoor routes, campus to campus travel, and bonus functionalities) can be developed and deployed independently. As of Sprint 2, the implementation focuses on a static campus map, which serves as a base component for integrating these additional services in upcoming sprints.

### 4.2 - Domain Model 
<img width="1178" height="756" alt="soen390_domain_model" src="https://github.com/user-attachments/assets/4b23fd19-3fbe-4c80-b925-8c43af1818c9" />

### 4.3 - Component Diagram
![image](https://github.com/user-attachments/assets/1b860571-16ef-492c-8d38-c3e674f58819)

### 4.4 - ER Diagram
Current architecture doesn't require a database and as such an ER diagram is not needed. May get updated in the future with extra requirements.

### 4.5 - Class Diagram
![class_diagram](https://github.com/user-attachments/assets/0494e78b-c829-41e3-9fc1-87b1ceb8bfe2)

### 4.6 - Design Patterns
#### Command
The Command design pattern allows a function to be encapsulated within an object and executed later, without the object needing to know the inner workings of the function. This project utilizes the Command design pattern through the use of event handlers. Functions are encapsulated within event handlers, such as the onPress prop of a component, and the component can then call that function when needed. For example, within AppHeader.tsx, we have:
```
        <CampusButton
          label="SGW"
          active={campus === "SGW"}
          onPress={() => onCampusChange("SGW")}
        />
```
CampusButton is a component that receives an onPress handler which stores the onCampusChange function, without needing to know the inner workings of that function. <br>
For this project, the Command design pattern allows a clean separation between the UI elements and the business logic of the application, as it allows the behaviour of components such as CampusButton to be changed without changing how they are displayed. Additionally, if several actions need to be taken when an event such as onPress occurs, multiple functions can be called within the handler without needing to modify the component’s logic.
Our [command commit](https://github.com/team-exception-handlers/soen390-project/commit/444b96958cd3a9c7700b85fb806a8c38d58736c8) where we implemented this design pattern

#### Strategy
The Strategy design pattern allows different algorithms to be selected at runtime through a common interface, instead of hardcoding one implementation everywhere. We have implemented a Strategy like behavior in routing and travel mode handling. In 'osrmDirections.ts', the route profile changes which routing backend URL is used:
```
const OSRM_BASE_URLS: Record<RouteProfile, string> = {
  walking: ".../routed-foot/route/v1",
  cycling: ".../routed-bike/route/v1",
  driving: ".../routed-car/route/v1",
};
```
Then `buildOsrmRouteUrl(..., profile)` chooses the strategy based on routing profile.
This is useful because routing logic can evolve (might add/remove transportation modes or even change API provider) without rewriting UI components. It keeps routing decisions modular and makes future changes easier.

Our [commit link](https://github.com/team-exception-handlers/soen390-project/commit/0818c3b32a74aff764de1f7b0277a93777964b0f) where we implemented our strategy design pattern


#### Observer
The Observer design pattern lets dependent parts in a system react automatically when changes happen. This can be done in React with state + effects. In `index.tsx`, we used `useEffect` to react to changes such as campus, destination, origin, or route mode to trigger side effects like location subscription updates or route fetching. For example, route loading runs when dependencies change:
```
useEffect(() => {
  // route loading logic using the OSRM API
}, [isDirectionsMode, destinationBuilding, actualOriginPoint, routeMode]);
```
This Observer like behavior is really important because map UI, location updates, and routing are event driven. It keeps the app responsive to user actions and live location changes without tightly coupling every component to every other component.

Our [Observer commit](https://github.com/team-exception-handlers/soen390-project/commit/a222525df6334bfb7be2f63575962c942cf34b7b) where we implemented this design pattern

### 4.7 - External Libraries
- **[Lucide](https://lucide.dev/icons)** for UI elements such as icons.

  **Pros:**
  - Well documented and easy to use with React.
  - Very lightweight and free to use.
  - Provides a clean, consistent style aligned with modern UI design.

  **Cons:**
  - Limited to icons only; does not provide higher-level UI components such as dashboards or tables.

  **Rationale:**
  Lucide was chosen because it provides a simple and efficient icon solution for the user interface without introducing heavy dependencies.

- **[Three.js](https://threejs.org)** for 3D rendering of the campus buildings and floors. 

  **Pros:**
  - Flexible JavaScript library for rendering 3D models in the browser.
  - Integrates easily with modern technologies like React.
  - A lot lighter and less resource consuming than game engines like Unity.
 
  **Cons:**
  - Steeper learning curve than sticking to a traditional 2D app.
  - Requires a manual implementation of scene features like lighting and physics.
  - Performance could be heavy on mobile devices

  **Rationale:** 
  Three.js was chosen as the right compromise between no 3D rendering at all and using a complete game engine (Unity or Unreal Engine) which would have been time consuming.

- **[Google Maps API](https://developers.google.com/maps) or [Leaflet](https://leafletjs.com/)** for the outdoor map. 

  **Leaflet Pros:**
  - Open source and free to use.
  - Lightweight and quick to set up.
  - Some team members have prior experience working with Leaflet.
 
  **Leaflet Cons:**
  - Limited amount of built in features compared to Google Maps API.
  - Doesn't include 3D view of buildings
  - Any advanced features might require some plugins.

  **Google Maps API Pros:**
  - Many more built in features compared to Leaflet.
  - Includes 3D view of buildings.
  - Has a lot of documentation and long-term support.
 
  **Google Maps API Cons:**
  - Requires API keys and tokens.
  - More complex to setup/configure than Leaflet.

  **Rationale:** 
  Leaflet is easier to setup and some team members already have experience working with it while Google Maps is more complex to setup and requires the use of tokens but offers richer context and 3D views of buildings. Decision will be made once we start working on the outdoor campus map related tasks.


- **[Transitous API](https://transitous.org/) or [Google Maps Directions API](https://developers.google.com/maps/documentation/directions)** for route planning (public transit)

  **Transitous API Pros:**
  - Free and open-source based public transit routing service.
  - Focused specifically on public transportation journey planning.
  - Uses open transit data and open routing engines.
  - No billing setup or Google Cloud configuration required.

  **Transitous API Cons:**
  - Community-run service without guaranteed uptime.
  - Not intended for heavy commercial usage without permission.
  - Smaller ecosystem and less documentation compared to Google.

  **Google Maps Directions API Pros:**
  - Supports multiple travel modes (driving, walking, cycling, transit).
  - Very detailed route information and step-by-step navigation.
  - Extensive documentation and long-term platform support.
  - Integrates easily with other Google Maps services.

  **Google Maps Directions API Cons:**
  - Requires API keys, authentication, and billing setup.
  - Slightly more complex to configure and manage.

  **Rationale:**
Transitous was chosen because it provides free, open-source public transit routing without requiring API billing or Google Cloud configuration. Since the project primarily focuses on transit-based route planning, Transitous offers the necessary functionality while aligning with open-data principles and keeping the system simpler to set up and maintain.


- **[Google Calendar API](https://developers.google.com/workspace/calendar/api) or [Concordia Open Data API](https://www.concordia.ca/web/open-data.html)** for directions to the user's next class.

  **Google Calendar API Pros:**
  - Allows the app to read upcoming events directly from the user's calendar.
  - Users can select among multiple calendars.
  - Well documented and widely used.

  **Google Calendar API Cons:**
  - Requires OAuth authentication and user permission.
  - Depends on a third-party service.
  - Only works if the user has their courses stored in Google Calendar.

  **Concordia Open Data API Pros:**
  - Provides official course schedule and classroom information from Concordia.
  - Does not require users to maintain a separate calendar.
  - Better aligned with university course and classroom data.

  **Concordia Open Data API Cons:**
  - Less documentation and fewer examples than Google APIs.
  - May require additional work to map course schedules to a specific student.

  **Rationale:**  
  Google Calendar API was chosen because it allows the system to easily retrieve upcoming events and determine the user's next class based on the current time. It also supports selecting among multiple calendars and provides a well-documented and widely used API. Although it requires user authentication and depends on a third-party service, it simplifies identifying the next event and retrieving the classroom location compared to working directly with the university schedule data.

## **5. User Interface (UI) Design**
### 5.1 - Personas

This section outlines the primary user personas identified for the campus navigation app. Each persona represents a distinct user group with specific goals, challenges, and accessibility considerations. 

### Persona 1: Sophie the Student

**Age:** 18  
**Occupation:** Undergraduate Student  
**Location:** Montreal, Canada  

Sophie is a first-year international undergraduate student at Concordia University who attends classes on both the Loyola and Sir George William (SGW) campuses. As a new university student, she relies heavily on her mobile phone to manage her schedule, navigate between buildings, and locate campus services. Because she frequently moves between campuses and buildings, efficient and reliable navigation is critical to her daily routine.

**Goals**
- Arrive to class on time without getting lost  
- Find buildings, classrooms, campus services, and points of interest  

**Pain Points**
- Difficulty understanding the campus map  
- Challenges navigating indoors and between buildings  
- Limited time between classes  

**Typical System Tasks**
- View current location on campus  
- Generate directions to the next class based on schedule and current location  
- Navigate outdoors between buildings  
- View nearby points of interest (e.g., washrooms, elevators)

---  

### Persona 2: Dr. John Smith, the Professor

**Age:** 75  
**Occupation:** Professor  
**Location:** Montreal, Canada  

Dr. Smith is a part-time professor who teaches undergraduate courses and supervises graduate students. His daily activities require frequent movement between classrooms, offices, and laboratories across campus. While he is familiar with most campus buildings, indoor navigation presents challenges due to low vision, particularly when signage is small or lacks sufficient contrast.

**Goals**
- Arrive on time to lectures, meetings, and labs  
- Quickly locate classrooms, labs, and offices  
- Navigate indoor spaces efficiently using the shortest route  

**Pain Points**
- Poor indoor signage  
- Difficulty locating specific rooms  
- Limited time between scheduled activities  

**Typical System Tasks**
- View current location on campus  
- Use indoor navigation to locate rooms and laboratories  
- Navigate outdoors between buildings  
- Identify efficient routes between consecutive activities  
- Locate nearby facilities such as elevators or restrooms  

**Accessibility Considerations**
- High-contrast map and navigation modes  
- Adjustable and larger text sizes  
- Screen magnification support  
- Speech-to-text for search and navigation input
  
---

### Persona 3: Annie, the Visitor

**Age:** 16  
**Occupation:** High School Student  
**Location:** New York, USA  

Annie is a high school student visiting Concordia University to explore the campus and learn more about student life. As a first-time visitor, she is unfamiliar with both the SGW and Loyola campuses and requires clear, intuitive navigation to move confidently between buildings and facilities.

**Goals**
- Explore both campuses and understand their layouts  
- Locate buildings, student services, and facilities  
- Navigate without feeling lost  

**Pain Points**
- Anxiety about getting lost  
- Unfamiliarity with campus buildings and layouts  
- Difficulty navigating between campuses  

**Typical System Tasks**
- View current location on campus  
- Access an overview of campus layouts  
- Search for buildings, services, and points of interest  
- Navigate outdoors and indoors as needed  

**Accessibility Considerations**
- Strong visual cues and icons instead of text-heavy explanations  

---

### Persona 4: Mark, the Administration Staff Member

**Age:** 36  
**Occupation:** Administrative Staff  
**Location:** Montreal, Canada  

Mark works at the Birks Student Service Center and frequently moves between service counters, offices, and meeting rooms. A recent hand injury has limited his dexterity, making precise or repetitive touch gestures uncomfortable. Although he is familiar with campus buildings, he benefits from efficient indoor navigation with minimal interaction.

**Goals**
- Move efficiently between offices and meeting rooms  
- Arrive on time to meetings and appointments  
- Navigate indoors using the shortest possible routes  

**Pain Points**
- Interfaces requiring precise or repetitive gestures  
- Difficulty using apps with one hand  
- Time pressure when navigating indoors  

**Typical System Tasks**
- View current location on campus  
- Use indoor navigation to locate offices and meeting rooms  
- Search for the shortest route to a destination  

**Accessibility Considerations**
- Speech-to-text for search  
- Simplified navigation flows  
- Larger touch targets to support one-handed use  


### 5.2 - Equity
#### Illiterate & Low-Literacy Users

Some users cannot rely on reading complex sentences due to limited literacy, language barriers, or cognitive difficulties. The following considerations help ensure the interface remains usable for them.
- Use simple language  
- Keep text short and direct   
- Support text with icons, symbols, and visuals    


#### Users with Hand Injuries

Some users have limited motor control and reduced precision. The following considerations help ensure the interface remains usable for them.
- Use large, well-spaced buttons and controls    
- Allow sufficient time for interactions (no strict time limits)  
- Provide undo or revert options  


#### Users with Colour Vision Deficiency

Some users cannot reliably distinguish certain colours, so information should not rely on colour alone.
- Do not use colour as the only way to convey information
- Provide contrast between text and background  
- Use icons and labels alongside colour  
- Avoid problematic colour combinations 


### 5.3 - Mockups
#### Screen 1: Default Map View
Default Map View: This view allows the user to toggle between campuses, search for locations on campus and view their profile.
<br> User Stories: US-1.1, US-1.2, US-1.3.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when opening the app.
<br>
<img width="618" height="554" alt="Screenshot 2026-03-02 at 2 57 29 PM" src="https://github.com/user-attachments/assets/e0de98ba-03c9-4691-9380-b19279c5770a" />


#### Screen 2: User Location View
User Location View: This view allows the user to see where they are located on campus, and select a building for directions.
<br> User Stories: US-1.1, US-1.2, US-1.3, US-1.4, US-2.1.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this once location services are enabled.
<br>
<img width="541" height="549" alt="Screenshot 2026-03-02 at 2 57 57 PM" src="https://github.com/user-attachments/assets/3ce3dc1f-128e-469f-8f52-8064d1466358" />


#### Screen 3: Additional Building Information View
Additional Building Information View: This view allows the user to see additional information about the building they selected.
<br> User Stories: US-1.5.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all get this view once they select a building on the map.
<br>
<img width="416" height="541" alt="Screenshot 2026-02-08 at 9 59 08 AM" src="https://github.com/user-attachments/assets/f472da16-8e1f-401d-a2dc-40aa95897b39" />

#### Screen 4: Building Directions View
Building Directions View: This view allows the user to obtain directions for the building they want to reach.
<br> User Stories: US-1.1, US-1.2, US-1.3, US-1.4, US-2.1, US-2.2, US-2.3.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all obtain this view when asking for building directions.
<br>
<img width="549" height="531" alt="Screenshot 2026-02-08 at 9 59 41 AM" src="https://github.com/user-attachments/assets/85e803a6-a8d1-451a-8663-ae3a51553584" />

#### Screen 5: Campus to Campus Directions Prompt View
Campus to Campus Directions Prompt View: This view allows the user to be prompted for directions to the other campus when the other campus is selected. 
<br> User Stories: US-1.1, US-1.3, US-2.4.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when selecting the campus which they are not situated on.
<br>
<img width="476" height="595" alt="Screenshot 2026-03-02 at 2 58 57 PM" src="https://github.com/user-attachments/assets/61d07d5e-3f87-44b9-a543-f31e0d471add" />

#### Screen 6: Campus to Campus Directions View
Campus to Campus Directions View: This view allows the user to select their method of transportation to reach the other campus.
<br> User Stories: US-2.3, US-2.4, US-2.5, US-2.6.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when obtaining directions to the other campus
<br>
<img width="608" height="571" alt="Screenshot 2026-03-02 at 2 59 44 PM" src="https://github.com/user-attachments/assets/8ca3be62-02e1-4076-85e5-05913e9295a8" />

#### Screen 7: Campus to Campus Walking Directions View
Campus to Campus Walking Directions View: This view allows the user to obtain walking directions to the other campus.
<br> User Stories: US-2.3, US-2.4, US-2.5.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when walking directions to the other campus are selected.
<br>
<img width="541" height="619" alt="Screenshot 2026-03-02 at 3 00 33 PM" src="https://github.com/user-attachments/assets/fed6c596-6a9e-4963-bf60-57765fcb7b90" />

#### Screen 8: Campus to Campus Driving Directions View
Campus to Campus Walking Driving View: This view allows the user to obtain driving directions to the other campus.
<br> User Stories: US-2.3, US-2.4, US-2.5.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when driving directions to the other campus are selected.
<br>
<img width="503" height="589" alt="Screenshot 2026-03-02 at 3 00 48 PM" src="https://github.com/user-attachments/assets/5b74b4ca-2301-41db-9541-6d038e74eba1" />

#### Screen 9: Campus to Campus Public Transport Directions View
Campus to Campus Public Transport Directions View: This view allows the user to obtain public transport directions to the other campus.
<br> User Stories: US-2.3, US-2.4, US-2.5.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when public transport directions to the other campus are selected.
<br>
<img width="541" height="589" alt="Screenshot 2026-03-02 at 3 01 07 PM" src="https://github.com/user-attachments/assets/97e759ad-0d3d-4df1-bcc1-57d2c3092ff0" />

#### Screen 10: Campus to Campus Shuttle Directions View
Campus to Campus Shuttle Directions View: This view allows the user to obtain shuttle directions to the other campus.
<br> User Stories: US-2.3, US-2.4, US-2.5, US-2.6.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when shuttle directions to the other campus are selected.
<br>
<img width="450" height="568" alt="Screenshot 2026-03-02 at 3 01 27 PM" src="https://github.com/user-attachments/assets/10bd8787-c95f-4c65-b25d-f1b0131ae842" />

#### Screen 11: Connect to google calendar
Connect to google calendar view: This allows the user to connect their google calendar to the app.
<br> User Stories: US-3.1.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when they select the calendar tab and try to pair their google calendar.
<br>
<img width="426" height="640" alt="image" src="https://github.com/user-attachments/assets/03e87475-bd85-402a-9442-0760f780bef0" />


#### Screen 12: Select among multiple calendars to find the location of the classroom from the calendar event 
Select among multiple calendars view: This allows the user to choose between their multiple google calendars to import the one with course data. This also allows the user to see their schedule for the day, which includes all courses they have in their calendar.
<br> User Stories: US-3.1, US-3.2, US-3.3, US-3.4.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when they select the calendar tab and try to pair their google calendar.
<br>
<img width="464" height="620" alt="image" src="https://github.com/user-attachments/assets/5c18a57b-4c3c-4907-90dc-f547a2b9668d" />

#### Screen 13: Accessibility Settings for students with disabilities
Accessibility Settings view: This view allows the user to select which types of indoor transportation to use.
<br> User Stories: US-4.3.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when they select the accessibility settings button.
<br>
<img width="394" height="405" alt="image" src="https://github.com/user-attachments/assets/251b3ded-b7d6-4f68-ae38-7b87af2e0d79" />

#### Screen 14: Be able to show directions between rooms in different floors
Directions between different rooms view: This view allows the user to have the option to set the start or end locations to be inside of buildings.
<br> User Stories: US-4.5, US-4.6.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when select the rooms and floors.
<br>
<img width="454" height="558" alt="Screenshot 2026-03-02 at 3 03 14 PM" src="https://github.com/user-attachments/assets/a947f620-aee7-464c-8742-c2d8f573e992" />

#### Screen 15: Locate rooms in the indoor maps for a specific floor
Indoor maps for a specific floor view: This view allows the users to choose a destination room based on the floor of any building.
<br> User Stories: US-4.1, US-4.4.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when they look at the map layout of a floor.
<br>
<img width="742" height="626" alt="Screenshot 2026-03-02 at 3 03 42 PM" src="https://github.com/user-attachments/assets/a93cec71-8493-4492-a89d-5a3209d8a223" />

#### Screen 16: Outdoor directions to Indoor Point of Interest View
Outdoor directions to Indoor Point of Interest View: This view allows the user to obtain outdoor directions to an indoor point of interest, such as the washroom
<br> User Stories: US-4.1, US-4.2, US-4.4, US-4.5
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when directions to an indoor point of interest is selected while they are outside the building of the point of interest.
<br>
<img width="591" height="606" alt="Screenshot 2026-02-22 at 9 59 59 AM" src="https://github.com/user-attachments/assets/e062aead-dc9d-4d41-9684-5c78545e5fd0" />

#### Screen 17: Indoor directions to Indoor Point of Interest View
Indoor directions to Indoor Point of Interest View: This view allows the user to obtain indoor directions to an indoor point of interest, such as the washroom
<br> User Stories: US-4.1, US-4.2, US-4.4, US-4.5
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when directions to an indoor point of interest is selected while they are located in the same building as the point of interest.
<br>
<img width="489" height="622" alt="Screenshot 2026-02-22 at 10 02 14 AM" src="https://github.com/user-attachments/assets/64e458fc-6a48-4b1c-a376-e9c9bd549d3a" />

#### Screen 18: Directions to Outdoor Point of Interest View
Directions to Outdoor Point of Interest View: This view allows the user to obtain directions to an outdoor point of interest, such as the Normand Bethune statue.
<br> User Stories: US-5.1,US-5.2.
<br> Personas: Sophie (Student), Dr. Smith (Professor), Annie (Visitor), Mark (Staff) all see this view when directions to an outdoor point of interest is selected.
<br>
<img width="584" height="586" alt="Screenshot 2026-02-22 at 10 03 51 AM" src="https://github.com/user-attachments/assets/d2b5b97c-efe6-4bd5-91ae-b79ed34cde8c" />


## **6. Testing Plan and Report**

### 6.1 - Unit Testing

For this project, our team selected Jest as the framework to use for unit testing. Alongside Jest, we are using babel as Jest was made for JavaScript. The relevant units to test are the various utils files, the app files and the reusable components found under components. Notable code files that will not be unit tested include all files under constants.

### 6.2 - Test code coverage

The following is a screenshot of the code coverage report that is produced every time our tests run:

<img width="472" height="780" alt="Screenshot 2026-04-05 at 8 19 44 PM" src="https://github.com/user-attachments/assets/7e1e8845-fb74-4d68-bc0a-c52e85477763" />

### 6.3 - Acceptance Testing

Release 1: https://github.com/team-exception-handlers/soen390-project/issues?q=is%3Aissue%20state%3Aclosed%20label%3Aacceptance-test%20milestone%3A%22Sprint%20%232%22

Release 2: https://github.com/team-exception-handlers/soen390-project/issues?q=is%3Aissue%20state%3Aclosed%20label%3Aacceptance-test%20milestone%3A%22Sprint%20%234%22

Release 3: <br> https://github.com/team-exception-handlers/soen390-project/issues?q=is%3Aissue%20state%3Aclosed%20label%3Aacceptance-test%20milestone%3A%22Sprint%20%235%22 <br> <br> https://github.com/team-exception-handlers/soen390-project/issues?q=is%3Aissue%20state%3Aclosed%20label%3Aacceptance-test%20milestone%3A%22Sprint%20%236%22

### 6.4 - System/End-2-End Tests
End-2-End testing was done using Maestro to verify that the application functions correctly from the user’s perspective by simulating real user interactions across the application.

### US-1.1: [Support both SGW and Loyola campus maps](https://github.com/team-exception-handlers/soen390-project/issues/6)  

Links to: [AT-1.1](https://github.com/team-exception-handlers/soen390-project/issues/153)

<img width="477" height="238" alt="Screenshot 2026-02-06 at 7 03 00 PM" src="https://github.com/user-attachments/assets/c16d2d30-0cdb-4f5a-abd3-d0cabd26777c" /> ![US1 1](https://github.com/user-attachments/assets/0db05577-5e35-434c-a72e-6dd4e57905b2)


### US-1.4: [Show the building I am currently located](https://github.com/team-exception-handlers/soen390-project/issues/9)

Links to: [AT-1.4](https://github.com/team-exception-handlers/soen390-project/issues/156)

<img width="405" height="135" alt="Screenshot 2026-02-06 at 7 47 20 PM" src="https://github.com/user-attachments/assets/fbb3a432-dca2-484e-ae32-eef55a418a56" /> ![US1 4](https://github.com/user-attachments/assets/f5d0efda-00c3-4a85-9983-f45b8a0520a2)

### US-1.5: [Show additional information for each building (pop-up information)](https://github.com/team-exception-handlers/soen390-project/issues/10) 

Links to: [AT-1.5](https://github.com/team-exception-handlers/soen390-project/issues/157)

<img width="526" height="203" alt="Screenshot 2026-02-06 at 7 50 40 PM" src="https://github.com/user-attachments/assets/f6d628f0-c5be-424a-bc42-a3dc062b0f3a" /> ![US1 5a](https://github.com/user-attachments/assets/1b2b4b3f-2e43-4b94-aae2-436974daa92a)

### US-1.5: With Campus Toggling
<img width="620" height="335" alt="Screenshot 2026-02-06 at 7 55 38 PM" src="https://github.com/user-attachments/assets/458fa6bd-58d8-47be-83b0-7bb2ef7f231a" /> ![US1 5b](https://github.com/user-attachments/assets/fadb4bcb-8e91-47a4-b36f-705dc80d1fac)

### US-2.1: [Be able to select a start and destination building](https://github.com/team-exception-handlers/soen390-project/issues/11)

Links to: [AT-2.1](https://github.com/team-exception-handlers/soen390-project/issues/158)

<img width="1063" height="448" alt="Screenshot 2026-02-26 at 4 16 32 AM" src="https://github.com/user-attachments/assets/1853e880-eefc-45b4-96b8-57c24e7fd968" /> ![us21](https://github.com/user-attachments/assets/9c01fe24-ed29-4182-af96-4de80f55d167)

### US-2.2: [Be able to have the building I am currently located as the start](https://github.com/team-exception-handlers/soen390-project/issues/12) 

Links to: [AT-2.2](https://github.com/team-exception-handlers/soen390-project/issues/159)

<img width="594" height="191" alt="Screenshot 2026-02-26 at 4 17 02 AM" src="https://github.com/user-attachments/assets/71f2843d-2608-4c71-9ae6-21737632c1c2" /> ![Simulator Screen Recording - iPhone 17 Pro - 2026-02-26 at 04 16 51](https://github.com/user-attachments/assets/9eae0032-a35c-44cc-ac94-9e5323fec71b)

### US-2.4: [Support directions from SGW to Loyola and vice versa](https://github.com/team-exception-handlers/soen390-project/issues/14)

Links to: [AT-2.4](https://github.com/team-exception-handlers/soen390-project/issues/161)

<img width="585" height="520" alt="Screenshot 2026-02-26 at 4 19 49 
![us24](https://github.com/user-attachments/assets/759322f9-f653-467c-ad97-76c16b41284b)
AM" src="https://github.com/user-attachments/assets/53dd9e1d-3f74-434e-88f5-8c5cf37005ef" /> ![us24](https://github.com/user-attachments/assets/d7e0152e-65a5-4a55-8459-0911ed09ae9e)

### US-2.5: [Support multiple transportation ways (Walk, Car, Public transportation)](https://github.com/team-exception-handlers/soen390-project/issues/15)

Links to: [AT-2.3](https://github.com/team-exception-handlers/soen390-project/issues/160) and [AT-2.5](https://github.com/team-exception-handlers/soen390-project/issues/162)

### **Walking:**
<img width="539" height="515" alt="2 5a" src="https://github.com/user-attachments/assets/97bddf36-b6a9-4801-944b-67b8ea5950b5" /> ![25a](https://github.com/user-attachments/assets/51914bb9-f8d3-4de6-a0e6-e9d3338aea47)

### **Bike, Car, Public Transit:**
<img width="531" height="664" alt="Screenshot 2026-02-26 at 2 21 45 PM" src="https://github.com/user-attachments/assets/2c3f96b3-77b2-4454-b303-0ba1a2217f17" /> ![25b](https://github.com/user-attachments/assets/6df85a42-3cdc-4e84-b83d-e9aaef1d9be5)

### US-2.6: [Support for the Concordia Shuttle Service (time-aware and location aware)](https://github.com/team-exception-handlers/soen390-project/issues/16)

Links to: [AT-2.6](https://github.com/team-exception-handlers/soen390-project/issues/163)

<img width="437" height="614" alt="Screenshot 2026-03-08 at 11 45 11 AM" src="https://github.com/user-attachments/assets/8aa5f142-df83-4c52-849f-a2c4322bf467" /> ![shuttle-new](https://github.com/user-attachments/assets/650bdfbb-75df-4c81-b8b4-20c5d14abd7f)

### US-3.1: [Connect to Google Calendar](https://github.com/team-exception-handlers/soen390-project/issues/17)

Links to: [AT-3.1](https://github.com/team-exception-handlers/soen390-project/issues/164)

<img width="483" height="152" alt="Image" src="https://github.com/user-attachments/assets/a06efdec-c670-4750-b9c0-93118c87c837" />  ![Image](https://github.com/user-attachments/assets/e525a9d2-9ae8-4883-90bf-8f5ba471654b)

### [US-3.2: Select among multiple calendars (assume the calendar includes my courses)](https://github.com/team-exception-handlers/soen390-project/issues/18) 

Links to: [AT-3.2](https://github.com/team-exception-handlers/soen390-project/issues/165) 

<img width="455" height="191" alt="Screenshot 2026-03-19 at 10 30 08 PM" src="https://github.com/user-attachments/assets/66156164-cda4-4154-8be5-74c0bbb80f96" />![Adobe Express - Simulator Screen Recording - iPhone 17 Pro - 2026-03-21 at 17 02 27](https://github.com/user-attachments/assets/0dcc7943-91e5-47a9-be9a-cbb9f32ee6be)

### [US-3.3 - Find the location of the classroom from the next (upcoming) Calendar Event](https://github.com/team-exception-handlers/soen390-project/issues/19)

Links to: [AT-3.3](https://github.com/team-exception-handlers/soen390-project/issues/166)

<img width="444" height="123" alt="Image" src="https://github.com/user-attachments/assets/8c6e7681-ae1c-48a6-9ec5-76672aeb6f04" /> ![Image](https://github.com/user-attachments/assets/6938902b-91c5-4e2b-b145-2f64afb7026d)

### [US-3.4: Generate directions to my next class (based on the current time)](https://github.com/team-exception-handlers/soen390-project/issues/20)

Links to: [AT-3.4](https://github.com/team-exception-handlers/soen390-project/issues/167)

<img width="836" height="616" alt="Image" src="https://github.com/user-attachments/assets/0b12ebc6-d6a4-4658-819c-8632162ed06f" />

https://github.com/user-attachments/assets/8a5f8c38-15c5-461d-a696-d66a6bbcc90c

### [US-4.1: Locate rooms (start or destination points) in the Indoor maps for a specific floor](https://github.com/team-exception-handlers/soen390-project/issues/21)

Links to: [AT-4.1](https://github.com/team-exception-handlers/soen390-project/issues/168)

<img width="514" height="417" alt="Image" src="https://github.com/user-attachments/assets/bfecc81e-5358-40ba-bc69-6cd3ad591144" /> ![Image](https://github.com/user-attachments/assets/065cd885-80db-4667-9f7a-1900318a97b3)

### [US-4.2: Show shortest path directions](https://github.com/team-exception-handlers/soen390-project/issues/22)

Links to: [AT-4.2](https://github.com/team-exception-handlers/soen390-project/issues/169)

<img width="538" height="425" alt="Image" src="https://github.com/user-attachments/assets/1383be27-8fc7-4c8c-9ec1-bcb6f7a6e586" /> ![Image](https://github.com/user-attachments/assets/a309405c-c3a1-4302-be4a-0182755a5015)

### [US-4.3: Show directions for students with disabilities](https://github.com/team-exception-handlers/soen390-project/issues/23)

Links to: [AT-4.3](https://github.com/team-exception-handlers/soen390-project/issues/170)

<img width="603" height="539" alt="Image" src="https://github.com/user-attachments/assets/9546ce62-062f-4245-b24a-919efc010e95" /> ![Image](https://github.com/user-attachments/assets/e154f982-ee36-4b00-b82b-c86f31857138)

### [US-4.4: Manage Indoor Points of Interest and Navigation](https://github.com/team-exception-handlers/soen390-project/issues/24)

Links to: [AT-4.4](https://github.com/team-exception-handlers/soen390-project/issues/171)

<img width="602" height="764" alt="Image" src="https://github.com/user-attachments/assets/d503572e-a2ab-4af3-9984-2d1af1e211cf" />

<img width="596" height="617" alt="Image" src="https://github.com/user-attachments/assets/c4c2626a-ba31-484b-b3f1-7857c1ce9801" />

https://github.com/user-attachments/assets/9aca3e1d-b981-453b-af24-664c0d0d193d

### [US-4.5: Be able to show directions between rooms in different floors](https://github.com/team-exception-handlers/soen390-project/issues/25)

Links to: [AT-4.5](https://github.com/team-exception-handlers/soen390-project/issues/172)

<img width="530" height="439" alt="Image" src="https://github.com/user-attachments/assets/3ab57ea6-f46e-463e-b7d0-b6fa929d3cef" /> ![Image](https://github.com/user-attachments/assets/a1fee034-d5f2-45b4-9c83-936730f4de59)

### [US-4.6: Support Cross-Campus and Cross-Building Navigation](https://github.com/team-exception-handlers/soen390-project/issues/26)

Links to: [AT-4.6](https://github.com/team-exception-handlers/soen390-project/issues/173)

<img width="845" height="822" alt="Image" src="https://github.com/user-attachments/assets/8acc53d1-f9af-46da-bde8-1ccb4b0b93ef" />

<img width="830" height="444" alt="Image" src="https://github.com/user-attachments/assets/854f3400-124d-4381-965a-5c0b06a5dc65" />

https://github.com/user-attachments/assets/8d0af50d-a088-49e8-a53d-e592d7779ab3

### [US-5.1: Filter, Sort, and Display Points of Interest Search Results](https://github.com/team-exception-handlers/soen390-project/issues/27)

Links to: [AT-5.1](https://github.com/team-exception-handlers/soen390-project/issues/174)

<img width="873" height="595" alt="Image" src="https://github.com/user-attachments/assets/21239b38-60b7-4555-a20b-3870e0cac88b" />

https://github.com/user-attachments/assets/8dbd8c90-fecf-408f-aa24-3e39c7265b15

### [US-5.2: Generate Outdoor Routes to Points of Interest](https://github.com/team-exception-handlers/soen390-project/issues/28)

Links to: [AT-5.2](https://github.com/team-exception-handlers/soen390-project/issues/175)

<img width="807" height="802" alt="Image" src="https://github.com/user-attachments/assets/e6cbf92e-ff86-4836-a9b9-5b7845181d61" />

<img width="802" height="132" alt="Image" src="https://github.com/user-attachments/assets/ccd118a8-a696-44ff-8274-731b2a8f603e" />

https://github.com/user-attachments/assets/e0b5e7a0-267f-4f25-8bb1-f48b4057032b


## E2E Testing - Maestro on iOS Simulator

**Workflow file:** `.github/workflows/e2e-ios-maestro.yml`  
**How to trigger:** manually via `workflow_dispatch` on GitHub Actions, or called from another workflow  
**Runs on:** `macos-latest`, times out after 75 minutes

---

### What gets tested

All the flows are defined in `.maestro/flows/ci/_suite.yml`. Maestro runs them one after another in the same session on a live iOS Simulator. Here's what's covered:

- `us1.1` – Viewing the campus maps
- `us1.5a` – Building info pop-up
- `us1.5b` – Toggling between campuses from the pop-up
- `us2.1` – Selecting a start and destination building
- `us2.4` – Getting directions between SGW and Loyola
- `us2.5a` – Walking directions on the same campus
- `us2.5b` – Different transport modes across campuses
- `us2.6` – Concordia shuttle
- `us3.1` – Calendar integration
- `us4.1` – Finding a room on a specific floor
- `us4.2` – Indoor shortest path directions
- `us4.3` – Accessible indoor directions
- `us4.5` – Directions between floors

---

### How the pipeline works

**1. Build the app**

We build a Release `.app` for the iOS Simulator using `xcodebuild`. If the `ios/` folder isn't cached, `expo prebuild` runs first to generate the native project. We also set `EXPO_PUBLIC_ENABLE_E2E_HOOKS=1` so the app knows it's running in a test environment.

To keep build times within a reasonable time frame, there are three levels of caching:

- **`ios/` native project** — invalidated when `app.json`, `package.json`, or `package-lock.json` changes
- **`ios/Pods`** — invalidated when `Podfile` or `Podfile.lock` changes
- **Xcode DerivedData** — invalidated when Xcode project files or any JS source file changes

We include a hash of the JS source in the DerivedData cache key so that changes to app code always trigger a fresh Metro bundle, even if the native side didn't change.

**2. Getting the simulator ready**

We boot the simulator after the build is done. The runner only has 14 GB of RAM and running the simulator during the build caused it to silently fail. The workflow picks the best device that's available: first tries iPhone 17 Pro, then iPhone 17, then the next iPhone and waits for it to actually be ready:

1. Device shows `Booted`
2. SpringBoard is running (signal that the UI is up)
3. `installd` is running

We also take a screenshot as a health check. If that fails, we reboot the simulator once and try again. On macOS 15 / Xcode 16 we also have to explicitly open `Simulator.app` or Maestro's XCTest driver never finishes connecting.

**3. Running the flows**
Maestro runs the test suite and outputs a JUnit XML report. 

**4. Retry on flaky runner failures**
If a test fails, we look through the logs to see if it was the runner messing up instead of our code. Some common signs are:

- `iOS driver not ready in time`  
- `App crashed or stopped while executing flow`  
- `Unable to lookup in current state: Shutting Down`  

If we spot any of these, we just restart the simulator and run the whole test suite one more time. The macOS GitHub runners can be somewhat unreliable, so this helps avoid a bunch of false failures.

### Required secret

| Secret | Use |
|---|---|
| `EXPO_PUBLIC_GOOGLE_CLIENT_ID` | Google Sign-In / Calendar auth during the tests |

---

### Note 
E2E workflows in the CI pipeline have currently been disabled so it doesn't run automatically

### 6.5 - Usability Testing

For usability testing, our team looked to create online tests that would allow outside testers to share their feedback through specific tasks and real usage of our application. To achieve this our app is deployed using vercel and integrated into our usability tests.

#### 6.5.1 - Metrics

| Metric                                   | Description                                                                |
|------------------------------------------|----------------------------------------------------------------------------|
| Task completion rate                     | Measures whether users successfully completed the assigned task            |
| Time taken to complete test              | Tracks how long participants needed to finish the task                     |
| Satisfaction with the user interface     | Captures user satisfaction with the interface                              |
| Open-ended comment collection            | Gathers qualitative feedback and user comments                             |
| Number of interactions                   | Tracks number of clicks/taps                                               |
| First-click accuracy                     | Measures whether the first action taken is correct                         |
| Click heatmap                            | Captures location of aggregated clicks on the ui                           |
| Cognitive load (self-reported)           | Captures perceived mental effort during tasks                              |

#### 6.5.2 - Tools

Our team first investigated Lyssna and Maze for usability testing. Both have certain features available on their free plans but only Maze includes live screen recording while testing the app. A preliminary ui test on Lyssna is available here: [https://app.lyssna.com/do/ndfukgfcowgy/eiwyed](https://app.lyssna.com/do/ndfukgfcowgy/eiwyed)

| Tool | Pros | Cons |
|--------|------------------------------------------|------------------------------------------|
| Lyssna | Includes features: live website testing, screen capture, accessible online link, all types of questions, automatic report generation. | Requires payment live website testing and screen capture | 
| Maze | Includes features: live website testing, screen capture, accessible online link, all types of questions, automatic report generation. Regularly used in industry. | All required features are available on their free plan |

Our team selected Maze as the tool we would use for the complete usability testing. The preliminary test we got testers to fill out is here: [https://t.maze.co/502834186](https://t.maze.co/502834186)

For this preliminary test users were given the following task description: "Begin a navigation to the CL Annex. It's on the downtown SGW campus. Click 'End task' when the directions show up on screen."

We will use the feedback obtained during our usability testing to improve our user interface and app.

#### 6.5.3 - User group characteristics/Load characteristics

Our testers are majority students at Concordia. Those that are not Concordia students still fit into our target users as either the student demographic or the faculty/staff demographic:
- Average age: 24.54
- Median age: 22

<img width="600" height="369" alt="image" src="https://github.com/user-attachments/assets/387d2a45-a5de-4e21-81eb-3949bbf1ae6d" />
<img width="600" height="335" alt="image" src="https://github.com/user-attachments/assets/562793da-20b8-4ff9-b86d-c3ff00cafddd" />
<img width="600" height="265" alt="image" src="https://github.com/user-attachments/assets/eda698e4-2f25-4c3f-85f0-34e59ed1083e" />
<img width="600" height="340" alt="image" src="https://github.com/user-attachments/assets/2a49a47e-54ac-4442-ab57-86ef3a3dd790" />


#### 6.5.4 - Test results

##### Tasks

| Number | Task                                                                                                           |
|--------|----------------------------------------------------------------------------------------------------------------|
| 1      | Toggle to the Loyola campus                                                                                    |
| 2      | Add your google calendar                                                                                       |
| 3      | Search for the LB building                                                                                     |
| 4      | Begin a navigation from H110 to H260 (H building is on SGW campus)                                             |
| 5      | Begin a navigation from the H building (on SGW campus) to the RA building (on Loyola campus) using the shuttle |

##### Preliminary Testing (Sprint 4)

The dates that our preliminary users completed their tests (Also shown is the device and length it took each tester to complete the given task):

<img width="500" height="325" alt="image" src="https://github.com/user-attachments/assets/87b85789-8365-49fe-bdfa-a22148bdbdfd" />

The report for our preliminary usability testing can be found here: [https://app.maze.co/report/live-CL-navigation/btxrp7mmdhs66k/f568f5fb](https://app.maze.co/report/live-CL-navigation/btxrp7mmdhs66k/f568f5fb)

##### Full Testing (Sprint 5)

The report for our full usability testing can be found here: [https://app.maze.co/report/Navigation-test-1/4c17mn4wzt0c/intro](https://app.maze.co/report/Navigation-test-1/4c17mn4wzt0c/intro)

<img width="585" height="331" alt="Average clicks" src="https://github.com/user-attachments/assets/1d1ae406-ced4-4339-b874-9f3a9b6488ac" />
<img width="585" height="331" alt="Average time" src="https://github.com/user-attachments/assets/fc9a7b3b-516c-49ef-8450-a190ac2c3055" />

The same data from the above 2 charts in a scatterplot to show the relationship:

<img width="895" height="551" alt="clicks vs time" src="https://github.com/user-attachments/assets/9f403104-a1d7-477c-8ca7-0c1f1443915f" />

###### Task Heatmaps

Task: Toggle to the Loyola campus (average completion: 6.49s)

![maze_screenshot_interaction](https://github.com/user-attachments/assets/01924ecc-9c5f-4b01-8575-467dcee90d4f)
![maze_screenshot_interaction (3)](https://github.com/user-attachments/assets/ab8c7319-b5eb-4819-b8d4-82a1791698f9)

Task: Add your google calendar (average completion: 57.69s)

![maze_screenshot_interaction (2)](https://github.com/user-attachments/assets/50ec8a29-0f9f-4b8e-b77d-e48b0d8bd82b)
![maze_screenshot_interaction](https://github.com/user-attachments/assets/d51eadcd-a8c7-417b-ba89-e04bdf54b407)

Task: Search for the LB building (average completion: 68.76s)

![maze_screenshot_interaction (1)](https://github.com/user-attachments/assets/900aedfb-85c2-4837-8ff5-ebac9d8d9c25)
![maze_screenshot_interaction](https://github.com/user-attachments/assets/8bb1b02f-df8d-48f7-88a8-6240f5f40599)

Task: Begin a navigation from H110 to H260 (H building is on SGW campus). (average completion: 70.48s)

![maze_screenshot_interaction](https://github.com/user-attachments/assets/9b32d290-6a96-46aa-b971-15d39b0a8894)
![maze_screenshot_interaction (1)](https://github.com/user-attachments/assets/7c5b079f-6824-4b93-ac1e-8ed55ff6f411)

Task: Begin a navigation from the H building (on SGW campus) to the RA building (on Loyola campus) using the shuttle. (average completion: 24.65s)

![maze_screenshot_interaction](https://github.com/user-attachments/assets/c20475eb-64cd-4408-a281-09a92940be60)
![maze_screenshot_interaction (1)](https://github.com/user-attachments/assets/473459d4-8ae1-4cb8-b483-d64e4bf8b3f8)


#### 6.5.5 - Analysis and actions

Here is the task by task analysis:

| Task                                  | First-click accuracy  | Succesfully complete task | Analysis                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                        |
|---------------------------------------|----------------|-------------------|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Toggle to the Loyola campus           | 100%                  | 100%                      | All testers were able to complete this task in one click (100% first click accuracy and it only took one click to complete) so it has relatively good usability.                                                                                                                                                                                                                                                                                                                                                                                                                                 |
| Add your google calendar              | 100%                  | 0%                        | Testers discovered a bug which prevented users from properly completing this task. However, this task did show us that testers could easily figure out where the calendar page was found (all testers accurately clicked to the calendar page in one click).                                                                                                                                                                                                                                                                                                                                    |
| Search for LB building                | 100%                  | 100%                      | Very high clicks and high time: poor usability. As shown in the 'Clicks vs time to complete task' graph, this task is a significant outlier compared to the other tasks. This is the only task where testers had more than 1 click per second (at 1.156 clicks per second). This task took testers far more clicks and time to complete than we had presumed. Testers didn't know when they were clicked into the typing area as they could not see the cursor (even though all of them did click into the search bar in one click) and as a result, often spam-clicked inside the typing area. |
| Navigation from H110 to H260          | 83.3%                 | 91%                       | Moderate clicks and high time. Several different fields to fill out took the testers a comparatively large amount of time to select and fill out. This task also included the cursor search bar issue. This task has the lowest first-click accuracy (at 83.8%). An example of an inaccurate first click is attempting to search for a room before selecting the building.                                                                                                                                                                                                                                                                                                                                                                                                                                     |
| Navigation from H to RA using shuttle | 85.7%                 | 71%                       | Reasonable time and clicks given the task complexity although this task does have the lowest successful completion rate. We had initially assumed that this would be the most difficult task (as it specified buildings across both campuses and a specific navigation method to use), but it proved to be completable in a manageable amount of time and clicks for testers who did complete it. Testers struggled with the ui issue that buildings from the other campus did not show up when searching for them (e.g. to search for Loyola buildings, users had to be toggled to the Loyola campus). Testers on small screens also struggled with the walking instructions popping up and covering the option to switch to the shuttle.                                                                                                                       |

An obvious bug was that the google calendar interaction did not function in the web url app. This was fixed in the following bug report: https://github.com/team-exception-handlers/soen390-project/issues/408

Through our analysis of the usability results, the following ui improvements were defined and implemented:
| UI improvement                                                                                                                         | Screenshot from usability test | Implemented in PR |
|------------------------------------------------------------------------------------------------------------------------|-----------------------------------------|-----------------|
| Make the search bar cursor visible when the user has the search bar selected                                                           | <img width="157" height="63" alt="image" src="https://github.com/user-attachments/assets/4bf2a6f1-0eec-48fc-ada7-0e731d47c0ab" /> | [https://github.com/team-exception-handlers/soen390-project/pull/418](https://github.com/team-exception-handlers/soen390-project/pull/418) |
| Make buildings that are on the other campus searchable (e.g. SGW buildings show up even when toggled to Loyola)                        | <img width="289" height="157" alt="image" src="https://github.com/user-attachments/assets/2ec8861d-2e56-4959-99e9-67f215cbfa5e" /> | [https://github.com/team-exception-handlers/soen390-project/pull/416](https://github.com/team-exception-handlers/soen390-project/pull/416) |
| Ensure that the campus toggle is not covered by the android bezel                                                         | <img width="190" height="48" alt="image" src="https://github.com/user-attachments/assets/18a5c542-44ae-48e0-9983-fee7e17c1079" /> | [https://github.com/team-exception-handlers/soen390-project/pull/417](https://github.com/team-exception-handlers/soen390-project/pull/417) |
| Make the walking instructions pop up lower so that the other options are visible                                                       | <img width="181" height="63" alt="image" src="https://github.com/user-attachments/assets/30bbbc5d-6508-4deb-b3c7-35740725a1ec" /> | [https://github.com/team-exception-handlers/soen390-project/pull/421](https://github.com/team-exception-handlers/soen390-project/pull/421) |
| Move the location reminder so that it does not clip with the android back button, or render above the search results and directions | <img width="126" height="22" alt="image" src="https://github.com/user-attachments/assets/bff21928-c760-4db4-bb4f-ede986d2d28d" /> | [https://github.com/team-exception-handlers/soen390-project/pull/417](https://github.com/team-exception-handlers/soen390-project/pull/417) |
| Alter the minimum size of the 'Room #' buttons and their corresponding navigation buttons so that they do not overlap with each other. | <img width="240" height="86" alt="image" src="https://github.com/user-attachments/assets/a9546c06-476a-45d7-8d8c-cc5a84dd89a1" /> | [https://github.com/team-exception-handlers/soen390-project/pull/417](https://github.com/team-exception-handlers/soen390-project/pull/417) |

#### Post Usability Fixes Testing

Here's the report for our usability testing done after we made our ui usability fixes: [https://app.maze.co/report/Post-usability-fixes/3j6q1il7mnkqa7hs/intro](https://app.maze.co/report/Post-usability-fixes/3j6q1il7mnkqa7hs/intro)

And the updated graph to show the improved time and clicks:
<img width="895" height="550" alt="clicks vs time" src="https://github.com/user-attachments/assets/dd749540-bdb7-496d-a075-e5c16b7fb25b" />

## **7. Defect Tracking Report**
**Release 1**\
Bug 1: https://github.com/team-exception-handlers/soen390-project/issues/333

Bug 2: https://github.com/team-exception-handlers/soen390-project/issues/334

Bug 3: https://github.com/team-exception-handlers/soen390-project/issues/336

**Release 2**\
Bug 1: https://github.com/team-exception-handlers/soen390-project/issues/381

Bug 2: https://github.com/team-exception-handlers/soen390-project/issues/383

Bug 3: https://github.com/team-exception-handlers/soen390-project/issues/386

**Release 3**\
Bug 1: https://github.com/team-exception-handlers/soen390-project/issues/408

Bug 2: https://github.com/team-exception-handlers/soen390-project/issues/404

Bug 3: https://github.com/team-exception-handlers/soen390-project/issues/396

Bug 4: https://github.com/team-exception-handlers/soen390-project/issues/394

Bug 5: https://github.com/team-exception-handlers/soen390-project/issues/423

Bug 6: https://github.com/team-exception-handlers/soen390-project/issues/431

## **8. Code Review Report**
To guarantee code quality, accuracy, and conformity to project specifications, code reviews were carried out via GitHub Pull Requests. All feature implementations were submitted as pull requests and reviewed by one or more team members before being merged into the main branch. The review process was supported by automatic quality checks in addition to manual reviews.
### Examining Procedure
Pull requests were made for testing, refactoring, bug fixes, feature additions, and modifications to the CI settings.
GitHub was used to appoint reviewers, and approvals were required before merging.
When required, reviewers used discussion threads and inline comments to offer criticism.
Feedback was addressed by the authors prior to final approval and merging.
### Examples of  reviewed Pull Requests 
###  PR #353: Cover up expected errors in unit tests
Enhancing unit test reporting and stability was the main goal of this pull request.
Before merging, it was reviewed and authorized by a team member.
SonarQube Cloud and Codecov were among the automated inspections that were carried out.
All updated and coverable lines were tested, according to Codecov.
No new issues or security hotspots were found during SonarQube Quality Gate.
This PR shows how to validate changes using both manual approval and automated automation.
### PR #346: Testing from E2E
End-to-end (E2E) tests utilizing Maestro were introduced in this pull request for a number of user stories related to campus maps, the user's current location, and building details.
Several reviewers gave feedback and took part in the review process.
Discuss the test coverage findings that SonarQube and Codecov reported.
Reviewers addressed whether an exception to the SonarQube quality gate was appropriate after determining that E2E tests do not directly improve unit test coverage numbers.
The group decided that an exception was appropriate in this instance due to the type of files involved and the importance of E2E testing.
Bug reports were created to address any other UI-related problems found during testing.
This PR highlights collaborative decision-making and thoughtful evaluation of automated quality metrics during the review process.
### Automated Review Support 
Codecov was used to identify uncovered lines and report code coverage on new changes.
SonarQube Cloud was utilized to identify security hotspots, duplication, and problems with code quality.
In order to inform merge decisions, both automated reports and manual feedback were examined.


### Summary

The group used an organized code review process that combined automated quality checks with peer reviews. Examine the discussions that centered on maintainability, test coverage, and code correctness to make sure that modifications were thoroughly considered before being incorporated into the main branch.

## **9. Refactoring Report**
**Release 1**
| Refactoring Type | Commit | Reason |
|-----------------|--------|--------|
| **Extract Class** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/c007a7e6e140e3f5275dd225b628409333d6db67#diff-ea7f70dea9b63c4fcf80ad308f46fc316bfd05e41531a2a44dd56e1ea215a637R6-R22) | SonarQube flagged components that were nested. React components shouldn’t be nested since their state will be lost on every re-render of the parent component. |
| **Extract Variable** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/caba4fd4d252b13c828b0c7123280f0d3a53823b#diff-0dea5d0a6b8ccb419c337e686abbe0e1f10d621730040c98e66756e5a242be5fR12-R18) | SonarQube flagged nested ternary operations. They are hard to read, so extracting them into a function makes the code easier to understand. |
| **Remove Commented Code** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/f630e991b26f0649b861616dd3baf63f18fc91ef) | SonarQube flagged commented-out code because it adds clutter, makes the code harder to maintain, and becomes outdated since it never runs. |
| **Handle Exception Properly (Silent Catch Block)** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/9a78ca2b8c83595a19846ae337d44944dc2080e8) | SonarQube flagged the silent catch block because it could mask potential errors. |
| **Removal of Unused Assignment** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/1809c1bbcb3bb27b6862ba7a02eb4528198dba37) | SonarQube flagged a redundant assignment because the variable was never used, adding unnecessary code. |
| **Extract Variable** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/be4dc535cbd21f604ae18c8e53bcede1a3871a76) | SonarQube flagged nested ternary operations because they are hard to read and make the logic harder to understand. |
| **Consolidate Conditional Expression** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/f08759357c4fdb984a899410b0177e1628a51061) | SonarQube flagged negated conditions in if-else statements because they make the code harder to understand when reading it. |
| **Extract Variable** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/a2ceba8cf7b95e11f999462907c9bb8e7439d234) | SonarQube flagged repeated conditional expressions because they duplicate logic and reduce readability. |
| **Change Function Declaration** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/f844dca17213e626e518134c3703fd992f7a75ee#diff-78378f76dec70375232e4c380b9d40a9fbd89143b428c904ec26f16f3e1f37d3L29-R29) | SonarQube flagged React props because they were not read-only. Props should be immutable to prevent child components from modifying parent data. |
| **Consolidate Conditional Expression** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/8f10689d1c4d3c32d528583fae58728a82961ab5#diff-78378f76dec70375232e4c380b9d40a9fbd89143b428c904ec26f16f3e1f37d3L41-R41) | SonarQube flagged negated conditions in if-else statements because they make the code harder to understand when reading it. |
| **Extract Class** | [commit](https://github.com/team-exception-handlers/soen390-project/commit/9d2df9734486d1924dc3e67c85ecc2b293a263a1#diff-ea7f70dea9b63c4fcf80ad308f46fc316bfd05e41531a2a44dd56e1ea215a637L77) | SonarQube flagged nested React components. Extracting them prevents state loss during re-renders and improves maintainability. |
| **Extract Variable** | [commit](https://github.com/team-exception-handlers/soen390-project/commit/e00c52ba14ce4ba8548c3228098131a5df2e9ffe#diff-f1376aabc191da604c7467683d96ee39e243cbc17a4a4caaa41d43f1979a1ebdR460-R491) | SonarQube flagged nested ternary operations. Extracting them improves readability. |
| **Rename Variable** | [commit](https://github.com/team-exception-handlers/soen390-project/commit/b49be8e1eaeae9885ff531f7f06cb297e6c2ff04#diff-3509163203f7ce4a75be983f26ad53f8fbd9d56a3bc52c9e544a50d994440baaR58-R70) | SonarQube recommended replacing `global` with `globalThis` to follow modern JS  standards. |
| **Change Function Declaration** | [commit](https://github.com/team-exception-handlers/soen390-project/commit/c6261235ba24da3cdf5395de013bb0f43d207210#diff-70bd17ddaf18d2236dada7de6a616ce8d457465b8d70ce16b054b03f89a127b7R4-R11) | SonarQube flagged the mutable React props. Marking them read-only enforces immutability and improves safety. |
| **Change Function Declaration** | [commit](https://github.com/team-exception-handlers/soen390-project/commit/e1ad33075e63c3cc0790c2d188a2dc8290dad377#diff-f1376aabc191da604c7467683d96ee39e243cbc17a4a4caaa41d43f1979a1ebdR50-R51) | SonarQube flagged deprecated APIs. Replacing them ensures future compatibility. |

**Release 2**
| Refactoring Type | Commit | Reason |
|-----------------|--------|--------|
| **Extract Variable** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/379/changes/a0dd38fa377445d82893b547f6afdb2219a8bae2) | SonarQube flagged nested ternary operations. They are hard to read, so extracting them improves readability and makes the code easier to understand. |
| **Extract Variable** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/379/changes/29ee14c65937a3d5112880d73052e0413b2f8fee) | SonarQube flagged nested ternary operations. They are hard to read, so extracting them improves readability and makes the code easier to understand. |
| **Extract Variable** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/379/changes/34d7bd2edf5209a790137573c3bcced12baa55e9) | SonarQube flagged nested ternary operations. They are hard to read, so extracting them improves readability and makes the code easier to understand. |
| **Replace Array Index Keys with Stable Keys** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/379/changes/55c134abd57e6911c6b254e594996c16f1c9c685) | SonarQube flagged the use of array index keys and unused variables. Array indexes can cause rendering issues when list items change, so they were replaced with stable keys. Unused variables were removed to improve readability. |
| **Removal of Unused Assignment** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/379/changes/c11e8a3eaee56406f7a00254d03c8834c25d0d02) | SonarQube flagged a redundant assignment because the variable was never used, adding unnecessary code. |
| **Remove Unused Variable** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/379/changes/92a64e98f273b176af4257feb398e32d7af1ab39) | SonarQube flagged unused variables because they add unnecessary code and reduce readability. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/d317a12d74586b39c70f0d0647b755bcffd55a7e) | SonarQube flagged React components that did not validate their prop types. Adding prop validation improves type safety and documentation of component inputs. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/d317a12d74586b39c70f0d0647b755bcffd55a7e) | SonarQube flagged React components that did not validate prop types (S6774). Adding prop validation improves maintainability and helps prevent incorrect props. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/d317a12d74586b39c70f0d0647b755bcffd55a7e) | SonarQube flagged React components missing prop type validation (S6774). This was added to improve reliability and documentation of expected props. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/d317a12d74586b39c70f0d0647b755bcffd55a7e) | SonarQube flagged missing prop validation for React components. Adding prop types improves code clarity and prevents misuse. |
| **Move Function to Higher Scope** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/44a837544622ebd5c83f282fdbd22147371a0b1b) | SonarQube flagged functions that could be moved to a higher scope (S7721). Moving them improves code structure and avoids unnecessary re-creation during execution. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/e7b0dfce0c97109622510aaafa09abf92c43232f) | SonarQube flagged React components that did not validate prop types (S6774). Adding prop validation improves type safety and maintainability. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/e7b0dfce0c97109622510aaafa09abf92c43232f) | SonarQube flagged missing prop type validation for React components. Adding prop types helps ensure correct usage of component properties. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/e7b0dfce0c97109622510aaafa09abf92c43232f) | SonarQube flagged React components missing prop validation. Adding prop types improves code safety and documentation. |
| **Use Optional Chaining** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/5954f3c9465d8e52f2022e9a9bc2d0b25c2d59ab) | SonarQube recommended using optional chaining (S6582) instead of multiple null checks. Optional chaining simplifies the code and improves readability. |
| **Use Optional Chaining** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/5954f3c9465d8e52f2022e9a9bc2d0b25c2d59ab) | SonarQube flagged repeated null checks. Optional chaining was used to simplify conditional property access. |
| **Use Optional Chaining** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/5954f3c9465d8e52f2022e9a9bc2d0b25c2d59ab) | SonarQube recommended optional chaining to reduce verbose null checks and improve readability. |
| **Use Optional Chaining** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/5954f3c9465d8e52f2022e9a9bc2d0b25c2d59ab) | SonarQube flagged unnecessary conditional checks. Optional chaining simplifies access to nested properties. |
| **Use Optional Chaining** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/5954f3c9465d8e52f2022e9a9bc2d0b25c2d59ab) | SonarQube recommended optional chaining to improve readability and reduce nested conditional checks. |
| **Use Optional Chaining** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/5954f3c9465d8e52f2022e9a9bc2d0b25c2d59ab) | SonarQube flagged verbose null checks. Optional chaining simplifies property access and improves maintainability. |
| **Use Optional Chaining** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/5954f3c9465d8e52f2022e9a9bc2d0b25c2d59ab) | SonarQube recommended replacing manual null checks with optional chaining for clearer code. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/fa955943892f8b3717c6fe78f80299e6b02573b6) | SonarQube flagged React components missing prop validation. Adding prop types improves reliability and maintainability. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/fa955943892f8b3717c6fe78f80299e6b02573b6) | SonarQube flagged missing prop validation (S6774). Adding prop types ensures expected data types are passed to components. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/fa955943892f8b3717c6fe78f80299e6b02573b6) | SonarQube flagged React components that did not validate props. Adding prop types improves documentation of component APIs. |
| **Add Prop Type Validation** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/fa955943892f8b3717c6fe78f80299e6b02573b6) | SonarQube flagged missing prop validation for React components. Adding prop types improves maintainability and reduces runtime errors. |
| **Move Function to Higher Scope** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/af950a6e39d8b5d461e656b53aee0c93f8846857) | SonarQube flagged functions that could be declared at a higher scope (S7721). Moving them improves code organization and avoids repeated function creation. |
| **Update Node.js Module Import** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/377/changes/9d2b35a1e7abed8b25958b7aaa29e927e7034277) | SonarQube flagged Node.js built-in modules imported without the `node:` protocol (S7772). Updating imports ensures compliance with modern Node.js standards. |

**Release 3**
| Refactoring Type | Commit | Reason |
|-----------------|--------|--------|
| **Remove Duplicate Code** | [Commit](https://github.com/team-exception-handlers/soen390-project/commit/a63c5456a9f8084a2c6e47efd037a9832f3ba023) | A duplicate "exit"/"cancel" direction panel button was removed because it added unnecessary maintenance overhead without any real benefit and could have led to inconsistent behavior. |
| **Extract Type** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/415/commits/92b2dddd428a1cbe026898c80a22b5e457007a51) | A shared `LatLng` type was introduced in `types/map.ts` and reused across map components, hooks, and routing utilities. Extracting this repeated coordinate shape into a common type improves consistency, reduces duplication, and makes the code easier to maintain.|
| **Extract Class** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/415/commits/92b2dddd428a1cbe026898c80a22b5e457007a51) | The map screen had grown into a very large component with multiple UI responsibilities. Extracting parts of it into dedicated components in `CurrentBuildingBanner`, `FloorPlanModal`, `LocationPermissionBanner`, `NativeCampusMap`, and `WebCampusMap` improves readability, maintainability, and testability. |
| **Move Function to Higher Scope** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/415/commits/92b2dddd428a1cbe026898c80a22b5e457007a51) | Map-specific utility logic was moved out of the main screen into helper modules in `mapScreen.helpers.ts` and `buildWebMapHtml.ts`. This reduces the complexity of the screen component and keeps rendering logic separate from reusable helper logic. |
| **Extract Hook** | [Commit](https://github.com/team-exception-handlers/soen390-project/pull/415/commits/92b2dddd428a1cbe026898c80a22b5e457007a51) | Route state and user location synchronization were extracted into `useMapRouteState` and `useUserCampusLocation`. This separates stateful logic from UI code, making the feature easier to maintain, reuse, and test. |

## **10. Quality Measurements**
| <img width="245" height="536" alt="image" src="https://github.com/user-attachments/assets/456c3bbe-92b4-44b5-9f8b-b6bd86972f1a" /> | <img width="248" height="592" alt="image" src="https://github.com/user-attachments/assets/c87979d7-338f-48af-bdec-1c0cdb523fb4" /> | <img width="250" height="168" alt="image" src="https://github.com/user-attachments/assets/564454d5-9c29-4504-b79e-6d3be0d3f1d7" /> |
|---|---|---|
| <img width="249" height="698" alt="image" src="https://github.com/user-attachments/assets/07c386af-6bc1-40f6-af59-31c2f10012e1" /> | <img width="249" height="487" alt="image" src="https://github.com/user-attachments/assets/bde00dbd-e2d2-4bdc-b1a2-143581a9bbb0" /> | <img width="250" height="381" alt="image" src="https://github.com/user-attachments/assets/fb6a8ffe-d557-4633-98d8-600d26758333" /> |

### Measurement Charts

| Description | Chart |
|---|---|
| Size | <img width="1306" height="751" alt="image" src="https://github.com/user-attachments/assets/034d72b0-b99b-4155-830b-d191a5295f4d" width = "1000"/> |
| Duplication | <img width="1300" height="747" alt="image" src="https://github.com/user-attachments/assets/b9e6a538-ccaf-4208-933e-0b5d2f405951" width = "1000"/> |
| Complexity | <img width="1300" height="741" alt="image" src="https://github.com/user-attachments/assets/91d8587b-53f5-4651-8058-8efc770f7f88" width = "1000"/>|
| Technical Debt | <img width="1302" height="744" alt="image" src="https://github.com/user-attachments/assets/7c472578-324b-4726-8f92-aec0013b6785" width = "1000"/> |
| Security Vulnerabilities | <img width="1302" height="741" alt="image" src="https://github.com/user-attachments/assets/e14e36d6-72d9-432c-94f3-3afb3e994f1a" width = "1000"/> |
| Code Convention Violations | <img width="1303" height="745" alt="image" src="https://github.com/user-attachments/assets/fb2d672a-5560-4fb5-b5ea-9f23e2f1b234" width = "1000"/>|





### SonarQube Summary

<img width="1163" height="728" alt="image" src="https://github.com/user-attachments/assets/1624f6a6-2345-49e0-abc0-361cdacc7dd5" />

### Codecov Summary

#### Codecov Sunburst

![Codecov Sunburst](https://codecov.io/gh/team-exception-handlers/soen390-project/graphs/sunburst.svg?token=F4F7IRJST3)

#### Codecov Grid

![Codecov Grid](https://codecov.io/gh/team-exception-handlers/soen390-project/graphs/tree.svg?token=F4F7IRJST3)

## **11. Professional Ethics and Accountability**
The campus navigation software has relatively low ethical risk, but several considerations were addressed during its design. Since the application includes indoor navigation and building layouts, access control is important to prevent misuse of sensitive information. To mitigate this risk, the system can be restricted to authenticated campus users and exclude sensitive areas from public visibility.

Additionally, the software considers user privacy by minimizing the collection and storage of location data and clearly informing users about how navigation data is used. Accessibility is also a key ethical concern, and the application aims to support users with disabilities by providing accessible routes and readable interface design. Finally, maintaining accurate and up-to-date maps is essential to ensure user safety and trust.
