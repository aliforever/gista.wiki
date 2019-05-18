# Installation
To install gista simply run:

```go
go get -u github.com/aliforever/gista
```
# Getting started
## Constructor
```go
i,err := gista.New(nil)
if err != nil {
    fmt.Print(err)
    return
}
```
