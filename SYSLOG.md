# log01-nicolas

## Firewall
    > sudo firewall-cmd --add-port=514/udp --permamemt
    > sudo firewall-cmd --add-port=514/tcp --permamemt
    > sudo firewall-cmd --reload
    > sudo firewall-cmd --list-all

## /etc/rsyslog.conf
Uncomment the following lines:
![https://imgur.com/a/FCxFyns](https://imgur.com/a/FCxFyns)