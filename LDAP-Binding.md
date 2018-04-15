http://www.forumsys.com/tutorials/integration-how-to/ldap/online-ldap-test-server/

ldapsearch -W -h ldap.forumsys.com -D "uid=tesla,dc=example,dc=com" -b "dc=example,dc=com"

```
Here are the credentials for an Online LDAP Test Server that you can use for testing your applications that require LDAP-based authentication.  Our goal is to eliminate the need for you to download, install and configure an LDAP sever for testing. If all you need is to test connectivity and authentication against a few identities, you have come to the right place.  If you find this useful or would like us to enhance/modify this test LDAP server, please leave a comment.

LDAP Server Information (read-only access):

Server: ldap.forumsys.com  
Port: 389

      Bind DN: cn=read-only-admin,dc=example,dc=com
Bind Password: password

All user passwords are password.

You may also bind to individual Users (uid) or the two Groups (ou) that include:

ou=mathematicians,dc=example,dc=com

riemann
gauss
euler
euclid
ou=scientists,dc=example,dc=com

einstein
newton
galieleo
tesla
LDAP-Users

The list of users and groups available are displayed above.  For searching, editing and maintaining your own LDAP server, or for connecting to this Online Test LDAP instance, we recommend Apache Directory Studio.
```


```
For completeness, these are the obfuscated settings i have used:

Sub category: ldap

ldap server uri:
ldap://fqdn:389

ldap bind dn:
CN=<user>,OU=<serviceaccount>,DC=some,DC=com

ldap bind password:
******

ldap user dn template:
blank

ldap group type: (copied from video)
GroupOfNamesType

ldap require group: (blank now)
blank

ldap deny group:
blank

ldap start tls:
off

ldap user search: (works now)
[ "DC=some,DC=com", "SCOPE_SUBTREE", "(sAMAccountName=%(user)s)" ]

ldap group search: (works now)
[ "DC=some,DC=com", "SCOPE_SUBTREE", "(objectClass=groupOfNames)" ]

ldap user attribute map:
{ "first_name": "givenName", "last_name": "sn", "email": "mail" }

ldap user flags by group:
{ "is_superuser": "CN=<your admin group>,OU=whatever,DC=some,DC=com" }

ldap organization map:
{ "yourORG": { "admins": "OU=<your admin group>,OU=whatever,DC=some,DC=com", "remove_users": false, "remove_admins": false, "users": true } }

ldap team map: (we dont realy use one)
{ "Linux": { "organization": "yourORG", "users": "CN=<your admins linux group>,OU=whatever,DC=some,DC=com", "remove": false } }
```


