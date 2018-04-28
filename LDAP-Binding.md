# Overview
Following procedure was able to configure AWX to bind to a pure LDAP server.
* This wiki procedure use [online LDAP test server from ldap.forumsys.com.](http://www.forumsys.com/tutorials/integration-how-to/ldap/online-ldap-test-server/)
  * So we don't have to spend time on debugging others' LDAP environment.
* ***tesla*** and other users are able to login. 
* Tested on AWX 1.0.5.23 on CentOS 7.4 using docker install. 
* Tested on AWX 1.0.5.32 on Centos 7.4 using [rpm install](https://copr.fedorainfracloud.org/coprs/mrmeee/awx-dev/packages/).
 * TRICK to get around SAVE bug. **The Save button doesn't work at first try, one need to logout and login as admin again, when asked for want to save change, we need to save the change(previous)**.
# Reference
* https://django-auth-ldap.readthedocs.io/en/stable/index.html
* [Read Tower's doc on LDAP config and concepts.](http://docs.ansible.com/ansible-tower/3.2.3/html/administration/ldap_auth.html)

# Procedure
* Do a ldapsearch test on your AWX. 
  * This confirm your network and ldap.forumsys.com server are working.
  * run "yum install -y openldap-clients" if ldapsearch not installed already.
  * We should see [LDIF output from following command](https://github.com/awxpkg/rpm/blob/master/docs/ldap.forumsys.com.ldap.md).
```
ldapsearch -x -H ldap://ldap.forumsys.com -D "uid=tesla,dc=example,dc=com" \
       -b "dc=example,dc=com" -w password
```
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
"DC=example,DC=com", "SCOPE_SUBTREE", "(uid=%(user)s)"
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
   "admins": "CN=Admins,ou=admins,dc=example,dc=com",
   "remove_admins": false,
   "remove_users": false,
   "users": [
    "CN=Scientists,ou=scientists,dc=example,dc=com"
   ]
  }
}
```
**ldap team map:**

```
{
 "Scientists": {
  "organization": "Default",
  "users": ["CN=Scientists,ou=scientists,dc=example,dc=com"],
  "remove": true
 }
}
```
# Debug

* see the ldap login status from awx_web.

```
 docker logs -f awx_web
```
* see the ldap login status if you are using awx-rpm instance.

```
tail -f /var/log/awx/web.log
```
* end

# Errors
* tesla login but with a warning.
```
2018-04-27 11:05:14,002 DEBUG    django_auth_ldap search_s('DC=example,DC=com', 2, '(uid=%(user)s)') returned 1 objects: uid=tesla,dc=example,dc=com
2018-04-27 11:05:14,031 DEBUG    django_auth_ldap Created Django user tesla
2018-04-27 11:05:14,031 DEBUG    django_auth_ldap Populating Django user tesla
2018-04-27 11:05:14,031 WARNING  django_auth_ldap uid=tesla,dc=example,dc=com does not have a value for the attribute givenName
2018-04-27 11:05:14,039 DEBUG    django_auth_ldap uid=tesla,dc=example,dc=com is not a member of cn=read-only-admin,dc=example,dc=com
2018-04-27 11:05:14,043 DEBUG    django_auth_ldap search_s('DC=example,DC=com', 2, '(&(objectClass=group)(member=uid=tesla,dc=example,dc=com))') returned 0 objects:
2018-04-27 11:05:14,047 DEBUG    django_auth_ldap uid=tesla,dc=example,dc=com is not a member of cn=admins,ou=admins,dc=example,dc=com
2018-04-27 11:05:14,049 DEBUG    django_auth_ldap uid=tesla,dc=example,dc=com is not a member of cn=scientists,ou=scientists,dc=example,dc=com
2018-04-27 11:05:14,135 DEBUG    django_auth_ldap uid=tesla,dc=example,dc=com is not a member of cn=scientists,ou=scientists,dc=example,dc=com
2018-04-27 11:05:14,157 INFO     awx.api.generics User tesla logged in.

```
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
*  tesla user failed to login.
 * [we need to replace cn to uid](https://stackoverflow.com/questions/37033097/using-django-auth-ldap-with-active-directory-authentication-failed-to-map-the-u?utm_medium=organic&utm_source=google_rich_qa&utm_campaign=google_rich_qa)
   * tesla DN started with uid=tesla, not cn=tesla.
 * Error message
```
DEBUG    django_auth_ldap search_s('DC=example,DC=com', 2, '(cn=%(user)s)') returned 0 objects:
DEBUG    django_auth_ldap Authentication failed for tesla: failed to map the username to a DN.
```

* Example shown when you remove "{}" in LDAP ORGANIZATION MAP

```
{"Test Org": {"admins":"CN=Domain Admins,CN=Users,DC=example,DC=com","users:["CN=Domain Users,CN=Users,DC=example,DC=com"],"remove_users":true,"remove_admins":true},"Test Org2":
{"admins":"CN=Administrators,CN=Builtin,DC=example,DC=com","users":true,"remove_users":true,"remove_admins":true}}
```

* Example shown when you remove "{}" in LDAP TEAM MAP

```
{"My Team": {"organization":"Test Org",   "users:["CN=Domain Users,CN=Users,DC=example,DC=com"],"remove_users":true} 
{"Other Team": {"organization":"Test Org2","users:"CN=Other User,CN=Users,DC=example,DC=com"],"remove_users":false}
```
# Direct update LDAP setting.
* psql command.
```
UPDATE conf_setting  SET value = '"ldap://ldap.forumsys.com:389"'  WHERE key = 'AUTH_LDAP_SERVER_URI';
UPDATE conf_setting  SET value = '"cn=read-only-admin,dc=example,dc=com"'  WHERE key = 'AUTH_LDAP_BIND_DN';
UPDATE conf_setting  SET value = '"passowrd"'   WHERE key = 'AUTH_LDAP_BIND_PASSWORD';
UPDATE conf_setting  SET value = 'admin'  WHERE key = 'AUTH_LDAP_USER_DN_TEMPLATE';
UPDATE conf_setting  SET value = 'false'  WHERE key = 'AUTH_LDAP_START_TLS';
UPDATE conf_setting  SET value = '["DC=example,DC=com", "SCOPE_SUBTREE", "(uid=%(user)s)"]'  WHERE key = 'AUTH_LDAP_USER_SEARCH';
UPDATE conf_setting  SET value = '{"first_name": "givenName", "last_name": "sn", "email": "mail" }'  WHERE key = 'AUTH_LDAP_USER_ATTR_MAP';
UPDATE conf_setting  SET value = '["DC=example,DC=com", "SCOPE_SUBTREE", "(objectClass=group)"]'  WHERE key = 'AUTH_LDAP_GROUP_SEARCH';
UPDATE conf_setting  SET value = '"MemberDNGroupType"'  WHERE key = 'AUTH_LDAP_GROUP_TYPE';
UPDATE conf_setting  SET value = '{"member_attr": "member", "name_attr": "cn"}' WHERE key = 'AUTH_LDAP_GROUP_TYPE_PARAMS';
UPDATE conf_setting  SET value = '' WHERE key = 'AUTH_LDAP_REQUIRE_GROUP';
UPDATE conf_setting  SET value = '' WHERE key = 'AUTH_LDAP_DENY_GROUP';
UPDATE conf_setting  SET value = '{"is_superuser": "CN=read-only-admin,DC=example,DC=com"}'
       WHERE key = 'AUTH_LDAP_USER_FLAGS_BY_GROUP';
UPDATE conf_setting SET value ='{"Default": {"admins": "CN=Admins,ou=admins,dc=example,dc=com", "remove_admins": false, "remove_users": false, "users": [ "CN=Scientists,ou=scientists,dc=example,dc=com"]}}'
WHERE key = 'AUTH_LDAP_ORGANIZATION_MAP';
UPDATE conf_setting SET value='{"Scientists": { "organization": "Default", "users": ["CN=Scientists,ou=scientists,dc=example,dc=com"], "remove": true}}'
WHERE key = 'AUTH_LDAP_TEAM_MAP';

```