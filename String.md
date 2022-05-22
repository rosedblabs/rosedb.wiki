## Set

```go
err = db.Set([]byte("name"), []byte("RoseDB"))
if err != nil {
   fmt.Printf("write data err: %v", err)
   return
}
```

## Get

```go
v, err := db.Get([]byte("name"))
if err != nil {
   fmt.Printf("read data err: %v", err)
   return
}
fmt.Println("val = ", string(v))
```

## SetEX

```go
err = db.SetEX([]byte("type"), []byte("RoseDB-Strs"), time.Second*5)
if err != nil {
   fmt.Printf("write data err: %v", err)
   return
}
```