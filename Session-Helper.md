# Class

* It's the module that controls the sessions (logins)

# Methods 

* **def sign_in user**
 * Sign in using the login information.


* **def current_user=(user)**
 * Makes sure that the user who is logged is the one meant to be logged .


* **def authorize**
 * Checks if the user is  logged.


* **def sign_out**
 * Signs out the user.

# Variables

* **user.update_attribute**   
 * Update the user credentials.

* **self.current_user**     
 * See if the user that's logged in is the right user. 

* **remember_token**     
 * Stores the token of the login.

* **cookies.permanent**  
 * Make sure that the user token are not logged out of the system.
