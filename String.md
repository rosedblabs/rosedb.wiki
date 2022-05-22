## Set

```go
err = db.Set([]byte("name"), []byte("RoseDB"))
if err != nil {
   fmt.Printf("write data err: %v", err)
   return
}
```