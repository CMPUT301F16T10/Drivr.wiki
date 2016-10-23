# Requests

**UC 1** Rider Specifies Request Locations

>   **US 01.01.01** As a Rider, I want to request rides between two locations.

1. Actors
    1. Rider
1. Triggers
    1. Rider chooses to create a new Request.
1. Preconditions
    1. The Rider is at the Request input.
1. Basic Flow of Events
    1. System prompts user to create a request
    2. System prompts user for a starting location or chooses default location
    3. User enters start location
    4. System prompts user for a destination location
    5. User enters a destination location
    6. System confirms starting locations and destination location
    7. User confirms starting location and destination location
    8. System creates request

1. Exceptions 
   3.0 User enter invalid starting location
   3.1 System provides error message 
   3.2 Return to step 3
   5.0 User enter invalid destination location
   5.1 System provides error message 
   5.2 Return to step 3
   
1. Postconditions
    1. A Request is made.
1. Alternate Flow of Events
    1. Source Location and/or Destination Location doesn’t exist.
        1. Ask for valid location.

**UC 2** View Rider Requests

>   **US 01.02.01** As a Rider, I want to see current Requests I have open.

1. Actors
    1. Rider
1. Triggers
    1. The Rider selects to view Requests.
1. Preconditions
    1. The Rider has Requests that are Pending.
1. Basic Flow of Events
    1. The Rider selects the Requests view from the application.
    2. The Application switches to a screen where the Requests are shown.
1. Alternate Flow of Events
    1. There are no Requests.
        1. Nothing is shown.

**UC 3** Notify Rider Request Accepted

>   **US 01.03.01** As a Rider, I want to be notified if my Request is Accepted.

1. Actors
    1. Rider
1. Triggers
    * The Rider is notified.
1. Preconditions
    1. The Rider has made a Request.
    2. The Application notifies Drivers near the Source Location that there is a request nearby.
1. Basic Flow of Events
    1. The Driver accepts a Request.
    2. The Application sends a notification to the Rider informing him/her that the request has been Accepted.

1. Postconditions
    1. The Rider is notified.
1. Alternate Flow of Events
    1. Driver does not Accept Request.
        1. Another Driver Accepts the Request.

**UC 4** Rider Cancels Requests

>   **US 01.04.01** As a Rider, I want to cancel Requests.

1. Actors
    1. Rider
1. Triggers
    * The Rider wishes to Cancel a Request and selects the Requests.
1. Preconditions
    1. The Rider has made one or more Requests.
1. Basic Flow of Events
    1. Use Case: View Rider Request.
    2. The Rider selects a Request.
    3. The Application gives the option to cancel a Request.
    4. The Rider chooses to cancel a Request.
1. Postconditions
    1. The Request is cancelled.
1. Alternate Flow of Events
    1. The Rider chooses not to cancel the Request.
        1. The Application does not take any Action.

**UC 5** Rider Contacts Driver

>   **US 01.05.01** As a Rider, I want to be able to phone or email the Driver who Accepted a Request.

1. Actors
    1. Rider
    2. Driver
1. Triggers
    * The Rider wishes to contact their Driver.
1. Preconditions
    1. The Driver has accepted a Request.
1. Basic Flow of Events
    1. Use Case: Notify Rider Request is Accepted.
    2. The system prompts user to enter Driver user-name
    3. The user enter Driver user-name 
    4. The system searches for Driver specified
    5. The Application shows the Rider the Contact Information of the Driver.
    6. The Rider contacts the Driver.
1. Exceptions
    3 The driver specified doesn't exist 
      3.1 System provides and error message 
      3.2 Return to step 3

1. Alternate Flow of Events
    1. The Rider cannot contact the Driver.
        1. The Rider will Confirm with another Driver.

**UC 6** Rider Estimates Fare

>   **US 01.06.01** As a Rider, I want an estimate of a fair fare to offer to Drivers.

1. Actors
    1. Rider
    2. Driver
1. Triggers
    1. Rider wishes to travel from one location to another.
1. Basic Flow of Events
    1. Use Case: Rider Specifies Request Locations.
    2. An Application computes an estimated Fare based on the specified Source Location and Destination Location.
    3. The Rider is shown the estimate.

**UC 7** Rider Confirms And Pays

>   **US 01.07.01** As a Rider, I want to Confirm the completion of a Request and enable payment.

