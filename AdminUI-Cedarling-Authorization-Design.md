# Principals (Actors)

These are the kinds of principles we can add to our schema and policy store:

- Admin: full control across all system settings, manage roles and permissions
- Identity Manager: manages user lifecycle (create/update/disable users, set passwords, manage settings for clients, scripts, SCIM, FIDO, SAML)
- Security Auditor: read access to logs, cannot modify critical config
- App Developer: create & manage OAuth clients, redirect URIs, client secrets for App
- Support Agent: Limited access, reset password, unlock accounts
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
  action in ["add", "update", "delete", "view"],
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