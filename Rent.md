**[Home](Home)** › Rent

# Rent

Long-term number rent — order, inspect state, extend, close.

**On this page:** [Get](#get) · [State](#state) · [Extend](#extend) · [Tariffs](#tariffs) · [Close](#close)

```go
rent := onlinesim.New("APIKEY").Rent()
```

![Workflow](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetRent.png)

---

## Get

```go
item, err := rent.Get(ctx, onlinesim.GetRentParams{
	Country:   7,
	Days:      1,
	Extension: false,
})
```

---

## State

```go
list, err := rent.State(ctx)
one, err := rent.StateOne(ctx, tzid)
```

---

## Extend

```go
item, err := rent.Extend(ctx, tzid, 1)
_ = rent.PortReload(ctx, tzid)
```

---

## Tariffs

```go
all, err := rent.Tariffs(ctx)
one, err := rent.TariffsOne(ctx, 7)
```

---

## Close

```go
_ = rent.Close(ctx, tzid)
```
