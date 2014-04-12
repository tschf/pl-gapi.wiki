Assumes installation steps have been completed.

The refresh token is returned in the URL, to the specified page. The refresh contains the character '/' which as per the docs: http://docs.oracle.com/cd/E37097_01/doc/doc.42/e35127/apex_escape.htm#AEAPI29272 is escaped in session state, so the '/' character is stored as: \&#x2F;.

Before saving this somewhere, it's necessary to restore it. This can be achieved with: UTL_I18N.UNESCAPE_REFERENCE. See: http://docs.oracle.com/cd/E11882_01/appdev.112/e16760/u_i18n.htm#ARPLS71170