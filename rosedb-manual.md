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

## Close a database

After using a opened database, you can close it finally.

```go
   config := rosedb.DefaultConfig()
   config.DirPath = "/tmp/rosedb"
   db, err := rosedb.Open(config)
   if err != nil {
      panic(err)
   }
   defer db.Close()
```

## Configs



## Operations

### String

`String` supports any types of key and value(`interface{}`).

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

#### SetEx

The expired duration must be a opsitive number.

```go
err := db.SetEx("key", "val", 200)
// err := db.SetEx("key", "val", -1) // wrong!
```

#### Get

```go
var val string
err = db.Get("test-key", &val) // must pass a type pointer.

var res interface{}
err = db.Get("key", &res)
```

#### GetSet

```go
var oldVal int
err = db.GetSet("key", "new-val", &oldVal)
```

#### MSet

```go
err := db.MSet("k1", "v1", "k2", 2)
```

#### MGet

```go
vals, err := db.MGet("k1", "k2")
```

The values are `[]byte`, you must invoke method `DecodeValue` to get the original type.

https://github.com/roseduan/rosedb/blob/main/utils/codec.go

#### Append

```go
db.Set("app-123", "11")

// Append val only support string.
err := db.Append("app-123", "666")
// If old value not exist, it is the same as Set.
```

#### StrExists

```go
ok := db.StrExists("key")
```

#### Remove

```go
err := db.Remove("key")
```

#### PrefixScan

#### RangeScan



#### Expire

```go
err := db.Expire("key", 10) // must be a positive number.
```

#### Persist

```go
err := db.Persist("key")
```

#### TTL

```go
ttl := db.TTL("key")
```

### List

#### LPush

```go
res, err := db.LPush([]byte("key"), []byte("val-1"), []byte("val-2"), []byte("val-3"))
```

### Hash



### Set



### Sorted Set



### Transaction

