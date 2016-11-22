# Requests

**UC 1** SpecifyRequestLocations

>   **US 01.01.01** As a Rider, I want to request rides between two locations.

1. Actors
    1. Rider
1. Triggers
    1. Rider chooses to create a new Request.
1. Preconditions
    1. The Rider is at the Request input.
1. Postconditions
    1. A Request is made.
1. Basic Flow of Events
    1. System prompts user to create a request and asks user for a starting location or chooses default location
    2. User enters start location
    3. System prompts user for a destination location
    4. User enters a destination location
    5. System confirms starting locations and destination location
    6. User confirms starting location and destination location
    7. System creates request
1. Exceptions
    * 2.0 User enter invalid start location
    * 2.1 System provides error message
    * 2.2 Return to step 2
    * 4.0 User enter invalid destination location
    * 4.1 System provides error message
    * 4.2 Return to step 4

**UC 2** RiderViewRequests

>   **US 01.02.01** As a Rider, I want to see current Requests I have open.

1. Actors
    1. Rider
1. Triggers
    1. The Rider selects to view Requests.
1. Preconditions
    1. The Rider has Requests that are Pending.
1. Basic Flow of Events
    1. The system shows the Rider a list of requests that have been made.

**UC 3** RiderRequestAccepted

>   **US 01.03.01** As a Rider, I want to be notified if my Request is Accepted.

1. Actors
    1. Rider
    2. Driver
1. Preconditions
    1. The Rider has made a Request.
    2. A Driver Accepts a Request made by the Rider.
1. Basic Flow of Events
    1. The system asynchronously notifies the Rider that the Request has been Accepted.

**UC** 4 RiderCancelsRequest

>   **US 01.04.01** As a Rider, I want to cancel Requests.

1. Actors
    1. Rider
1. Triggers
    1. The Rider wishes to Cancel a Request and selects the Requests.
1. Preconditions
    1. The Rider has made one or more Requests.
1. Postconditions
    1. The Request is Cancelled.
1. Basic Flow of Events
    1. Use Case: RiderViewRequests.
    2. The Rider selects a Request.
    3. The system gives the option to Cancel a Request.
    4. The Rider chooses to Cancel a Request.
1. Exceptions
    * 4.0 The Rider chooses not to cancel the Request.
    * 4.1 The Request is not Cancelled.

**UC 5** ContactDriver

>   **US 01.05.01** As a Rider, I want to be able to phone or email the Driver who Accepted a Request.

1. Actors
    1. Rider
    2. Driver
1. Triggers
    1. The Rider wishes to contact their Driver.
1. Preconditions
    1. The Driver has accepted a Request.
1. Basic Flow of Events
    1. Use Case: RiderRequestAccepted.
    2. The system prompts user to enter Driver user-name
    3. The user enter Driver user-name
    4. The system searches for Driver specified and shows the Rider the Contact Information of the Driver.
    5. The Rider contacts the Driver.
1. Exceptions
    * 3.0 The driver specified doesn't exist
    * 3.1 System provides an error message stating driver doesn't exist
    * 3.2 Return to step 3

**UC 6** EstimateFare

>   **US 01.06.01** As a Rider, I want an estimate of a fair fare to offer to Drivers.

1. Actors
    1. Rider
    2. Driver
1. Triggers
    1. Rider wishes to travel from one location to another.
1. Basic Flow of Events
    1. Use Case: SpecifyRequestLocations.
    2. The system computes an estimated Fare based on the specified Source Location and Destination Location and shows the Rider.
    3. The Rider may edit the estimate before submitting the offer.
1. Exceptions
    * 3.0 The offer amount is not valid.
    * 3.1 Return to step 3

**UC 7** RiderPays

>   **US 01.07.01** As a Rider, I want to Confirm the completion of a Request and enable payment.

1. Actors
    1. Rider
1. Triggers
    1. The Rider is notified that the Driver Accepted a Request.
1. Basic Flow of Events
    1. Use Case: RiderRequestAccepted.
    2. Rider Confirms the Request.
    3. Driver takes Rider to the desired location.
    4. System allows Rider to pay.
1. Exceptions
    * 3.0 The Driver does not get the Rider to the Destination Location.
    * 3.1 The Rider does not need to pay.
    * 4.0 Rider doesn't have specified funds
    * 4.1 System prompts Rider to enter new payment Info

**UC 8** RiderConfirms

>   **US 01.08.01** As a Rider, I want to Confirm a Driver's Acceptance. This allows us to choose from a list of Acceptances if more than one Driver Accepts simultaneously.

1. Actors
    1. Rider
    2. Driver
1. Triggers
    1. The Rider is notified of the Driver's Acceptance.
1. Preconditions
    1. The Driver Accepts a Request.
1. Postconditions
    1. The Rider Confirms a Driver.
