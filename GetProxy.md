[[<< go back](https://github.com/s00d/onlinesim-go-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetProxy.png "Workflow Diagram")

# Methods

```go
import "github.com/s00d/onlinesim-go-api"
driver := NewClient("APIKEY", "en", "").Proxy()
```

# Example

```go
import "github.com/s00d/onlinesim-go-api"

driver := NewClient("APIKEY", "en", "").Proxy()
error, get = driver.GetDays("shared") // error, get = driver.GetTraffic("1GB")
if error != nil {
  panic(error)
}
error, state = driver.State() // error, state = driver.StateOne(tzid)
if error != nil {
  panic(error)
}
```

## GetDays [[docs ru](https://onlinesim.ru/docs/api/ru#getproxy)] [[docs en](https://onlinesim.ru/docs/api/en#getproxy)]

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $type     | private         | proxy type  for days |

***

## GetTraffic [[docs ru](https://onlinesim.ru/docs/api/ru#getproxy)] [[docs en](https://onlinesim.ru/docs/api/en#getproxy)]

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| treffic     | 1GB         | proxy traffic |

***

## State [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get proxy list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $orderby   | no            | ASC or DESC |

***

## StateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get selected proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## ChangeIp [[docs ru](https://onlinesim.ru/docs/api/ru#changeip)] [[docs en](https://onlinesim.ru/docs/api/en#changeip)]

Change proxy ip

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## ChangeType [[docs ru](https://onlinesim.ru/docs/api/ru#changetype)] [[docs en](https://onlinesim.ru/docs/api/en#changetype)]

Change proxy type

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## SetComment [[docs ru](https://onlinesim.ru/docs/api/ru#setcomment)] [[docs en](https://onlinesim.ru/docs/api/en#setcomment)]

Add comment to proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $comment   | no            | comment for proxy^ empty string for delete |