1. Actors
    1. Rider
1. Triggers
    1. The Rider is notified that the Driver Accepted a Request.
1. Preconditions
    1. A Driver Accepts a Request and agrees on a Fare with the Rider.
1. Basic Flow of Events
    1. Use Case: Notify Rider Request Accepted.
    2. Rider Confirms with the Driver.
    3. Driver takes Rider to the desired location.
    4. system confirms location is the desired location.
    5. The Application allows the Rider to pay.
Exceptions
    3 Rider is not taken to desired location
      3.1 
    5 Rider doesn't have specified funds
      5.1 Prompt Rider to enter new payment Info

1. Postconditions
    1. The Rider makes the payment.
1. Alternate Flow of events
    1. Rider doesn’t make it to the Destination Location.
        1. Driver doesn’t get paid.
    1. Payment method fails.
        1. Find another payment method.

**UC 8** Rider Confirms Driver Acceptance

>   **US 01.08.01** As a Rider, I want to Confirm a Driver's Acceptance. This allows us to choose from a list of Acceptances if more than one Driver Accepts simultaneously.

1. Actors
    1. Rider
    2. Driver
1. Triggers
    1. The Rider is notified of the Driver's Acceptance.
1. Preconditions
    1. The driver Accepts a Request.
1. Basic Flow of Events
    1. The Application shows the Rider a list of Drivers who has Accepted the Request.
    2. The system prompts user to select a Driver.
    3. The Rider select one Driver from the list.
    4. system confirms selected Driver
    5. The system notifies the Driver that his Acceptance has been Confirmed 
    6. The system notifies other Drivers that their request has been canceled.
Exceptions
    3 Driver has canceled Request
      3.1 Return to step 3
    4 Driver has deleted account
      4.1 Return to step 3
    
1. Postconditions
    1. The Rider Confirms a Driver.
1. Alternate Flow of Events
    1. User does not select a Driver.
        1. The Request will remain Pending.

# Status

**UC 9** User Request Status

>   **US 02.01.01** As a User, I want to see the status of a Request that I am involved in

1. Actors
    1. User
1. Triggers
    1. The User selects to view Requests.
1. Preconditions
    1. The User has done some noteworthy activity with a Request (making a Request or Accepting a Request).
1. Basic Flow of Events
    1. The User can select to view a list of their Requests.
    2. The Application shows a list of Requests and their status.

# User profile

**UC 10** Create User Profile

>   **US 03.01.01** As a User, I want a profile with a unique username and my contact information.

1. Actors
    1. User
1. Triggers
    1. User opens the Application for the first time or wishes to change an existing profile.
1. Basic Flow of Events
    1. The system prompts User for username.
    2. User enters username.
    3. The system checks availability of username.
    4. The system prompts User for contact information.
    5. The user enters contact information.
    6. The system creates User.

Exceptions
    2 User enters invalid username
      2.1 Display error message about username 
      2.2 Return to step 2
    3 Username is taken
      3.1 Display Error message
      3.2 Return to Step 3
    5 User enters invalid contact information
      5.1 Display error message about contact information
      5.2 Return to Step 5
    

1. Alternate Flow of Events
    1. Username is already taken, or username length is too long or short.
        1. The Application prompts the User to create a different username.
    1. Contact information already exists.
        1. Inform User that Contact Information is already in the database.
        2. Send User an email associated with the username they set up before.

**UC 11** Edit Profile Contact Information

>   **US 03.02.01** As a User, I want to edit the contact information in my profile.

1. Actors
    1. User
1. Triggers
    1. User needs or wishes to edit their contact information.
1. Preconditions
    1. The User already has an account.
1. Basic Flow of Events
    1. User clicks on profile
    2. The Application shows the User their current Contact Information.
    3. The User selects Contact Information they want to edit.
    4. The Application prompts the User to specify their new Contact Information.
    5. The User confirms the edit.
    6. The system updates contact information.


1. Postconditions
    1. The User’s contact information has changed.
1. Alternate Flow of Events
    1. The User cancels the operation before confirming the change.
        1. No changes are made.

**UC 12** Show Information For Another User

>   **US 03.03.01** As a User, I want to, when a username is presented for a thing, retrieve and show its contact information.

1. Actors
    1. User
1. Triggers
    1. User wish to view information associated with a username presented to them.
