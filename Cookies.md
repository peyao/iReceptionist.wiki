# Cookies

Cookies are set in the **ROOT/client/auth/scripts/index.js** file.

The following cookies are set:

    $cookies.put('token', tokenString);
    $cookies.putObject('user', tokenObj);
    $cookies.putObject('business', businessObj);

The cookies are applied to certain paths based on the user role.

* Venkman: Cookies applied to /vip
    * No *business* object in cookies.
* Business: Cookies applied to /app
* Regardless of role: Cookies applied to /auth


### What are the cookies used for?

* **token**
    * Token string identifying user.
    * Used in HTTP requests requiring authentication.
    * Use as:
        * Authorization: Bearer {token}
* **user**
    * User object containing user details
* **business**
    * Business object containing business details.

### When are cookies removed?

Cookies are deleted when the user logs out.
