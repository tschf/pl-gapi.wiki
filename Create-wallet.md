### Download the certificate chain

Go to https://www.googleapis.com/ and go to menu option: Tools, Page info

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/5_firefox_page_info.png)

Go to the Security tab, and click the View Certificate button

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/7_view_certificate.png)

Go to the Details tab and click the Export button

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/6_export_cert.png)

Specify the export type as: Base64-encoded ASCII, certificate chain (required if using the command line method) or Base X.509 Certificate with chain (PKCS#7), and specify a convenient location (such as the same location as the wallet - if you are downloading this from your local machine, you will need to transfer it across to the database server)

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/8_confirm_save.png)

### Installing the certificate chain

#### Oracle XE

If you are on express edition, Oracle Wallet Manager (owm) is not available, so you will need to use command line tools to create and import the wallet specified above.

Assuming you have the cert file names as: googleapis.com.cert; in the location: /u01/app/oracle/wallet/, run the follwoing command:

```shell
cd /u01/app/oracle/wallet
openssl pkcs12 -export -in googleapis.com.cert -out ewallet.p12 -nokeys
```

#### Oracle 11g

Log into the server and launch Oracle Wallet Manager (owm)

```shell
ssh -X oracle@example.com
owm
```

Create a new wallet

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/1_new_wallet.png)

Enter password and click OK

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/2_set_password.png)

When prompted to create a certificate request, click no

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/3_create_new_cert_req.png)

Save the wallet to the desired location (I am using the default: /home/oracle/app/oracle/product/11.2.0/dbhome_2/owm/wallets/oracle)

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/4_save_wallet.png)

Import the certificate chain

In Oracle Wallet Manager go to the menu Operations, Import Trusted Certificate

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/9_import_trusted_cert.png)

Choose, Select a file that contains the certificate

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/10_trusted_cert_source.png)

Select the certificate saved previously, and click OK.

![](https://raw.github.com/trent-/pl-gapi/master/doc/images/create%20wallet/11_confirm_trusted_cert.png)

Save the wallet by going to the menu Wallet, Save.