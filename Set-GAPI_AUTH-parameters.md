###Set client ID and client secret

In the Google API Console: https://code.google.com/apis/console

Go to the APIs & auth tab, then to Credentials.

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/auth%20params/1_client_id_secret.png)

Set the following parameters:

* GAPI_AUTH.G_CLIENT_ID - to the value next to "1-" 
* GAPI_AUTH.G_CLIENT_SECRET - to the value next to "2-"

###Optionally, set redirect URL

The function: GAPI_AUTH.GET_REDIRECT_URL will make a best effort to determine the redirect URL at run time, but if this fails to get it, you may like to set this parameter.

This is the value as defined in the Google API Console, as from the above screenshot.

The parameter is: gapi_auth.redirect_url - located in the package body. 

nb: This relates to the callback URL after the user accepts the authorization.