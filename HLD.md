<!-- High level Diagram -->
# High-Level Diagram

![High-Level Diagram](./hld-diagram.png)
<!-- Main Components  working-->

Component	         Responsibility
Register Page	   New user registration
Login Page	User login
Auth Controller	Handles registration and login
User Model	Stores user information
bcrypt	Password hashing and verification
JWT	Creates authentication tokens
Auth Middleware	Verifies JWT
Role Middleware	Checks permissions
Profile Page	Displays and updates user profile