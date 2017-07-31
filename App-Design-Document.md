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

#### Objective
[explain the goal of the app]
This app is designed to make the experience of learning and creating music simple and accessible by anyone with an apple device. It features a wide range of instruments, with lessons available for each instrument as well as for rhythm and for the in-app music creator, designed to make music creation simple and fun. 
#### Audience
[who is this app targeting?]
This app is targeting people of any age with music interests.
#### Experience
[how will your users interact with this app?]
Normal users are able to access all of the tutorials for each instrument as well for general music concepts. The will also have access to a beatmaker, which contains notes from each instrument that can play for different lengths and can be layered over notes from other instruments/beats to create music. 
//MVP : includes rhythm tutorial. maybe other tutorials...

[Back to top ^](#)

---

### Technical

#### Screens
* [list the different screens used in the app]
* Home screen (1st screen seen, contains an explanation of the app, has a button with a segue to a screen with a list of each tutorial)
* Tutorial list screen (contains cells to take you to each tutorial)
* Sample tutorial screen(gives explanation of the instrument/rhythm/ music element, is interactive, containing buttons that produce notes from that particular instrument) 
* Beat Maker screen (contains a beat maker that has notes from each instrument included, which can be programmed to play for different lengths and can be layered with other instrument notes to create music) 

#### External services
* N/A

#### Views, View Controllers, and other Classes
* Views 
  * Tutorial Cell - contains information on a given tutorial (name, picture, etc.) When clicked it will bring you to the actual tutorial. 
// GENERALIZE ARCHITECTURE

* Controllers 
  * Beat maker view controller //DETAIL THESE!!!
  * navigation controller
  * tutorial view controller(1 per tutorial) 

#### Data models
* N/A

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* MONDAY: Make the home page, complete with the button that directs to a scene containing a list of all tutorials, a button that directs to the beatmaker, and a brief explanation of the app(1.5 hours) 
Make the tutorial list page with buttons that will direct to each specific tutorial (1 hours) 
* TUESDAY 
Research for specific instruments and rhythm teaching methods, take notes on key elements that will be beneficial to the user(don't overcomplicate) (2 hours)
Create the beatmaker page/ research how to make the beatmaker( 1.5 hours) 
write each tutorial (3 hours) 
Begin making beatmaker 
* WEDNESDAY
compile all sound files (1 hour) 
begin making the beatmaker(3 hours) 
make one tutorial screen (2 hours) 
* THURSDAY
continue to make the beatmaker(3 hours) 
edit tutorial(1 hour) 
begin creating other tutorial(2 hours) 
import sound files into the project 
* FRIDAY
review everything and make sure it is functional, thus far. (however long) 
do miscellaneous work(rest of time)  
#### Week 2
_finishing a usable build_
* [goals for the week, should be finishing a usable app]
Monday: Focus on Finishing the step sequencer; if completed, test functionality; if not, continue the sequencer the following day. 
Tuesday: Finish the step sequencer if not finished the previous day. If finished, write the tutorial and add the different screens that correspond to each of the functions of the step sequencer. 
Wednesday: 
#### Week 3
* [goals for the week]

#### Week 4
* [goals for the week, should be finishing all core features]

#### Week 5
_starting the polish_
* [goals for the week]

#### Week 6
_submitting to the App Store_
* [goals for the week, should be finishing the polish -- demo day on Saturday!]

[Back to top ^](#)