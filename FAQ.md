# Frequently Asked Questions

- [Frequently Asked Questions](#frequently-asked-questions)
  - [Why does this project exist?](#why-does-this-project-exist)
  - [Why should I use this?](#why-should-i-use-this)
  - [How does our dev workflow work?](#how-does-our-dev-workflow-work)
    - [1. API specification (_Swagger-First_)](#1-api-specification-swagger-first)
    - [2. ERM specification and migrations (_SQL-First_)](#2-erm-specification-and-migrations-sql-first)
    - [3. Types and models](#3-types-and-models)
    - [4. Implement handlers / TDD](#4-implement-handlers--tdd)
  - [General dependencies](#general-dependencies)
  - [How does our VSCode setup work?](#how-does-our-vscode-setup-work)
  - [I don't understand the projects' directory layout!](#i-dont-understand-the-projects-directory-layout)
  - [Your `Makefile` is massive, I don't understand.](#your-makefile-is-massive-i-dont-understand)
  - [Which `ENV` variables are possible?](#which-env-variables-are-possible)
  - [How can I write Swagger v2 schemas?](#how-can-i-write-swagger-v2-schemas)
  - [How can I see request/response headers / payload / query for my debugging purposes?](#how-can-i-see-requestresponse-headers--payload--query-for-my-debugging-purposes)
  - [How do I install additional go modules?](#how-do-i-install-additional-go-modules)
  - [I want to install an additional go module, that I use as CLI and lib.](#i-want-to-install-an-additional-go-module-that-i-use-as-cli-and-lib)
  - [I want to install an additional system level or CLI-only dependency.](#i-want-to-install-an-additional-system-level-or-cli-only-dependency)
  - [I want to add an additional VSCode extension / default setting to the devContainer.](#i-want-to-add-an-additional-vscode-extension--default-setting-to-the-devcontainer)
  - [OAuth2 JSON payloads are `snack_case`, other payloads use `camelCase`?](#oauth2-json-payloads-are-snack_case-other-payloads-use-camelcase)
  - [`goswagger` generated types/validations use pointers everywhere, shouldn't we avoid that?](#goswagger-generated-typesvalidations-use-pointers-everywhere-shouldnt-we-avoid-that)
  - [My final image fails with `\"CMD\": executable file not found in $PATH"` or file not found?](#my-final-image-fails-with-cmd-executable-file-not-found-in-path-or-file-not-found)
  - [`404` Not found. But I've implemented that handler/route?!](#404-not-found-but-ive-implemented-that-handlerroute)
  - [Why can't I use a PostgreSQL `boolean DEFAULT true`?](#why-cant-i-use-a-postgresql-boolean-default-true)
  - [WTF is IntegreSQL, have you forked PostgreSQL?](#wtf-is-integresql-have-you-forked-postgresql)
  - [Most tests use `WithTestServer`, whats that?](#most-tests-use-withtestserver-whats-that)
  - [How do I get the current environment?](#how-do-i-get-the-current-environment)
  - [Windows/MacOS: `make test` fails with no error but `go test ./...` works just fine?](#windowsmacos-make-test-fails-with-no-error-but-go-test--works-just-fine)

## Why does this project exist?

Projects at allaboutapps typically start on a greenfield, meaning we use this project as a template for our new projects and potentially also remove/adapt certain base functionalities of it.

If we encounter new useful things while working on these projects and identify them as an often encountered requirement, we back-port this functionality into this [go-starter](https://github.com/allaboutapps/go-starter) project.

Of course, we cannot provide an official guarantee, that we will maintain this OSS project forever (*best effort* as part of customer project maintenances) and that all decisions that we are going to make for this project going forward are in your interest, **but** we have a strong dedicated team working with this stack in-house day-by-day as part of customer projects (and coming up with ideas to improve it) and it's our very interest to be as transparent and free (as in [MIT License](https://github.com/allaboutapps/go-starter/blob/master/LICENSE)) as possible, so you can customize a fork of this project to your likings.  

## Why should I use this?

We at [all about apps](https://allaboutapps.at/) previously build most backend services with [Node.js](https://nodejs.org/en/). We even built and open-sourced our own [aaa-backend-stack](https://github.com/allaboutapps/aaa-backend-stack) which we still maintain for our customer projects running in production since up to 6 years.

When it comes to building monolithic services (and that's still our typical approach - you don't use a microservice architecture until you really need it), you are in a bad position if you need to rely on a system that does not have preemptive scheduling baked in at the language level. Just imagine any CPU-intensive business-logic that is blocking or being async forgetting to `yield`. 

Well, since Go 1.14, [you have preemptive green threads](https://medium.com/a-journey-with-go/go-asynchronous-preemption-b5194227371c) with any goroutine by default. For further information about concurrency models see this awesome article: [Cooperative vs. Preemptive: a quest to maximize concurrency power](https://medium.com/traveloka-engineering/cooperative-vs-preemptive-a-quest-to-maximize-concurrency-power-3b10c5a920fe). Simply put, the concurrency story of Go is really strong, thus the language is a *perfect fit* for our typical applications we build at [all about apps](https://allaboutapps.at/).

When it comes to web application frameworks, Go is still pretty fragmented, no full-blown web application framework (like Django, Sprint Boot, Nest.js, Rails) is stable enough in our opinion. As we have a pretty good understanding about this domain, due to our all of our previous projects including problems we encountered there, we thus set out to build our stack from scratch with Go. Some key facts that were of uttermost importance for us:
* Don't to introduce too many dependencies: Anything within Go's [`Standard Library`](https://golang.org/pkg/) is preferred to use.  
* *SQL-first*: Stay as close to SQL as possible (while still having good proper ORM) and allow us the use all features of PostgreSQL (our preferred relational database).
* *Swagger-first*: Stay as close to OpenAPI v2/v3 as possible. We want to write these by hand and don't autogenerate it. Instead, this specification should be the single-source-of-truth to autogenerate the server (struct and validation) and clients that consume it. 
* Fast parallel integration tests with isolated PostgreSQL databases: We thus ported our previous test-strategy to [IntegreSQL](https://github.com/allaboutapps/integresql) and integrated this project with it.
* RESTful JSON APIs: We typically write very specialized services, that are integrated native mobile Apps (Swift/Kotlin) and SPAs (TypeScript). We won't add GraphQL to this stack (as it simply does not fit our requirements) and only add gRPC, Websockets, SOAP, etc. integrations when we explicitly need them in customer projects, never in this template.
* All dev workflows should be as easy and fast as possible: go's compiler is insanely fast, any other build and test related tasks should be as optimized as possible. We thus tweaked our [`Makefile`](https://github.com/allaboutapps/go-starter/blob/master/Makefile) as best as we could.
* Every dev should be able to quickly get the an IDE without any manual setup: As we use the [VSCode's devContainers](https://code.visualstudio.com/docs/remote/containers) feature, we get this feature for free.
* The dev environment should resemble production as close as possible: Using docker-compose and solely working with docker containers in our local dev environment, we are as close as it gets without having to setup a local Kubernetes cluster.
* Check syntax, formatting and linting: Go provides great tools for auto-formatting src-files and linting ([golangci-lint](https://github.com/golangci/golangci-lint)). We don't stop here, we also want those syntax checks for `*.sql` files and enforce a consistent style over *any* structured content in our project.

We think this turned out pretty well and as of 2020-08 have several services based upon go-starter running in production in our Kubernetes clusters. Please just give it a try and see if it fits your usecase.

## How does our dev workflow work?

After forking this project, starting docker-compose (`./docker-helper --up`) and setting the module-name (`make init-module-name`), you are ready to start.

We typically had an initial specification phase prior to starting a new project. Meaning, we have a rough understanding about the general requirements, user stories and required database structure (ERM).

### 1. API specification (_Swagger-First_)

We then set out to specify design the initial API with Swagger by well writing plain Swagger v2 YAML directly. See [`/api`](https://github.com/allaboutapps/go-starter/tree/master/api). As we run within a VSCode devContainer, certain extensions and code-completion help us to design the request/response models/payloads (see [`/api/definitions`](https://github.com/allaboutapps/go-starter/tree/master/api/definitions)) and the actual endpoints (see [`/api/paths`](https://github.com/allaboutapps/go-starter/tree/master/api/paths)). We use the SwaggerUI available at [http://localhost:8081](http://localhost:8081) to get an better overview of what we are attempting to build.

### 2. ERM specification and migrations (_SQL-First_)

There exist various tools to help you design an ERM ([entity-relationship model](https://en.wikipedia.org/wiki/Entity%E2%80%93relationship_model)), we typically just use [Lucidchart](https://app.lucidchart.com/). Please refer to the [PostgreSQL Wiki](https://wiki.postgresql.org/wiki/Design_Tools) for other tools.

Anyhow in the end we require you to specify all database related operation regarding the structure in plain SQL migrations. See [`/migrations`](https://github.com/allaboutapps/go-starter/tree/master/migrations).

### 3. Types and models

With your API-spec as Swagger v2 YAML files under `/api` and your PostgreSQL database as SQL files under `/migrations`, you now need to run `make`. This triggers various sub-targets including e.g. go compilation and linting, but most importantly for us it:
* runs [`goswagger`](https://goswagger.io/) via `make swagger` to mix all definitions and paths to a single schema, flattens it into a hostable `/api/swagger.yml`, and finally validates and generates Go `structs` and `validation` methods into [`/internal/types`](https://github.com/allaboutapps/go-starter/tree/master/internal/types).
* runs SQL validation, formatting and introspection via `make sql-generate` to finally generate a tailor-made ORM powered by [SQLBoiler](https://github.com/volatiletech/sqlboiler) available at [`/internal/models`](https://github.com/allaboutapps/go-starter/tree/master/internal/models).

We call this our **Swagger-First & SQL-First** philosophy.

### 4. Implement handlers / TDD

You then continue to implement the business logic (the `x` in `generated database ORM <-> x <-> generated RESTful JSON API types and validations`) in Go by relying on the already those generated files. Typically you will implement and test API RESTful JSON handlers (see [`/internal/api/handlers`](https://github.com/allaboutapps/go-starter/tree/master/internal/api/handlers) that confirm to the API spec and are properly tested. 

Note that the [`/internal/api/handlers/handlers.go`](https://github.com/allaboutapps/go-starter/blob/master/internal/api/handlers/handlers.go) file to attach those actual implemented routes to our server is also autogenerated and part of a `make`.

In general we favor integration tests (see any test file utilizing the `WithTestServer` helper) over unit tests. Execute them by running `make test` or if you are lazy, just issue `make all` to reinitialize, install deps, generate, build, lint, test the whole service.

## General dependencies

Of course, it's not possible for us to build a project like this, without reusing certain functionalities from other great projects. So here are those, that we think to have a big impact on this project:

* [VSCode](https://code.visualstudio.com/)
  - We evaluated pretty must all available possibilities for IDEs with Go. The thing that sets VSCode apart is its [DevContainers](https://code.visualstudio.com/docs/remote/containers) functionality. We rely on this feature, as we want you to work in very same environment as our CI operates (build and test) and as to be close as possible to the final production docker container. Furthermore it's very nice that the same dev-environment we use, is available to everyone else and easy to setup.
  - The official go language server [gopls](https://github.com/golang/tools/blob/master/gopls/doc/user.md) is now a first-class citizen in VSCode, its VSCode extension [vscode-go](https://marketplace.visualstudio.com/items?itemName=golang.Go) is now also directly maintained by Google.
* [SQLBoiler](https://github.com/volatiletech/sqlboiler)
  - SQLBoiler is a tool to generate a Go ORM tailored to your database schema.
  - Please check out the [Getting Started videos on YouTube](https://github.com/volatiletech/sqlboiler#videos) to get an idea why this ORM is awesome.
* [goswagger](https://github.com/go-swagger/go-swagger)
  - A golang implementation of Swagger 2.0 (aka OpenAPI 2.0): it knows how to serialize and deserialize swagger specifications.
  - With our previous Node.js-based stack [aaa-backend-stack](https://github.com/allaboutapps/aaa-backend-stack) we made the mistake to generate a Swagger-Spec from the actual implementation (though an middleware). It should be vice-versa, we want to generate the types and payload validations from our hand-made Swagger spec (*Swagger-first*).
* [allaboutapps/integresql](https://github.com/allaboutapps/integresql)
  - IntegreSQL manages isolated PostgreSQL databases for your integration tests.
  - Disclaimer, we are the authors. Previously we baked our PostgreSQL testing strategy into our language specific test runner. It did not even work with parallel tests. This changed, we use this utility service to have real PostgreSQL databases while testing that are isolated from each other but still fast and won't be a bottleneck.
* [echo](https://github.com/labstack/echo)
  - High performance, minimalist Go web framework
  - Well it's fast as hell and comes with very minimal abstractions. It's not leaking into the whole application service and a joy to use for our engineers.
* [sql-migrate](https://github.com/rubenv/sql-migrate)
  - SQL schema migration tool for Go.
  - Well our migrations should be plain SQL (*SQL-first*), auto-wrapped by a transaction. This CLI tool provides everything we need and its migrations-handling is easy to integrate into our testing workflows and final deployment jobs.
* [cobra](https://github.com/spf13/cobra)
  - Cobra is both a library for creating powerful modern CLI applications as well as a program to generate applications and command files.
  - We typically have some scripts in our services that may be manually executed. These should be first-class citizens and compiled into our main-application.

A detailed overview can be found if you skim our [go.mod](https://github.com/allaboutapps/go-starter/blob/master/go.mod), our [Dockerfile](https://github.com/allaboutapps/go-starter/blob/master/Dockerfile) and our [docker-compose.yml](https://github.com/allaboutapps/go-starter/blob/master/docker-compose.yml).

## How does our VSCode setup work?

> The Visual Studio Code Remote - Containers extension lets you use a Docker container as a full-featured development environment. It allows you to open any folder inside (or mounted into) a container and take advantage of Visual Studio Code's full feature set.
Source: [Developing inside a Container](https://code.visualstudio.com/docs/remote/containers)

After installing this extension you only need to make sure an up-to-date version of [Docker](https://docs.docker.com/install/) is running. Open this project as workspace and hit `Remote-Containers: Reopen in Container` after typing CMD+SHIFT+P or click on the yellow button (bottom-left corner).

![vscode devcontainer](https://public.allaboutapps.at/go-starter-wiki/vscode-devcontainers.png)

When you are then finally inside the container, you should be automatically asked to install all VSCode go tool into the container (will only be required after container rebuilds, extension installs are cached). If you are not asked, open the command palette (`CMD+SHIFT+P`) and choose `Go: Install/Update Tools`.

![vscode devcontainer](https://public.allaboutapps.at/go-starter-wiki/vscode-devcontainers_02.png)

Select all tools.

![vscode devcontainer](https://public.allaboutapps.at/go-starter-wiki/vscode-devcontainers_03.png)

To check if everything works, we may run a specific test directly out of VSCode or use the debugging utils (set a breakpoint).

![vscode devcontainer](https://public.allaboutapps.at/go-starter-wiki/vscode-devcontainers_04.png)

If you open a terminal inside VSCode, you are also automatically attached to the docker container.

![vscode devcontainer](https://public.allaboutapps.at/go-starter-wiki/vscode-devcontainers_05.png)

## I don't understand the projects' directory layout!

I should be a pretty default layout of a go project as we are based upon [golang-standards/project-layout](https://github.com/golang-standards/project-layout).

If you are unsure why a certain folder exists, there are also additional `README.md`s in the projects' subfolders:
* [`/api`](https://github.com/allaboutapps/go-starter/tree/master/api)
* [`/assets`](https://github.com/allaboutapps/go-starter/tree/master/assets)
* [`/cmd`](https://github.com/allaboutapps/go-starter/tree/master/cmd)
* [`/docs`](https://github.com/allaboutapps/go-starter/tree/master/docs)
* [`/internal`](https://github.com/allaboutapps/go-starter/tree/master/internal)
* [`/migrations`](https://github.com/allaboutapps/go-starter/tree/master/migrations)
* [`/scripts`](https://github.com/allaboutapps/go-starter/tree/master/scripts)
* [`/web`](https://github.com/allaboutapps/go-starter/tree/master/web)

## Your `Makefile` is massive, I don't understand.

Please run `make help` to get an overview of all available make targets. This should print something like the following (as of 2020-08-13).

```bash
make help
usage: make <target>
note: targets flagged with '(opt)' are *internal* and executed as part of another target.

all                                      Runs (pretty much) all targets: make clean, init, build, info and test.
build                                    Default make target: make build-pre, go-format, go-build and lint.
build-pre                                (opt) Runs prebuild related targets (sql, swagger, go-generate).
check-gen-dirs                           (opt) Ensures internal/models|types only hold generated files.
check-handlers                           (opt) Checks if implemented handlers match their spec (path).
clean                                    (opt) Cleans tmp and api/tmp folder.
get-module-name                          (opt) Prints current go module-name (pipeable).
go-build                                 (opt) Runs go build.
go-format                                (opt) Runs go format.
go-generate                              (opt) Generates the internal/api/handlers/handlers.go binding.
go-lint                                  (opt) Runs golangci-lint.
go-test-by-name                          (opt) Run tests, output by testname.
go-test-by-pkg                           (opt) Run tests, output by package.
go-test-print-coverage                   (opt) Print overall test coverage (must be done after running tests).
go-test-print-slowest                    (opt) Print slowest running tests (must be done after running tests).
help                                     Show this help.
info-module-name                         (opt) Prints current go module-name.
info                                     Prints database spec, implemented vs. speced handlers, go module-name and current go version.
init                                     Runs make modules, tools and tidy.
lint                                     (opt) Lints and checks handler paths match swagger spec.
modules                                  (opt) Cache packages as specified in go.mod.
set-module-name                          Wizard to set a new go module-name.
sql-boiler                               (opt) Runs sql-boiler introspects the spec db to generate internal/models/*.go.
sql-check-and-generate                   (opt) Runs make sql-check-structure and sql-boiler.
sql-check-files                          (opt) Check syntax and unneccessary use of NULL keyword.
sql-check-migrations-unnecessary-null    (opt) Checks migrations/*.sql for unneccessary use of NULL keywords.
sql-check-structure-default-zero-values  (opt) Ensures spec database objects default values match go zero values.
sql-check-structure-fk-missing-index     (opt) Ensures spec database objects have FK-indices set.
sql-check-structure                      (opt) Runs make sql-check-structure-*.
sql-check-syntax                         (opt) Checks syntax of all *.sql files.
sql-drop-all                             Wizard to drop ALL databases: spec, development and tracked by integresql.
sql-format                               (opt) Formats all *.sql files.
sql-generate                             (opt) Runs all sql related formats/checks and finally generates internal/models/*.go.
sql-reset                                Wizard to drop and create our development database.
sql-spec-migrate                         (opt) Applies migrations/*.sql to our spec database.
sql-spec-reset                           (opt) Drop and creates our spec database.
swagger-concat                           (opt) Regenerates api/swagger.yml based on api/paths/*.
swagger                                  (opt) Runs make swagger-concat and swagger-server.
swagger-server                           (opt) Regenerates internal/types based on api/swagger.yml.
test-by-name                             Run tests, output by testname, print coverage.
test                                     Run tests, output by package, print coverage.
tidy                                     (opt) Tidy our go.sum file.
tools                                    (opt) Install packages as specified in tools.go.
```

Unless you are debugging this `Makefile`, you won't need any command flagged as `(sub)`, as it's already executed by a more general make target like: `make`, `make all`, `make test`, `make test-by-name`, `make init`, ...

## Which `ENV` variables are possible?

Have a look at [`DefaultServiceConfigFromEnv()`](https://github.com/allaboutapps/go-starter/blob/master/internal/config/server_config.go#L66) to get an overview of available environment variables and how these are further used throughout the codebase.

Note that configuration through `ENV_VARS` is *intentionally* our sole mechanism to configure applications. We don't intend to add additional means (e.g. [viper](https://github.com/spf13/viper)), it should stay as simple as possible.

## How can I write Swagger v2 schemas?

Anything in the [official spec](https://swagger.io/specification/v2/) is supported. Specifically have a look at the YAML examples in [Basic Structure](https://swagger.io/docs/specification/2-0/basic-structure/) and [Paths and Operations](https://swagger.io/docs/specification/2-0/paths-and-operations/). Just ensure you are still using v2 syntax ([go-swagger](https://github.com/go-swagger/go-swagger) does not support Swagger/OpenAPI v3). 

## How can I see request/response headers / payload / query for my debugging purposes?

See [here](https://github.com/allaboutapps/go-starter/blob/master/internal/config/server_config.go#L122), all these related environment variables default to the boolean `false`: `SERVER_LOGGER_LOG_REQUEST_BODY`, `SERVER_LOGGER_LOG_REQUEST_HEADER`, `SERVER_LOGGER_LOG_REQUEST_QUERY`, `SERVER_LOGGER_LOG_RESPONSE_BODY`, `SERVER_LOGGER_LOG_RESPONSE_HEADER`.

Testing: Run your tests with the verbose flag `-v` on (e.g. `SERVER_LOGGER_LOG_RESPONSE_BODY=true go test ./... -v -race -count=1`). Note that the `-v` flag is always activated when running in VSCode, thus, it's pretty common to interactively set the env in your container and trigger the respective test from VSCode and inspect the log output directly in its console.

Running: `SERVER_LOGGER_LOG_RESPONSE_BODY=true app server`.

## How do I install additional go modules?

See [Package Management With Go Modules: The Pragmatic Guide](https://medium.com/@adiach3nko/package-management-with-go-modules-the-pragmatic-guide-c831b4eaaf31).

Typically you don't need to explicitly install any go module by `go get`, just *use it by importing* it in a *.go file.
Be aware that any installed modules that are *not used* within your project will be automatically wiped by `go mod tidy`, which is executed as part of our make pipelines (as part of `make init`, `make all` and `make tools`).

## I want to install an additional go module, that I use as CLI and lib.

We provide the [`/tools.go`](https://github.com/allaboutapps/go-starter/blob/master/tools.go) file for this purpose. As unused modules are automatically removed from the `go.mod` by `go mod tidy` you also need to import CLI-only tools *somewhere*. 

## I want to install an additional system level or CLI-only dependency.

Look for `apt-get` installs in our [Dockerfile](https://github.com/allaboutapps/go-starter/blob/master/Dockerfile#L35) (especially any installs between `-- START MANDADORY --` and `-- END MANDADORY --`. Other CLI-only that are only required for development (mostly tooling related) are installed by `wget/curl` also in this [Dockerfile](https://github.com/allaboutapps/go-starter/blob/master/Dockerfile#L72) (e.g. [`pgFormatter`](https://github.com/darold/pgFormatter/releases), [`gotestsum`](https://github.com/gotestyourself/gotestsum/releases), [`golangci-lint`](https://github.com/golangci/golangci-lint/releases), [`goswagger`](https://github.com/go-swagger/go-swagger/releases)).

## I want to add an additional VSCode extension / default setting to the devContainer.

Refer to the [`/.devcontainer/devcontainer.json`](https://github.com/allaboutapps/go-starter/blob/master/.devcontainer/devcontainer.json#L72) configuration. After changing this file, you need to rebuild the image you run on (and reattach to the docker container). Either to this by executing `./docker-helper.sh --rebuild` or by using VSCodes containers features.

Typically you should not change the [`/.vscode/extensions`](https://github.com/allaboutapps/go-starter/blob/master/.vscode/extensions.json) file, as these are only extension recommendations for your **hosts'** VSCode installation.

## OAuth2 JSON payloads are `snack_case`, other payloads use `camelCase`?

TL;DR: We prefer `camelCase` for all payloads except OAuth2, where these payloads are standardized. 

See:
* [Google JSON Style Guide](https://google.github.io/styleguide/jsoncstyleguide.xml?showone=Property_Name_Format#Property_Name_Format)
* [Should I use camelCase for OAuth2](https://stackoverflow.com/questions/57831533/should-i-use-camelcase-for-oauth2)

## `goswagger` generated types/validations use pointers everywhere, shouldn't we avoid that?

Please still only use pointers where appropriate and if you really need them. 

The following is goswagger specific:

`Required` strings without a set `minLength` are represented as a pointer, as otherwise it would be impossible to distinguish `""` and `nil` (not supplied) values. Go has [zero values](https://tour.golang.org/basics/12).

Here are the rules in goswagger that turn something into a pointer:

* structs
* `x-nullable`, `x-isnullable`: explicit override to accept null values (otherwise not accepted by Swagger)
* required property
* extending with `allOf` a schema with another schema with just `x-nullable` (or other extensions, but no new properties) turns the schema into a pointer

Primitive types (number, bool and string) are turned into pointers whenever we need to validate valid zero values vs unset (i.e. the zero value is explicitly checked against validation)

See:
* [When to use pointers in Go?](https://medium.com/@meeusdylan/when-to-use-pointers-in-go-44c15fe04eac)
* [Goswagger Nullability](https://goswagger.io/use/models/schemas.html#nullability)
* [Goswagger Issue 1188](https://github.com/go-swagger/go-swagger/issues/1188#issuecomment-436818934)

## My final image fails with `\"CMD\": executable file not found in $PATH"` or file not found?

We use a [multi-staged Dockerfile](https://github.com/allaboutapps/go-starter/blob/master/Dockerfile). The final stage (called `app`) is a barebones minimal Debian image with all compiled executables and assets.

Typically you either:
* Forgot to also install the apt-get dependencies in the final stage - search for `-- START MANDADORY --` in the [Dockerfile](https://github.com/allaboutapps/go-starter/blob/master/Dockerfile#L35) or
* Forgot to copy over additional assets or other files - search for `COPY` statements in the [Dockerfile](https://github.com/allaboutapps/go-starter/blob/master/Dockerfile#L182).

## `404` Not found. But I've implemented that handler/route?!

Ensure you are running `make` (or specifically `make go-generate`) after adding a new file/handler to `/internal/api/handlers`. The `/internal/api/handlers/handlers.go` file is autogenerated and looking by default looking for implemented handlers to attach in `/internal/api/handlers/**/*.go`.

An implemented handler to attach to `/internal/api/handlers/handlers.go` should be named like `Get|Put|Post|Delete|Options|Head|Patch*Route` and return an `*echo.Route`.

Also see our go generate [script](https://github.com/allaboutapps/go-starter/blob/master/scripts/handlers/gen_handlers.go).

## Why can't I use a PostgreSQL `boolean DEFAULT true`?

Yep, we disallow that and many other potential misuses of `DEFAULT` in combination with SQLBoiler (because of go zero values). Please read the commented section in [/scripts/sql/default_zero_values.sql](https://github.com/allaboutapps/go-starter/blob/master/scripts/sql/default_zero_values.sql)

## WTF is IntegreSQL, have you forked PostgreSQL?

Nope, it's just a tiny RESTful JSON server that runs beside a PostgreSQL database. It provides a language independent way to work with isolated and fast PostgreSQL databases while running your tests.

You'll never have to worry that one test leaks data into another test.

For further information see [allaboutapps/integresql](https://github.com/allaboutapps/integresql).

## Most tests use `WithTestServer`, whats that?

Every test gets its own isolated `Server` to use within a test. As soon as want to test an handler/router, you are actually expected to write an integration test.

Inside the closure you provide to `WithTestServer`, you have access to all already initialized components of your service (and an isolated PostgreSQL database provided by [IntegreSQL](https://github.com/allaboutapps/integresql).

Please refer to the [`/internal/test/test_*.go`](https://github.com/allaboutapps/go-starter/tree/master/internal/test) files to get an idea how we provide the integration test initialization handling.

Hint: `WithTestServer` (and all other `WithTest`) are totally safe for parallel test execution. Don't forget to call `t.Parallel()`.

## How do I get the current environment?

We do not have a single variable that holds the information about the current environment (e.g. "development", "test", "production"). We do however provide a variety of util methods to read environment variables and store them in a config (see `server_config.go` for examples).

Based on the values in the config, a different implementation or setting for unit tests (mock), production, etc. can be used. Please refer to the [`/internal/test/test_*.go`](https://github.com/allaboutapps/go-starter/tree/master/internal/test) files to get an idea how we provide the integration test initialization handling (for the "test" environment).


## Windows/MacOS: `make test` fails with no error but `go test ./...` works just fine?

If some test cases fail with no error message but when using `go test ./...` (without `-race`) the test cases work just fine, it may be because of too little RAM in the Docker VM. Try adding RAM to avoid this problem.

![docker_vm_increase_mem](https://public.allaboutapps.at/go-starter-wiki/docker_vm_increase_mem.png)