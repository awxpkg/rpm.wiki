# Overview

* This wiki procedure use online LDAP test server from ldap.forumsys.com.
  * So we don't have to spend time on debugging others' LDAP environment.
* Goal is to have ***tesla*** scientist be able to login since he is in Scientist LDAP OU group. 
* Tested on AWX 1.0.5.23 on CentOS 7.4 using docker install. 

# Procedure
* Do a ldapsearch test on your AWX. 
  * This confirm your network and ldap.forumsys.com server are working.
  * We should see the [whole ldapserach output](https://github.com/awxpkg/rpm/blob/master/docs/ldap.forumsys.com.ldap.md).



* http://www.forumsys.com/tutorials/integration-how-to/ldap/online-ldap-test-server/

Here are the credentials for an Online LDAP Test Server that you can use for testing your applications that require LDAP-based authentication.  Our goal is to eliminate theneed for you to download, install and configure an LDAP sever for testing. If all you need is to test connectivity and authentication against a few identities, you have come to the right place.  If you find this useful or would like us to enhance/modify this test LDAP server, please leave a comment.

* LDAP Server Information (read-only access):

```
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

* For completeness, these are the obfuscated settings i have used:

* Sub category: ldap

**ldap server uri:**
```
ldap://ldap.forumsys.com:389
```
**ldap bind dn:**
```
cn=read-only-admin,dc=example,dc=com
```
**ldap bind password:**
```
password
```
**ldap user dn template:**
```
blank
```
**ldap group type:**
```
GroupOfNamesType
```
**ldap require group:**
```
blank
```
**ldap deny group:**
```
blank
```
**ldap start tls:**
```
off
```
**ldap user search:**
```
["DC=example,DC=com", "SCOPE_SUBTREE", "(sAMAccountName=%(user)s)" ]
```
**ldap group search:**
```
[ "DC=example,DC=com", "SCOPE_SUBTREE", "(objectClass=groupOfNames)" ]
```
**ldap user attribute map:**
```
{ "first_name": "givenName", "last_name": "sn", "email": "mail" }
```
**ldap user flags by group:**
```
{ "is_superuser": "CN=read-only-admin,DC=example,DC=com" }
```
**ldap organization map:**
```
blank
```
**ldap team map:**
```
blank
```

