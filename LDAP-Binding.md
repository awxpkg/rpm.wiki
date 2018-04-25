# Overview

* This wiki procedure use [online LDAP test server from ldap.forumsys.com.](http://www.forumsys.com/tutorials/integration-how-to/ldap/online-ldap-test-server/)
  * So we don't have to spend time on debugging others' LDAP environment.
* Goal is to have ***tesla*** scientist be able to login since he is in Scientist LDAP OU group. 
* Tested on AWX 1.0.5.23 on CentOS 7.4 using docker install. 

# Procedure
* Do a ldapsearch test on your AWX. 
  * This confirm your network and ldap.forumsys.com server are working.
  * We should see the [whole ldapserach output](https://github.com/awxpkg/rpm/blob/master/docs/ldap.forumsys.com.ldap.md).
* Read [online LDAP test server from ldap.forumsys.com.](http://www.forumsys.com/tutorials/integration-how-to/ldap/online-ldap-test-server/)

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

## LDAP auth setting in AWX.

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
[
"DC=example,DC=com", "SCOPE_SUBTREE", "(cn=%(user)s)"
]
```
**ldap group search:**
```
[
"DC=example,DC=com", "SCOPE_SUBTREE", "(objectClass=group)" 
]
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
{
  "Default": {
   "admins": "CN= Admins,ou=admins,dc=example,dc=com”,
   "remove_admins": false,
   "remove_users": false,
   "users": [
    "CN= Scientists,ou=scientists,dc=example,dc=com”
   ]
  }
}
```
**ldap team map:**

```
{
 "Scientists": {
  "organization": "Default",
  "users": "CN= Scientists,ou=scientists,dc=example,dc=com",
  "remove": true
 }
}
```
# Debug

* see the login status from awx_web.

```
 docker logs -f awx_web
```
* end
# Errors
* read-only-admin login but with warning message

```
DEBUG    django_auth_ldap search_s('DC=example,DC=com', 2, '(cn=%(user)s)') returned 1 objects: cn=read-only-admin,dc=example,dc=com
DEBUG    django_auth_ldap Populating Django user read-only-admin
WARNING  django_auth_ldap cn=read-only-admin,dc=example,dc=com does not have a value for the attribute givenName
WARNING  django_auth_ldap cn=read-only-admin,dc=example,dc=com does not have a value for the attribute mail
DEBUG    django_auth_ldap cn=read-only-admin,dc=example,dc=com is not a member of cn=read-only-admin,dc=example,dc=com
DEBUG    django_auth_ldap search_s('DC=example,DC=com', 2, '(&(objectClass=group)(member=cn=read-only-admin,dc=example,dc=com))') returned 0 objects:
DEBUG    django_auth_ldap cn=read-only-admin,dc=example,dc=com is not a member of cn= admins,ou=admins,dc=example,dc=com
DEBUG    django_auth_ldap cn=read-only-admin,dc=example,dc=com is not a member of cn= scientists,ou=scientists,dc=example,dc=com
DEBUG    django_auth_ldap cn=read-only-admin,dc=example,dc=com is not a member of cn= scientists,ou=scientists,dc=example,dc=com
INFO     awx.api.generics User read-only-admin logged in.

```
* Failed to map the username to a DN.

```
[pid: 27|app: 0|req: 166/395] 192.168.1.103 () {42 vars in 789 bytes} [Wed Apr 25 22:04:34 2018] 
  GET /api/login/ => generated 5680 bytes in 39 msecs (HTTP/1.1 200) 8 headers in 360 bytes (1 switches on core 0)
192.168.1.103 - - [25/Apr/2018:22:04:34 +0000] 
  "GET /api/login/ HTTP/1.1" 200 5680 "http://192.168.1.186/" "Mozilla/5.0 
   (Windows NT 10.0; Win64; x64; rv:59.0) Gecko/20100101 Firefox/59.0"
2018-04-25 22:04:34,642 DEBUG    
django_auth_ldap search_s('DC=example,DC=com', 2, '(cn=%(user)s)') returned 0 objects:
2018-04-25 22:04:34,643 DEBUG    
  django_auth_ldap Authentication failed for tesla: failed to map the username to a DN.
  192.168.1.103 - - [25/Apr/2018:22:04:34 +0000] "POST /api/login/ HTTP/1.1" 
   401 5876 "http://192.168.1.186/" "Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:59.0) Gecko/20100101 Firefox/59.0"
[pid: 26|app: 0|req: 99/396] 192.168.1.103 () {46 vars in 906 bytes} 
[Wed Apr 25 22:04:34 2018] POST /api/login/ => generated 5876 bytes in 251 msecs (HTTP/1.1 401) 8 headers in 370 bytes (1 switches on core 0)

```

