# Deliverables

## Screenshot of your site loaded in a browser - with the HTTPS and address of your server visible

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/ab57a29d-2118-4bcf-b2d7-26845d0bf8e9)

## Screenshot of your Qualys SSL Lab Report

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/8a107ee4-d76d-4039-9dd8-a3ccca00a1ac)


# Steps

## To enable TLS on a server

### Connect to your instance and confirm that Apache is running

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/b91a06c6-60fc-4553-be29-b66dd6d67424)

### Add TLS support by installing the Apache module mod_ssl

`sudo yum install -y mod_ssl`

### Run the script to generate a self-signed dummy certificate and key for testing

```
cd /etc/pki/tls/certs
sudo ./make-dummy-cert localhost.crt
```

```
This generates a new file localhost.crt in the /etc/pki/tls/certs/ directory. The specified file name matches the default that is assigned in the SSLCertificateFile directive in /etc/httpd/conf.d/ssl.conf.

This file contains both a self-signed certificate and the certificate's private key. Apache requires the certificate and key to be in PEM format, which consists of Base64-encoded ASCII characters framed by "BEGIN" and "END" lines
```

### Open the /etc/httpd/conf.d/ssl.conf file and comment out the following line, because the self-signed dummy certificate also contains the key. If you do not comment out this line before you complete the next step, the Apache service fails to start.

`SSLCertificateKeyFile /etc/pki/tls/private/localhost.key`

### Restart Apache

`sudo systemctl restart httpd`

* Note: Make sure that TCP port 443 is accessible on your EC2 instance via your Inbound Security Group

### Your Apache web server should now support HTTPS

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/80e87a61-0886-4964-9712-875b0448e540)

## Test and harden your TLS Server

### On the Qualys SSL Lab site, enter the Public DNS name of your server. After about two minutes, you receive a grade (from A to F) for your site and a detailed breakdown of the findings.

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/d5fa45b3-7256-4425-ace2-d276113fc7f6)

## To correct and future-proof the TLS configuration

### Open the configuration file /etc/httpd/conf.d/ssl.conf and comment out the following line:

`#SSLProtocol all -SSLv3`

### Add the following directive:

`SSLProtocol -SSLv2 -SSLv3 -TLSv1 -TLSv1.1 +TLSv1.2`

```
This directive explicitly disables SSL versions 2 and 3, as well as TLS versions 1.0 and 1.1. The server now refuses to accept encrypted connections with clients using anything except TLS 1.2. The verbose wording in the directive conveys more clearly, to a human reader, what the server is configured to do.

Note
Disabling TLS versions 1.0 and 1.1 in this manner blocks a small percentage of outdated web browsers from accessing your site.
```

## To modify the list of allowed ciphers

### In the configuration file /etc/httpd/conf.d/ssl.conf, find the following line and comment it out

`#SSLCipherSuite HIGH:MEDIUM:!aNULL:!MD5`

```
Specify explicit cipher suites and a cipher order that prioritizes forward secrecy and avoids insecure ciphers. The SSLCipherSuite directive used here is based on output from the Mozilla SSL Configuration Generator (https://mozilla.github.io/server-side-tls/ssl-config-generator/), which tailors a TLS configuration to the specific software running on your server.
```

### First determine your Apache and OpenSSL versions by using the output from the following commands

```
yum list installed | grep httpd 
yum list installed | grep openssl
```

### Enter version info into generator

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/480dca21-3d26-4b58-8d7c-9e0078393a60)

### Copy the generated directive into /etc/httpd/conf.d/ssl.conf

`SSLCipherSuite ECDHE-ECDSA-AES128-GCM-SHA256:ECDHE-RSA-AES128-GCM-SHA256:ECDHE-ECDSA-AES256-GCM-SHA384:ECDHE-RSA-AES256-GCM-SHA384:ECDHE-ECDSA-CHACHA20-POLY1305:ECDHE-RSA-CHACHA20-POLY1305:DHE-RSA-AES128-GCM-SHA256:DHE-RSA-AES256-GCM-SHA384:DHE-RSA-CHACHA20-POLY1305`

### Finally, uncomment the following line

`#SSLHonorCipherOrder on`

```
This directive forces the server to prefer high-ranking ciphers, including (in this case) those that support forward secrecy. With this directive turned on, the server tries to establish a strong secure connection before falling back to allowed ciphers with lesser security.
```

### After completing both of these procedures, save the changes to /etc/httpd/conf.d/ssl.conf and restart Apache
### Test your server again on Qualys SSL Labs, you may see that some of the warnings are gone

![image](https://github.com/nicolas-tullio/Tech-Journal/assets/90063315/9b7074d3-b699-4318-a32e-2447e43ee50b)
