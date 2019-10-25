# Passbolt

[Springfield Devs](https://sgf.dev) uses [Passbolt](https://www.passbolt.com) to share community project credentials with contributors.

## Web Services

Passbolt web services are hosted on an AWS EC2 instance (ec2-3-15-211-121.us-east-2.compute.amazonaws.com) in the DEVS-H4G AWS account (979662945731). This server should be completely stateless (e.g. delete server and build new server without losing data). HTTP/HTTPS services are accessible from any IP ([https://passbolt.sgf.dev/](https://passbolt.sgf.dev/)). SSH is accessible from specific IPs. Login using the "passbolt.sgf.dev" SSH key in DEVS 1Password. This server sends outbound email through AWS SES.

## Database Services

Passbolt data is hosted in an AWS RDS instance (sgfdevs-h4g.chnw7hqqilq3.us-east-2.rds.amazonaws.com) that should only be accessible from other instances attached to the same Security Group. Daily backup snapshots are stored for 7 days. Credentials are stored in AWS H4G details in DEVS 1Password.