1. Basic Flow of Events
    1. The User views a username on screen and clicks the name.
    2. The system searches for user with username
    3. The Application shows the User the Contact Information associated with the username.
Exception
    2 The User no longer exists
      2.1 Display Error Message of non-existent user
      2.2 Exit 

1. Alternate Flow of Events
    1. Username does not exist.
        1. The Application notifies the User that no Contact Information was found.

# Searching

**UC 13** Browse And Search Open Requests

>   **US 04.01.01** As a Driver, I want to browse and search for open Requests by Geo-location.

1. Actors
    1. Driver
1. Triggers
    1. Driver wishes to find requests near them.
1. Preconditions
    1. The Driver is on the search input.
1. Basic Flow of Events
    1. The system prompts Driver to enter a location
    2. The Driver enters a location or uses default location
    3. The system searches for all pending requests near location
    4. The Application shows all Requests that are open to the Driver in map view.
    5. The Driver selects the Requests that they want to Accept.
Exception
    2 The driver enters an invalid location
      2.1 Display Error message
      2.2 Return to step 2
    3 No requests exists near Driver
      3.1 Display Error message
      3.2 Return driver to step 2
    5 Request has been cancelled/Accepeted
      5.1 Display Error message
      5.2 Return Driver to step 2 

1. Alternate Flow of Events
    1. The Driver sees a Request that has already been Accepted.
        1. Upon attempt to Accept the Request, the Driver is notified that the Request has been Accepted already.
    1. The Driver Accepts the Request simultaneously with another Driver.
        1. The corresponding Rider receives multiple Acceptance notifications.

**UC 14** Driver Searches Requests By Keyword

>   **US 04.02.01** As a Driver, I want to browse and search for open Requests by keyword.

1. Actors
    1. Driver
1. Triggers
    1. Driver wishes to find a request based on the description.
1. Preconditions
    1. The Driver is on the search input.
1. Basic Flow of Events
    1. The system prompts Driver to enter keyword(s).
    2. The Driver enters keywords to search for Requests.
    3. The system searches request linked to keyword(s).
    4. The Application shows all Requests that contain the specified keyword(s).
1. Alternate Flow of Events
    1. No Requests has the Keyword.
        1. No Requests are displayed by the Application.

# Accepting

**UC 15** Driver Receives Payment

>   **US 05.01.01** As a Driver, I want to Accept a Request I agree with and Accept that offered payment upon completion.

1. Actors
    1. Driver
1. Triggers
    1. Driver wants to Accepts a Request they wish to fulfill.
1. Basic Flow of Events
    1. Use Case: Rider Specifies Request Locations.
    2. The Driver Accepts a Request.
    3. Use Case: Rider Confirms Driver Acceptance.
    4. The Driver picks up the Rider at the Source Location and drops off Rider at the Destination Location.
    5. The system check drop off location is the destination location.
    6. The Application allows the Rider to pay the Driver when Request is completed.
1. Alternate Flow of Events
    1. Driver cannot find the Rider at Source Location or cannot reach the Destination Location.
        1. Driver does not get paid.

**UC 16** Driver Views Requests

>   **US 05.02.01** As a Driver, I want to view a list of things I have Accepted that are Pending, each Request with its description, and locations.

1. Actors
    1. Driver
1. Triggers
    1. Driver wishes to view current Requests.
1. Preconditions
    1. The Driver has Accepted a Request.
    2. The Rider has not Confirmed the Request yet.
1. Basic Flow of Events
    1. The driver clicks on Requests
    2. The Driver is shown a list of all Pending Requests.
    3. The Driver selects a specific Request.
    4. The Application displays the Request's description and locations.

**UC 17** Driver Sees Confirmation

>   **US 05.03.01** As a Driver, I want to see if my Acceptance was Confirmed.

1. Actors
    1. Driver
1. Triggers
    1. The Driver is notified of a Confirmed Request.
1. Preconditions
    1. The Driver has Accepted a Request.
1. Basic Flow of Events
    1. The User Confirms the Request after it has been Accepted by the Driver.
    2. The system logs user confirmation.
    3. The Application sends a notification that the Rider has Confirmed the Request.
    4. Driver can see that his Acceptance was Confirmed.

1. Postconditions
    1. The Rider completes the trip with the Driver.
    2. The Application deletes all other Pending Requests with other Drivers.
