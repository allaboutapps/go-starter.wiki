# Frequently Asked Questions

## OAuth2 JSON payloads are `snack_case`, other payloads use `camelCase`?

TL;DR: We prefer `camelCase` for all payloads except OAuth2, where these payloads are standardized. 

See:
* [Google JSON Style Guide](https://google.github.io/styleguide/jsoncstyleguide.xml?showone=Property_Name_Format#Property_Name_Format)
* [Should I use camelCase for OAuth2](https://stackoverflow.com/questions/57831533/should-i-use-camelcase-for-oauth2)

## `goswagger` generated types/validations use pointers everywhere, shouldn't we avoid that?

Please still only use pointers where appropriate and if you really need them. 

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
* Forgot to copy over additional assets or other files - search for `COPY` statement in the [Dockerfile](https://github.com/allaboutapps/go-starter/blob/master/Dockerfile#L182).

## Windows/MacOS: `make test` fails with no error but `go test ./...` works just fine?
If some test cases fail with no error message but when using `go test ./...` (without `-race`) the test cases work just fine, it may be because of too little RAM in the Docker VM. Try adding RAM to avoid this problem.

![docker_vm_increase_mem](https://public.allaboutapps.at/go-starter-wiki/docker_vm_increase_mem.png)