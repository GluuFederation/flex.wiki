# Overview

Admin UI is a reactive web interface to simplify the management and configuration of your Auth Server. It is one of the key services of Gluu Flex that enables viewing and editing configuration properties, interception scripts, clients, users, metrics, etc in one place. 

## Installation

Gluu Flex can be installed using [VM installer](../../install/vm-install/vm-requirements.md) or using [Rancher](../recipes/getting-started-rancher.md) on Cloud Native. 

During installation, we need to provide a Software Statement Assertion (SSA) which is used by Admin UI to register an OIDC client to access license APIs. Check the following [guide](../../install/software-statements/ssa.md) for the steps to issue SSA from the Agama Lab web interface.

![image](https://github.com/GluuFederation/flex/assets/32794267/ee136815-b4a8-4a93-aff6-591d9213f091)

After installation Admin UI can be accessed on `https://hostname/admin` (the one provided during setup). 


When you first complete an installation, the default `username` is `admin` and the `password` is the admin password provided during installation. 




