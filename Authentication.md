####Description: Authentication Service
Manages user authentication and login.

<a name="post_pmapi_auth" />
**Method:** _POST_

**URL:** _http://pmapi/auth_

Starts the authentication process, displaying either the online or offline authentication page.

**Output:**  
Status Codes:  
* 200 -- Authentication completed. The _user_ service will be populated with the user's information if authentication was successful.  
* 400 -- Bad Request: Authentication is already in progress  
* 403 -- Forbidden: Authentication failed, or could not be attempted.  
* 500 -- Internal Server Error: Basic settings not configured.  

Once begun, all other service requests will be rejected with 403-Forbidden status code until the authentication process completes.

If device is online, initializes the login process and shows the login page. This page is configured in User Settings under the "login_url" key as the base URL, and the constant "/pg/session/create" path. This page is expected to perform an authorization grant oAuth authentication.

If device is offline, and offline login was previously configured, displays the offline login page.

The offline login web app is configured in the Boot document, with the element "offlineName". This web app will be extracted, and the filename configured in webApp document "main" element will be used to start the login process. This web page will be called with two query string parameters:
* t = _token_
* u = _username_

Where:
* _token_ is a token that must be used to call the authentication service to complete authentication (see below)
* _username_ is the username of the offline user.

---
**Method:** _POST_

**URL:** _http://pmapi/auth/setup_

Starts the offline authentication setup process, displaying the offline authentication setup page.

**Output:**  
Status Codes:  
* 200 -- Setup completed.  
* 400 -- Bad Request: Authentication is already in progress, user is not already authenticated online, boot document does not contain offline package configuration, offline package setup element not configured, or keychain is already configured for this user.

The filename configured in offline webApp document "setup" element will be used to start the setup process. This web page will be called with two query string parameters:
* t = _token_
* u = _username_

Where:  
* _token_ is a token that must be used to call the authentication service to complete the setup process
* _username_ is the username of the offline user.

---
**Method:** _POST_

**URL:** _http://pmapi/auth/update_

Starts the offline authentication management process, displaying the offline management setup page where a user should be able to change their password.

**Output:**  
Status Codes:  
* 200 -- Update completed.  
* 400 -- Bad Request: Authentication is already in progress, user is not already authenticated online, boot document does not contain offline package configuration, offline package setup element not configured, or keychain is already configured for this user.

The filename configured in offline web app document "manage" element will be displayed. This web page will be called with two query string parameters:
* t = _token_
* u = _username_

Where:  
* _token_ is a token that must be used to call the authentication service to complete the setup process
* _username_ is the username of the offline user.

It is expected this web page will in turn call the _http://pmapi/auth/\<token>/update_ to complete the process of updating the users password.

---
**Method:** _PUT_

**URL:** _http://pmapi/auth/\<token>/authenticate_

Authenticates a user's offline password.

**Input:** Query string elements:
* p = _password_

Where _token_ is the token passed to the authentication page when started. See _http://pmapi/auth_ above.
And _password_ is the user's password to authenticate.

**Output:**  
Status Codes:  
* 200 -- Password  is valid. The authentication page will now be closed, and the _http://pmapi/auth_ request will complete.  
* 400 -- Bad Request: Authentication is not already in progress, or query string elements are not as expected.  
* 403 -- Forbidden: Provided password did not validate.  
* 404 -- Not Found: Token is invalid, or the system is not expecting the authenticate request at this time.  

---
**Method:** _PUT_

**URL:** _http://pmapi/auth/\<token>/setup_

**Input:** Query string elements:
* p = _password_

Where _token_ is the token passed to the authentication page when started. See _http://pmapi/auth/setup_ above.
And _password_ is the user's password to configure.

**Output:**  
Status Codes:  
* 200 -- The password was saved. The authentication setup page will now be closed, and the _http://pmapi/auth/setup_ request will complete.  
* 400 -- Bad Request: Authentication setup is not already in progress, or query string elements are not as expected, or user is no longer authenticated online.  
* 404 -- Not Found: Token is invalid, or the system is not expecting the setup request at this time.  

--- 
**Method:** _PUT_

**URL:** _http://pmapi/auth/\<token>/update_

**Input:** Query string elements:
* o = _old password_
* p = _new password_

Where _token_ is the token passed to the authentication page when started. See _http://pmapi/auth/update_ above.
_old password_ is the users original password.  _new password_ is the new offline password to store for the user.

**Output:**  
Status Codes:  
* 200 -- The password was saved. The authentication setup page will now be closed, and the _http://pmapi/auth/setup_ request will complete.  
* 400 -- Bad Request: Authentication setup is not already in progress, or query string elements are not as expected, or user is no longer authenticated online.  
* 403 -- Forbidden: The old password does not match
* 404 -- Not Found: Token is invalid, or the s ystem is not expecting the setup request at this time.  

---

**Method:** _DELETE_

**URL:** _http://pmapi/auth_

Cancels a current in-process login or setup, resetting the authentication service to allow a new POST request.

**Output:**  
Status Codes:  
* 200 -- The authentication process was successfully canceled.  
* 400 -- Bad Request: Authentication is not already in progress.  

---

**Method:** _GET_

**URL:** _http://pmapi/auth_

Returns the status of the login process via HTTP Status codes:

**Output:**  
Status Codes: 
* 302 (Found) is returned if there is currently a login or setup in process
* 404 (Not Found) is returned if there is no login or setup currently in process