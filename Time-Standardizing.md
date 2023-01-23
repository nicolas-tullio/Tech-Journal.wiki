# Ubuntu
In /etc/rsyslog.conf comment out:
`$ActionFileDefaultTemplate RSYSLOG_TraditionalFileFormat`
- Then restart the rsyslog service

# Rocky Linux
In /etc/rsyslog.conf comment out:
`module(load="built in:omfile"Template="RSYSLOG_TraditionalFileFormat")`
- Then restart the rsyslog service