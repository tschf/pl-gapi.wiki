Create a schema if you do not have one in mind

```SQL
create user <user> identified by <password>;
grant create session to <user>;
grant create type to <user>;
grant create procedure to <user>;
```