This document defines a Cedar-based fine-grained authorization architecture for the Admin UI. It is modeled on the Gluu AdminUI Cedarling Authorization Design and expands it into a practical implementation plan: schema, roles, resources, policy patterns, evaluation flows, and examples.

# Principals (Actors)

These are the kinds of principles we can add to our schema and policy store:

- Admin: full control across all system settings, manage roles and permissions
- Identity Manager: manages user lifecycle (create/update/disable users, set passwords, manage settings for clients, scripts, SCIM, FIDO, SAML)
- Security Auditor: read access to logs, cannot modify critical config
- Developer: create & manage OAuth clients, redirect URIs, client secrets for App
- Support Staff: Limited access, reset password, unlock accounts
- End User: Standard user who can manage their own credentials

# Resources

- AuthServer (Config)
- User
- OAuthClient
- CustomScripts
- SMTPConfig
- SAMLConfig
- AuditLog
- Scope
- Assests
- ConfigAPI
- Role

# Policies and permissions

## Admin

**Admin can manage Auth server config**

```
permit(
  principal in Role::"Admin",
  action in ["view", "update"],
  resource is AuthServer
);
```

**Admin can manage users**

```
permit(
  principal in Role::"Admin",
  action in ["add", "update", "delete", "view", "lock", "unlock", "reset_password"],
  resource is User
);
```

**Admin can manage OAuth clients**

```
permit(
  principal in Role::"Admin",
  action in ["add", "update", "delete", "view"],
  resource is OAuthClient
);
```

**Admin can manage Custom Scripts**

```
permit(
  principal in Role::"Admin",
  action in ["add", "update", "delete", "view"],
  resource is CustomScripts
);
```

## Identity Manager

**Manager can manage OAuth clients**

```
permit(
  principal in Role::"Manager",
  action in ["add", "update", "delete", "view"],
  resource is OAuthClient
);
```

**Manager can manage Custom Scripts**

```
permit(
  principal in Role::"Manager",
  action in ["add", "update", "delete", "view"],
  resource is CustomScripts
);
```

## Security Auditor

**Auditor can access logs**

```
permit(
  principal in Role::"Auditor",
  action in ["view"],
  resource is AuditLog
);
```

## Developer

**Develoepr can manage OAuth clients**

```
permit(
  principal in Role::"Develoepr",
  action in ["add", "update", "delete", "view"],
  resource is OAuthClient
);
```

## Support Staff

**Support Staff can lock/unlock user**

```
permit(
  principal in Role::"SupportStaff",
  action in ["lock", "unlock"],
  resource is User
);
```

## End User

**End user can manage profile**

```
permit(
  principal in Role::"EndUser",
  action in ["updatePassword", "updateEmail", "updateName"],
  resource is Profile
);
```

# Settings in Admin UI

<img width="2060" height="1295" alt="image" src="https://github.com/user-attachments/assets/bec5465d-f1fd-4ac6-972f-732998fb3348" />

<img width="2068" height="1335" alt="image" src="https://github.com/user-attachments/assets/88f7aa44-3174-4147-a945-0114dcd348b4" />
