Auth Microservice

A reusable authentication and authorization microservice built with Spring Boot and MongoDB, designed to be integrated into any project.

✨ Features

-User Signup & Login (email + password)

-JWT Authentication (access + refresh tokens)

-OAuth2 Integration (Google, GitHub – easily extendable)

-MongoDB Storage for flexible and fast lookups

-Role-based Access Control (default: USER, ADMIN)

-Secure Password Hashing with BCrypt

-Swagger/OpenAPI Docs auto-generated

-Modular design → can be plugged into any microservice ecosystem

📦 Endpoints

-POST /auth/signup → Register new user

-POST /auth/login → Login with email/password

-POST /auth/oauth/google → Login via Google

-POST /auth/oauth/github → Login via GitHub

-POST /auth/refresh-token → Refresh JWT

-GET /auth/profile → Fetch logged-in user details

🛠️ Tech Stack
-Java Version: 21

-Spring Boot 3.5.4

-Spring Security

-Spring Data MongoDB

-JWT (jjwt)

-Spring OAuth2 Client

-Swagger (springdoc-openapi)