This page provides some example Apache2 configurations that may assist you with securing PHP license watcher.  Each installations needs are different.  For example some installs they want to require admin login for all access.  Others want public access to view license data but not change.  Below are some examples that can be mixed and matched to meet your needs.

## Admin only



## Admin only, using LDAP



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