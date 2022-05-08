# Basic Operations

Basic operations for RoseDB.

## Open a database

```go
import (
   "fmt"
   "github.com/flower-corp/rosedb"
   "path/filepath"
)

func main() {
   path := filepath.Join("/tmp", "rosedb")
   opts := rosedb.DefaultOptions(path)
   db, err := rosedb.Open(opts)
   if err != nil {
      fmt.Printf("open rosedb err: %v", err)
      return
   }
   defer db.Close()
}
```

You must specify a file path to open rosedb.

And you can set other options by `otps.XXX`.



