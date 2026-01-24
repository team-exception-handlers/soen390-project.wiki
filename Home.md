# Sprint 1

## **1. Introduction**
The Campus Guide mobile application for Concordia University, aims to help users in navigating both the Loyola, and Sir George Williams (SGW) campuses by integrating outdoor and indoor navigation, class-to-class directions, and nearby points of interest. By providing context-aware navigation, this application seeks to improve campus accessibility, reduce travel uncertainty, and enable users to explore both campuses with ease.

## **2. Requirements**

## **3. Release Planning**
### Sprint 1 Summary
This sprint’s primary focus was on getting the project started by researching different technologies and initializing the project for use in the coming weeks. We began by setting up the GitHub repository, workflow scripts, and the wiki. We then took time to research the different personas who would use the app (such as students and teachers), decide which tasks would be tackled in the next sprint, and design possible app mockups for Sprint 2.

One challenge we faced was deciding whether the app should require users to create accounts or allow them to remain fully anonymous. Ultimately, we decided that the app would operate in guest mode by default, while still giving users the option to create an account to save their settings and import class schedules if desired.

We also spent time designing domain models and component diagrams to determine the most suitable architecture for the project, and also explored different frameworks and technologies that could support the development of our mobile application. Another challenge arose here, as some group members preferred using a game engine such as Unity or Unreal Engine to render the 3D components of the app, while others advocated for more traditional technologies like React Native or Flutter. In the end, the team reached a compromise and agreed on using React Native alongside the three.js renderer. This combination provides the stable and low-risk structure of React Native, while three.js enables visually engaging 3D navigation of Concordia’s different floors.

## **4. Architecture**
### 4.1 - Overview of the Architecture
### 4.2 - Domain Model
- This is the domain Model for sprint 1 
<img width="588" height="672" alt="image" src="https://github.com/user-attachments/assets/d5aec3a8-2500-40c6-99b9-781b19708df6" />

### 4.3 - Component Diagram
<img width="693" height="584" alt="image" src="https://github.com/user-attachments/assets/48cb95dc-ef44-440d-a698-5acc488e40f0" />

### 4.4 - ER Diagram
### 4.5 - Class Diagram
### 4.6 - Design Patterns
### 4.7 - External Libraries
- [Lucide](https://lucide.dev/icons) for UI elements such as icons. Well documented and easy to use with React.
- [Three.js](https://threejs.org) for 3D rendering of the campus buildings and floors. Chosen as the right compromise between no 3D rendering at all and using a complete game engine (Unity or Unreal Engine) which would have been time consuming.
- [Google Maps API](https://developers.google.com/maps) or [Leaflet](https://leafletjs.com/) for the outdoor map. Leaflet is easier to setup and some team members already have experience working with it while Google Maps is more complex to setup and requires the use of tokens but offers richer context and 3D views of buildings. Decision will be made once we start working on the outdoor campus map related tasks.
- Google Calendar API will need to be used in later sprints when it comes to fetching classes from the user's calendar. We are still unsure about other alternatives. This section will be updated once we pick up progress on the calendar related tasks.

## **5. User Interface (UI) Design**
### 5.1 - Personas
### 5.2 - Equity
### 5.3 - Mockups

## **6. Testing Plan and Report**
### 6.1 - Unit Testing
### 6.2 - Test code coverage
### 6.3 - Acceptance Testing
### 6.4 - System/End-2-End Tests
### 6.5 - Usability Testing
#### 6.5.1 - Metrics
#### 6.5.2 - Tools
#### 6.5.3 - User group characteristics/Load characteristics
#### 6.5.4 - Test results
#### 6.5.5 - Analysis and actions

## **7. Defect Tracking Report**

## **8. Code Review Report**

## **9. Refactoring Report**

## **10. Quality Measurements**