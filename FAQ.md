# Frequently Asked Questions

## Windows/MacOS: `make test` fails with no error but `go test ./...` works just fine
If some test cases fail with no error message but when using `go test ./...` (without `-race`) the test cases work just fine, it may be because of too little RAM in the Docker VM. Try adding RAM to avoid this problem.

![docker_vm_increase_mem](https://public.allaboutapps.at/go-starter-wiki/docker_vm_increase_mem.png)