### Summary:

1. Authentication
2. Roles Management

## Authentication

For the Authentication, it has been decided to use `UseCookieAuthentication` instead of other options, due to the facility and level of control provided.
It has been registered with an Authorization Scheme "CookieMiddleware".

## Roles Management

In order to handle Roles, Claims have been used to set up these. We have 3 claims in use in the application:

`Role`: Defines the Major Role of the User Account.

`UserMail`: Register the User's Email for further use.

`IsAuthenticated`: Used to verify if the user is authenticated.