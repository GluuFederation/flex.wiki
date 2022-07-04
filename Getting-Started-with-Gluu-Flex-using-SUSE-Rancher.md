<!--- [Give the motivation for the guide, its scope, and its intended audience.] -->

## Introduction 

Gluu Flex (“Flex”) is a cloud native digital identity platform which enables organisations to authenticate and authorize people and software through the use of open standards like OpenID Connect, OAuth and FIDO. 

It is a downstream commercial distribution of the Linux Foundation Janssen Project software, plus two tools from Gluu: a web administration tool and a self-service web portal.

Rancher’s helm-based deployment approach simplifies the deployment and configuration of Flex, enabling organisations to take advantage of Flex’s modular design to improve their security posture while simultaneously enabling just-in-time auto-scaling.

The key services of Flex include:

- **Jans Auth Server**:  OAuth Authorization Server and OpenID Connect Provider APIs for person and software authentication.
 
- **Jans Fido**: API for enrolment and authentication with physical tokens (USB or Bluetooth), platform authenticators or passkeys.
 
- **Jans SCIM**: API for user management.

- **Jans Config API**: Configures all Janssen.

- **Gluu Casa**: Self-service web portal which enables people to manage their credentials.

- **Gluu Admin UI**: Web admin tool.  

## Scope 

In this Quickstart Guide, we’ll; 
1. Deploy Flex and add some users
2. Enable two-factor authentication
3. Authentication is not useful unless it protects something. So in this Quickstart, we’ll show how to protect the Rancher UI with Flex
4. Finally, we’ll show how to protect content on an Apache web server

## Audience 

This document is intended for DevOps engineers, site reliability engineers (SREs), platform engineers, software engineers, and developers who are responsible for managing and running stateful workloads in Kubernetes clusters. 

<!--- [Provide an overview of the minimum viable architecture with hints or guidance for upscaling to fully-supported, enterprise deployment.  Include relevant images.] -->

## Technical overview

