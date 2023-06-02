# Overview

Admin UI is a reactive web interface to simplify the management and configuration of your Auth Server. It is one of the key services of Gluu Flex that enables viewing and editing configuration properties, interception scripts, clients, users, metrics, etc in one place. 

## Installation

Gluu Flex can be installed using [VM installer](../../install/vm-install/vm-requirements.md) or using [Rancher](../recipes/getting-started-rancher.md) on Cloud Native. 

During installation, we need to provide a Software Statement Assertion (SSA) which is used by Admin UI to register an OIDC client to access license APIs. Check the following [guide](../../install/software-statements/ssa.md) for the steps to issue SSA from the Agama Lab web interface.

![image](https://github.com/GluuFederation/flex/assets/32794267/ee136815-b4a8-4a93-aff6-591d9213f091)

## Flex License

After installation Admin UI can be accessed on `https://hostname/admin` (the `hostname` is provided during setup). The web interface will ask for a valid `license key` issue by Gluu. The user will need to enter a valid license key and submit it. This is a one-time activity and the application will not ask for license-key again (when accessing Admin UI) until its expiry.

![image](https://github.com/GluuFederation/flex/assets/32794267/024ccea7-4903-42ba-9ff2-fc971a9e77be)

Log into Admin UI using the default username (`admin`) and the `password` (the admin password provided during installation). 

![image](https://github.com/GluuFederation/flex/assets/32794267/15dba3fd-3a86-478f-956d-edd721e8b0db)



