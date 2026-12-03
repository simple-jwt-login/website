# Protect WordPress REST API Endpoints

The Protect Endpoints feature lets you require a valid JWT for any WordPress REST API route. Use it to lock down sensitive data, such as user profiles, private posts, or custom post types, so only authenticated callers can access it, optionally restricted to specific WordPress roles.

When a protected endpoint is called without a valid JWT, the plugin returns a `401` error immediately, before WordPress processes the request:

```
{

  "success": false,

  "data": {

    "message": "You are not authorized to access this endpoint.",

    "error_code": 75

  }

}
```

If a valid JWT is provided but the user doesn't have one of the roles required by a **JWT + Roles** rule, the plugin returns a `403` error instead:

```
{

  "success": false,

  "data": {

    "message": "You do not have the required role to access this endpoint.",

    "error_code": 114

  }

}
```

## Settings[​](#settings "Direct link to Settings")

Configure under **Settings → Simple JWT Login → Protect Endpoints**.

### Protect Endpoints[​](#protect-endpoints "Direct link to Protect Endpoints")

![Protect Endpoints settings](data:image/png;base64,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)

Enable or disable the endpoint protection feature. When disabled, no JWT check is applied to any REST route.

### Endpoint Rules[​](#endpoint-rules "Direct link to Endpoint Rules")

![Endpoint Rules](data:image/png;base64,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)

Define per-endpoint rules. Click **+ Add Endpoint** to add a rule. Rules are evaluated top to bottom - the first matching rule wins.

Since version 4.2.0, rules match the route and HTTP method WordPress actually dispatches. Alternate URLs such as `/index.php/wp-json/...` and method overrides (`?_method=` or `X-HTTP-Method-Override`) can't be used to get around a rule.

Since version 4.2.0, requests to the WordPress batch endpoint (`/batch/v1`) and `_embed` sub-requests are checked too: each sub-request is matched against the rules with its own route and method.

**Each rule has the following fields:**

| Field       | Options                            | Description                                                                                                                                                                                                                                                        |
| ----------- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
| HTTP Method | ALL, GET, POST, PUT, PATCH, DELETE | Which request methods the rule applies to.                                                                                                                                                                                                                         |
| Match type  | Starts with, Exact match           | Whether the path must start with the value or match it exactly.                                                                                                                                                                                                    |
| Endpoint    | text input                         | The REST API path to match (for example, `/wp/v2/users`).                                                                                                                                                                                                          |
| Type        | Public, JWT required, JWT + Roles  | **Public** - always accessible, even with protection enabled by default. **JWT required** - a valid JWT is required, for any authenticated user. **JWT + Roles** - a valid JWT is required *and* the user must have at least one of the specified WordPress roles. |
| Roles       | comma-separated list               | Only shown when Type is **JWT + Roles**. WordPress roles allowed to access the endpoint (for example, `administrator, editor`).                                                                                                                                    |

### Default Action[​](#default-action "Direct link to Default Action")

![Default Action](data:image/png;base64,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)

Controls what happens to any endpoint that doesn't match any of the preceding rules:

| Option                                                                | Behavior                                                                                                              |
| --------------------------------------------------------------------- | --------------------------------------------------------------------------------------------------------------------- |
| **Allow access - protect only the endpoints listed above**            | All REST routes are public by default. Only endpoints matching a **JWT required** or **JWT + Roles** rule need a JWT. |
| **Require a valid JWT - keep only the endpoints listed above public** | All REST routes require a JWT by default. Only endpoints matching a **Public** rule stay public.                      |

### REST API index[​](#rest-api-index "Direct link to REST API index")

Since version 4.3.1, the REST API index (`/wp-json/`, the discovery endpoint that lists the available routes) is not blocked unless a rule targets it, also when the **Default Action** is **Require a valid JWT**.

To keep the index protected, add an endpoint rule for `/wp-json/` with Type **JWT required** or **JWT + Roles**. This rule matches the index only, never the other routes.

