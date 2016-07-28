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
Give people a way to ask and answer questions in the current town that they’re in. People who answer questions will be rewarded with points added to their profiles.

#### Audience
There is a broad spectrum of people who could use the app, and it includes people looking for places to eat, trying to find new friends, looking for a jogging partner, etc. People can also post listings on their items for sale to a local audience.

#### Experience
Users will have the ability to create new questions, answer existing ones, and upvote/downvote existing questions. All content on the service will only be visible to people who are currently in the same place, making the content more relevant.

[Back to top ^](#)

---

### Technical

#### Screens
* Login/Signup
* Questions: screen that displays a list of all available questions, with two tabs on top that allow either Timeline or Categories. Timeline - sorted by time of creation. Categories - the user can then find questions based on preset categories set by developer.
* Profile: People can set a profile picture, and has some basic information stored on there, including the amount of questions answered and amount of upvotes.

#### External services
* IQKeyboardManager
* Chameleon Framework
* Parse
* Google Maps or Core Location

#### Views, View Controllers, and other Classes
* Views
  * QuestionCell
  * ProfileView
  
* View Controllers
  * QuestionsViewController
  * AskViewController
  * ProfileViewController
  * FriendsViewController

* Models
  * Question
  * Profile

#### Parse Data models
* Question
* Vote
* User

[Back to top ^](#)

---

### MVP Milestones
[The overall milestones of first usable build, core features, and polish are just suggestions, plan to finish earlier if possible. The last 20% of work tends to take about as much time as the first 80% so do not slack off on your milestones!]

#### Week 1
_planning your app_
* Have wireframes and basic design structure done
* Get location timeline done
* Begin basic UI
* Begin code

Finished timeline with location querying

#### Week 2
_finishing a usable build_
* App should be functional w/o Parse
* Implement location services 
* Continue tidying up UI

Got replies working and custom cells/tableview headers

#### Week 3
* Work on chat feature, get it finished by end of the week
* Continue UI

#### Week 4
* Start and finish user profile
* Continue UI

#### Week 5
_starting the polish_
* Work on onboarding/tutorials
* Create progress HUD for posting stuff
* Create app icon
* Do error handling
* Finish everything and submit app

[Back to top ^](#)