# Frequently Asked Questions

## `make test` fails with no error but `go test ./...` works just fine
If some test cases fail with no error message but when using `go test ./...` the test cases work just fine, it may be because of too little RAM in the docker VM. Try adding RAM to avoid this problem.