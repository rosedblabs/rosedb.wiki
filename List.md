## LPush

```go
err = db.LPush([]byte("students"), []byte("Tom"), []byte("Jame"), []byte("Ming"))
if err != nil {
   fmt.Printf("write data err: %v", err)
   return
}
```

## LPushX

```go
err = db.LPushX([]byte("not-exist"), []byte("Tom"))
fmt.Println(err) // ErrKeyNotFound
err = db.LPushX([]byte("students"), []byte("Rose"))
if err != nil {
   fmt.Printf("write data err: %v", err)
   return
}
```

## RPush

```go
err = db.RPush([]byte("students"), []byte("Jack"), []byte("Wei"))
if err != nil {
   fmt.Printf("write data err: %v", err)
   return
}
```

## RPushX

```go
err = db.RPushX([]byte("not-exist"), []byte("Jack"))
fmt.Println(err) // ErrKeyNotFound
err = db.RPushX([]byte("students"), []byte("Duan"))
if err != nil {
   fmt.Printf("write data err: %v", err)
   return
}
```

## LPop

```go
lPopStu, err := db.LPop([]byte("students"))
if err != nil {
   fmt.Printf("lpop data err: %v", err)
   return
}
fmt.Println(string(lPopStu))
```

## RPop

```go
rPopStu, err := db.RPop([]byte("students"))
if err != nil {
   fmt.Printf("rpop data err: %v", err)
   return
}
fmt.Println(string(rPopStu))
```