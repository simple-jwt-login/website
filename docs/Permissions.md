---
slug: /permissions/
title: Per-Role Permissions for JWT Login
sidebar_label: Permissions
description: Restrict by WordPress role who can get a JWT, auto-login, reset a password, be deleted, create API keys or log in with OAuth, plus token lifetime and allowed IPs per role.
keywords: [WordPress role restrictions, JWT per role, WordPress REST API permissions, token lifetime per role, allowed IPs per role, simple_jwt_login_user_can]
author: Nicu Micle
author_url: https://github.com/nicumicle
---

Available since version 4.3.2. **Security > Permissions** limits what users can do through the plugin endpoints, based on their WordPress role. Every rule is off by default.

A refused request answers HTTP `403` with an [error code](./Error-Codes.md) from `134` to `140`:

```json
{
  "success": false,
  "data": {
    "message": "This user is not allowed to authenticate.",
    "error_code": 134
  }
}
```

The rules are checked when the action happens. Changing a rule does not revoke JWTs, refresh tokens or API keys issued earlier.

## Role rules

Each action has its own rule card:

| Rule | Endpoints | Refused request | Error code |
|------|-----------|-----------------|------------|
| Who can get a JWT | [`/auth`](./auth/Authentication.md), [`/auth/refresh`](./auth/RefreshToken.md), [two-factor verify](./integrations/ThirdParty/02_TwoFactor.md), OAuth `/oauth/token` | No JWT is issued. [Registration](./Register-User.md) still creates the user, the response has no `jwt`. JWTs issued earlier keep working. | `134` |
| Who can use auto-login | [`/autologin`](./Login-User.md), "force login after register" | No WordPress session is created. A user registered with "force login after register" is created, but not logged in. | `135` |
| Whose password can be reset by API | [`/user/reset_password`](./Reset-Password.md) | Changing the password is refused. Sending the reset code answers like an unknown email and no code is created. | `136` |
| Who can be deleted by API | [`DELETE /users`](./Delete-User.md) | Nothing is deleted. | `137` |
| Who can create personal API keys | [`POST /api-keys`](./API-Keys.md), **My API Keys** page | The key is not created and the create form is hidden. Existing keys keep working. | `138` |
| Who can log in with OAuth | [OAuth](./integrations/OAuth/index.md) login button and `/oauth/token` | For a new user, the role new users get is checked before the user is created, so a refused user is never created. | `139` |

The rule checks the user the action applies to: the user that logs in for **get a JWT**, **auto-login** and **OAuth**, the account being reset or deleted for **reset password** and **delete user**, and the current user for **API keys** (keys are always created for the current user).

Endpoints that do more than one action check every rule involved:

| Flow | Rules checked |
|------|---------------|
| OAuth login button (WordPress session) | Who can log in with OAuth, allowed IPs per role |
| OAuth `/oauth/token` (returns a JWT) | Who can log in with OAuth, who can get a JWT, allowed IPs per role |
| Two-factor verify | Who can get a JWT, allowed IPs per role, and who can log in with OAuth when the challenge started from an OAuth login. The role is checked again, in case it changed since the challenge was sent. |
| [Register](./Register-User.md) | Who can get a JWT (for the `jwt` in the response) and who can use auto-login (for "force login after register"), each with allowed IPs per role. A refusal never fails the registration. |

### Rule settings

| Setting | Description |
|---------|-------------|
| Enable this rule | When off, the other settings of the card are ignored. |
| Mode | **Deny selected roles**: a user with any of the roles is refused. **Allow only selected roles**: only a user with at least one of the roles is allowed. |
| Roles | Search the roles registered on the site, or type a role name and press Enter. Names are matched exactly (case-sensitive). |
| Block users with no role | Users without a role on the site are always refused. On multisite this means no role on this site, even with roles on other sites. |

With no role selected, the rule restricts nobody, in both modes (except users with no role, when **Block users with no role** is on).

A role must exist in WordPress when the settings are saved, otherwise the save is refused with `Role "<name>" does not exist in WordPress.` Role names are at most 64 characters, without leading or trailing spaces, commas, quotes, `< >` or `[ ]`.

:::tip
These rules decide **who** can get a JWT. To limit which REST routes a JWT can call, use [Protect Endpoints](./Protect-Endpoints.md).
:::

## Token lifetime per role

