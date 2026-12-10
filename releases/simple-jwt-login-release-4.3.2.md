# New Plugin Release 4.3.2

December 9, 2026 ·

<!-- -->

4 min read

[![Nicu Micle](https://github.com/nicumicle.png)](/releases/authors/nicumicle)

[Nicu Micle](/releases/authors/nicumicle)

Creator of Simple JWT Login

[](https://x.com/nicumicle "X")[](https://github.com/nicumicle "GitHub")

The version `4.3.2` has been released today on [WordPress](https://wordpress.org/plugins/simple-jwt-login).

This release adds the **Security > Permissions** page: per-role rules for getting a JWT, auto-login, password reset, user deletion, personal API keys and OAuth, plus token lifetime and allowed IPs per role. Every rule is off by default.

## New Features[​](#new-features "Direct link to New Features")

### Security > Permissions[​](#security--permissions "Direct link to Security > Permissions")

Each rule card has its own switch, a mode (**Deny selected roles** or **Allow only selected roles**), the roles, picked from a searchable list of the site's roles, and **Block users with no role**. A role that does not exist is refused on save. Refused requests get HTTP `403`:

| Rule                               | Applies to                                                                                                                                                   | Error code |
| ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------ | ---------- |
| Who can get a JWT                  | `/auth`, `/auth/refresh`, two-factor verify, OAuth token endpoint. Registration still succeeds, the response has no `jwt`. JWTs issued earlier keep working. | `134`      |
| Who can use auto-login             | `/autologin`, before a WordPress session is created. With "force login after register", a refused user is registered but not logged in.                      | `135`      |
| Whose password can be reset by API | Changing the password. Sending the code answers like an unknown email, without creating a code.                                                              | `136`      |
| Who can be deleted by API          | `DELETE /users`. Nothing is deleted.                                                                                                                         | `137`      |
| Who can create personal API keys   | `POST /api-keys`. **My API Keys** hides the create form. Existing keys keep working.                                                                         | `138`      |
| Who can log in with OAuth          | Both OAuth flows. For a new user, the role new users get is checked before the user is created.                                                              | `139`      |

See [Permissions](/docs/permissions.md) and [Error Codes](/docs/error-codes.md).

### Token lifetime per role[​](#token-lifetime-per-role "Direct link to Token lifetime per role")

A shorter or longer JWT and refresh token lifetime per role, at most `525600` minutes (one year). A user with several roles gets the shortest one, and a role without a value counts as the global lifetime. See [Token lifetime per role](/docs/permissions.md#token-lifetime-per-role).

### Allowed IPs per role[​](#allowed-ips-per-role "Direct link to Allowed IPs per role")

The client IP must be in the list of every role of the user that has a list. Same format as the other IP lists, with `*` wildcards. Checked on `/auth`, `/auth/refresh`, two-factor verify, OAuth and auto-login, after the password check (error code `140`). See [Allowed IPs per role](/docs/permissions.md#allowed-ips-per-role).

The lifetime and IP cards show a row only for the roles you add, so sites with many roles keep a short settings page.

### `simple_jwt_login_user_can` filter[​](#simple_jwt_login_user_can-filter "Direct link to simple_jwt_login_user_can-filter")

Overrides the role rules. Receives `$allowed`, `$action` and `$user` (a `WP_User`, or `null` for a new OAuth user that is not created yet). Enable it under **Hooks**. See [`simple_jwt_login_user_can`](/docs/hooks.md#simple_jwt_login_user_can).

```
add_filter('simple_jwt_login_user_can', function ($allowed, $action, $user) {

    if ($action === 'delete_user' && $user instanceof WP_User && $user->ID === 1) {

        return false;

    }



    return $allowed;

}, 10, 3);
```

The settings are stored under `permissions.*`. Invalid values report settings errors `24001` to `24004`. AI agents can change them only when **Allow changing roles** is on in [AI Abilities](/docs/integrations/third-party/ai-abilities.md).

## Bug Fixes[​](#bug-fixes "Direct link to Bug Fixes")

* Settings page: a save with more fields than PHP's `max_input_vars` is now refused with an error, instead of resetting the settings PHP dropped to their defaults.
* Allowed IP lists match an IPv6 address in any notation (for example `2001:DB8::1` and `2001:db8:0:0:0:0:0:1`). Before, only the exact text the server reported matched.
* Audit log: a failed `/auth/refresh` is now logged with the user ID when the user is known (from the refresh token or a revoked JWT), instead of always without a user. Unknown or invalid tokens are still logged without a user.

***

If you encounter any issues after updating, please open an [issue](https://github.com/nicumicle/simple-jwt-login/issues) on GitHub.

**Tags:**

* [feature](/releases/tags/feature)
* [bugfix](/releases/tags/bugfix)
