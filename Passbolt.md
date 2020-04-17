# Passbolt

[Springfield Devs](https://sgf.dev) uses [Passbolt](https://www.passbolt.com) to share community project credentials with contributors.

## Web Services

Passbolt web services are hosted on an AWS EC2 instance (ec2-3-15-211-121.us-east-2.compute.amazonaws.com) in the Ohio Region (us-east-2) of the DEVS-H4G AWS account (979662945731). Daily backup snapshots of the EBS Volume are stored for 35 days.

The web server is mostly stateless, except for the initial Server Keys and user avatar images, meaning you can delete web server and build new web server without losing password data.

HTTP/HTTPS services are accessible from any IP ([https://passbolt.sgf.dev/](https://passbolt.sgf.dev/)). An existing admin must create website account for new users. 

SSH is accessible from specific IPs. Login to SSH using "admin" user and the "passbolt.sgf.dev" SSH key in DEVS 1Password.

This server checks for software updates via HTTPS. This server sends outbound email through AWS SES.

## Database Services

Passbolt data is hosted on an AWS RDS instance (sgfdevs-h4g.chnw7hqqilq3.us-east-2.rds.amazonaws.com) in the Ohio Region (us-east-2) of the DEVS-H4G AWS account (979662945731). 

MySQL service should only be accessible from other instances attached to the same Security Group. Daily backup snapshots are stored for 31 days. Credentials are stored in AWS H4G details in DEVS 1Password.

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
