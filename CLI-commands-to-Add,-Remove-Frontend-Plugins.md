## Install Plugin

Users can develop frontend plugins for Admin UI. Please refer [Frontend Plugin development document](https://github.com/GluuFederation/gluu-admin-ui/wiki/Gluu-Admin-UI:-Frontend-Plugin-development-document) for details. The newly developed frontend plugin can be installed in Admin UI application using the below command. The plugin should be a zip file. 

```
npm run plugin:install <path_of_the_plugin_zip_on_disk>
```

## Show All Plugins

This command will display all plugins installed on Admin UI application.

```
npm run plugin:showAll
```

## Enable Plugins 

The plugins installed in Admin UI need to be enabled so that they are included when the project is built. We need to pass the names of plugins separated by `_,` delimiter as parameters of this command. On successful execution, it will enable those plugins.

```
npm run plugin:enable services_,auth-server_,schema_,admin
```

## Disable Plugin

The plugins in Admin UI can be disabled so that they are not included when the project is built. We need to pass the names of plugins separated by `_,` delimiter as parameters of this command. On successful execution, it will disable those plugins.

```
npm run plugin:disable services_,auth-server_,schema_,admin
```

## Show all Enabled plugins

This command with show list of the plugins enabled in project.

```
npm run plugin:showEnabled
```