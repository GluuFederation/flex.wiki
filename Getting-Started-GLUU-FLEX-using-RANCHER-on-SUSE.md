<!--- [Give the motivation for the guide, its scope, and its intended audience.] -->

# Introduction 

Gluu Flex is designed to support cloud-native deployments and it is a self-hosted software stack to enable your organization to build a world class digital identity platform to authenticate both people and software. 

With Helm charts available out of the box, Gluu Flex can handle the most demanding requirements for concurrency. Thanks to cloud native auto-scaling and zero downtime updates, you can build a robust, multi-datacenter topology. You can take advantage of new cloud databases like Amazon Aurora and Google Spanner. 

This guide focuses on setting-up (installation and configuration) of the Gluu Flex using Rancher on Suse (Linux in general).  This guide also covers details on securing a web application using Gluu Flex. To secure a web application, this guide uses the mod_auth_openidc Apache module to add Relying Party (RP) functionality to existing Apache reverse proxy. RP implements authentication flows from OpenID Connect specification.   

## Motivation 

The motivation behind this guide is to prepare detailed instructions for easy setup and understanding Gluu Flex. Following these instructions will quickly set up the environment and use it to secure a web application. 

## Scope 

This guide will cover the Gluu Flex installation using Rancher and demonstrate using it for securing a web application. 

## Audience 

This guide is intended as a quick start guide for the new users, it will help with easy setup and configuration of Gluu Flex using Rancher. This guide also covers securing a web application by using Gluu Flex which is an OpenID Connect Provider (OP). 

<!--- [Provide an overview of the minimum viable architecture with hints or guidance for upscaling to fully-supported, enterprise deployment.  Include relevant images.] -->

# Technical overview  

<!--- [Be sure to clearly state prerequisites for this guide.  Reference other documents to provide guidance where possible.  Include any special consideration notes.] -->

# Prerequisites 

<!--- [Provide step-by-step guide (provide console commands or focused screenshots) to installing the components of this solution, assuming the prerequisites are in place.  If it helps clarity, subdivide into sections for each component.] -->

# Installation 

## Rancher Marketplace

For this quick start we will use a [single node Kubernetes (microk8s)](https://rancher.com/docs/rancher/v2.6/en/installation/other-installation-methods/single-node-docker/). 

> For a more generic setup, you may use Rancher UI to deploy the setup. For more options please follow this [link](https://rancher.com/docs/rancher/v2.6/en/installation/). 


**Summary of steps**:

1. Provision a Linux 4 CPU, 16 GB RAM, and 50GB SSD VM with ports `443` and `80` open. Save the VM IP address. For development environments, the VM can be set up using VMWare Workstation Player or VirtualBox with a desired SUSE version running inside the VM.
2. Install [snap](https://snapcraft.io/docs/installing-snap-on-opensuse) on SUSE.
3. Install [Microk8s](https://microk8s.io/docs/getting-started).
4. Enable Microk8s services `dns`, `storage`, `registry` and `ingress`.
   ```bash
   microk8s.enable dns registry ingress storage
   # set alias for microk8s kubectl
   sudo snap alias microk8s.kubectl kubectl
   # Place kube config in root location. This is for demo purposes only
   microk8s.config > ~/.kube/config
   ```
5. Install [Helm](https://helm.sh/docs/intro/install/).
6. In preparation for the next step we will generate a self signed certificate for our example domain `rancher.my.org`.
   ```
   kubectl create ns cattle-system
   openssl req -x509 -nodes -days 365 -newkey rsa:2048 -keyout tls.key -out tls.crt -subj "/CN=rancher.my.org/O=rancher.my.org"
   kubectl create secret tls secret --key tls.key --cert tls.crt -n cattle-system
   ```
7. After installing Microk8s follow [instructions](https://rancher.com/docs/rancher/v2.6/en/installation/install-rancher-on-k8s/) to install Rancher.
8. Add an ingress to get immediate access to the rancher UI. 
```
cat << EOF | kubectl apply -f -
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: rancher
  namespace: cattle-system
  annotations:
    kubernetes.io/ingress.class: public
    nginx.ingress.kubernetes.io/ssl-redirect: "false"
    nginx.ingress.kubernetes.io/proxy-read-timeout: "300"
spec:
  tls:
    - hosts:
        - "rancher.my.org"
      secretName: secret
  rules:
    - host: "rancher.my.org"
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: rancher
                port:
                  number: 80
EOF
```
8. Map the ip of your SUSE VM with domain `rancher.my.org` in `/etc/hosts`.
   ```
   .....
   3.65.27.95 rancher.my.org
   ```
9. Open this URL`https://<VM-IP-ADDRESS-FROM-FIRST-STEP>` in a browser and log in with the username `admin` and the password from the previous step. If you are logging into Rancher for the first time, you'll need to enter just the password, and on the next step, Rancher will ask you to reset your current password.
10. Next you'll see the Rancher home page with a list of existing clusters. By default, the name of the newly created cluster would be `local`. Click on the cluster name to go to the dashboard.
11. From the top-left menu expand `Apps & Marketplace` and click `charts`.
12. Search  and install the nginx-ingress-controller chart. In the option select `NodePort` instead of `Loadbalancer` for the `Service`
13.  Search and install the OpenEBS chart.
14. [OPTIONAL IF USING SQL] To install a quick setup with `MySQl` as the backend you need to either provide the connection parameters to a fresh setup or follow the below instructions for a test setup :

  - Since Rancher UI currently doesn't have a `MySQL` chart. Hence, we will install it manually.
  - Open a kubectl shell from the top right navigationl menue `>_`. 
  - Run `helm repo add bitnami https://charts.bitnami.com/bitnami`
  - Run `helm repo update`
  - Run `kubectl create ns gluu`
  - Pass in a custom password for the database. Here we used `Test1234#`. The admin user will be left as `root`. Notice we are installing in the `gluu` namespace. Run `helm install my-release --set auth.rootPassword=Test1234#,auth.database=jans,global.storageClass=openebs-hostpath bitnami/mysql -n gluu`
  - Once mysql is up and running. Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
  - Click on `Install` on the right side of the window. 
  - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window.
  - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
  - only change `SQL database host uri` to `my-release-mysql.gluu.svc.cluster.local`, `SQL database username` to `root` and `SQL password` to the password you chose when you installed mysql. For us that would be `Test1234#`.
  - Click on the next section labeled `NGINX` and enable all the endpoints.
  - You may also customize the settings for the Flex installation. Specifically `Optional Services` from where you can enable different services.
  - Click on `Install` on the bottom right of the window

15. [OPTIONAL IF USING OPENDJ INSTEAD OF MYSQL]:
  - Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
  - Click on `Install` on the right side of the window. 
  - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window.
  - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
  - Change the `Gluu Persistence backend` to `ldap` and `Enable installation of OpenDJ`.
  - Click on the next section labeled `Volumes`. Change `StorageClass provisioner` to `"openebs.io/local"`, disable `Enable StorageClass volume expansion` and change `StorageClass reclaim policy` to `delete`.
  - You may also customize the settings for the Flex installation. Specifically `Optional Services` from where you can enable different services.
  - Click on `Install` on the bottom right of the window

<!--- [Demonstrate a key functionality (include console commands or focused screenshots).  Be detailed enough for reader to follow the steps.] -->

# Demonstration 

<!--- [Restate the motivation, summarize what was covered, suggest next steps.] -->

# Summary 
