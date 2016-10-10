## Requests

**US 01.01.01** Rider Specifies Request Locations

>   As a Rider, I want to request rides between two locations.

1. Actors
    1. Rider
1. Basic Flow of Events
    1. Rider specifies the destination.
    2. Rider specifies a starting location.
1. Alternate Flow of Events
    1. Source and/or destination location doesn’t exist.
        1. Ask for valid location.

**US 01.02.01** View Rider Requests

>   As a Rider, I want to see current requests I have open.

1. Actors
    1. Rider
1. Basic Flow of Events
    1. The Rider selects the requests view.
    2. The requests are shown.
1. Alternate Flow of Events
    1. There are no requests.
        1. Nothing is shown.

**US 01.03.01** Notify Rider Request Accepted

>   As a Rider, I want to be notified if my request is accepted.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider has made a request.
1. Basic Flow of Events
    1. Drivers near the source location of the rider sees request.
    2. Driver accepts request.
    3. Rider receives notification that his/her request has been accepted.
1. Alternate Flow of Events
    1. Driver does not accept request.
        1. Another Driver accepts the request.

**US 01.04.01** Rider Cancels Requests

>   As a Rider, I want to cancel requests.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider has made a request.
1. Basic Flow of Events
    1. Use Case: View Rider Request.
    2. Each request has the option to be cancelled.
    3. The Rider chooses to cancel a request.
1. Postconditions
    1. The request is cancelled.

**US 01.05.01** Rider Contacts Driver

>   As a Rider, I want to be able to phone or email the Driver who accepted a request.

1. Actors
    1. Rider
    2. Driver
1. Preconditions
    1. The Rider has made a request.
    2. The Driver has accepted the request.
1. Basic Flow of Events
    1. Use Case: Notify Rider Request is accepted.
    2. The Rider is able to see the Driver’s contact profile including their contact information.

**US 01.06.01** Rider Estimates Fare
>   As a Rider, I want an estimate of a fair fare to offer to drivers.

1. Actors
    1. Rider
    2. Driver
1. Basic Flow of Events
    1. Use Case: Rider Specifies Request Locations.
    2. An estimate fare is computed based on the source and destination locations.
    3. The Rider is shown the estimate.

**US 01.07.01** Rider Confirms And Pays

>   As a Rider, I want to confirm the completion of a request and enable payment.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider has made a request.
    2. The Driver has accepted the request.
    3. Rider and Driver agrees upon a fair.
1. Basic Flow of Events
    1. Use Case: Notify Rider Request Accepted.
    2. Driver takes Rider to the desired location.
    3. Rider pays using payment method.
1. Alternate Flow of events
    1. Rider doesn’t make it to the destination.
        1. Driver doesn’t get paid.
    1. Payment method fails.
        1. Find another payment method.

**US 01.08.01** Rider Confirms Driver Acceptance

>   As a Rider, I want to confirm a Driver's acceptance. This allows us to choose from a list of acceptances if more than one Driver accepts simultaneously.

1. Actors
    1. Rider
    2. Driver
1. Basic Flow of Events
    1. The Rider is shown a list of possible Drivers.
    2. The Rider may select one Driver from the list.
    3. Use Case: Driver Offer Accepted
1. Alternate Flow of Events
    1. User does not select a Driver.
        1. The request will remain pending.

## Status

**US 02.01.01** User Request Status

>   As a User, I want to see the status of a request that I am involved in

1. Actors
    1. User
1. Basic Flow of Events
    1. The User can select to view a list of their requests.
    2. The list of requests and statuses shown.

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

>   As a Driver, I want to browse and search for open requests by geo-location.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver goes to the map view and is able to see all the requests that are open.
    2. The Driver is able to select the request that they want to accept.
1. Alternate Flow of Events
    1. The Driver sees a request that has already been accepted.
        1. Upon attempt to accept the request, the Driver is notified that the request has been accepted already.
    1. The Driver accepts the request simultaneously with another Driver.
        1. The corresponding Rider receives multiple acceptance notifications.

**US 04.02.01** Driver Searches Requests By Keyword

