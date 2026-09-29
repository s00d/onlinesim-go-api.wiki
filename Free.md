**[Home](Home)** › Free

# Free

Public free numbers and messages (no paid operations).

```go
free := onlinesim.New("APIKEY").Free()
```

![Workflow](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png)

---

## Countries

```go
countries, err := free.Countries(ctx)
```

---

## Numbers

```go
numbers, err := free.Numbers(ctx, 7)
```

---

## Messages

```go
messages, err := free.Messages(ctx, 9001234567, 1)
```

---

## FreeList

```go
list, err := free.FreeList(ctx)
```
