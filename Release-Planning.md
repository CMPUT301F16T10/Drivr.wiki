**Abbreviation Notes:**
 + UI = User Interface
 + US = User Story
 + UC = Use Case
 + Use Case numbers follow those [defined in our Wiki](https://github.com/CMPUT301F16T10/Drivr/wiki/Use-Cases)

---
###**PROJECT PART 1**

Project Part 1 completed September 29.

---
###**PROJECT PART 2 ("Requirements Analysis, Prototyping, Project Plan")**

**October 9:** Project Status:
+ UML started (for Part 3)

**October 10:** Project Status:
+ Wiki for project started
+ Base Android Studio project uploaded
+ All Use Cases started on Wiki
+ Glossary started on Wiki

**October 11:** Project Status:
+ Glossary updated on Wiki

**October 12:** Project Status:
+ Test Cases added to project
+ UML added to project (for Part 3)

**October 13:** Project Status:
+ Full Release Planning added to Wiki
+ Test Cases updated for project

**October 14:** Project Status:
+ Test Cases updated for project
+ Storyboard uploaded to Wiki
+ Use Cases updated on Wiki
+ Minor additions to Glossary and Release Planning.

**_October 14: Project Part 2 Due & Completed_**

**_October 16: Individual Task and Peer Review_ for Part 2 (completed)**

---
###**PROJECT PART 3 (“Object-Oriented Analysis/Design”)**

_Note: We already made most of the UML diagram during Part 2._

**October 21:** Project Status:
+ Updated Glossary for TA feedback
+ Updated Release Planning for TA feedback
+ Updated Test Cases for TA feedback

**October 22:** Project Status:
+ Updated Use Cases for TA feedback (TA feedback fully complete)

**October 23:** Project Status:
+ Added Test Cases and ElasticSearch class for project

**October 24:** Project Status:
+ Finished UML for Part 3 added to project

**_October 24: Project Part 3 Due & Completed_**

**_November 2: Individual Task and Peer Review_ for Part 3 (completed)**

---
###**PROJECT PART 4 (“Half-way Prototype”)**

**_From October 25 to November 14 - 3 weeks_**

**No TA feedback had to be implemented.**

**November 9:** Project Status:
+ User Interface implemented
+ Maps implemented (covers US 10 - UC 30, 31)

**November 10:** Project Status:
+ Requests implemented
+ User Profiles UI implemented (covers US 3)
+ Login screen implemented (covers US 3 - UC 13)

**November 11:** Project Status:
+ Request improvement with map
+ User Profile improvement

**November 12:** Project Status:
+ ElasticSearch implemented (covers US 1 - UC 1, 2, 4, 7, 8 / US 2 - UC 12 / US 3 - UC 13, 14, 15 / US 4 - UC 17, 18 / US 5 - UC 22, 23) 
+ Offline Behaviour implemented (US 8 - UC 26, 27, 28, 29)
  * (Neither working due to a dependency issue - fixed in Part 5)

**November 13:** Project Status:
+ Several improvements

**November 14:** Project Part 4 completed
+ MockElasticSearch created for testing, emulates what would happen in ElasticSearch
+ JavaDoc generated
+ UML updated
+ More improvements
+ Estimate fare based on distance (covers US 1 - UC 6)
+ Show request status (covers US 2 - UC 12)
+ Can edit the User Profile (covers US 3 - UC 14)
+ Show start and end locations on a map (covers US 10 - UC 30)

**_November 14: Project Part 4 Due_**
## Implemented user Stories for Project part 4
* US 01.01.01
* US 01.02.01
* US 03.01.01
* US 03.02.01
* US 10.01.01

NOTE: elastic search is not working but the hooks for all user stories implementing search and maps are implemented and waiting to be populated by the database.

**_November 15: Individual Task and Peer Review_ for Part 4**

---
###**PROJECT PART 5 (“Final Prototype”)**

**_November 15 to November 28 - 2 weeks_**

**November 18:** Project Status:
+ Vehicle Description and Ratings now stored in a User (US 1 - UC 9, 10, 11 / US 3 - UC 16)

**November 19:** Project Status:
+ ElasticSearch now stores locations for a request (US 4 - UC 20)

**November 20:** Project Status:
+ First dependency fix for ElasticSearch applied
+ ElasticSearch test cases fixed
+ Login activity fixed to work with ElasticSearch (completes US 3 - UC 13)

**November 21:** Project Status:
+ Second (and final) dependency fix for ElasticSearch applied
+ Added ability to enter Driver Mode from settings

**November 22:** Project Status:
+ Use Cases 9, 10, 11, 16, 19, 20, 21 added to Wiki

**November 23:** Project Status:
+ Requests can be made from main activity map (completes US 10 - UC 30)

**November 24:** Project Status:
+ Driver search page implemented (covers US 4 - UC 17, 18, 19, 21)
+ Requests in the UI now show location (completes US 4 - UC 20) 

**November 25:** Project Status:
+ Map expands to include source/destination markers (improves US 10 - UC 30, 31)

**November 26:** Project Status:
+ Requests and ElasticSearch now include a KM variable (covers US 4 - UC 19)
+ ElasticSearch now returns requests by date added descending
+ Requests can now include a description (covers US 4 - UC 18)

**November 27:** Project Status:
+ ElasticSearch now returns search by Keyword, Location, Geolocation for only open requests (covers US 4 - UC 17, 18, 21)
+ Offline Behaviour now looks at stored OpenRequests gotten from ElasticSearch (completes US 8 - UC 29)
+ SearchRequest fully implemented and working (completes US 4 - UC 17, 18, 19, 21)
+ (more stuff here!)
+ Release Planning updated (completes TA Feedback)

**November 28:** Project Status:
+ (final stuff here!)
+ Final iteration of the project for 301 uploaded
+ UML updated and finished
+ Release Planning updated and finished

**_November 28: Project Part 5 Due & Submitted_**

**_November 29: Individual Task and Peer Review_ for Part 5**

---
###**FUTURE ITERATIONS**

**December:** Hiatus on project due to finals + Christmas

**January:**
+ Implement the ability to pay by credit card
+ Implement the mandatory use of passwords when creating an account and logging in
+ Have all nearby requests appear on the main activity map if you're a driver
+ Re-work Requests and ElasticSearch to prevent any possible conflict of overwriting
+ In general, more improvements and bug fixes to already existing code

**February:**
+ Implement the User being able to store their home address in their user profile
+ Implement the User being able to store their favorite locations to use while making or searching for requests
+ Get a new server to store ElasticSearch on
+ In general, final improvements and bug fixes to already existing code

**March:**
+ Extensively 
+ Release the final product to the population