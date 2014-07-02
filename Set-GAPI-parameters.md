In the package body of GAPI, set the wallet information:

Path: g_wallet_path; Password: g_wallet_password

e.g.

```sql
    g_wallet_path varchar2(400) := 'file:/u01/app/oracle/wallet/';
    g_wallet_password varchar2(400) := 'passwordhere';
```