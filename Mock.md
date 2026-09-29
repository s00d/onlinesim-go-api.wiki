**[Home](Home)** › Mock

# Mock

Local HTTP mock that speaks the OnlineSim JSON protocol — no real numbers, no paid calls. Same package consumers import from the module (`github.com/s00d/onlinesim-go-api/v2/mock`).

**On this page:** [Install](#install) · [Example](#example) · [Persist](#persist-state) · [Helpers](#helpers) · [Coverage](#coverage)

---

## Install

```bash
go get github.com/s00d/onlinesim-go-api/v2
```

```bash
go run ./examples/mock_sms_flow
go test ./...
```

---

## Example

Ephemeral (tests) — state dies with the process:

```go
package main

import (
	"context"
	"fmt"

	onlinesim "github.com/s00d/onlinesim-go-api/v2"
	"github.com/s00d/onlinesim-go-api/v2/mock"
)

func main() {
	m := mock.Start()
	defer m.Close()
	m.ScriptSMS(mock.SmsScript{
		Service:         "telegram",
		Number:          "+19001234567",
		Code:            "123456",
		PollsBeforeCode: 1,
	})

	client := m.Client()
	ordered, err := client.Numbers().GetWithNumber(context.Background(), onlinesim.GetNumberParams{Service: "telegram"})
	if err != nil {
		panic(err)
	}
	code, err := client.Numbers().WaitCode(context.Background(), ordered.Tzid, onlinesim.WaitCodeOptions{
		Interval:    0, // no sleep in tests
		MaxAttempts: 5,
	})
	if err != nil {
		panic(err)
	}
	fmt.Println(code)
}
```

Library tests in this repository use the same API.

---

## Persist state

Opt-in JSON file for CLI / multi-run workflows. Keeps `balance` / `zbalance` / `income`, `next_tzid`, `ops`, and `webhook_url`.

**Not** persisted: `ScriptSMS` / `FailNoNumber` / `FailBalance` (per-run test setup).

```go
m, err := mock.NewBuilder().
	StatePath("/tmp/onlinesim-mock.json").
	// StatePathFromEnv()  // reads ONLINESIM_MOCK_STATE
	Start()
if err != nil {
	panic(err)
}
defer m.Close()
_ = m.Client()
```

| | |
|:--|:--|
| Env | `ONLINESIM_MOCK_STATE` |
| Reset | `mock.ResetState(path)` or delete the file |

---

## Helpers

| Method | Purpose |
|:-------|:--------|
| `Start()` / `NewBuilder().StatePath(...).Start()` | Raise mock server |
| `ResetState(path)` | Delete state file |
| `ScriptSMS(SmsScript)` | Queue number + SMS code delivery |
| `FailNoNumber(service)` | Force `NO_NUMBER` on `getNum` |
| `FailBalance(code)` | Next `getBalance` returns an API error once |
| `SetBalance(...)` | Control `getBalance` (persisted when path set) |
| `Client(opts...)` | `*onlinesim.Client` pointed at the mock |
| `BaseURL()` | Base URL for a custom `WithBaseURL` |

---

## Coverage

| Area | Endpoints |
|:-----|:----------|
| User | `getBalance`, `getProfile`, `profile`, `webhook-logs`, payments |
| Numbers | `getNum`, `getState`, close / revise / ban, price, tariffs |
| Free | country / phone / message lists, freeList |
| Rent | get / state / close / tariffs |
| Proxy | tariffs / get / state / changeIp / changeType |

See also [Webhooks](Webhooks) and [pkg.go.dev · mock](https://pkg.go.dev/github.com/s00d/onlinesim-go-api/v2/mock).
