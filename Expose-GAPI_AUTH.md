We need to expose the package gapi_auth to apex_public_user so that google can redirect us to the callback procedure stored in that package (GAPI_AUTH.CALLBACK).

```bash
grant execute on gapi_auth to apex_public_user
```

Depending on your environment, you may need to perform some additional steps to expose this procedure. See the following links:

http://daust.blogspot.com.au/2006/04/xe-calling-stored-procedures.html
https://community.oracle.com/thread/2320336

or if you are using Oracle Rest Data Services (ORDS) (Formerly, Apex Listener), in your listener config (e.g: /etc/tomcat6/apex/default.xml) update the entries: 

* \<entry key="security.requestValidationFunction"/\> -- removing the function WWV_FLOW_EPG_INCLUDE_MOD_LOCAL
* \<entry key="security.inclusionList"\>GOOGLE.GAPI_AUTH.CALLBACK\</entry\> -- adding our callback procedure.

```xml
<entry key="security.inclusionList">GOOGLE.GAPI_AUTH.CALLBACK</entry>
<entry key="security.requestValidationFunction"/>
```