Welcome to the PhotoHelper wiki and App Design Document!

## Table of Contents
  * [App Design](#app-design)
    * [Objective](#objective)
    * [Audience](#audience)
    * [Experience](#experience)
  * [Technical](#technical)
    * [Screens](#Screens)
    * [External services](#external-services)
    * [Views, View Controllers, and other Classes](#Views-View-Controllers-and-other-Classes)
  * [MVP Milestones](#mvp-milestones)
    * [Week 1](#week-1)
    * [Week 2](#week-2)
    * [Week 3](#week-3)
    * [Week 4](#week-4)
    * [Week 5](#week-5)
    * [Week 6](#week-6)

---

### App Design

#### Objective [explain the goal of the app]
The objective of the app is to take a photo and translate it into text so it can help people with dyslexia, which is a learning disorder by having difficulty with reading and english learners to learn how to read, speak the words, and create confidence. 

#### Audience [who is this app targeting?]
The audience for this app is people with dyslexia and english-learners.

#### Experience [how will your users interact with this app?]
The user will take a photo, which then will be in text and an button for the voice reader to read the text out loud. They would also be available to click on the word and it will state the pronunciation and the definition. They can also have a history of the text. 

[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]
- Main Screen with 3 different buttons (Take Photo, History, Disclaimer/Introduction)
- Take Photo will take a photo 
     -and then a second screen that translate the photo into text 
     -and a third screen that allow a voice reader to say the words out loud and provide pronunciation and definition.
- History page will show the history of the photo-converted to text
- Disclaimer/Introduction shows the instructions for the app

#### External services 
* [list which APIs or external services will your app use?]
- OCR
- voice reader

#### Views, View Controllers, and other Classes
* Views
  * [list all views you will need]
- Main Page (First page into app)
- PhotoTaker
  - Photo taking
  - Photo to Text
  - Voice reader
- History
- Disclaimer/Introduction

* View Controllers
  * [list all view controllers you will need]
- photo taker
- history
- voice reader

* Other Classes
  * [list any other classes you will need]

#### Data models
* [list all Parse data models your app will need]
- Might use parse that allows people to share their text and comment on it in order for understanding.
- Use realm to store data

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planing your app_
* [goals for the week]

#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]

#### Week 3 (July 5 - July 8)
* [goals for the week]
- practice building an app (hackathon)

#### Week 4 (July 11 - July 15)
* [goals for the week, should be finishing all core features]
- starting on User Interfaces
- starting on core features

#### Week 5 (July 18 - 22)
_starting the polish_
* [goals for the week]
- polish the app

#### Week 6 (July 25 - 29)
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)