![gluu-flex-arch](https://user-images.githubusercontent.com/47318409/175854297-f6e191a8-41f7-43fd-a906-e2066b39559a.png)

---

![gluu-flex-building-blocks](https://user-images.githubusercontent.com/47318409/175858209-9bb04bff-4943-4a93-8e3e-ff5c6e059a5a.png)

In addition to the core services listed in the Introduction above, the Rancher deployment includes the following components:

- MySQL:
- Nginx:
- Key Rotation:
- Cert Manager:
- Configuration job:
- ConfigMap: 
- Secrets store:
- Persistence job:

<!--- [Be sure to clearly state prerequisites for this guide.  Reference other documents to provide guidance where possible.  Include any special consideration notes.] -->

## Prerequisites 

<!--- [Provide step-by-step guide (provide console commands or focused screenshots) to installing the components of this solution, assuming the prerequisites are in place.  If it helps clarity, subdivide into sections for each component.] -->

- Docker running locally (Linux preferred) 

- Kubernetes cluster with 3 worker nodes

- Sufficient RBAC permissions to deploy and manage applications in the cluster.

- LinuxIO kernel modules on the worker nodes

- Essential tools and CLI utilities installed on your local workstation and are available in your $PATH E.g. Kubectl, helm

- The IP of the SUSE vm need to get mapped inside /etc/hosts with the domain chosen for gluu, E.g. if it's the domain you used in the setup is demoexample.gluu.org

```
3.65.27.95 demoexample.gluu.org
```

## Installation 

**Summary of steps**:

1. Install MYSQL:

    To install a quick setup with `MySQl` as the backend, you need to either provide the connection parameters of a fresh setup or follow the below instructions for a test setup :

    - Since SUSE Rancher currently doesn't have a `MySQL` chart. Hence, we will install it manually.
    - Open a kubectl shell from the top right navigation menu `>_`. 
    - Run 
    ```
    helm repo add bitnami https://charts.bitnami.com/bitnami
    helm repo update
    kubectl create ns gluu
    ```
    - Pass in a custom password for the database. Here we used `Test1234#`. The admin user will be left as `root`. Notice we are installing in the `gluu` namespace. Run 

    ```
    helm install my-release --set auth.rootPassword=Test1234#,auth.database=jans bitnami/mysql -n gluu
    ```

2. Install Gluu Flex:

    - Once mysql is up and running. Head to the `Apps & Marketplace` --> `Charts` and search for `Gluu`
    - Click on `Install` on the right side of the window. 
    - Place `gluu` as the `Namespace` then click on `Next` on the right side of the window.
    - On the `Edit Options` tab which is the first one highlighted click on `Persistence`.
    - only change `SQL database host uri` to `my-release-mysql.gluu.svc.cluster.local`, `SQL database username` to `root` and `SQL password` to the password you chose when you installed mysql. For us that would be `Test1234#`.
    - Click on the next section labeled `NGINX` and enable all the endpoints.
    - Enable Casa and the Admin UI. Navigate to Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes. 
    - You may also customize the settings for the Flex installation like. Specifically `Optional Services` from where you can enable different services like ClientApi and Jackrabbit.
    - Click on `Install` on the bottom right of the window

NOTE: To enable `Casa` and `Admin Ui` after having deployed the first time, go to the SUSE Rancher Dashboard -> Apps -> Installed Apps -> gluu -> Click on the 3 dots on the right, Upgrade -> Optional Services and check the `Enable casa` and `boolean flag to enable admin UI` boxes and click Update.

## Connecting to the Setup

The running deployment and services of different Gluu Flex components like `casa`, `admin ui`, `scim`, `auth server`, etc can be viewed by navigating through the SUSE Rancher. Go to workloads and see the running pods, Go under service discovery and checkout the ingresses and services. All should be in a healthy and running state. 

1. In order to access the setup from a browser or another VM, we need to change the ingress class annotation from `kubernetes.io/ingress.class: nginx` to `kubernetes.io/ingress.class: public` e.g., for the specific component you want to access publicly in the browser;
    - Navigate to through the SUSE Rancher UI to `Service Discovery` -> `Ingresses`
    - Choose the name of the ingress for a component that points to a certain target / url e.g `gluu-nginx-ingress-fido2-configuration` for fido 
    - Click on the three dots in the top right corner 
    - Click on `Edit Yaml `
    - On line 6, change the `kubernetes.io/ingress.class` annotation value from `nginx` to `public`
    - Click `Save`.

2. The ip of the SUSE vm need to get mapped inside `/etc/hosts` with the domain chosen for gluu, e. if it's the domain you used in the setup is demoexample.gluu.org, 

```
3.65.27.95 demoexample.gluu.org
```

## Testing Configuration endpoints

3. Go to the browser and try accessing some Gluu Flex endpoints like `https://demoexample.gluu.org/.well-known/fido2-configuration` that we worked with in this example. You should get a similar response like the one below;

    ```
    {"version":"1.1","issuer":"https://demoexample.gluu.org","attestation":{"base_path":"https://demoexample.gluu.org/jans-fido2/restv1/attestation","options_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/attestation/options","result_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/attestation/result"},"assertion":{"base_path":"https://demoexample.gluu.org/jans-fido2/restv1/assertion","options_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/assertion/options","result_enpoint":"https://demoexample.gluu.org/jans-fido2/restv1/assertion/result"}}
     ```

4. Kindly note that you can also access those endpoints via curl command, E.g.

    ```
    curl -k https://demoexample.gluu.org/.well-known/openid-configuration
    ```

5. You can do the same for every ingress of each component that you want to access publicly from the browser.

## Server Configuration with the Jans-cli.

jans-cli is a Command Line Interface for Gluu Configuration. It also has menu-driven interface that makes it easier to understand how to use Gluu Server through the Interactive Mode.

The cli can be installed either locally or it can also be deployed on a server.

1. Download [jans-cli.pyz](https://github.com/JanssenProject/jans-cli/releases). This package can be built [manually](https://github.com/JanssenProject/jans/tree/main/jans-cli#build-jans-clipyz-manually)

2. Get a client and its associated password (jans role based client). Here, we will use the client id and secret created for the setup. In the SUSE rancher UI, open a kubectl shell from the top right navigation menu `>_` and run the following commands

    ```
    TESTCLIENT=$(kubectl get cm cn -o json -n gluu | grep '"role_based_client_id":' | sed -e 's#.*:\(\)#\1#' | tr -d '"' | tr -d "," | tr -d '[:space:]')
    ```

    ```
    TESTCLIENTSECRET=$(kubectl get secret cn -o json -n gluu | grep '"role_based_client_pw":' | sed -e 's#.*:\(\)#\1#' | tr -d '"' | tr -d "," | tr -d '[:space:]' | base64 -d)
    ```

To see other configmaps and secrets created during the setup, run `kubectl get cm cn -o json -n gluu` and `kubectl get secret cn -o json -n gluu`. What we do above is grep for the 2 `role based client id` and `role based client password` values that we need.

3. In the same open kubectl shell, Print and save the values of the test client and test client secret

    ```
    echo $TESTCLIENT
    ```

    ```
    echo $TESTCLIENTSECRET
    ```

4. To run this step, make sure the fqdn that you used in the setup is reachable. For our case, we'll map the vm IP to the domain (demoexample.gluu.org) in `/etc/hosts`. From where you installed it, run the `jans-cli` and try it out

    ```
    ./config-cli.pyz
    ``` 

    Note that the config values are stored in `$Home/.config/jans-cli.ini`. You can edit that file directly to fill in the values, or you can provide them with the command as shown below.

    ```
    python3 config-cli.pyz --host demoexample.gluu.org --client-id TESTCLIENT_VALUE --client_secret TESTCLIENTSECRET_VALUE
    ```

    You will get a menu with a list from which you can choose any options by selecting its number. For example, number 2, to get Default Authentication Method.

5. Please, follow this [link](https://github.com/JanssenProject/jans/blob/main/docs/user/using-jans-cli) to read the jans-cli docs for a better understanding of the Janssen Command-Line functionalities.

## Testing Admin UI

Login to the Gluu Admin UI. To do this, you’ll have to make an ssh tunnel, because the Admin UI is not Internet facing. 

You should be able to login as user admin. Remember, the password was set during installation.

You should also add another test user for foo via the admin UI, and this user should be used for testing Casa and 2FA. 

## Testing Casa

Although you have not enabled two-factor authentication yet, you should still be able to login to Casa as the admin user. Point your browser to [https://demoexample.gluu.org/casa](https://demoexample.gluu.org)

## Enabling Two Factor Authentication

In this part we are going to enable two standard authentication mechanisms: OTP and FIDO. 

This can be done through the admin UI. The scripts have to be enabled in the AS. Then the OTP and FIDO components have to be enabled in the Casa admin UI. 

After the AS and Casa are enabled, go back to Casa as an end user, and register an OTP device (i.e. Google Authenticator) and a FIDO device. 

## Protecting Rancher with Flex

In this part we are going to configure the Rancher Admin UI to be an OpenID Connect relying party, and route to the Flex server for authentication.

1. Create a client in Flex Admin UI with the correct response type and scopes
2. Configure Rancher to use Gluu Flex for authentication


## Protecting an Apache Website

In this part we are going to use docker to locally configure an apache web server, and then install the mod_auth_openidc module and configure it accordingly.

Using local docker containers, our approach is to spin up two Apache containers, one serving static content (with server-side includes configured so we can display headers and environment information), and one acting as the OpenID Connect authenticating reverse proxy.

#### Create an Application Container

1. Create a project folder named `test` and add the following files;

`app.conf`

```
ServerRoot "/usr/local/apache2"
Listen 80

LoadModule mpm_event_module modules/mod_mpm_event.so
LoadModule authz_core_module modules/mod_authz_core.so
LoadModule include_module modules/mod_include.so
LoadModule filter_module modules/mod_filter.so
LoadModule mime_module modules/mod_mime.so
LoadModule log_config_module modules/mod_log_config.so
LoadModule setenvif_module modules/mod_setenvif.so
LoadModule unixd_module modules/mod_unixd.so
LoadModule dir_module modules/mod_dir.so

User daemon
Group daemon

<Directory />
  AllowOverride none
  Require all denied
</Directory>

DocumentRoot "/usr/local/apache2/htdocs"
<Directory "/usr/local/apache2/htdocs">
  Options Indexes FollowSymLinks Includes
  AllowOverride None
  Require all granted

  SetEnvIf X-Remote-User "(.*)" REMOTE_USER=$0
  SetEnvIf X-Remote-User-Name "(.*)" REMOTE_USER_NAME=$0
  SetEnvIf X-Remote-User-Email "(.*)" REMOTE_USER_EMAIL=$0
</Directory>

DirectoryIndex index.html
<Files ".ht*">
    Require all denied
</Files>

ErrorLog /proc/self/fd/2
LogLevel warn
LogFormat "%h %l %u %t \"%r\" %>s %b \"%{Referer}i\" \"%{User-Agent}i\"" combined
LogFormat "%h %l %u %t \"%r\" %>s %b" common
CustomLog /proc/self/fd/1 common

TypesConfig conf/mime.types
AddType application/x-compress .Z
AddType application/x-gzip .gz .tgz
AddType text/html .shtml
AddOutputFilter INCLUDES .shtml
```

`user.shtml`

```
<html>
<head>
<title>Hello User</title>
</head>
<body>
<p>Hello <!--#echo var=REMOTE_USER_NAME -->!</p>
<p>You authenticated as: <!--#echo var=REMOTE_USER --></p>
<p>Your email address is: <!--#echo var=REMOTE_USER_EMAIL --></p>
<p>Environment:</>
<p><!--#printenv -->!</p>
</body>
</html>
```

`index.html`

```
<html>
<head>
<title>Hello World</title>
</head>
<body>
<p>Hello world!</p>
</body>
</html>
```

2. Start an Apache container serving some static content. This container will play the role of an application being protected by the authenticating reverse proxy.

    ```
    docker run -dit -p 8110:80 \
           -v "$PWD/app.conf":/usr/local/apache2/conf/httpd.conf \
           -v "$PWD/index.html":/usr/local/apache2/htdocs/index.html \
           -v "$PWD/user.shtml":/usr/local/apache2/htdocs/user.shtml \
           --name apache-app httpd:2.4
    ```

Note that we are using a popular pre-built image useful for acting as a reverse proxy for authentication in front of an application. It contains a stripped down Apache with minimal modules, and adds the `mod_auth_openidc` module for performing OpenID Connect authentication.

3. Make a test curl command call to ensure you get back some content

    ```
    curl http://localhost:8110/user.shtml
    ```

#### Create an Authenticating Reverse Proxy Container


