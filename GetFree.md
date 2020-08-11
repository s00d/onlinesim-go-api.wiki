[[<< go back](https://github.com/s00d/onlinesim-go-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png "Workflow Diagram")

# Methods

```go
import "github.com/s00d/onlinesim-go-api"
driver := NewClient("APIKEY", "en", "").Free()
```

# Example

```go
import "github.com/s00d/onlinesim-go-api"
driver := NewClient("", "en", "").Free()
error, countries = driver.Countries()
if error != nil {
  panic(error)
}
error, numbers = driver.Numbers(countries[0].country)
if error != nil {
  panic(error)
}
error, messages = driver.Messages(numbers[0].number)
if error != nil {
  panic(error)
}
```

## Countries [[docs ru](https://onlinesim.ru/docs/api/ru#getfreecountrylist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreecountrylist)]

Get country list

***

## Numbers [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get numbers list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $country | 7             | country code |

***

## Messages [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get messages

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $number | no             | phone number |
| $page| 1             | page number |