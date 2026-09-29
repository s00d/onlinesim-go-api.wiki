**[Home](Home)** › OnlineProxy

# OnlineProxy

Client for [onlineproxy.io](https://onlineproxy.io) (`https://onlineproxy.io/api/client/v1/`). Uses `Authorization: Bearer` with your apikey (or `WithOAuth`).

```go
op := onlinesim.New("APIKEY").OnlineProxy()
```

---

## List / get

```go
list, err := op.GetProxyList(ctx)
one, err := op.GetProxy(ctx, "123")
```

---

## Rotate / comment / order

```go
rot, err := op.RotateProxy(ctx, "token")
_, err = op.CreateOrUpdateProxyComment(ctx, "123", "note")
available, err := op.GetAvailableProxiesForOrder(ctx)
order, err := op.OrderProxy(ctx, map[string]string{"period": "7"})
```

---

## Tariffs / balance

```go
tariffs, err := op.GetProxyTariffs(ctx)
bal, err := op.GetUserBalance(ctx)
```
