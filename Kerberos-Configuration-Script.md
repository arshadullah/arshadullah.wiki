Select Cent Os on Google Cloude

Yum clean all

yum install krb5­workstation ­y

yum install krb5­server ­y

yum install krb5­auth­dialog ­y

yum install krb5­server­ldap ­y

yum install krb5­server ­y

yum install pam_krb5 ­y

rpm ­qa | grep krb5

vi /etc/krb5.conf

[libdefaults]

default_realm=example.com

[realm]

kdc = ipadd:88

admin_server = ipadd:749

[appdefaults]

validate = true

cd /var/kerberos/krb5kdc

vi kadm5.acl

*/admin@EXAMPLE.COM

vi kdc.conf

master_key_type = des3­hmac­sha1

default_principal_flags = +preauth

kdb5_util create ­r EXAMPLE.COM ­s

enter KDC daTABASE MASTER KEY:

kadmin.local

kadmin.local: addprinc root/admin

kadmin.local: addprinc linux/admin

kadmin.local: listprincs

kadmin.local: ktadd ­k /var/kerberos/krb5kdc/kadm5.keytab kadmin/admin

kadmin.local: ktadd ­k /var/kerberos/krb5kdc/kadm5.keytab kadmin/changepw

kadmin.local: addprinc ­randkey host/server.example.com

kadmin.local: ktadd ­k /etc/krb5.keytab host/server.example.com

kadmin.local: exit

service krb5kdc start

service kadmin start

ps ­ef | grep krb5

ps ­ef | grep kadmin

netstat ­nat | grep 88

netstat ­nat | grep 749

ktutil

ktutil: rkt /var/kerberos/krb5kdc/kadm5.keytab

ktutil: list

ktutil: quit

Cleint Configuration

Yum clean all

rpm ­qa | grep krb5

yum install krb5­workstation ­y

yum install krb5­workstation ­y

yum install krb5­auth­dialog ­y

yum install krb5­server­ldap ­y

yum install krb5­server ­y

yum install pam_krb5 ­y

rpm ­qa | grep krb5

hostname

hostname client.example.com

copy /etc/krb.conf of server to client

kadmin ­p root/admin

kadmin: addprinc ­randkey host/client.example.com

kadmin: ktadd ­k /etc/krb5.keytab host/xlient.example.com

kadmin: exit

vi /etc/ssh/ssh_config

GSSAPIAuthentication yes

GSSAPIDelegateCredentials yes

service sshd restart

klist

kinit

ssh linux@client