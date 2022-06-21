<!--- [Give the motivation for the guide, its scope, and its intended audience.] -->

## Introduction 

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

## Technical overview

![gluu-flex-arch-diagram](https://user-images.githubusercontent.com/47318409/174594448-305a34dd-fa25-489c-822b-faf61f2b2433.svg)
 
<!--- [Be sure to clearly state prerequisites for this guide.  Reference other documents to provide guidance where possible.  Include any special consideration notes.] -->

## Prerequisites 

<!--- [Provide step-by-step guide (provide console commands or focused screenshots) to installing the components of this solution, assuming the prerequisites are in place.  If it helps clarity, subdivide into sections for each component.] -->

## Installation 

## Rancher Marketplace

For this quick start we will use a [single node Kubernetes install in docker with a self-signed certificate](https://rancher.com/docs/rancher/v2.6/en/installation/other-installation-methods/single-node-docker/). 

> For a more generic setup, you may use Rancher UI to deploy the setup. For more options please follow this [link](https://rancher.com/docs/rancher/v2.6/en/installation/). 


**Summary of steps**:

1. Provision a Linux 4 CPU, 16 GB RAM, and 50GB SSD VM with ports `443` and `80` open. Save the VM IP address. For development environments, the VM can be set up using VMWare Workstation Player or VirtualBox with a desired SUSE version running inside the VM.
2. Install Docker by by following appropriate instructions given in this [link](https://docs.docker.com/engine/install/).
3. After Docker Install, execute the following
    ```bash
    docker run -d --restart=unless-stopped -p 80:80 -p 443:443 --privileged rancher/rancher:latest
    ```
    The final line of the returned text is the `container-id`, which you'll need for the next step.
4. After a few moments, Execute the following command to get the [boostrap password] (https://rancher.com/docs/rancher/v2.6/en/installation/resources/bootstrap-password/#specifying-the-bootstrap-password-in-docker-installs) required for login.
    ```bash
    docker logs  <container-id>  2>&1 | grep "Bootstrap Password:"
    ```
5. Open this URL`https://<VM-IP-ADDRESS-FROM-FIRST-STEP>` in a browser and log in with the username `admin` and the password from the previous step. If you are logging into Rancher for the first time, you'll need to enter just the password, and on the next step, Rancher will ask you to reset your current password.
6. Next you'll see the Rancher home page with a list of existing clusters. By default, the name of the newly created cluster would be `local`. Click on the cluster name to go to the dashboard.
7. From the top-left menu expand `Apps & Marketplace` and click `charts`.
8. Search  and install the nginx-ingress-controller chart. In the option select `NodePort` instead of `Loadbalancer` for the `Service`
9.  Search and install the OpenEBS chart.
10. [OPTIONAL; IF USING SQL] To install a quick setup with `MySQl` as the backend, you need to either provide the connection parameters to a fresh setup or follow the below instructions for a test setup :

    - Since Rancher UI currently doesn't have a `MySQL` chart. Hence, we will install it manually.
    - Open a kubectl shell from the top right navigation menu `>_`. 
    - Run `helm repo add bitnami https://charts.bitnami.com/bitnami`
    - Run `helm repo update`
    - Run `kubectl create ns gluu`
    - Pass in a custom password for the database. Here we used `Test1234#`. The admin user will be left as `root`. Notice we are installing in the `gluu` namespace. Run `helm install my-release --set auth.rootPassword=Test1234#,auth.database=jans bitnami/mysql -n gluu`
    - Once mysql is up and running. Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
    - Click on `Install` on the right side of the window. 
    - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window.
    - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
    - only change `SQL database host uri` to `my-release-mysql.gluu.svc.cluster.local`, `SQL database username` to `root` and `SQL password` to the password you chose when you installed mysql. For us that would be `Test1234#`.
    - Click on the next section labeled `NGINX` and enable all the endpoints.
    - Enable Casa and the Admin UI. Navigate to Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes. 
    - You may also customize the settings for the Flex installation like. Specifically `Optional Services` from where you can enable different services like ClientApi and Jackrabbit.
    - Click on `Install` on the bottom right of the window

11. [OPTIONAL; IF USING OPENDJ]:
    - Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
    - Click on `Install` on the right side of the window. 
    - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window. Note that to install the app into a new namespace enter it's name in the Namespace field and select it.
    - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
    - Change the `Gluu Persistence backend` to `ldap` and `Enable installation of OpenDJ`.
    - Enable Casa and the Admin UI. Navigate to Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes.
    - You may also customize the settings for the Flex installation. Specifically `Optional Services` from where you can enable different services.
    - Click on `Install` on the bottom right of the window

12. NOTE: To enable `Casa` and `Admin Ui` after having deployed the first time, go to the rancher UI -> Apps -> Installed Apps -> gluu -> Click on the 3 dots on the right, Upgrade -> Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes and click Update.

### Connecting to the Setup.

The running deployment and services of different gluu flex components like `casa`, `admin ui`, `scim`, `auth server`, etc can be viewed by navigating through the Rancher UI. Go to workloads and see the running pods, Go under service discovery and checkout the ingresses and services. All should be in a healthy and running state. 

13. In order to access the setup from a browser or another VM, we need to change the ingress class annotation from `kubernetes.io/ingress.class: nginx` to `kubernetes.io/ingress.class: public` E.g For the specific component you want to access publicly in the browser;
    - Navigate to through the rancher UI to `Service Discovery` -> `Ingresses`
    - Choose the name of the ingress for a component that points to a certain target / url e.g `gluu-nginx-ingress-fido2-configuration` for fido 
    - Click on the three dots in the top right corner 
    - Click on `Edit Yaml `
    - On line 6, change the `kubernetes.io/ingress.class` annotation value from `nginx` to `public`
    - Click `Save`.

14. The ip of the SUSE vm need to get mapped inside `/etc/hosts` with the domain chosen for gluu, e. if it's the domain you used in the setup is demoexample.gluu.org, 

    ```3.65.27.95 demoexample.gluu.org```

15. Go to the browser and try accessing some gluu flex endpoints like `https://demoexample.gluu.org/.well-known/fido2-configuration` that we worked with in this example. You should get a similar response like the one below;

```{"version":"1.1","issuer":"https://demoexample.gluu.org","attestation":{"base_path":"https://demoexample.gluu.org/jans-fido2/restv1/attestation","options_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/attestation/options","result_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/attestation/result"},"assertion":{"base_path":"https://demoexample.gluu.org/jans-fido2/restv1/assertion","options_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/assertion/options","result_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/assertion/result"}}```

Kindly note that you can also access those endpoints via curl command. 

16. Even though it's tedious, you can do the same for every ingress of each component that you want to access publicly from the browser. 
