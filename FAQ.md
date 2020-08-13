# Frequently Asked Questions

## OAuth2 JSON payloads are `snack_case`, other payloads use `camelCase`?

TL;DR: We prefer `camelCase` for all payloads except OAuth2, where these payloads are standardized. 

See:
* [Google JSON Style Guide](https://google.github.io/styleguide/jsoncstyleguide.xml?showone=Property_Name_Format#Property_Name_Format)
* [Should I use camelCase for OAuth2](https://stackoverflow.com/questions/57831533/should-i-use-camelcase-for-oauth2)

## Windows/MacOS: `make test` fails with no error but `go test ./...` works just fine?
If some test cases fail with no error message but when using `go test ./...` (without `-race`) the test cases work just fine, it may be because of too little RAM in the Docker VM. Try adding RAM to avoid this problem.

![docker_vm_increase_mem](https://public.allaboutapps.at/go-starter-wiki/docker_vm_increase_mem.png)

