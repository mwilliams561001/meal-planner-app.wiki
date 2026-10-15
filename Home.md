# Meal Planner Mobile Application

## I. Project Description

The proposed project is a mobile Meal Planner application designed to help users organize meals for the week.

- The application will give users one place to plan meals instead of keeping meal ideas in different notes, messages, or lists.
- The goal is to create a simple application that is easy to use and can be expanded as new course concepts are introduced.

## II. Problem Addressing

Meal planning can become disorganized when users have to keep track of meal ideas, schedules, and grocery needs in several different places.

- Users may spend extra time deciding what to prepare each day or forget meals they already planned.
- The Meal Planner application will address this problem by allowing users to plan meals ahead of time in one organized location.
- A weekly meal plan can also make it easier to prepare for grocery shopping and keep track of upcoming meals.

## III. Platform

The application will be developed for the Android mobile platform.

- Android was selected because the course focuses on Android mobile application development and the platform supports the features needed for this project.
- I plan to start with the basic Android development concepts we are learning and add to the app as I learn more throughout the course.

## IV. Front-End and Back-End Support

### Front End

- The front end will include the screens, buttons, text fields, and menus that the user interacts with.
- Users will be able to view their weekly meal plan, select a day, and add or edit meals.
- The interface will focus on being simple, readable, and easy to navigate.

### Back End

- The back end will support saving and retrieving the meal information entered by the user.
- The exact storage method can be determined as the project develops and additional course concepts are introduced.
- My first goal is to make sure users can save and view their meal information correctly. More features can be added later as the project develops.

## V. Functionality

The Meal Planner application includes the following features:

- Displays a weekly meal planning interface.
- Allows users to enter and save meals.
- Stores meal information locally using SharedPreferences.
- Allows users to view previously saved meals.
- Provides Add Meal and View Grocery List buttons.
- Retains saved meal information when the application is reopened.

## VI. Design and Wireframes

The application will use a simple layout with clear navigation between the main screens.

Initial wireframes include:

1. Home Screen
2. Weekly Meal Plan Screen
3. Add/Edit Meal Screen
4. Meal Details Screen

The wireframes show the planned placement of the major controls and information. The complete wireframes are included in the project outline.

## Wireframe Design
The Meal Planner wireframe was created to plan the layout and organization of the application before development. I first created a hand-drawn wireframe and then developed a digital version in Canva. The design provides users with a simple weekly view of planned meals, an option to add meals, access to a grocery list, and navigation between the main areas of the application.



<img width="316" height="572" alt="Screenshot 2026-09-10 9 30 39 PM" src="https://github.com/user-attachments/assets/42190312-9b6a-4e4a-a310-0bb1dbfe5881" />

## Database Design and SQLite

### Why Databases Are Important

Databases allow mobile applications to store, organize, retrieve, and update information. For the Meal Planner application, a database could store meals, ingredients, dates, and grocery-list information so that users can access their information when they return to the app.

### Planning the Database with the Wireframe

The wireframe helps identify what information needs to be stored in the database. For example, the Add Meal screen allows a user to enter meal information, while the weekly meal plan displays information that has already been saved. Planning the interface and database together helps connect the user experience with the application's data requirements.

### Using SQLite in Android

SQLite can be used to store structured data locally on an Android device. A basic database process includes:

1. Define the database schema, including tables and columns.
2. Create and maintain the database.
3. Add information to the database.
4. Read stored information.
5. Update information when changes are made.
6. Delete information that is no longer needed.

Android also recommends the Room Persistence Library as an abstraction layer over SQLite because it can make database development easier and reduce errors.

### GCP and Future Development

Google Cloud Platform could be considered as the Meal Planner application grows and requires cloud-based services. Cloud resources could support future features such as storing or synchronizing information beyond a single device. Using GCP credits could provide an opportunity to experiment with these cloud services during development without immediately requiring the same investment as a production application.

### Database and App Design

The database and user interface should work together. The wireframe shows what information the user sees and enters, while the database determines how that information is organized and stored behind the scenes.

## Project Update and Version Changelog

The Meal Planner project has continued to progress from the initial planning stage into the design and development stage. The project documentation now includes application design, wireframes, database planning, and the planned use of SQLite for local data storage.

### Previous Version - Initial Planning

- Created the Meal Planner project concept and identified the problem the application will address.
- Defined the platform, planned functionality, and front-end and back-end requirements.
- Created the GitHub repository, README, and project Wiki.
- Created the initial hand-drawn and digital wireframes.

### Current Version - Design and Development

- Updated the Wiki with the Meal Planner wireframe and application design information.
- Added database and SQLite planning to the project documentation.
- Identified how the user interface and database will work together.
- Updated the README and project documentation to reflect current progress.
- Prepared the project for the next stage of Android development.

### Final Version - Android Application Development

- Developed the Meal Planner interface using Android Studio and Java.
- Created a weekly meal planning display with Add Meal and View Grocery List buttons.
- Implemented functionality for entering and saving meals.
- Used SharedPreferences to store meal information locally.
- Added functionality to retrieve and display saved meals.
- Built and tested the application using the Android emulator.
- Updated the GitHub repository with the latest application code.
- Documented the application design, development progress, and testing.

## Android Application Development

The Meal Planner application was developed using Android Studio and Java. The application includes a weekly meal planning interface, an Add Meal button, and a View Grocery List button. Users can enter and save meals, view previously saved meals, and retain their information using SharedPreferences for local storage. The application was successfully built and tested using the Android emulator. The completed source code has also been uploaded to GitHub.
<img width="1919" height="1143" alt="Screenshot 2026-09-27 3 20 06 PM" src="https://github.com/user-attachments/assets/b04a8044-7138-4566-8128-5f343dd5523d" />

## Final Application Download
Scan the QR code below to download the Meal Planner Android application.
<img width="450" height="450" alt="qrcode_github com" src="https://github.com/user-attachments/assets/3d933375-ef7c-47d5-9220-5ee691100735" />

## Final Project Reflection

Developing the Meal Planner application helped me better understand the Android application development process. Throughout this project, I learned how to design an interface, write Java code, implement button functionality, and use SharedPreferences to save meal information locally.

One of the biggest challenges was troubleshooting development issues and making sure the application worked correctly. Testing the application in the Android emulator helped me identify and correct problems.

Overall, this project gave me hands-on experience with Android Studio, GitHub, application design, and testing. I was able to take my initial idea and turn it into a working Android application.