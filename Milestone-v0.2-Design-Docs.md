# common layout

Here are the common layout parts in _layout.cshtml
* title bar (single line, not scrollable)
  * with mobile menu looking icon on left
  * TruckTrack in the middle
  * user / account icon on right
* the three tabs at the top (single line, not scrollable)
  * nearby
  * report
  * find
  * sometimes, the content below the three tabs will not align with any tab. In this case, no tab should show as "selected"
* footer below the content (single line, visible when user scrolls to the bottom)
  * (c) 2022 MIS567 at UNCW
 
# Required Views

* getlocation 
  * used when no current location is passed on a GET or POST
  * Says that we need a location to provide services
  * has a single button that says "give location"
  * upon clicking the button, our js code tries to get the location, which prompts the user to allow location
  * once js has location, sends a GET request to root (homecontroller) with the location
  * this view will not display the 3 tabs
* nearby
  * used for GET .../nearby http requests
  * sets viewBag property "tab" to "nearby"
  * must add to the ViewBag:
    * a list of report objects that are nearby (the logic of what is "nearby" will likely change)
    * a list of trucks that have their "homecity" close to user's location
* report
  * used for GET .../report http requests
  * sets viewBag property "tab" to "report"
  * must add to the ViewBag:
    * a list of report objects that have recently been reported nearby
    * a list of trucks that have their "homecity" close to the user's location
* truck
  * used for GET.../truck/457834 http requests
  * where 457834 is the truckId
  * shows the 3 tabs, for navigation purposes
  * must add a truck object to the @model
  * the scaffolded Details.cshtml page would probably work
* error
  * used for any error

# How to link to a lat/long google map

```shell
https://maps.google.com/?q=<lat>,<lng>
```

# Http requests

This is not a single page application (SPA) that interacts with the server through asynchronous javascript and XML. This application will generate a GET or POST on almost every user action.

On every user action, we *will obtain the current location and send it on the GET or POST request*.
Any http request that does not contain a location will be sent to the getlocation view.

Here are all the requests that will be support for this milestone:
* GET or POST without a location is routed to getlocation view
* GET http://...com/ routed to "nearby" view
* GET http://...com/home routed to "nearby" view
* GET http://...com/nearby routed to "nearby" view
* GET http://...com/report routed to "report" view
* GET http://...com/find routed to "find" view
* GET http://...com/truck routed to "truck" view
* POST http://...com/report routed to "nearby"

## April 27 decisions
We did some work on the whiteboard and decided that for this milestone, a single controller with multiple actions would work. We can always change it later. Based on this, here are the _**happy path**_ http requests:

* GET http://.....com/home 
  * Controller: home 
  * Action: getLocation
  * View: GetLocation.csthml
* GET http://.....com/home/42.787834346/66.4523428437/
  * Controller: home 
  * Action: nearby
  * View: Nearby.csthml
* GET http://.....com/home/truck/3/42.787834346/66.4523428437/
  * Controller: home 
  * Action: truck
  * View: Truck.csthml
* GET http://.....com/home/report/42.787834346/66.4523428437/
  * Controller: home 
  * Action: report
  * View: Report.csthml
* POST http://.....com/home/report/42.787834346/66.4523428437/
  * Controller: home 
  * Action: report
  * View: Nearby.csthml
* GET http://.....com/home/find/42.787834346/66.4523428437/
  * Controller: home 
  * Action: find
  * View: Find.csthml
* POST http://.....com/home/find/42.787834346/66.4523428437/
  * Controller: home 
  * Action: find
  * View: Results.csthml







