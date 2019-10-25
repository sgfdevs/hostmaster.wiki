# Passbolt

[Springfield Devs](https://sgf.dev) uses [Passbolt](https://www.passbolt.com) to share community project credentials with contributors.

## Web Services

Passbolt web services are hosted on an AWS EC2 instance (ec2-3-15-211-121.us-east-2.compute.amazonaws.com) in the DEVS-H4G AWS account (979662945731). This server should be completely stateless (e.g. delete server and build new server without losing data). HTTP/HTTPS services are accessible from any IP ([https://passbolt.sgf.dev/](https://passbolt.sgf.dev/)). SSH is accessible from specific IPs. Login using the "passbolt.sgf.dev" SSH key in DEVS 1Password. This server sends outbound email through AWS SES.

## Database Services

Passbolt data is hosted in an AWS RDS instance (sgfdevs-h4g.chnw7hqqilq3.us-east-2.rds.amazonaws.com) that should only be accessible from other instances attached to the same Security Group. Daily backup snapshots are stored for 30 days. Credentials are stored in AWS H4G details in DEVS 1Password.

## Recovery

See [Passbolt Backup](https://help.passbolt.com/hosting/backup)

* Database: Restore RDS snapshot and point a new Passbolt installation to the MySQL database.
* Avatars: Restore images to `/var/www/passbolt/webroot/img/public`
* Server Key: Restore files to `/var/www/passbolt/config/gpg` or restore key from DEVS 1Password (`gpg --export-secret-key -a "passbolt server" > private.key`)
* App Config: Create new configure or restore config from DEVS 1Password (`cat /var/www/passbolt/config/passbolt.php`)
