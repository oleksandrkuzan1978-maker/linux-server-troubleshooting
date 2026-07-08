# linux-server-troubleshooting
Troubleshooting IP address connection issues
Linux Server Incident Response
Project Overview

Diagnosed and resolved a production-like Linux server failure hosted on AWS.

The objective was to identify the root cause of a web application outage, restore the service and implement a permanent solution to prevent similar incidents.

Environment
Linux
AWS EC2
Apache HTTP Server
MediaWiki
Bash
SSH
Cron
Systemd
Incident

The MediaWiki application became unavailable.

During troubleshooting the following issues were discovered:

Disk usage reached 100%
Apache could not restart correctly
LocalSettings.php could not be replaced
Incorrect cron job generated recursive log archives
Server IP configuration required correction
Tasks Performed

✔ Connected to AWS EC2 via SSH

✔ Diagnosed Apache service

✔ Investigated disk usage

✔ Located oversized log files

✔ Restored configuration files

✔ Corrected MediaWiki settings

✔ Investigated cron jobs

✔ Developed automated backup script

✔ Configured scheduled backups

✔ Restored web service

Technologies
Linux
Bash
Apache
SSH
Cron
AWS
Systemd
Skills Demonstrated
Linux Administration
Incident Response
Troubleshooting
System Diagnostics
Root Cause Analysis
Automation
Bash Scripting
