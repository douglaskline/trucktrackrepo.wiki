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

# How to link to a lat/long google map

```shell
https://maps.google.com/?q=<lat>,<lng>
```

# Http requests

This is not a single page application (SPA) that interacts with the server through asynchronous javascript and XML. This application will generate a GET or POST on almost every user action.

On every user action, we *will obtain the current location and send it on the GET or POST request*.