1. Basic Flow of Events
    1. The system shows the Rider a list of Drivers who have Accepted the Request and prompts user to select a Driver.
    2. The Rider Confirms one Driver from the list.
    3. The system notifies the Driver that his Acceptance has been Confirmed and notifies other Drivers that theirs has been Declined
1. Exceptions
    * 2.0 Driver has canceled Request
    * 2.1 Return to step 2
    * 3.0 Accepted Driver has deleted their account
    * 3.1 Return to step 2

**UC 9** ViewVehicle

>	**US 01.09.01** As a Rider, I should see a description of the Driver's vehicle.

1. Actors
	1. Rider
1. Triggers
	1. The Rider chooses an option to view a Driver's vehicle information.
1. Preconditions
	1. The Driver has Accepted the Rider's Request.
	2. The Driver has a valid vehicle.
        3. The Rider is at the Driver's Profile.
1. Postconditions
	1. The Rider is at the vehicle information page.
1. Basic Flow of Events
	1. Use Case: RiderRequestAccepted.
	2. The Rider goes to the Driver's Profile.
	3. The Rider selects an option to view the Driver's vehicle.
1. Exceptions
	* 3.0 The Driver obtains a new vehicle.
	* 3.1 System displays old vehicle's information until the Driver updates their vehicle information.

**UC 10** ViewDriverRating

>	**US 01.10.01** As a Rider, I want to see some summary rating of the Drivers who accepted my offers.

1. Actors
	1. Rider
1. Triggers
	1. The Rider is on a Driver's profile.
1. Preconditions
	1. The Driver has Accepted the Rider's Request.
	2. The Rider is viewing the Driver's Profile.
1. Basic Flow of Events
	1. Use Case: RiderRequestAccepted.
	2. The Rider goes to the Driver's Profile.
	3. System displays a summary rating of the Driver on their profile.
1. Exceptions
	* 3.0 The Driver has no rating yet.
	* 3.1 No rating is shown.

**UC 11** RateDriver

>	**US 01.11.01** As a Rider, I want to rate a Driver for his/her service (1-5).

1. Actors
	1. Rider
1. Triggers
	1. Rider has completed the trip with the Driver.
1. Preconditions
	1. Use Case: RiderPays.
1. Postconditions
	1. Driver's summary rating adjusts to account for the new rating.
1. Basic Flow of Events
	1. Rider goes to the Driver's profile.
	2. Rider chooses an option to rate the Driver.
	3. The Rider chooses a rating based on the Driver's services on a score from 1-5.

# Status

**UC 12** RequestStatus

>   **US 02.01.01** As a User, I want to see the status of a Request that I am involved in

1. Actors
    1. User
1. Triggers
    1. The User selects to view Requests.
1. Preconditions
    1. The User has made a Request
1. Basic Flow of Events
    1. The User can select to view a list of their Requests.
    2. The system shows a list of Requests and their status.
    3. The User can select a Request to view.
    4. The system shows the user information about the Request.

# User profile

**UC 13** CreateProfile

>   **US 03.01.01** As a User, I want a profile with a unique username and my contact information.

1. Actors
    1. User
1. Triggers
    1. User opens the Application for the first time or wishes to change an existing profile.
1. Basic Flow of Events
    1. The system prompts User for username.
    2. User enters username.
    3. The system checks validity of username and then prompts User for contact information.
    4. The user enters contact information.
    5. The system creates User.
1. Exceptions
    * 2.0 User enters invalid username
    * 2.1 Display error message about username's invalid requirements 
    * 2.2 Return to step 2
    * 3.0 Username is taken
    * 3.1 Display Error message about username invalid availability 
    * 3.2 Return to Step 2
    * 4.0 User enters invalid contact information
    * 4.1 Display error message about contact information
    * 4.2 Return to Step 4

**UC 14** EditProfile

>   **US 03.02.01** As a User, I want to edit the contact information in my profile.

1. Actors
    1. User
1. Triggers
    1. User needs or wishes to edit their contact information.
1. Preconditions
    1. The User already has an account.
1. Postconditions
    1. The User’s contact information has changed.
1. Basic Flow of Events
    1. User selects on their Profile.
    2. The system shows the User their current Contact Information.
    3. The User selects Contact Information they want to edit.
    4. The system prompts the User to specify their new Contact Information.
    5. The User confirms the edit.
    6. The system updates contact information.
1. Exceptions
    * 5.0 The User cancels the operation before confirming the change.
    * 5.1 No changes are made.

**UC 15** ShowUserInformation

>   **US 03.03.01** As a User, I want to, when a username is presented for a thing, retrieve and show its contact information.

1. Actors
    1. User
1. Triggers
    1. User wish to view information associated with a username presented to them.
1. Basic Flow of Events
    1. The User views a username on screen and selects the username.
    2. The system searches for User with username and shows the User the Contact Information associated with the username.
