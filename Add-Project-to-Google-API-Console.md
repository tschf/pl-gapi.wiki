1. Go to https://cloud.google.com/console and set up a project:

    ![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20project/1_create_project.png)

2. Create a client ID, by navigating to APIS & Auth, then selecting the Credentials node, then click the Create New Client ID button

    Leave Application Type as the default: 'Web Application
Specify the Authorized redirect URI as: _apex_url_/GOOGLE.GAPI_AUTH.CALLBACK. E.g. if my apex URL was: http://example.com/apex/ and the name of my schema was GOOGLE I would specify: http://example.com/apex/GOOGLE.GAPI_AUTH.CALLBACK
