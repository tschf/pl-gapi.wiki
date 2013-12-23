```bash
wget http://downloads.sourceforge.net/project/pljson/PL_JSON/v1.0.4/json_v1_0_4.zip
mkdir pljson
unzip json_v1_0_4.zip -d pljson
cd pljson
sqlplus google/google@//example.com/orcl
@install.sql
```

nb: Eventually, I hope this to become redundant and to use the built in JSON types