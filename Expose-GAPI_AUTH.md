We need to expose the package gapi_auth to apex_public_user so that google can redirect us to the callback procedure stored in that package (GAPI_AUTH.CALLBACK).

```bash
grant execute on gapi_auth to apex_public_user
```

Depending on your environment, you may need to perform some additional steps to expose this procedure. See the following links:

http://daust.blogspot.com.au/2006/04/xe-calling-stored-procedures.html
https://community.oracle.com/thread/2320336