---
'@spritz-finance/api-client': minor
---

**Breaking:** remove `user.requestApiKey()` and `user.authorizeApiKeyWithOTP()`, deprecated since 0.23.0. The email one-time code flow behind them is retired, along with its API routes (`/users/request-key`, `/users/validate-key`). API keys issued through it keep working. For a lost key, see "Recovering an API key" in the README.
