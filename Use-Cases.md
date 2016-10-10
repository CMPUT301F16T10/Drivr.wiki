## Requests

**US 01.01.01** Rider Specifies Request Locations

>   As a Rider, I want to request rides between two locations.

1. Actors
    1. Rider
1. Basic Flow of Events
    1. Rider specifies the Destination Location.
    2. Rider specifies a starting location.
1. Alternate Flow of Events
    1. Source Location and/or Destination Location doesn’t exist.
        1. Ask for valid location.

**US 01.02.01** View Rider Requests

>   As a Rider, I want to see current Requests I have open.

1. Actors
    1. Rider
1. Basic Flow of Events
    1. The Rider selects the Requests view.
    2. The Requests are shown.
1. Alternate Flow of Events
    1. There are no Requests.
        1. Nothing is shown.

**US 01.03.01** Notify Rider Request Accepted

>   As a Rider, I want to be notified if my Request is Accepted.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider has made a Request.
1. Basic Flow of Events
    1. Drivers near the Source Location of the rider sees Request.
    2. Driver Accepts the Request.
    3. Rider receives notification that his/her Request has been Accepted.
1. Alternate Flow of Events
    1. Driver does not Accept Request.
        1. Another Driver Accepts the Request.

**US 01.04.01** Rider Cancels Requests

>   As a Rider, I want to cancel Requests.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider has made a Request.
1. Basic Flow of Events
    1. Use Case: View Rider Request.
    2. Each Request has the option to be cancelled.
    3. The Rider chooses to cancel a Request.
1. Postconditions
    1. The Request is cancelled.

**US 01.05.01** Rider Contacts Driver

>   As a Rider, I want to be able to phone or email the Driver who Accepted a Request.

1. Actors
    1. Rider
    2. Driver
1. Preconditions
    1. The Rider has made a Request.
    2. The Driver has Accepted the Request.
1. Basic Flow of Events
    1. Use Case: Notify Rider Request is Accepted.
    2. The Rider is able to see the Driver’s contact profile including their contact information.

**US 01.06.01** Rider Estimates Fare
>   As a Rider, I want an estimate of a fair fare to offer to Drivers.

1. Actors
    1. Rider
    2. Driver
1. Basic Flow of Events
    1. Use Case: Rider Specifies Request Locations.
    2. An estimate fare is computed based on the Source Location and Destination Locations.
    3. The Rider is shown the estimate.

**US 01.07.01** Rider Confirms And Pays

>   As a Rider, I want to Confirm the completion of a Request and enable payment.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider has made a Request.
    2. The Driver has Accepted the Request.
    3. Rider and Driver agrees upon a fare.
1. Basic Flow of Events
    1. Use Case: Notify Rider Request Accepted.
    2. Driver takes Rider to the desired location.
    3. Rider pays using payment method.
1. Alternate Flow of events
    1. Rider doesn’t make it to the Destination Location.
        1. Driver doesn’t get paid.
    1. Payment method fails.
        1. Find another payment method.

**US 01.08.01** Rider Confirms Driver Acceptance

>   As a Rider, I want to Confirm a Driver's Acceptance. This allows us to choose from a list of Acceptances if more than one Driver Accepts simultaneously.

1. Actors
    1. Rider
    2. Driver
1. Basic Flow of Events
    1. The Rider is shown a list of possible Drivers.
    2. The Rider may select one Driver from the list.
    3. Use Case: Driver Offer Confirmed
1. Alternate Flow of Events
    1. User does not select a Driver.
        1. The Request will remain Pending.

## Status

**US 02.01.01** User Request Status

>   As a User, I want to see the status of a Request that I am involved in

1. Actors
    1. User
1. Basic Flow of Events
    1. The User can select to view a list of their Requests.
    2. The list of Requests and statuses shown.

## User profile

**US 03.01.01** Create User Profile

>   As a User, I want a profile with a unique username and my contact information.

1. Actors
    1. User
1. Basic Flow of Events
    1. User specifies username and contact information.
    2. User is prompted to set up a password.
1. Alternate Flow of Events
    1. Username is already taken, or username is too short or too long.
        1. Prompt the User to create a different username.
    1. Contact information already exists.
        1. Inform User that contact information is already in the database.
        2. Send User a text message with the username they set up before.

**US 03.02.01** Edit Profile Contact Information

>   As a User, I want to edit the contact information in my profile.

1. Actors
    1. User
1. Basic Flow of Events
    1. The User is shown their current contact information.
    2. The User selected to edit the information.
    3. The User enters the new information.
    4. The User confirms the edit and the changes are saved.
1. Postconditions
    1. The User’s contact information has changed.
1. Alternate Flow of Events
    1. The User cancels the operation before confirming the change
        1. No changes are made.

**US 03.03.01** Show Information For Another User

>   As a User, I want to, when a username is presented for a thing, retrieve and show its contact information.

1. Actors
    1. User
1. Basic Flow of Events
    1. User specifies username, phone number, and email.
    2. User is prompted to set up a password.
