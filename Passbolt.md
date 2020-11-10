# Passbolt

[Springfield Devs](https://sgf.dev) uses [Passbolt](https://www.passbolt.com) to share community project credentials with contributors. Browse to [passbolt.sgf.dev](https://passbolt.sgf.dev/) to access the SGF Devs Passbolt Service.

Service setup and maintenance is documented below.

## Web Services

Passbolt web services are hosted on an AWS EC2 instance (ec2-3-15-211-121.us-east-2.compute.amazonaws.com) in the Ohio Region (us-east-2) of the DEVS-H4G AWS account (979662945731). Daily backup snapshots of the EBS Volume are stored for 35 days.

The web server contains:
* Server Keys (/var/www/passbolt/config/gpg)
* User avatar images (/var/www/passbolt/webroot/img/public)
* Password Database (MySQL)

HTTP/HTTPS services are accessible from any IP ([https://passbolt.sgf.dev/](https://passbolt.sgf.dev/)). An existing admin must create website account for new users. 

SSH is accessible from specific IPs. Login to SSH using "admin" user and the "passbolt.sgf.dev" SSH key in DEVS 1Password.

This server sends outbound email through AWS SES.

## Database Services

Passbolt data is hosted in a MySQL (MariaDB) server on the same EC2 instance that hosts the web service. Daily backup snapshots are stored for 31 days (/var/lib/mysql-backup/). Root and Passbolt User Credentials are stored in AWS H4G details in DEVS 1Password.

## OS Updates

This server is not configured to perform automatic updates. Follow these steps to perform OS updates.

1. Login to the AWS EC2 console
1. Temporarily attach the "Outgoing Web Requests" security policy to the server (so that it can make HTTP/HTTPS connections and download updates)
1. SSH into the EC2 server (ssh admin@passbolt.sgf.dev). Refer to DEVS 1Password for SSH key.
1. Update APT (sudo apt update)
1. Upgrade APT packages (sudo apt upgrade)
1. Reboot server (reboot)
1. Remove the "Outgoing Web Requests" security policy from the server.

## Recovery

See [Passbolt Backup](https://help.passbolt.com/hosting/backup)

* Database: Restore RDS snapshot and point a new Passbolt installation to the MySQL database.
* Avatars: Restore images to `/var/www/passbolt/webroot/img/public`
* Server Key: Restore files to `/var/www/passbolt/config/gpg` or restore key from DEVS 1Password (`cat /var/www/passbolt/config/gpg/serverkey_private.asc`)
* App Config: Create new configure or restore config from DEVS 1Password (`cat /var/www/passbolt/config/passbolt.php`)

## Troubleshooting

04/16/2020 - Server was not responding. Restarted Nginx to resolve issue.

```
ssh admin@passbolt.sgf.dev
sudo /etc/init.d/nginx restart
```
