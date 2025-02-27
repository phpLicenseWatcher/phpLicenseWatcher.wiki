This page provides some example Apache2 configurations that may assist you with securing PHP license watcher.  Each installations needs are different.  For example some installs they want to require admin login for all access.  Others want public access to view license data but not change.  Below are some examples that can be mixed and matched to meet your needs.

## Admin only
Example from apache2 config file requiring authentication to access site using password file.  PHP license watcher is installed in the folder `licenses`.
```
<Directory /var/www/html/licenses/ >
    AuthType Basic
    AuthName "License Usage"
    AuthBasicProvider file
    AuthUserFile "/etc/apache2/lic-users"

    Require all granted
    Require user admin
</Directory>
```

## Admin only, using OS auth
This method password protects the whole installation.  Login using a username and password configured to login to the server OS and that is a member of the group specified, in this case the admin group "wheel".

Install the Apache modules needed for this authentication method.
`apt install libapache2-mod-authz-unixgroup libapache2-mod-authnz-external pwauth`

Update Apache config file
```
# Setup external authentication
<IfModule mod_authnz_external.c>
    AddExternalAuth pwauth /usr/sbin/pwauth
    SetExternalAuthMethod pwauth pipe
</IfModule>

<Directory /var/www/html/licenses/ >
    # Setup Basic Authentication
    AuthType Basic
    AuthBasicProvider external
    AuthExternal pwauth

    # Only allow members of the "wheel" group
    Require unix-group wheel
</Directory>
```

## Admin only, using LDAP
Example from apache2 config file requiring authentication to access site using LDAP from a Windows domain controller.  PHP license watcher is installed in the folder `licenses`.
```
<Directory /var/www/html/licenses/ >
        AllowOverride All

        AuthType Basic
        AuthName "License Monitor"
        AuthBasicProvider ldap
        AuthUserFile /dev/null

        AuthLDAPURL "ldap://ldap-server1.domain.com:389/OU=user,DC=domain,DC=COM?sAMAccountName" NONE
        AuthLDAPBindDN "username"
        AuthLDAPBindPassword *************
        AuthLDAPMaxSubGroupDepth 2

        #require ldap-group CN=GROUPNAME,OU=user,DC=domain,DC=COM
        #require ldap-user "username"
        Require ldap-filter memberof:1.2.840.113556.1.4.1941:=CN=GROUPNAME,OU=user,DC=domain,DC=COM

</Directory>
```

## Public View, Admin changes

Example .htaccess file that allows authenticated users to view license status and usage, but requires a password to make changes. 

```
AuthType Basic
AuthName "License Usage"
AuthBasicProvider file
AuthUserFile "/etc/httpd/users"

<Files ~ "(common|index|details|license_alert|monitor_detail|usage|graph_data).php|style.css">
  <RequireAll>
    Require all granted
    Require not env blockAccess
  </RequireAll>
</Files>

<Files ~ "(admin*|check_installation|usage).php|features_admin_jquery.js">
  <RequireAll>
    Require all granted
    Require user admin
  </RequireAll>
</Files>
```