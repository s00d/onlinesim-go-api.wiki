**[Home](Home)** › Webhooks

# Webhooks

Receive SMS as `POST` JSON on your URL — for temporary numbers (`receiving_sms`) and rent (`rent_sms`).

**On this page:** [Configure](#configure-url) · [Payload](#incoming-payload) · [Logs](#delivery-logs)

Related: [User](User) methods · [Mock](Mock)

---

## Configure URL

```go
user := onlinesim.New("APIKEY").User()
url := "https://example.com/hooks/sms"
_ = user.SetWebhookURL(ctx, &url)
// _ = user.ClearWebhookURL(ctx)

profile, _ := user.Profile(ctx)
fmt.Println(profile.WebhookURL)
```

| | |
|:--|:--|
| **Endpoint** | `POST /api/profile.php` |
| **Body** | `{ "profile": { "webhook_url": "..." } }` |
| **Clear** | `nil` or empty string |
| **Side effect** | Active receive/rent ops get the new URL too |

---

## Incoming payload

Your server receives `POST` JSON. Respond with **HTTP 200**. There is no HMAC signature.

```go
import onlinesim "github.com/s00d/onlinesim-go-api/v2"

func handle(body []byte) error {
	p, err := onlinesim.ParseWebhookJSON(body)
	if err != nil {
		return err
	}
	// p.Code, p.Number, p.WebhookType, …
	_ = p
	return nil
}
```

Accepts either a flat payload or `{ "data": { ... } }`. Numeric fields may arrive as numbers or strings.

---

## Delivery logs

```go
page, err := user.WebhookLogs(ctx, 1)
fmt.Println(len(page.Data))
```
