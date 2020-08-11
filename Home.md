# Onlinesim GO API

Wrapper for automatic reception of SMS-messages by onlinesim.ru

## Where apikey?

You need to create an account [HERE](https://onlinesim.ru/auth/register) and go to profile to get [APIKEY](https://onlinesim.ru/v2/pages/profile)

### Installation
You can install or upgrade package with:
```bash
go get github.com/s00d/onlinesim-go-api
```
### Example
```go
package main

import (
    "github.com/s00d/onlinesim-go-api"
)

func main() {
    client := NewClient("", "en", "")
    
    error, data := client.GetNumber().get("vkcom", 7)
    if error != nil {
        panic(error)
    }

    println("end")
    println(fmt.Sprintf("%+v\n", data))
}
```

## Documentation

All documentation is in the wiki of this project - **[Documentation](https://github.com/s00d/onlinesim-go-api/wiki)**

## Bugs

If you have any problems, please create Issues here 
https://github.com/s00d/onlinesim-go-api/issues

## API

[GetUser API](https://github.com/s00d/onlinesim-go-api/wiki/GetUser) 

[GetNumbers API](https://github.com/s00d/onlinesim-go-api/wiki/GetNumbers) 

[GetRent API](https://github.com/s00d/onlinesim-go-api/wiki/GetRent) 

[GetProxy API](https://github.com/s00d/onlinesim-go-api/wiki/GetProxy) 

[GetForward API](https://github.com/s00d/onlinesim-go-api/wiki/GetForward) 

[GetFree API](https://github.com/s00d/onlinesim-go-api/wiki/GetFree) 