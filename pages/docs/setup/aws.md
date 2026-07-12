---
icon: lucide/hammer
title: AWS CLI Setup
tags:
  - AWS
  - Setup
  - Cloud
---

# AWS CLI Setup

You will need this to be able to:

Deploy and work with infrastructure using IaC Terraform or CDK

First 
install the company portal items by copy pasting the companyportal:  links below into your browser address bar, if it doesn’t open the company portal automatically you can search for them there.

 

AWS Command Line Interface v2 2.34.45 (x64)

[companyportal:ApplicationId=978ed181-0721-4415-b904-f9f4439eee03](companyportal:ApplicationId=ada7d439-b796-487b-8f27-dd699f6184ea)

AWS Session Manager Plugin 1.2.814.0 (EXE-x64)

[companyportal:ApplicationId=ada7d439-b796-487b-8f27-dd699f6184ea](companyportal:ApplicationId=ada7d439-b796-487b-8f27-dd699f6184ea)

Second
needs work

Configuration goes here.

Met Office AWS Portal: Accounts | AWS access portal

Configure aws sso login to work

Get a way to export AWS_PROFILE and notify that --profile will be required if not set for each command

=== `.aws/config`

```ini
[profile admin-mss-dev]
sso_session = metoffice
sso_account_id = 212913859105
sso_role_name = AdministratorAccess
region = eu-west-2
output = json

[sso-session metoffice]
sso_start_url = https://met-office.awsapps.com/start
sso_region = eu-west-2
sso_registration_scopes = sso:account:access
```

This Gist might help to fast forward this process: [AWS profile setup](https://gist.github.com/redurose/df016f65987e105941d50c8482e9733d) [aws_profile.mp4](https://metoffice-my.sharepoint.com/:v:/g/personal/ryan_durose_metoffice_gov_uk/IQBPo-z81FPdRY6Sz6dyWxG_Ab_jwd9QrGX9axkGJc_uwcs?e=2vA5cO)