# Mobile-Dev-PIT
Mobile Dev PIT

README FILE

First is to create a new folder, I named mine as pit1
Go to VSCode -> open folder -> pit1
After opening the pit1 folder, open the terminal window.

And write the ff prompt:
py -m venv .venv -> to create virtual environment
.\.venv\Scripts\activate -> activates your Python virtual environment
py -m pip install Django -> install Django
pip install django djangorestframework djangorestframework-simplejwt -> djangorestframework : Adds powerful REST API capabilities to Django, including serialization, views, and routers   djangorestframework-simplejwt: Provides JSON Web Token (JWT) authentication for secure API access.
django-admin startproject djangojwt - > starts a new Django project named djangojwt
django-admin startapp myapp -> creates a new Django app called myapp
cd djangojwt -> root of the django project

– 
djangjowt/settings.py
	INSTALLED_APPS 
Add:
'rest_framework',
 	'rest_framework_simplejwt',
 	 	'myapp',

'rest_framework' lets your Django app serve data as an API. 'rest_framework_simplejwt' adds secure login using tokens for protected API access. 'myapp' is your custom app where you build features like models, views, and endpoints.


	After MIDDLEWARE
	Add: 
		REST_FRAMEWORK = {
    'DEFAULT_AUTHENTICATION_CLASSES': (
        'rest_framework_simplejwt.authentication.JWTAuthentication',
    )
}

This tells Django REST Framework to use JWT tokens for authenticating API requests, enabling secure, stateless user login. 


—

myapp/serializers.py	
🔄 UserSerializer
Purpose: Converts Django User model data (like id, username, email, date_joined) into JSON format and vice versa.
Use: For displaying user info in API responses.
📝 RegisterSerializer
Purpose: Handles user registration by accepting username, email, and password, then creating a new user securely.
Use: For signup endpoints — it uses create_user() to hash the password properly.
🔐 LoginSerializer
Purpose: Accepts login credentials (username and password) for authentication.
Use: For login endpoints — typically paired with JWT token generation.
Together, these serializers help you manage user data for viewing, signing up, and logging in through a REST API. Let me know if you’d like to wire these into views and URLs next.

– 

myapp/views.py

RegisterView
Function: Accepts POST requests to create a new Django User using the RegisterSerializer.
Purpose: Provides a signup endpoint that validates input and calls create_user so passwords are hashed and a new user record is saved.
LoginView
Function: Accepts POST requests with username and password, authenticates the user, and returns JWT tokens plus serialized user data when credentials are valid.
Purpose: Implements the login endpoint that issues a Refresh token and an Access token (via RefreshToken.for_user) for stateless API authentication; returns a 401 error on failure.
DashboardView
Function: A GET endpoint protected by JWT authentication (IsAuthenticated) that reads request.user, serializes it, and returns a welcome message with user data.
Purpose: Demonstrates a protected resource that only authenticated users can access, using the JWT-authenticated user provided by the request.

–
djangojwt/urls.py
URL patterns:
admin/ — Provides Django’s admin interface for site management and data administration.
api/auth/register/ — Endpoint that accepts user signup data and creates a new user via RegisterView.
api/auth/login/ — Endpoint that accepts username and password, authenticates the user, and returns JWT tokens plus user data via LoginView.
api/token/ — Standard Simple JWT endpoint that issues access and refresh tokens when given valid credentials.
api/token/refresh/ — Standard Simple JWT endpoint that exchanges a refresh token for a new access token.
api/dashboard/ — Protected API endpoint that requires authentication and returns a personalized dashboard response for the logged-in user.
–
Go to terminal and write: 
py manage.py makemigrations -> Creates migration files that record changes you made to your Django models so the database schema can be updated accordingly
Py manage.py migrate -> Applies the generated migration files to the database, creating or altering tables and schema so the database matches your Django models.
Py manage.py runserver -> Starts Django’s development web server so you can serve the project locally and test your site or API at http://127.0.0.1:8000/.

– 
To REGISTER : Go to your browser and type this URL:
localhost:8000/api/auth/register

input : Username, Email address and Password













–
Go to db.sqlite3 -> auth_user
It should have the recent registration details that was inputed earlier


–

To LOGIN : Go to your browser and type this URL:
localhost:8000/api/auth/login

I should be able to login using my credentials that i registered earlier




















What each field means
refresh: long-lived JWT used to obtain new access tokens.
access: short-lived JWT used to authenticate API requests.
user: serialized Django User data for the authenticated account.
date_joined: ISO 8601 timestamp of when the user account was created.
Access token: a short-lived digital key you give the server with each request so it knows who you are and lets you use protected stuff (keeps sessions fast and limits damage if stolen).
Refresh token: a longer-lived key you keep more securely and use only to ask the server for a new access token when the short one expires, so you don’t have to log in again frequently. 
Why access and refresh tokens matter
They protect your account by making the daily key (access token) short-lived so a stolen key quickly becomes useless.
They keep apps convenient by letting users stay logged in without re-entering credentials; the refresh token quietly requests a new short-lived access token.
They reduce risk: even if one token is leaked, limited lifetime and careful storage minimize damage.
–
Dashboard View
Open Postman

Choose Bearer Token under Authorization tab
Copy the Access key (localhost:8000/api/auth/login)
And paste on the token (postman)

What it proves
The dashboard endpoint is protected and requires a valid JWT access token.
The server correctly decodes the token, sets request.user, and returns personalized data.
A Bearer Token is a string you send with an API request that proves you are an authenticated user: if the server "accepts" that token, it treats you as the token’s owner and grants access to protected endpoints.

Postman testing is using the Postman app to send requests to your API endpoints, inspect responses, and verify the API behaves correctly.

