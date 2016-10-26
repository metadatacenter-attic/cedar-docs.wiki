## Create a Google Application

Move to Google APIs Portal: https://console.developers.google.com and define a new API.

Now click on the Create Credentials button and choose OAuth Client ID

In the following window, select Web application as Application type and, in the Authorized Redirect URI, you have to specify your Keycloak URI, relative to your Realm, in our case 
https://auth.metadatacenter.net/auth/realms/CEDAR/broker/google/endpoint