>   As a Driver, I want to browse and search for open requests by keyword.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver enters keywords to search for requests.
    2. Any requests that contain any keywords in their description are shown.

## Accepting

**US 05.01.01** Driver Receives Payment

>   As a Driver, I want to accept a request I agree with and accept that offered payment upon completion.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. Use Case: Rider Specifies Request Locations.
    2. Driver accepts a request.
    3. Use Case: Rider Confirms Driver Acceptance.
    4. The Driver picks up the Rider at the source location, drops off Rider at destination.
    5. Rider pays Driver upon completion of request.
1. Alternate Flow of Events
    1. Driver cannot find the Rider at source location or cannot reach the destination.
        1. Driver does not get paid.

**US 05.02.01** Driver Views Requests

>   As a Driver, I want to view a list of things I have accepted that are pending, each request with its description, and locations.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver is shown a list of all requests, each request showing whether it is pending or accepted.
    2. The Driver selects a specific request to view its description and locations.

**US 05.03.01** Driver Sees Confirmation

>   As a Driver, I want to see if my acceptance was accepted.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. Driver accepts request and the User confirms the requests.
    2. Driver receives a notification that his acceptance was confirmed.
    3. Driver can see in his profile that his acceptance was confirmed.
1. Alternate Flow of Events
    1. The Driver’s request is not confirmed by the user.
        1. The Driver receives no notification.
        2. The Driver’s acceptance is deleted when the user completes the trip with another user.

**US 05.04.01** Driver Offer Accepted

>   As a Driver, I want to be notified if my ride offer was accepted.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver is notified of the acceptance.
    2. The Driver can select the notification to view more information about it.

## Offline behavior

**US 08.01.01** View Accepted Requests Offline

>   As a Driver, I want to see requests that I already accepted while offline.

1. Actors
    1. Driver
1. Preconditions
    1. The Driver is offline.
1. Basic Flow of Events
    1. The Driver selects accepted requests list.
    2. The most recent accepted requests from the last time Driver was online are shown.
1. Alternate Flow of Events
    1. The Driver goes online.
        1. List of accepted requests are updated.

**US 08.02.01** Rider View Requests Offline

>   As a Rider, I want to see requests that I have made while offline.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider is offline.
1. Basic Flow of Events
    1. The Rider selects to view the requests.
    2. The most recent requests from the last time the Rider was online are shown.
1. Alternate Flow of Events
    1. The Rider becomes online.
        1. The requests will update to show any changes since the Rider was last online.

**US 08.03.01** Rider Makes Pending Requests

>   As a Rider, I want to make requests that will be sent once I get connectivity again.

1. Actors
    1. Rider
1. Preconditions
    1. The Rider is offline.
1. Basic Flow of Events
    1. The Rider is able to make requests while offline.
    2. When the user goes online again, the requests are sent.
1. Alternate Flow of Events
    1. The Rider creates a request then deletes it before going back online.
        1. No request is sent out.

**US 08.04.01** Driver Accepts Request Offline

>   As a Driver, I want to accept requests that will be sent once I get connectivity again.

1. Actors
    1. Driver
1. Preconditions
    1. The Driver is offline
1. Basic Flow of Events
    1. The Driver accepts a request.
    2. The acceptance is saved locally.
1. Postconditions
    1. The Driver becomes online and the request is registered.

## Location

**US 10.01.01** Rider Specifies Locations

>   As a Rider, I want to specify a start and end geo-locations on a map for a request.

1. Actors
    1. Rider
1. Preconditions
    1. Rider is in map view.
1. Basic Flow of Events
    1. The Rider is able to select a location on a map for a source location.
    2. The Rider is able to select a location on a map for a destination location.
    3. The Rider is able to use the two locations to create a request.
1. Postconditions
    1. The Rider changes a location on a map.
        1. The request is updated to match the new locations.

**US 10.02.01** Driver View Locations

>   As a Driver, I want to view start and end geo-locations on a map for a request.

1. Actors
    1. Driver
1. Basic Flow of Events
    1. The Driver views a request.
    2. The Driver selects to view the locations.
    3. A view with the start and end locations are shown to the driver.