1. Alternate Flow of Events
    1. The Driver’s Request is not Confirmed by the user.
        1. The Driver receives no notification.
        2. The Application keeps the Request as pending, or deletes it if the Rider Confirms with another Driver.

**UC 18** Driver Offer Accepted

>   **US 05.04.01** As a Driver, I want to be notified if my ride offer was Confirmed.

1. Actors
    1. Driver
1. Triggers
    1. Notify Driver of Confirmed Request.
1. Preconditions
    1. The Driver Accepts a Request
    2. Rider Confirms an Accepted Request the Driver.
1. Postconditions
    1. The Driver receives a notification.
1. Basic Flow of Events
    1. The User accepts Driver's offer
    2. System logs user acceptance 
    3. System send notification to Driver of the Confirmation.
    4. The Application displays further information about the Request when the Driver selects it.

# Offline Behaviour

**UC 19** View Confirmed Requests Offline

>   **US 08.01.01** As a Driver, I want to see Requests that I already Accepted while Offline.

1. Actors
    1. Driver
1. Triggers
    1. Driver wishes to view Requests they have Accepted.
1. Preconditions
    1. The Driver is Offline.
    2. The Driver has some Accepted Requests.
1. Basic Flow of Events
    1. The Driver clicks on requests
    2. The Driver selects Accepted Requests list.
    3. The most recent Accepted Requests from the last time the Driver was Online are shown.
1. Postconditions
    1. The Driver opens the Application again at some point in the future.
    2. The Offline list of Confirmed Requests are updated.

**UC 20** Rider View Requests Offline

>   **US 08.02.01** As a Rider, I want to see Requests that I have made while Offline.

1. Actors
    1. Rider
1. Triggers
    1. Rider wishes to view any Requests they have made.
1. Preconditions
    1. The Rider is Offline.
    2. The Rider has already made some Requests.
1. Basic Flow of Events
    1. The Rider selects to view the Requests.
    2. The most recent Requests from the last time the Rider was Online are shown.
1. Postconditions
    1. The Rider opens the Application again at some point in the future.
    2. The Requests will update to show any changes since the Rider was last Online.

**UC 21** Rider Makes Pending Requests

>   **US 08.03.01** As a Rider, I want to make Requests that will be sent once I get connectivity again.

1. Actors
    1. Rider
1. Triggers
    1. Rider wishes to make a request.
1. Preconditions
    1. The Rider is Offline.
1. Basic Flow of Events
    1. Use Case 1
    2. The system logs request
    3. The application connects to the INTERNET.
    4. The system sends any Requests made Offline.
1. Postconditions
    1. The Request is made.
1. Alternate Flow of Events
    1. The Rider creates a Request then deletes it before going back Online.
        1. No Request is sent out.

**UC 22** Driver Accepts Request Offline

>   **US 08.04.01** As a Driver, I want to Accept Requests that will be sent once I get connectivity again.

1. Actors
    1. Driver
1. Triggers
    1. The Driver wishes to Accept a Request.
1. Preconditions
    1. The Driver is Offline.
1. Basic Flow of Events
    1. The Driver Accepts a Request while Offline.
    2. The application gets access to Internet.  
    3. The system logs the Acceptance. 
1. Postconditions
    1. The Request is registered.

# Location

**UC 23** Rider Specifies Locations

>   **US 10.01.01** As a Rider, I want to specify a start and end Geo-locations on a map for a Request.

1. Actors
    1. Rider
1. Triggers
    1. Rider wishes to graphically specify Source and Destinations Locations.
1. Preconditions
    1. Rider is viewing a map.
1. Basic Flow of Events
    1. The Rider selects a location on a map for a Source Location and Destination Location.
    2. The Application allows the Rider to make a Request from the selected points.
1. Postconditions
    1. The Request is updated to match the new locations.

**UC 24** Driver View Locations

>   **US 10.02.01** As a Driver, I want to view start and end Geo-locations on a map for a Request.

1. Actors
    1. Driver
1. Triggers
    1. The Driver wishes to graphically view Source and Destination Locations.
1. Preconditions
    1. Driver is viewing a map.
1. Basic Flow of Events
    1. The Application displays different Requests on a map to a Driver.
    2. The Driver selects a Request to view the Source and Destination Locations.
    3. The Application shows a view with the Start and Destination Locations.
