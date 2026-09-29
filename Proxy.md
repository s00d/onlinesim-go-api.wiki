**[Home](Home)** › Proxy

# Proxy

OnlineSim proxy product (`proxy/*.php` on the OnlineSim API host).

```go
proxy := onlinesim.New("APIKEY").Proxy()
```

---

## Tariffs

```go
tariffs, err := proxy.Tariffs(ctx)
```

---

## Get

```go
item, err := proxy.Get(ctx, onlinesim.GetProxyParams{
	Class:   "days",
	Type:    "private",
	Connect: "https",
	Count:   1,
	Session: true,
})
```

---

## State

```go
list, err := proxy.State(ctx, "ASC")
one, err := proxy.StateOne(ctx, tzid)
```

---

## Change IP / type / comment

```go
_ = proxy.ChangeIP(ctx, tzid)
connectType, err := proxy.ChangeType(ctx, tzid)
_ = proxy.SetComment(ctx, tzid, "note")
```
