### Summary:

1. Authentication
2. Roles Management

## Authentication

For the Authentication, it has been decided to use `UseCookieAuthentication` instead of other options, due to the facility and level of control provided.
It has been registered with an Authorization Scheme "CookieMiddleware".

For Login, it is important to keep in mind that the user must also select which kind of account he wants to login with, via the Dropdowns in the Login Screen.

## Roles Management

In order to handle Roles, Claims have been used to set up these. We have 3 claims in use in the application:

`Role`: Defines the Major Role of the User Account.

`UserMail`: Register the User's Email for further use.

`IsAuthenticated`: Used to verify if the user is authenticated.