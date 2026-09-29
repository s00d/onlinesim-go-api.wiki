# onlinesim-go-api

Typed Go client for the [OnlineSim](https://onlinesim.io) SMS API — temporary numbers, rent, free numbers, proxies, webhooks, onlineproxy.io, and a built-in HTTP mock for tests.

| | |
|:--|:--|
| **Module** | [`github.com/s00d/onlinesim-go-api/v2`](https://pkg.go.dev/github.com/s00d/onlinesim-go-api/v2) |
| **API docs** | [pkg.go.dev](https://pkg.go.dev/github.com/s00d/onlinesim-go-api/v2) |
| **License** | Apache-2.0 |

---

## Get an API key

1. [Create an account](https://onlinesim.io/auth/register)
2. Open [Profile](https://onlinesim.io/v2/pages/profile) → copy your apikey

---

## Installation

```bash
go get github.com/s00d/onlinesim-go-api/v2
```

```go
import onlinesim "github.com/s00d/onlinesim-go-api/v2"
```

For the reusable mock (tests / offline integration):

```go
import "github.com/s00d/onlinesim-go-api/v2/mock"
```

---

## Quick start

```go
package main

import (
	"context"
	"fmt"

	onlinesim "github.com/s00d/onlinesim-go-api/v2"
)

func main() {
	client := onlinesim.New("your-apikey")
	balance, err := client.User().Balance(context.Background())
	if err != nil {
		panic(err)
	}
	fmt.Println("balance =", balance.Balance)
}
```

### Client options

| Name | Description |
|:-----|:------------|
| `WithLang` | Locale (`en` / `ru`), optional |
| `WithDevID` | Developer id, optional |
| `WithOAuth` | OAuth bearer token, optional |
| `WithBaseURL` | Override API base URL (also used with [Mock](Mock)) |
| `WithHTTPClient` | Custom `*http.Client` |
| `WithRateLimit` | Requests per second (default `2`; `0` disables) |

```go
client := onlinesim.New("your-apikey",
	onlinesim.WithLang("en"),
	onlinesim.WithDevID(123),
)
```

---

## Modules

| Module | Access | What it covers |
|:-------|:-------|:---------------|
| [Numbers](Numbers) | `client.Numbers()` | Temporary SMS numbers, `WaitCode`, tariffs |
| [Rent](Rent) | `client.Rent()` | Long-term number rent |
| [User](User) | `client.User()` | Balance, profile, payments, webhook settings |
| [Free](Free) | `client.Free()` | Public free numbers & messages |
| [Proxy](Proxy) | `client.Proxy()` | OnlineSim proxies |
| [OnlineProxy](OnlineProxy) | `client.OnlineProxy()` | onlineproxy.io |
| [Webhooks](Webhooks) | inbound + `User` | Push SMS JSON to your URL |
| [Mock](Mock) | `.../v2/mock` | Local HTTP mock for CI / unit tests |

Default country dial code is **`7`** (`DefaultCountry`) when `Country` is omitted.

---

## Official OnlineSim docs

* [OpenAPI · English](https://onlinesim.io/openapi_docs/Onlinesim-API-UN/info)
* [OpenAPI · Russian](https://onlinesim.io/openapi_docs/ru/Onlinesim-API-UN/info)
