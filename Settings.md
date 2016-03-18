### Page Structure
The settings consist of five pages: account, company, notifications, forms, and billing. All five pages are visible to users with role > 0. Users with role 0 will only be able to see the account and notifications pages. Pages are hidden from users with role 0 using the ng-show directive in index.js.

### Backend Integration
Settings are saved to the backend using several services in the client/assets/services folder. The account and notification settings are specific to the user, so they are saved using the UserService. The company, forms, and billing settings are specific to the business, so they are saved using the BusinessService.

### Cloudinary and Dropzone
The user avatar, company logo, and form background are stored using Cloudinary. The inputs for uploading the images are Dropzones and are uploaded to Cloudinary using the DropZone service.

### Form Builder
The form builder on the forms page uses angular-form-builder. The form is a JSON object that is stored in the database as a string using JSON.stringify. When a business is created, the backend creates a default form that is displayed by getting the form string, parsing it using JSON.parse, and adding it to the 'default' form using $builder. It's important to have the form builder attributes in the HTML match the name of the form ('default') in the controller so that angular-form-builder can create the form properly. There is also a default form with just a name field in case the form string is null for any reason.

### Credit Card Validation
On the billing page, the user can change the billing plan for their company. For plans that are not free, the user has to input credit card information in order to switch to the plan. The credit card is not actually used, but the credit card information is validated using Stripe's jquery.payment plugin. For testing purposes, a good card number for testing is 4242 4242 4242 4242, and the expiration date must be at least the current month and year.

### Themes
There are three options for the themes: the overall color scheme, light or dark header, and light or dark sidebar. The theme is saved as a string in the backend in the form 'color.header.sidebar'. Each theme option has its id attribute set to the corresponding theme string in order to easily access the element and get the theme string to save to the backend. The themes are handled in index.html by parsing the theme string and using angular directives. For each color theme, there is a corresponding css file except for the default color theme. The default sidebar is dark so to make it light the class 'sidebar-light' is added. The header has 2 possible classes: 'navbar-default' for the light header, and 'navbar-inverse' for the dark header.

### Cookies
The current settings for the user are retrieved from cookies set in index.js. After settings are updated and saved to the backend, the cookie should be updated.

### Issues
Since cookies are used extensively for settings, most issues that come up with saving account settings have to do with the user and business cookies. If something is not working as expected, it is often helpful to delete all cookies and log in again.