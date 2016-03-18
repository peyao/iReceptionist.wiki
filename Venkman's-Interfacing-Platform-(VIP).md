To log into VIP, just use the following account:

    venkman@gmail.com:venkman

Most of the page is functional however much of the analytics are faked at this point.

All methods have commenting and anytime data is faked there is comments to signify that it is faked.

Dashboard Known Issues:
* The analytics on the graph is faked. There is a function that begins to grab the real information ($scope.getPlotData) but it is not completed because some of the information is hard to get due to the structure of the JSON objects. For example, its basically impossible to calculate the Average Employees per Client because the number of employees per business isn't stored in the backend. 
* Sometimes when swapping between screens on your laptop the graph will disappear. I have no idea what causes this, but possibly an error in the template. 
* Due to slow backend/network, most of the workload on load is wrapped in a $scope.continue() which is called once the business list is successfully loaded.
* Possibly get backend to reformat the analytics object for easier integration with the fields we plot.
* "Give Promotion" under the business's options currently has no functionality. 
* "Conversion Rate" on pie chart currently is just hard-coded in.

Employees Known Issues:
* Adding employees is in a weird state. There is no GET request for Venkman support staff currently so I think that adding works but I can't verify it on the front end without the GET request. 
* Basically a copy and paste of app/employees besides some small changes in the POST for adding employees.

Cookie Issues:
* Venkman's cookie is a little strange as it does not have a business and on some devices you have to delete your cookies to log in on a regular business account after logging in to Venkman's account.
