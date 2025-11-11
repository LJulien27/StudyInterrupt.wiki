# How our app handles user accounts:
We use google OAuth2.0 to authenticate users using their existing google accounts without having to retain important user information such as their email. When the user logs into our web app with their google account, we receive an authentication key from google, store locally on the user's browser, to temporarily remember the user. Our backend only need to store the user's unique google identifier (often called _sub_ identifier) to identifier each unique google user without keeping track of google emails or passwords. 

# How to become a test user:
The desired google email must be added to our google cloud (managed by the study break email address) for the extension as a test user to be able to log-in to our application using a google account.