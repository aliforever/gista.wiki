# Installation
To install gista simply run:

```go
go get -u github.com/aliforever/gista
```
# Getting started
## Constructor
```go
You can pass storageConfig of type `go*map[string]string` to have gista work with a different storage rather than the default file storage (currently gista supports file storage only, so pass nil)
i,err := gista.New(nil)
if err != nil {
    fmt.Print(err)
    return
}
```