1. Exceptions
    * 2.0 The User no longer exists
    * 2.1 Display Error Message of non-existent user
    * 2.2 Exit

**UC 16** AddVehicleInfo

>   **US 03.04.01** As a Driver, in my Profile I can provide details about the vehicle I drive.

1. Actors
	1. Driver
1. Triggers
	1. The Driver chooses an option to provide information for the vehicle that is used to complete requests.
1. Preconditions
	1. Driver has a legal and registered vehicle.
1. Postconditions
	1. Driver's vehicle information is updated on the Driver's profile.
1. Basic Flow of Events
	1. Driver is on their profile.
	2. Driver selects an option to add/delete their vehicle information.
	3. The Driver provides their vehicle information.
1. Exceptions
	* 3.0 The Driver obtains a new vehicle or changes a detail of the current vehicle.
	* 3.1 System provides an option to delete the old vehicle's information.
	* 3.2 Driver enters the new vehicle's information.

# Searching

**UC 17** BrowseOpenRequests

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
    3. The system searches for all pending requests near location and shows all Requests that are open to the Driver in map view.
    4. The Driver selects the Requests that they want to Accept.
* Exceptions
    * 2.0 The driver enters an invalid location
    * 2.1 Display Error message about an invalid location
    * 2.2 Return to step 2
    * 3.0 No requests exists near Driver
    * 3.1 Display Error message about no requests nearby
    * 3.2 Return driver to step 2
    * 4.0 Request has been Cancelled or Accepted
    * 4.1 Display Error message that request no longer is valid
    * 4.2 Return Driver to step 2

**UC 18** SearchesRequestsKeyword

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
    3. The system searches request linked to keyword(s) and shows all Requests that contain the specified keyword(s).
1. Exceptions
    * 3.0 No Requests have the keyword.
    * 3.1 No Requests are displayed.
    * 3.2 Return to step 2.

**UC 19** FilterRequests

>	**US 04.03.01** As a Driver, I should be able filter Request searches by price per KM and price.

1. Actors
	1. Driver
1. Triggers
	1. Driver chooses to apply filters Requests by price per KM and price, in addition to keywords.
1. Preconditions
	1. The Driver is on the search input.
1. Basic Flow of Events
	1. Use Case: SearchesRequestsKeyword.
	2. The Driver provides filters that should be applied to all searches.
	3. Only searches that apply to the filters are returned.
1. Exceptions
	* 2.0 The Driver provides no filters.
	* 2.1 Request is returned according to the keyword searches only.
	* 3.0 No searches apply to the filter supplied by the Driver.
	* 3.1 No searches are returned to the Driver.

**UC 20** ViewRequestAdresses 

>	**US 04.04.01** As a Driver, I should be able to see the addresses of the Requests.

1. Actors
	1. Driver
1. Triggers
	1. The Driver searches for Requests.
1. Preconditions
	1. The Driver is on the search input.
1. Basic Flow of Events
	1. Use Case: FilterRequests.
	2. The Driver selects a Request to view.
	3. The addresses are included when the Requests are shown to the Driver.
1. Exceptions
	* 3.0 There is no valid address at the Destination or Source Location.
	* 3.1 The Request is returned as usual without the address.

**UC 21** ViewRequestAdresses 

>	**US 04.05.01** As a Driver, I should be able to search by address or nearby an address.

1. Actors
	1. Driver
1. Triggers
	1. The Driver searches for Requests by address rather than by keyword.
1. Preconditions
	1. The Driver is on the search input.
1. Basic Flow of Events
	1. Driver enters an address to search input.
	2. The system searches for any Requests containing the address.
	3. The system returns all Requests containing the address.
1. Exceptions
	* 2.0 There are no Requests containing the address (either at the Destination or Source Location).
	* 2.1 No Requests are returned.

# Accepting

**UC 22** ReceivePayment

>   **US 05.01.01** As a Driver, I want to Accept a Request I agree with and Accept that offered payment upon completion.

1. Actors
    1. Driver
1. Triggers
    1. Driver wants to Accepts a Request they wish to fulfill.
1. Basic Flow of Events
    1. Use Case: SpecifyRequestLocations.
    2. The Driver Accepts a Request.
    3. Use Case: RiderConfirms.
    4. The Driver picks up the Rider at the Source Location and drops off Rider at the Destination Location.
    5. The system check drop off location is the destination location.
    6. The Rider pays the Driver when Request is completed.
1. Exceptions
    * 4.0 Rider does not make it to Destination Location
    * 4.1 Rider does not pay Driver

**UC 23** ViewDriverRequests

>   **US 05.02.01** As a Driver, I want to view a list of things I have Accepted that are Pending, each Request with its description, and locations.

1. Actors
    1. Driver
1. Triggers
    1. Driver wishes to view current Requests.
