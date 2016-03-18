We use services to interface with the backend API.

You can find them in:

    /client/assets/services/

The following services are available:

* AnalyticsService
    * Connect with the backend Analytics routes.
    * Work in progress! Untested!
* AuthenticationService
    * Handles login, registration, and some other auth stuff.
    * Forgot password -- unsure if it works.
* BusinessService
    * Handles getting business object based on token, and other business actions.
* DropZone (as a service)
    * Creates a new Dropzone with consistent settings -- usage found in drop_zone.js
* NotificationService
* SearchService
    * Use this for the search bar.
* UserService
    * Use this to get/update/delete users.
* VisitorService
    * Use this for the visitor queue on the dashboard and for checkin.


### Other Details
We are connecting to the backend API through a specified constant on each service file.
