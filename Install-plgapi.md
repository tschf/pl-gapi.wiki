Git method:
```shell
git clone https://github.com/trent-/pl-gapi.git
cd pl-gapi
sqlplus schema/password@//example.com/orcl
@install.sql
```
Zip method:
```shell
wget https://github.com/trent-/pl-gapi/archive/master.zip -O plgapi.zip
unzip plgapi.zip -d pl-gapi
cd pl-gapi
sqlplus schema/password@//example.com/orcl
@install.sql
```
