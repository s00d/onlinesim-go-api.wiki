**[Home](Home)** › User

# User

Balance, profile, payments, and webhook settings.

**On this page:** [Balance](#balance) · [Profile](#profile) · [Payments](#payments) · [Webhooks](#webhooks)

```go
user := onlinesim.New("APIKEY").User()
```

---

## Balance

```go
bal, err := user.Balance(ctx)
fmt.Println(bal.Balance, bal.Zbalance, bal.Income)
```

---

## Profile

```go
profile, err := user.Profile(ctx)
fmt.Println(profile.ID, profile.Email, profile.WebhookURL)
```

---

## Payments

```go
history, err := user.PaymentHistory(ctx)
pay, err := user.CreateEmpty(ctx, map[string]string{"sum": "10"})
```

---

## Webhooks

See [Webhooks](Webhooks) for inbound payload parsing and delivery logs.

```go
url := "https://example.com/hooks/sms"
_ = user.SetWebhookURL(ctx, &url)
_ = user.ClearWebhookURL(ctx)
logs, err := user.WebhookLogs(ctx, 1)
```