1. Preconditions
    1. The Driver has Accepted a Request.
    2. The Rider has not Confirmed the Request yet.
1. Basic Flow of Events
    1. The Driver selects Requests
    2. The system shows the Driver a list of all Pending Requests.
    3. The Driver selects a specific Request.
    4. The system displays the Request's description and locations.

**UC 24** ViewConfirmation

>   **US 05.03.01** As a Driver, I want to see if my Acceptance was Confirmed.

1. Actors
    1. Rider
    1. Driver
1. Triggers
    1. The Driver is notified of a Confirmed Request.
1. Preconditions
    1. The Driver has Accepted a Request.
1. Postconditions
    1. The Rider completes the trip with the Driver.
    2. The Application deletes all other Pending Requests with other Drivers.
1. Basic Flow of Events
    1. The Rider Confirms the Request after it has been Accepted by the Driver.
    2. The system logs user confirmation and sends a notification that the Rider has Confirmed the Request.
    3. Driver can see that his Acceptance was Confirmed.
1. Exceptions
    * 1.0 The Rider does not Confirm the Request.
    * 1.1 The Driver sees the the Request has not been Confirmed.

**UC 25** RequestConfirmed

>   **US 05.04.01** As a Driver, I want to be notified if my ride offer was Confirmed.

1. Actors
    1. Rider
    1. Driver
1. Triggers
    1. Notify Driver of Confirmed Request.
1. Preconditions
    1. The Driver Accepts a Request
1. Postconditions
    1. The Driver receives a notification.
1. Basic Flow of Events
    1. The Rider Confirms Driver's Request
    2. System logs Rider's Acceptance and sends notification to Driver of the Confirmation.
    3. The Driver may select to view additional information about the Request.
1. Exceptions
    * 1.0 Rider does not Confirm the Request
    * 1.1 The Request is Declined


# Offline Behaviour

**UC 26** ViewDriverRequestsOffline

>   **US 08.01.01** As a Driver, I want to see Requests that I already Accepted while Offline.

1. Actors
    1. Driver
1. Triggers
    1. Driver wishes to view Requests they have Accepted.
1. Preconditions
    1. The Driver is Offline.
    2. The Driver has some Accepted Requests.
1. Basic Flow of Events
    1. The Driver select Requests
    2. The system shows the Driver a list of Requests.
    3. The Driver selects to view Accepted Requests.
    4. The most recent Accepted Requests from the last time the Driver was Online are shown.


**UC 27** ViewRiderRequestsOffline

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


**UC 28** MakeRequestOffline

>   **US 08.03.01** As a Rider, I want to make Requests that will be sent once I get connectivity again.

1. Actors
    1. Rider
1. Triggers
    1. Rider wishes to make a request.
1. Preconditions
    1. The Rider is Offline.
1. Basic Flow of Events
    1. Use Case: SpecifyRequestLocations.
    2. The system queues the Request to made when back Online.
    2. The Rider goes Online.
    3. The system makes the Request.
1. Exceptions
    * 1.0 The Request is deleted before the Rider goes Online.
    * 1.1 The Request is not made.

**UC 29** AcceptRequestOffline

>   **US 08.04.01** As a Driver, I want to Accept Requests that will be sent once I get connectivity again.

1. Actors
    1. Driver
1. Triggers
    1. The Driver wishes to Accept a Request.
1. Preconditions
    1. The Driver is Offline.
1. Basic Flow of Events
    1. The Driver Accepts a Request.
    2. The system queues the Request to be Accepted when back Online.
    3. The Driver goes online.
    4. The system registers the Acceptance.
1. Exceptions
    * 4.0 The request had been accepted or altered.
    * 4.1 Display Error Message stating request is no longer valid.
    
# Location

**UC 30** SpecifyGeoLocations

>   **US 10.01.01** As a Rider, I want to specify a start and end Geo-locations on a map for a Request.

1. Actors
    1. Rider
1. Triggers
    1. Rider wishes to graphically specify Source and Destinations Locations.
1. Preconditions
    1. Rider is viewing a map.
1. Basic Flow of Events
    1. The Rider selects to make a new Request.
    2. The system shows the Rider a map.
    3. The Rider selects a Source Location and Destination Location on the map and submits.
    4. The system makes the Request.
1. Exceptions
    * 3.0 The Rider cancels the operation before submitting.
    * 3.1 No Request is made.


**UC 31** ViewGeoLocations

>   **US 10.02.01** As a Driver, I want to view start and end Geo-locations on a map for a Request.

1. Actors
    1. Driver
1. Triggers
    1. The Driver wishes to graphically view Source and Destination Locations.
1. Preconditions
    1. The Driver is viewing a Request.
1. Basic Flow of Events
    1. The Driver selects to view the Start Location and the Destination Location for a Request.
    2. The system shows a map with the locations indicated.
