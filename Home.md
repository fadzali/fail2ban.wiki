Welcome to the fail2ban wiki!

http {
    # memory limit for number of connections
    limit_conn_zone $remote_addr zone=connection_limit_per_ip:10m;

Allow 30 connection per an IP address at a time.
server {
    # connection limit
    limit_conn connection_limit_per_ip 30;