1. Alternate Flow of Events
    1. Username is already taken.
        1. Prompt the User to create a different username.
    1. Email already exists.
        1. Inform User that email is already in the database.
        2. Send User an email with username that was set up before with an option to reset password.

## Searching

**US 04.01.01** Browse And Search Open Requests

>   As a Driver, I want to browse and search for open Requests by Geo-location.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver goes to the map view and is able to see all the Requests that are open.
    2. The Driver is able to select the Request that they want to Accept.
1. Alternate Flow of Events
    1. The Driver sees a Request that has already been Accepted.
        1. Upon attempt to Accept the Request, the Driver is notified that the Request has been Accepted already.
    1. The Driver Accepts the Request simultaneously with another Driver.
        1. The corresponding Rider receives multiple Acceptance notifications.

**US 04.02.01** Driver Searches Requests By Keyword

>   As a Driver, I want to browse and search for open Requests by keyword.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver enters keywords to search for Requests.
    2. Any Requests that contain any keywords in their description are shown.

## Accepting

**US 05.01.01** Driver Receives Payment

>   As a Driver, I want to Accept a Request I agree with and Accept that offered payment upon completion.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. Use Case: Rider Specifies Request Locations.
    2. Driver Accepts a Request.
    3. Use Case: Rider Confirms Driver Acceptance.
    4. The Driver picks up the Rider at the Source Location, drops off Rider at the Destination Location.
    5. Rider pays Driver upon completion of Request.
1. Alternate Flow of Events
    1. Driver cannot find the Rider at Source Location or cannot reach the Destination Location.
        1. Driver does not get paid.

**US 05.02.01** Driver Views Requests

>   As a Driver, I want to view a list of things I have Accepted that are Pending, each Request with its description, and locations.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver is shown a list of all Requests, each Request showing whether it is Pending or Accepted.
    2. The Driver selects a specific Request to view its description and locations.

**US 05.03.01** Driver Sees Confirmation

>   As a Driver, I want to see if my Acceptance was Confirmed.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. Driver Accepts Request and the User Confirms the Request.
    2. Driver receives a notification that his Acceptance was Confirmed.
    3. Driver can see in his profile that his Acceptance was Confirmed.
1. Alternate Flow of Events
    1. The Driver’s Request is not Confirmed by the user.
        1. The Driver receives no notification.
        2. The Driver’s Acceptance is deleted when the user completes the trip with another user.

**US 05.04.01** Driver Offer Accepted

>   As a Driver, I want to be notified if my ride offer was Confirmed.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver is notified of the Confirmation.
    2. The Driver can select the notification to view more information about it.

## Offline Behaviour

**US 08.01.01** View Confirmed Requests Offline

>   As a Driver, I want to see Requests that I already Confirmed while Offline.

1. Actors
    1. Driver
1. Preconditions
    1. The Driver is Offline.
1. Basic Flow of Events
    1. The Driver selects Confirmed Requests list.
    2. The most recent Confirmed Requests from the last time Driver was Online are shown.
1. Alternate Flow of Events
    1. The Driver goes Online.
        1. List of Confirmed Requests are updated.

**US 08.02.01** Rider View Requests Offline

>   As a Rider, I want to see Requests that I have made while Offline.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider is Offline.
1. Basic Flow of Events
    1. The Rider selects to view the Requests.
    2. The most recent Requests from the last time the Rider was Online are shown.
1. Alternate Flow of Events
    1. The Rider becomes Online.
        1. The Requests will update to show any changes since the Rider was last Online.

**US 08.03.01** Rider Makes Pending Requests

>   As a Rider, I want to make Requests that will be sent once I get connectivity again.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider is Offline.
1. Basic Flow of Events
    1. The Rider is able to make Requests while Offline.
    2. When the user goes Online again, the Requests are sent.
1. Alternate Flow of Events
    1. The Rider creates a Request then deletes it before going back Online.
        1. No Request is sent out.

**US 08.04.01** Driver Accepts Request Offline

>   As a Driver, I want to Accept Requests that will be sent once I get connectivity again.

1. Actors
    1. Driver
1. Preconditions
    1. The Driver is Offline
1. Basic Flow of Events
    1. The Driver Accepts a Request.
    2. The Acceptance is saved locally.
1. Postconditions
    1. The Driver becomes Online and the Request is registered.

## Location

**US 10.01.01** Rider Specifies Locations

>   As a Rider, I want to specify a start and end Geo-locations on a map for a Request.

1. Actors
    1. Rider
1. Preconditions
    1. Rider is in map view.
1. Basic Flow of Events
    1. The Rider is able to select a location on a map for a Source Location.
    2. The Rider is able to select a location on a map for a Destination Location.
    3. The Rider is able to use the two locations to create a Request.
1. Postconditions
    1. The Rider changes a location on a map.
        1. The Request is updated to match the new locations.

**US 10.02.01** Driver View Locations

>   As a Driver, I want to view start and end Geo-locations on a map for a Request.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver views a Request.
    2. The Driver selects to view the locations.
    3. A view with the start and end locations are shown to the driver.
