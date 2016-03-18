###This page displays:
* the current visitors for the business
* the past visitors for the business with search, date picking, and pagination capabilities
* visitor analytics showing daily number of visitors for the past week and the current average wait time

###Current Visitors Known Issues:
* Unfound bug - sometimes pusher is returning an empty visitor and so a manual refresh is required to update this table.  Checkout/delete works.
* All / Mine filter is not implemented.  The idea was to only show the user's visitors if the form had an employee field.  The employee part of the table is not supposed to show either unless the form contains the employee field.  None of this filtering is implemented
* Originally there was to be pagination for this table but it was scrapped.  However the backend route was not changed, so the call for filling this table uses a default of 1 page with 500 visitors per page.

###Past Visitors Known Issues:
* Mostly working as expected
* There is meant to be a column sort similar to the VIP side but it was scrapped due to time constraints.

###Analytics Known Issues: 
* Analytics Route (analytics/visitors) exists but is not set up to display on the graph.  The data currently showing is fake and will be showing even when a brand new visitor is created.