# Use Case: User Reports a Truck

## Happy path #1 - for first release
1. User is is walking around, driving around, whatever. They see a food truck.
2. User opens the web page for TruckTrack.
1. User is walking around, driving around, whatever. They see a food truck.
1. User opens the web page for TruckTrack.
1. User chooses not to log in - they remain anonymous.
1. From main page, clicks on "Report".
1. User is prompted to grant location capability to the web page.
1. User grants location permission.
1. Latitude and Longitude of their current location is captured by webapp
1. User is offered a list of food trucks known to be in this geographic region.
1. The sited food truck is in the list.
1. User selects one.
1. the current time is used as the "begin time" for the report
1. User is offered a list of "end times", when the truck will be leaving. List includes unknown (default). 
1. User selects one.
1. User presented with review entries screen.
1. User can "go back" or "submit".
1. User selects  "submit".
1. The information is persisted.
1. User gets a thank you message.
1. User returned to "nearby" page, which displays their submission.

## Happy Path #2 - for second release
1. User is walking around, driving around, whatever. They see a food truck.
1. User opens the web page for TruckTrack.
1. User chooses not to log in - they remain anonymous.
1. From main page, clicks on "Report".
1. User is prompted to grant location capability to the web page.
1. User grants location permission.
1. User is offered several nearby locations to select from. Location meaning a brewery, a park, intersection of two streets, etc.
1. Appropriate location is in the list of options.
1. User selects one.
1. User is offered a list of food trucks known to be in this geographic region.
1. The sited food truck is in the list.
1. User selects one.
1. User is offered a list of "end times", when the truck will be leaving. List includes unknown (default). 
1. User selects one.
1. User presented with review entries screen.
1. User can "go back" or "submit".
1. User selects  "submit".
1. The information is persisted.
1. User gets a thank you message.
1. User returned to "nearby" page, which displays their submission.

## Alternate Path: Confirm a truck siting
1. User is walking around, driving around, whatever. They see a food truck.
1. User opens the web page for TruckTrack.
1. User chooses not to log in - they remain anonymous.
1. From main page, clicks on "Report".
1. User is prompted to grant location capability to the web page.
1. User grants location permission.
1. App detects one or more previous report nearby
1. User is presented with a list of nearby, relevant food truck reports.
1. User selects one
1. User is presented with the a Review Entries screen
1. all details are correct: location, end time, food truck
1. User selects "confirm"
1. User gets a thank you message.
1. User returned to "nearby" page, which displays their submission.
