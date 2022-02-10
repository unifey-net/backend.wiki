# Authorization
Most pages require authorization. At the moment, authorization *can only be done through the frontend* as it requires a reCAPTCHA token. To get your Unifey token, go to https://unifey.app/ and type `console.log(localStorage.get("token").token))` into the Developer Console in your browser. You should get a large string in return, that's your token. **Do not share this**. It gives complete control to your account.

## How to authorize web requests
Every web request that require authorization should have an Authorization header.

`Authorization: Bearer (token)`

## How rate limit works
Each page allows 50 requests at one time, adding another request every two seconds. However, this may change endpoint to endpoint, and you should check the individual endpoint to see if it's different than the others.

When you've surpassed the rate-limit, two headers will be sent. 

| Header | Meaning |
| - | - |
| `X-Rate-Limit-Reset` | The millisecond-epoch timestamp when the rate limit will reset. |
| `X-Rate-Limit-Retry-After-Seconds` | The amount of seconds til you can retry the same request. |