# Authentication & admin protection

The admin is a session-based Twig application (firewall `admin`, `form_login`); the API is
stateless (firewall `api`, opaque bearer tokens). See [Installation](Installation.md#3-security)
for the `security.yaml` to copy.

## Admin login

| Method   | Path             | Route                        |
|----------|------------------|------------------------------|
| GET/POST | `/admin/login`   | `gingerminds_core_login`     |
| GET/POST | `/admin/logout`  | `gingerminds_core_logout`    |
| GET      | `/admin/`        | `gingerminds_core_dashboard` |
| GET/POST | `/admin/profile` | `gingerminds_core_profile`   |

The login POST is handled by Symfony's `form_login` authenticator (CSRF enabled), not by a
controller. Compared to the Laravel core `AuthService`:

| Laravel core | Symfony bundle |
|---|---|
| `RateLimiter` 5 attempts per `email\|ip` | firewall `login_throttling` (per username + IP, 5 attempts / 5 minutes; also on the API login) |
| `Auth::attempt(..., $remember)` | `remember_me` (checkbox `_remember_me`) |
| `Origin` check against `auth.authorized_domains` (skipped in `local`) | `AuthorizedDomainListener`, driven by `gingerminds_core.security.authorized_domains` — an empty list disables it (typically in dev) |
| redirect to `route('dashboard')` | `default_target_path` (`gingerminds_core_dashboard` by default) |

Users are loaded by `gingerminds_core.security.user_provider`: roles, permissions and the
contributor are fetch-joined in one query when the session is refreshed, so permission checks
never trigger extra queries.

Override the login page with `templates/bundles/GingermindsCoreBundle/security/login.html.twig`.

## Protecting routes

Protection is declarative, by URL, in `access_control`:

```yaml
access_control:
    - { path: ^/admin/login$, roles: PUBLIC_ACCESS }
    - { path: ^/admin, roles: IS_AUTHENTICATED }
```

This replaces **both** Laravel layers (the `gingerminds-core.auth` middleware and the
`EnsureAdminAreaIsAuthenticated` safety net): any route under the admin prefix is protected,
whether it comes from the bundle, another Gingerminds bundle or the project.

## Protecting API operations

The API has no `access_control` rule: it is open by default and each resource closes what it
needs, operation by operation, with its `security` expression. A token is only required when
the voter denies access to the anonymous user, who then gets a 401 (a 403 once authenticated).
The core resources (users, contributors, roles, permissions) are closed on every operation.

A resource readable without a token, writable only with the permissions: an additional voter
granting `VIEW` (the core `ResourceVoter` denies anonymous users, one voter granting is enough):

```php
/** @extends Voter<string, mixed> */
final class PublicProductVoter extends Voter
{
    protected function supports(string $attribute, mixed $subject): bool
    {
        return ResourceVoter::VIEW === $attribute && ('product' === $subject || $subject instanceof Product);
    }

    protected function voteOnAttribute(string $attribute, mixed $subject, TokenInterface $token, ?Vote $vote = null): bool
    {
        return true;
    }
}
```

An operation without `security` is public. `make:gm:resource --api` secures the 5 operations
with the resource voter, so a generated resource stays closed until a voter opens it.

## API authentication (Sanctum equivalent)

```http
POST /api/login
Content-Type: application/json

{"email": "admin@example.com", "password": "..."}
```

```json
{"token": "gm_4f1c...", "token_type": "Bearer", "expires_at": "2026-11-05T09:30:00+00:00"}
```

Then `Authorization: Bearer gm_4f1c...` on every call. Tokens are random, stored as a SHA-256
hash (`api_tokens` table), expiring after `gingerminds_core.api.token_ttl` (24 hours by
default, `null`: never) and revocable. Each login issues a new token: the expired ones are deleted
by `gingerminds:api-token:purge`, a daily task of the `default` schedule when
`symfony/scheduler` is installed (otherwise, a cron):

```http
POST /api/logout                      # revokes the current token
POST /api/logout {"revoke_all": true} # revokes every token of the user
```

Everything goes through Symfony Security, no hand-made authentication:

| Step | Symfony piece | Bundle service |
|---|---|---|
| `POST /api/login` | custom authenticator (`Passport` + `UserBadge` + `PasswordCredentials`) on the `api_login` firewall | `gingerminds_core.security.api_login_authenticator` |
| token response | `AuthenticationSuccessHandlerInterface` | `gingerminds_core.security.api_login_success_handler` |
| login errors (401 / 422 / 429) | `AuthenticationFailureHandlerInterface` | `gingerminds_core.security.api_login_failure_handler` |
| login throttling | firewall `login_throttling` (429 when exceeded) | `gingerminds_core.security.api_login_rate_limiter`, from `gingerminds_core.api.login_throttling` |
| `Authorization: Bearer` | `access_token` authenticator + `AccessTokenHandlerInterface` | `gingerminds_core.security.api_token_handler` |
| `POST /api/logout` | `Security::logout()` → `LogoutEvent` on the `api` firewall | `gingerminds_core.security.api_token_revocation_listener` |

Not `json_login`: its contract differs from this API (400 on a missing field instead of 422,
untrimmed email). The user checker of the `api_login` firewall (`user_checker`) applies to the
API login, and the password hash is upgraded on login like with `form_login`.

### Hooking into the login / logout

Symfony's security events are the main extension point; they are dispatched on the firewall
(`api_login` for the login, `api` for the logout) and reach any global listener:

```php
#[AsEventListener]
public function onLogin(LoginSuccessEvent $event): void
{
    // $event->getUser(), $event->getResponse() (the token response, replaceable)
}

#[AsEventListener]
public function onLoginFailure(LoginFailureEvent $event): void {}

#[AsEventListener]
public function onLogout(LogoutEvent $event): void {} // $event->setResponse() replaces {"message": ...}
```

Check the firewall (`$event->getFirewallName()`) when the listener must ignore the admin login.
To change only the token payload, use a `LoginResponseEnricherInterface` (below); to change a
whole response, decorate one of the handlers above.

### Rate limit

Every request under the API prefix goes through the `gingerminds_core_api` limiter
(`gingerminds_core.api.rate_limit`, 60 requests / minute by default, sliding window), keyed by
the token's user, or the client IP when anonymous. Responses carry `X-RateLimit-Limit`,
`X-RateLimit-Remaining` and `X-RateLimit-Reset`; past the limit the API answers
`429 {"message": "..."}` (`security.api.too_many_requests`) with `Retry-After`.

An operation or a route uses another limiter, declared as usual under
`framework.rate_limiter` (each limiter counts on its own), or `false` to skip it:

```yaml
# config/packages/rate_limiter.yaml
framework:
    rate_limiter:
        export:
            policy: fixed_window
            limit: 5
            interval: '1 hour'
```

```php
// API Platform operation
new GetCollection(uriTemplate: '/products/export', extraProperties: ['rate_limiter' => 'export']),

// any Symfony route, API or not (e.g. a public contact form)
#[Route('/contact', name: 'contact', defaults: ['_rate_limiter' => 'contact'])]
```

Every error has the same shape, `{"message": "..."}`, translated in the `security` domain
(`translations/security.{fr,en}.yaml`, keys `security.api.*`). Invalid/expired tokens are
answered by `gingerminds_core.security.api_failure_handler` (401 + `WWW-Authenticate`),
declared as `failure_handler` of the `access_token` authenticator (see
[Installation](Installation.md#3-security)). A protected resource requested without any token
is answered by Symfony's own `access_token` entry point: 401, `WWW-Authenticate: Bearer` (no
error code, RFC 6750 §3) and a text/plain body; clients rely on the status and the header. To answer in the client's language, let Symfony
read `Accept-Language`:

```yaml
framework:
    enabled_locales: ['fr', 'en']
    set_locale_from_accept_language: true
```
Issue tokens from your own code with `ApiTokenRepository::createToken($user, 'name', $expiresAt)`.

### Enriching the login response

Implement `Gingerminds\CoreBundle\Security\Api\LoginResponseEnricherInterface` (autoconfigured):

```php
final class SiteLoginEnricher implements LoginResponseEnricherInterface
{
    public function enrich(UserInterface $user, array $data): array
    {
        return [...$data, 'sites' => $this->sites->idsFor($user)];
    }
}
```

## Authorization

Authentication (who) and authorization (what) are separate: see
[User → Roles & permissions](User.md#roles--permissions) for voters and permissions.

## Health check

`/health` is public and outside both firewalls' access control: see
[Configuration](Configuration.md#health-check-route).
