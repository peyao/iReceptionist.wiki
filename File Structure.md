### Structure

    /client
        /app            : Business client application (AngularJS)
        /assets         : Shared assets (bower_components, Angular services)
        /auth           : Login/Registration (AngularJS)
        /checkin        : Visitor checkin (AngularJS)
        /marketing      : Marketing page (Static)
        /vip            : VIP client application (AngularJS)

### /assets Folder
Bower is used in both **/assets** and **/marketing**. All the Angular code accesses **/assets**.

Note that when referencing **/assets** with an HTML anchor tag, the href MUST start with a **/assets/..**, not just **assets/..**, this is because the assets folder has a route defined in the root **app.js** with Express.

### Different AngularJS Applications
There are technically **four** different AngularJS applications here: **/app, /auth, /vip, /checkin**. They rely on common services defined in **/assets**. They have their own Angular controllers in their own respective /scripts folders.
