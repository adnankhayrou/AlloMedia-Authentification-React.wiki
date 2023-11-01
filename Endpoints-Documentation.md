# Endpoints

## User Authentication Endpoints

### Register a New User

- **Endpoint**: `/register`
- **Description**: Allows a user to register a new account.
- **Request Body**:
  - `name` (string): User's full name.
  - `email` (string): User's email address.
  - `password` (string): User's password.
  - `password_confirmed` (string): Confirmation of the user's password.
  - `role` (string): user need to chose the role.
- **Response**:
  - *Successful registration*: User need to verify the email.
  - *Registration failure*: Validation errors or an existing user with the same email.

### User Login

- **Endpoint**: `/login`
- **Description**: Handles user login requests.
- **Request Body**:
  - `email` (string): User's email address.
  - `password` (string): User's password.
- **Response**:
  - *Successful login*: User is redirected to home page.
  - *Login failure*: showing Error message.

### Forgot Password

- **Endpoint**: `/forgotPassword`
- **Description**: Allows a user to add exist email to create new password.
- **Request Body**:
  - `email` (string): User's email address.
- **Response**:
  - *Successful*: User need to check the email for creat new password.
  - *Registration failure*: Validation errors.

### Reset Password

- **Endpoint**: `/resetPassword`
- **Description**: Allows a user to add new password to change the old password.
- **Request Body**:
  - `password` (string): User's password.
  - `password_confirmed` (string): Confirmation of the user's password.
- **Response**:
  - *Successful*: password reseted seccessfoly .
  - *Registration failure*: Validation errors.

### User Logout

- **Endpoint**: `/logout`
- **Description**: Logs the user out of their account and redirected to the login page.