***

## Example Configurations[​](#example-configurations "Direct link to Example Configurations")

#### Example 1[​](#example-1 "Direct link to Example 1")

Assume you add a rule for `/wp/v2/users` with `ALL` and `Exact Match`.

The rule applies to these URLs:

* `http://yoursite.com/?rest_route=/wp/v2/users`
* `http://yoursite.com/wp-json/wp/v2/users`

#### Example 2[​](#example-2 "Direct link to Example 2")

Assume you add a rule for `/wp/v2/users` with `GET` and `Starts With`.

The rule applies to these URLs when called with `GET` only:

* `http://yoursite.com/?rest_route=/wp/v2/users`
* `http://yoursite.com/?rest_route=/wp/v2/users/1`
* `http://yoursite.com/wp-json/wp/v2/users`
* `http://yoursite.com/wp-json/wp/v2/users/1`
* `http://yoursite.com/wp-json/wp/v2/users/{any_other_path}`

#### Example 3[​](#example-3 "Direct link to Example 3")

Assume you add a rule for `/wp/v2` with `ALL`, `Starts With` and Type `JWT required`, and set the **Default Action** to `Allow access - protect only the endpoints listed above`.

This way, all the endpoints under `/wp/v2*` are protected and accessible only with a JWT.

For example, all these endpoints are protected:

* `/wp/v2/users`
* `/wp/v2/posts`
* `/wp/v2/comments`

#### Example 4[​](#example-4 "Direct link to Example 4")

Assume you add a rule for `/wp/v2/users` with `ALL`, `Starts With` and Type `JWT + Roles`, with Roles set to `administrator, editor`.

Only users with a valid JWT *and* the `administrator` or `editor` role can access `/wp/v2/users` and its sub-paths. Any other authenticated or anonymous request receives the "You do not have the required role to access this endpoint." error.

## Logged-in Users and API Keys[​](#logged-in-users-and-api-keys "Direct link to Logged-in Users and API Keys")

Since version 4.1.0, requests from users already logged in to WordPress (cookie + nonce authentication, as used by the block editor and other plugins) and requests authenticated with an [API key](/docs/api-keys.md) don't need a JWT to pass a **JWT required** rule.

**JWT + Roles** rules still apply to them: the logged-in user, or the API key's owner, must have one of the listed roles. Otherwise the request is rejected the same way as a JWT request with the wrong role.

## How to Pass the JWT[​](#how-to-pass-the-jwt "Direct link to How to Pass the JWT")

The JWT can be provided in multiple ways, depending on the options set in the plugin’s General settings:

* Header
* Request URI
* Request Body
* Session
* Cookie

Since version 4.1.1, header, cookie and session JWTs are ignored on requests from other sites unless their origin is listed in the CORS **Allow origin** setting. See [Cross-site requests](/docs/configuration.md#cross-site-requests).

### Examples[​](#examples "Direct link to Examples")

#### Sending JWT in header[​](#sending-jwt-in-header "Direct link to Sending JWT in header")

```
curl -X POST "http://localhost/wp-json/wp/v2/users" \

  -H "Authorization: Bearer YOUR_JWT"
```

#### Sending JWT as query parameter[​](#sending-jwt-as-query-parameter "Direct link to Sending JWT as query parameter")

```
curl -X POST "http://localhost/wp-json/wp/v2/users?jwt=YOUR_JWT"
```

#### Sending JWT using `rest_route`[​](#sending-jwt-using-rest_route "Direct link to sending-jwt-using-rest_route")

```
curl -X POST "http://localhost/?rest_route=/wp/v2/users&jwt=YOUR_JWT"
```

#### Sending JWT in request body[​](#sending-jwt-in-request-body "Direct link to Sending JWT in request body")

```
curl -X POST "http://localhost/wp-json/wp/v2/users" \

  -H "Content-type: application/json" \

  -d '{"JWT":"YOUR_JWT"}'
```
