[[<< go back](https://github.com/s00d/onlinesim-go-api/wiki)]

# Diagram

![Diagram](https://raw.githubusercontent.com/s00d/onlinesim-php-api/master/Diagrams/GetProxy.png "Workflow Diagram")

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
driver = client.proxy()
error, get = driver.getDays("shared") // error, get = driver.getTraffic("1GB")
if error != nil {
  panic(error)
}
error, state = driver.state() // error, state = driver.stateOne(tzid)
if error != nil {
  panic(error)
}
```

## getDays [[docs ru](https://onlinesim.ru/docs/api/ru#getproxy)] [[docs en](https://onlinesim.ru/docs/api/en#getproxy)]

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $type     | private         | proxy type  for days |

***

## getTraffic [[docs ru](https://onlinesim.ru/docs/api/ru#getproxy)] [[docs en](https://onlinesim.ru/docs/api/en#getproxy)]

Get new proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| treffic     | 1GB         | proxy traffic |

***

## state [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get proxy list

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $orderby   | no            | ASC or DESC |

***

## stateOne [[docs ru](https://onlinesim.ru/docs/api/ru#getstate35)] [[docs en](https://onlinesim.ru/docs/api/en#getstate35)]

Get selected proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## changeIp [[docs ru](https://onlinesim.ru/docs/api/ru#changeip)] [[docs en](https://onlinesim.ru/docs/api/en#changeip)]

Change proxy ip

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## changeType [[docs ru](https://onlinesim.ru/docs/api/ru#changetype)] [[docs en](https://onlinesim.ru/docs/api/en#changetype)]

Change proxy type

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |

***

## setComment [[docs ru](https://onlinesim.ru/docs/api/ru#setcomment)] [[docs en](https://onlinesim.ru/docs/api/en#setcomment)]

Add comment to proxy

| Params | Default | Description |
|:-------------:|:-------------:| :-------------:|
| $tzid   | no            | operation tzid |
| $comment   | no            | comment for proxy^ empty string for delete |