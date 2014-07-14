We need to expose the package gapi_auth to apex_public_user. There are two procedures in this package that needs to be accessible via the URL:

2. GAPI_AUTH.BEGIN_AUTH - Redirects to this procedure when starting the authorization process
1. GAPI_AUTH.CALLBACK - The callback procedure after confirming authorization

```bash
grant execute on gapi_auth to apex_public_user
```

Depending on your environment, you may need to perform some additional steps to expose this procedure. See the following links:

http://daust.blogspot.com.au/2006/04/xe-calling-stored-procedures.html
https://community.oracle.com/thread/2320336

In the Apex Schema (which can be identified from: APEX_APPLICATION.G_FLOW_SCHEMA_OWNER), you need to make changes to the function: wwv_flow_epg_include_mod_local to include the above mentioned procedures. So a sample function body would look like:

```sql
create or replace function wwv_flow_epg_include_mod_local(
    procedure_name in varchar2)
return boolean
is
begin
    return false; -- remove this statement when you modify this function
    --
    -- Administrator note: the procedure_name input parameter may be in the format:
    --
    --    procedure
    --    schema.procedure
    --    package.procedure
    --    schema.package.procedure
    --
    -- If the expected input parameter is a procedure name only, the IN list code shown below
    -- can be modified to itemize the expected procedure names. Otherwise you must parse the
    -- procedure_name parameter and replace the simple code below with code that will evaluate
    -- all of the cases listed above.
    --
    if upper(procedure_name) in (
          'GAPI_AUTH.BEGIN_AUTH',
          'GAPI_AUTH.CALLBACK') then
        return TRUE;
    else
        return FALSE;
    end if;
end wwv_flow_epg_include_mod_local;
```

Modifying this function is also documented in Oracle docs: http://docs.oracle.com/cd/E37097_01/doc/doc.42/e35129/adm_mg_service_set.htm#AEADM209