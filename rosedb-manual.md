# Basic Operations

## Open a databse

A rosedb instance will be stored in a directory of file system, so you must declare the directory in config(default dir path is `/tmp/rosedb_server`).

```go
import (
   "github.com/roseduan/rosedb"
)

func main() {
   config := rosedb.DefaultConfig()
   config.DirPath = "/tmp/rosedb"
   db, err := rosedb.Open(config)
   if err != nil {
      panic(err)
   }
   // ...
}
```

## Operations

### String

#### Set

```go
// key and value can be any type(interface{}).
err := db.Set("test-key", "rosedb")
if err != nil {
   panic(err)
}
```

#### SetNx

```go
// ok means whether the value is set.
ok, err := db.SetNx("set-nx", 1)
```

#### get



### List



### Hash



### Set



### Sorted Set



### Transaction

