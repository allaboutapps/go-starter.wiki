# Service Restructuring

With the recent update to the project structure, we've organized most of application logic, that was so far done directly in the handlers, to dedicated services. Currently the two important services are:
* `AuthService`: Wraps handling for managing and authenticating users (e.g. `UpdatePassword`, `ResetPassword`, `Login`, ...)
* `LocalService`: Intended to wrap handling that is **only** using services that are tightly coupled to the application like databases or caching layers. If possible always try to structure the service into smaller services according to your needs.

:warning: This might break existing applications that have custom changes to the handlers. The custom changes need to be reflected in the new services.

# Separate package for data/test fixtures

To get more separation between fixtures and other parts like helpers, that data/test fixtures have been moved to separate packages:
* Data fixtures: from `internal/data/` to `internal/data/fixtures`
* Test fixtures: from `internal/test/` to `internal/test/fixtures`

:warning: Existing changes to the fixtures need to be moved to the new location and imports need to be updated