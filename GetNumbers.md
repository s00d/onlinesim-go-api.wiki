[[<< go back](https://github.com/s00d/onlinesim-go-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetNumber.png "Workflow Diagram")

```go
import "github.com/s00d/onlinesim-go-api"

driver := NewClient("APIKEY", "en", "").Numbers()
```

# Example

```go
import "github.com/s00d/onlinesim-go-api"

driver := NewClient("APIKEY", "en", "").Numbers()
error, tariffs = driver.Tariffs()
if error != nil {
  panic(error)
}
error, get = driver.Get("vkcom", 7)
if error != nil {
  panic(error)
}
error, state = driver.State() // error, state = driver.StateOne(tzid)
if error != nil {
  panic(error)
}
error, messages = driver.Messages(state[0].number)
if error != nil {
  panic(error)
}
```


## Get [[docs ru](https://onlinesim.ru/docs/api/ru#getnum)] [[docs en](https://onlinesim.ru/docs/api/en#getnum)]

Get new number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $service | no | https://onlinesim.ru/docs/api/ru#getnum |
| $country | 7  | country |

***

## Price [[docs ru](https://onlinesim.ru/docs/api/ru#getprice)] [[docs en](https://onlinesim.ru/docs/api/en#getprice)]

Get service price

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $country | 7  | country |
| $service | no | https://onlinesim.ru/docs/api/ru#getnum |


***

## State [[docs ru](https://onlinesim.ru/docs/api/ru#getstate)] [[docs en](https://onlinesim.ru/docs/api/en#getstate)]

Get list number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $message_to_code | 1 | 1 - show code, 0 - show full message |
| $orderby | ASC | ASC or DESC |

***

## StateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getstate)] [[docs en](https://onlinesim.ru/docs/api/en#getstate)]

Get selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | 1 | tzid |
| $message_to_code | 1 | 1 - show code, 0 - show full message |

***

## Next [[docs ru](https://onlinesim.ru/docs/api/ru#setoperationrevise)] [[docs en](https://onlinesim.ru/docs/api/en#setoperationrevise)]

select next message

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## Close [[docs ru](https://onlinesim.ru/docs/api/ru#setoperationok)] [[docs en](https://onlinesim.ru/docs/api/en#setoperationok)]

Close selected number for service

| Params   | Default | Description |
|:--------:|:-------:| :----------:|
| $tzid | no | operation id |

***

## Tariffs [[docs ru](https://onlinesim.ru/docs/api/ru#getnumbersstats)] [[docs en](https://onlinesim.ru/docs/api/en#getnumbersstats)]

List tariffs for number for service
