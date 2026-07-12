---
icon: lucide/hammer
title: Python setup
tags:
  - Python
  - Setup
---

# Python setup

turn off windows store executable aliases should be turned off for python

`Apps/Advanced App Settings/App Execution Aliases`

I keep notepad for the new notepad and wt for windows terminal, but turn everything else off, otherwise you'll be opening the windows store everytime you type `python`

don't forget a jfrog token

Will need to setup the Script directories for powershell add add a pip.ini file in ~/pip/pip.ini:

```ini
[global]
index-url = https://ryan.durose%40metoffice.gov.uk:<token>@metoffice.jfrog.io/artifactory/api/pypi/pypi/simple
trusted-host = metoffice.jfrog.io
; proxy = http://webproxy-cloud.metoffice.gov.uk:8082
proxy = http://webproxy-cloud.metoffice.gov.uk:8080
;target = C:\Users\<user.name>\site-packages
```