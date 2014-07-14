1. Go to https://cloud.google.com/console and set up a project:

    ![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20project/1_create_project.png)
    ![](images/create%20project/1_create_project.png)

2. Create a client ID, by navigating to APIS & Auth, then selecting the Credentials node, then click the Create New Client ID button

    ![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20project/2_project_settings.png)

In the dialog that appears, leave Application Type as "Web Application". This project doesn't use JavaScript origins, so no need to change anything there.

Authorized Redirect URI needs to be constructed as follows:

Protocol://ApexUrl/SchemaName.GAPI_AUTH.CALLBACK. So, in my local environment, I access apex through the server http://example.com/apex, and I have a schema set up with the name GOOGLE. This gives me a redirect URI (as pictured above) of: http://example.com/apex/GOOGLE.GAPI_AUTH.CALLBACK