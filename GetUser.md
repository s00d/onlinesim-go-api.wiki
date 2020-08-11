[[<< go back](https://github.com/s00d/onlinesim-go-api/wiki)]

# Methods

```go
import "github.com/s00d/onlinesim-go-api"
driver := NewClient("APIKEY", "en", "").User()
```

# Example

```go
import "github.com/s00d/onlinesim-go-api"

driver := NewClient("APIKEY", "en", "").User()
error, balance = driver.Balance()
if error != nil {
  panic(error)
}
```

## Balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## Profile

Get User profile
