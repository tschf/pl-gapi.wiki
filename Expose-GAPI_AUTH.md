We need to expose the package gapi_auth to apex_public_user. There are two procedures in this package that needs to be accessible via the URL:

2. GAPI_AUTH.BEGIN_AUTH - Redirects to this procedure when starting the authorization process
1. GAPI_AUTH.CALLBACK - The callback procedure after confirming authorization

```bash
grant execute on gapi_auth to apex_public_user
```

Depending on your environment, you may need to perform some additional steps to expose this procedure. See the following links:

http://daust.blogspot.com.au/2006/04/xe-calling-stored-procedures.html
https://community.oracle.com/thread/2320336