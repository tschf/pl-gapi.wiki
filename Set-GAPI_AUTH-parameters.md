###Set client ID and client secret

In the Google API Console: https://code.google.com/apis/console

Go to the APIs & auth tab, then to Credentials.

Update gapi_auth.g_client_id and gapi_auth.g_client_secret in the package body, with the values in Client ID and Client secret respectively.

###Optionally, set redirect URL

This is the value as defined in the Google API Console, in the same section the client id and client secret appear. The package makes a best effort to determine this value automatically, but in the event that it's failing, you can set the value here. 

The parameter is: gapi_auth.redirect_url - located in the package body. 