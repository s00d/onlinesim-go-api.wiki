[[<< go back](https://github.com/s00d/onlinesim-go-api/wiki)]

# Methods

```go
import "github.com/s00d/onlinesim-go-api"
client := NewClient("APIKEY", "en", "")
driver = client.free()
```

# Example

```go
import "github.com/s00d/onlinesim-go-api"
client := NewClient("", "en", "")
driver = client.user()
error, balance = driver.balance()
if error != nil {
  panic(error)
}
```

## balance  [[docs ru](https://onlinesim.ru/docs/api/ru#getbalance)] [[docs en](https://onlinesim.ru/docs/api/en#getbalance)]

Get user balance and income

***

## profile

Get User profile
