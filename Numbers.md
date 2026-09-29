**[Home](Home)** › Numbers

# Numbers

Temporary SMS numbers — order, poll state, wait for codes, close or ban.

> Prefer `State()` over `StateOne` when you have several active operations: one request for all numbers is cheaper and safer for rate limits.

**On this page:** [Quick start](#quick-start) · [Get](#get) · [GetWithNumber](#getwithnumber) · [Price](#price) · [State](#state) · [WaitCode](#waitcode) · [Next / Close / Ban](#next--close--ban) · [Tariffs](#tariffs)

```go
numbers := onlinesim.New("APIKEY").Numbers()
```

![Workflow](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetNumber.png)

---

## Quick start

```go
package main

import (
	"context"
	"fmt"
	"time"

	onlinesim "github.com/s00d/onlinesim-go-api/v2"
)

func main() {
	numbers := onlinesim.New("APIKEY").Numbers()
	ctx := context.Background()

	tzid, err := numbers.Get(ctx, onlinesim.GetNumberParams{Service: "telegram"})
	if err != nil {
		panic(err)
	}
	code, err := numbers.WaitCode(ctx, tzid, onlinesim.WaitCodeOptions{
		Interval:    5 * time.Second,
		MaxAttempts: 24,
	})
	if err != nil {
		panic(err)
	}
	fmt.Println("code=", code)
}
```

---

## Get

[docs ru](https://onlinesim.io/docs/api/ru#getnum) · [docs en](https://onlinesim.io/docs/api/en#getnum)

Order a number. Returns `tzid`.

| Param | Default | Description |
|:------|:-------:|:------------|
| `Service` | required | Service slug |
| `Country` | `7` | Dial code (`DefaultCountry`) |
| `Reject` | `nil` | Exclusion list |
| `Extension` | `false` | Extension flag |

```go
tzid, err := numbers.Get(ctx, onlinesim.GetNumberParams{Service: "telegram", Country: 7})
```

---

## GetWithNumber

Same as `Get`, but also returns the phone number and metadata.

```go
ordered, err := numbers.GetWithNumber(ctx, onlinesim.GetNumberParams{Service: "telegram"})
// ordered.Tzid, ordered.Number, ordered.Country
```

---

## Price

```go
price, err := numbers.Price(ctx, "telegram", 7)
```

---

## State

```go
list, err := numbers.State(ctx, onlinesim.StateParams{MsgList: true, Clean: true})
one, err := numbers.StateOne(ctx, tzid, onlinesim.StateParams{})
code := one.MsgString()
```

Use `MessageToCode: onlinesim.IntPtr(0)` for the full SMS text.

---

## WaitCode

Polls `getState` until a code arrives (or attempts are exhausted → `ErrTimeout`).

| Field | Default | Description |
|:------|:-------:|:------------|
| `Interval` | `0` (no sleep) | Use `3*time.Second` in production / `DefaultWaitCodeOptions()` |
| `MaxAttempts` | `10` | Attempt cap |
| `NotEnd` | `false` | Call `Next` instead of `Close` |
| `FullMessage` | `false` | Full SMS text |

---

## Next / Close / Ban

```go
_ = numbers.Next(ctx, tzid)
_ = numbers.Close(ctx, tzid)
_ = numbers.Ban(ctx, tzid)
tzid2, err := numbers.Repeat(ctx, "telegram", 79001234567)
```

---

## Tariffs

```go
all, err := numbers.Tariffs(ctx)
one, err := numbers.TariffsOne(ctx, 7)
services, err := numbers.Service(ctx)
nums, err := numbers.ServiceNumber(ctx, "telegram")
```