A JWT and refresh token lifetime, in minutes, for each role. Use **Add role** to add a row for a role. Roles without a row, and empty fields, use the global lifetime from [Authentication](./auth/Authentication.md). The maximum is `525600` (one year).

The JWT lifetime applies only to JWTs with the `exp` claim (**Authentication > JWT Payload Configuration**).

A user with several roles gets the shortest lifetime of its roles. A role without a value counts as the global lifetime, so a per-role value longer than the global one applies only to users whose roles all have a longer value.

An empty field, or `0` saved through the settings API, means the global lifetime for that role.

When **Enable lifetimes per role** is off, every user gets the global lifetimes.

:::note
After a key rotation ([`wp jwt key rotate`](./integrations/CLI.md#wp-jwt-key)), the old signing key is kept for the longest JWT lifetime any role can get, so a JWT with a longer per-role lifetime stays valid until it expires.
:::

## Allowed IPs per role

A list of allowed client IPs for each role, in the same format as the other allowed IP fields: comma-separated addresses, IPv6 in any notation, IPv4 with `*` wildcards (`10.0.*.*`). Use **Add role** to add a row for a role. Roles without a row have no limit.

The client IP must be in the list of **every** role of the user that has a list. The global allowed IPs still apply.

Checked on `/auth`, `/auth/refresh`, two-factor verify, OAuth and auto-login, after the password check. A refused request gets error code `140`. On registration, a refused IP only leaves out the `jwt` and skips "force login after register". For a new OAuth user, the roles new users get are checked before the user is created.

When the client IP cannot be read, a user with a role that has a list is refused.

When **Enable allowed IPs per role** is off, the lists are ignored.

## Override with a filter

The [`simple_jwt_login_user_can`](./Hooks.md#simple_jwt_login_user_can) filter runs after the role rules and can allow or refuse any of the six actions. Enable it under **Hooks** first.

```php
add_filter('simple_jwt_login_user_can', function ($allowed, $action, $user) {
    // Refuse JWTs to users flagged as suspended, whatever their role.
    if ($action === 'get_jwt' && $user instanceof WP_User && get_user_meta($user->ID, 'suspended', true)) {
        return false;
    }

    return $allowed;
}, 10, 3);
```

`$action` is `get_jwt`, `autologin`, `reset_password`, `delete_user`, `api_keys` or `oauth`. `$user` is `null` for a new OAuth user that is not created yet.

The filter does not apply to token lifetimes or allowed IPs per role.

## WP-CLI

| Command | Permissions applied |
|---------|---------------------|
| `wp jwt login`, `wp jwt refresh` | Who can get a JWT and allowed IPs per role, like `/auth` and `/auth/refresh`. WP-CLI has no client IP, so a user with a role that has an IP list is refused. |
| `wp jwt api-key create` | Who can create personal API keys, checked for the key owner. |
| `wp jwt generate` | No role rule or IP list (the command is for administrators with shell access). The JWT gets the per-role lifetime, unless `--ttl` is passed. |

See the [WP-CLI commands](./integrations/CLI.md).

## Settings keys

The settings are stored under `permissions.*`:

| Key | Value |
|-----|-------|
| `permissions.<action>.enabled` | `true` / `false` |
| `permissions.<action>.mode` | `deny` (default) or `allow` |
| `permissions.<action>.roles` | list of role names |
| `permissions.<action>.block_no_role` | `true` / `false` |
| `permissions.token_lifetime.enabled` | `true` / `false` |
| `permissions.token_lifetime.roles` | `{"<role>": {"jwt_ttl": 15, "refresh_ttl": 1440}}` |
| `permissions.role_ips.enabled` | `true` / `false` |
| `permissions.role_ips.roles` | `{"<role>": "10.0.0.1, 192.168.*.*"}` |

`<action>` is one of `get_jwt`, `autologin`, `reset_password`, `delete_user`, `api_keys`, `oauth`.

AI agents using [AI Abilities](./integrations/ThirdParty/05_AIAbilities.md) can change these settings only when **Allow changing roles** is on.

### Settings errors

| Code | Cause |
|------|-------|
| `24001` | A role does not exist in WordPress, or its name is empty, longer than 64 characters, has leading or trailing spaces, or contains a comma, quote, `< >` or `[ ]`. |
| `24002` | The mode is not `allow` or `deny`. |
| `24003` | A lifetime is not a whole number of minutes from 1 to 525600. |
| `24004` | An allowed IP list contains an entry that is not an IP address or an IPv4 wildcard. |
