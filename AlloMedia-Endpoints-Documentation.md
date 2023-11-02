## EndPoints
***
### User Authentication Endpoints
***
#### Register a new user
* Endpoint: /api/auth/register
* Endpoint: /api/auth/register
* Description: Allow user to register a new account
* Request Body : 
    > name(string): user full name
    >
    > email(string): user email for registration
    >
    > password(string): user password
    >
    > role(string): The user can choose between his role first and register as client or livreur
* Response : 
    > Successful registration: User created successfully
    >
    > Registration failure: Validation errors or an existing user with the same email.

#### User Login 
* Endpoint : /api/auth/login
* Method : Post 
* Description: Allow user login to an existing account
* Request Body : 
    > email(string): the email is required to check if it exists to continue the login process
    >
    >password(string): User's password
* Responce : 
    > Successful Login: login successfully
    >
    > Login failure: password or email is wrong

#### Forget password
* Endpoint: /api/auth/forgetpassword
* Method: POST
* Description: Allow the user to receive an email to return his password
* Request Body : 
   > email(string): the email is required to send an email
* Response:
   > Successful operation: message: please check your email
   >
   > forget password failure: email does not exist or something went wrong

#### Reset Password 
 * Endpoint: /api/auth/resetpassword/:token
 * Method: POST
 * Description: Allow the user and after clicking the link sent to his email to reset his password and 
   update it
 * Request Body :
 > password(string): new user password

 * Response :
  > Successful operation: Password reset successfully
  >
  > reset password failure: token expired or internal server error


































