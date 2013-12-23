1. Go to https://code.google.com/apis/console/ and set up a project:

    ![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20project/1_create_project.png)

2. Create a client ID, by navigating to APIS & Auth, then selecting the Credentials node, then click the Create New Client ID button

    Leave Application Type as the default: 'Web Application
Specify the Authorized redirect URI as: https://www.example.com/apex/google.gapi_auth.callback

    nb: This URL will need to be adjusted to suit your environment. In my local set up, this is the URL I would use to reach the callback specified in the gapi_auth package
