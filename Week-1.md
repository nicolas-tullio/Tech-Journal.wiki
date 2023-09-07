# Passive Reconnaissance and tool usage
Passive reconnaissance is a form of gathering information without directly interacting with the selected target. Below are tools used in the passive recon phase.

## theHarvester
A tool for gathering e-mail accounts and subdomain names from public sources.

Example:
`theHarvester -d champlain.edu -l 500 -b google`

`-d`: the domain to search or company name (champlain.edu)

`-l`: limit the number of results to work with (500)

`-b`: data source: google, bing, yahoo, twitter, linkedin, etc. 

## metagoofil
Allows for extraction of metadata from public documents

Example:
`sudo metagoofil -d champlain.edu -t pdf -l 15 -o metagoo_out/`

`-d`: domain to search (champlain.edu)

`-t`: filetype to download (pdf, doc, xls, ppt, odp, ods, docx, xlsx, pptx)

`-l`: limit of results to search (default 200)

`-o`: working directory (location to save downloaded files)

## dnsrecon
A tool used to discover and enumerate DNS-related information about a target domain.

Example:

`dnsrecon -d chegg.com -a`

`-d`: domain (champlain.edu)

`-a`: zone transfer


## netcraft
Online browser-based tool that will find out the technologies and infrastructure used by any site.

Under "What's that site running?" enter the domain name and click the arrow. It will go into background, network, IP delegation, SSL/TLS, Web Trackers, etc. 

[https://www.netcraft.com/](https://www.netcraft.com/)