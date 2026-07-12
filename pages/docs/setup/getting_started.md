---
icon: lucide/play
title: getting started
tags:
  - Setup
---

# Getting started

First you will have to setup your environment with the tools for the job; which depends on where you want to develop:

- [Remote development on Amazon Linux](./remote_ec2_development.md)
- [Local development on Windows](./local_laptop_development.md)
- [Floating pool VDI development on RHEL](./floating_pool_vdi_development.md)

## Contributing to the playbooks

1. Clone the repo
2. Create a venv and install the requirements `python3 -m venv .venv && pip install -r requirements-dev.txt`
3. Become the codebuild role: [assume_codebuild_role.sh](../image_build_pipeline/scripts/assume_codebuild_role.sh)
4. Run terraform apply in the application terraform [application](../image_build_pipeline/application/locals.tf)
5. Run the provision script or just run the deploy playbook [moving-weather-deploy.yml](../ansible_playbooks/moving-weather-deploy/moving-weather-deploy.yml)
6. Run terraform destroy after iterating on the playbook
7. Commit changes