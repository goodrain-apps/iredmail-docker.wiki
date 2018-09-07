## 持久化存储

```bash
mysql:/var/lib/mysql
clamav:/var/lib/clamav
vmail:/var/vmail
```

## 环境变量

```
DOMAIN:dev.app
HOSTNAME:email
MYSQL_ROOT_PASSWORD:password
POSTMASTER_PASSWORD:{PLAIN}password
IREDAPD_PLUGINS:['reject_null_sender', 'reject_sender_login_mismatch', 'greylisting', 'throttle', 'amavisd_wblist', 'sql_alias_access_policy']
```

## 访问地址
```
https://<ip>:<port>/mail/
https://<ip>:<port>/iredadmin/
# 默认用户名/管理员用户
postmaster@dev.app
password
```

## 客户端

```
* POP3 service: port 110 over TLS (recommended), or port 995 with SSL.
* IMAP service: port 143 over TLS (recommended), or port 993 with SSL.
* SMTP service: port 587 over TLS.
```