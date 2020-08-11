[[<< go back](https://github.com/s00d/onlinesim-go-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetFree.png "Workflow Diagram")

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
driver = client.free()
error, countries = driver.countries()
if error != nil {
  panic(error)
}
error, numbers = driver.numbers(countries[0].country)
if error != nil {
  panic(error)
}
error, messages = driver.messages(numbers[0].number)
if error != nil {
  panic(error)
}
```

## countries [[docs ru](https://onlinesim.ru/docs/api/ru#getfreecountrylist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreecountrylist)]

Get country list

***

## numbers [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get numbers list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $country | 7             | country code |

***

## messages [[docs ru](https://onlinesim.ru/docs/api/ru#getfreephonelist)] [[docs en](https://onlinesim.ru/docs/api/en#getfreephonelist)]

Get messages

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $number | no             | phone number |
| $page| 1             | page number |