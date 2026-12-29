# VXC Chat API — Latest Message

A small Vercel API that keeps **only the latest Roblox message** in Upstash Redis.
Each successful `POST` replaces the previous value. It does not maintain message history.

## Endpoints

Base path: `/api/message`

### `POST /api/message`

Request JSON:

```json
{
  "message": "Hello from Roblox!",
  "jobId": "Roblox-Server-JobId"
}
```

The API also accepts the same fields wrapped in a `data` object:

```json
{
  "data": {
    "message": "Hello from Roblox!",
    "jobId": "Roblox-Server-JobId"
  }
}
```

Successful response:

```json
{
  "success": true,
  "data": {
    "message": "Hello from Roblox!",
    "jobId": "Roblox-Server-JobId"
  }
}
```

Validation:

- `message` must be a non-empty string, maximum 500 characters.
- `jobId` must be a non-empty string, maximum 128 characters.
- Both fields are required.

### `GET /api/message`

Returns the latest message:

```json
{
  "success": true,
  "data": {
    "message": "Hello from Roblox!",
    "jobId": "Roblox-Server-JobId"
  }
}
```

Before the first successful POST, `data` is `null`.

## Storage

The API stores one object at the Redis key `roblox:chat:latest` using `SET`.
A new POST overwrites that key. The value persists across Vercel function restarts as long as the configured Redis database retains it.

## Vercel environment variables

Configure the Upstash Redis integration or set these environment variables in Vercel:

- `UPSTASH_REDIS_REST_URL`
- `UPSTASH_REDIS_REST_TOKEN`

Redeploy after changing environment variables.

## Important security note

This version does not authenticate callers. Anyone who can reach the endpoint can read the current message and replace it with another one. Add authentication or restrict access before using it for private or trusted-only communication. CORS is not authentication.

## Roblox example

Use `HttpService` from a server-side Script. Enable HTTP requests in the experience settings.

```lua
local HttpService = game:GetService("HttpService")
local API_URL = "https://YOUR-DOMAIN.vercel.app/api/message"

local payload = {
    message = "Hello from Roblox!",
    jobId = game.JobId
}

local ok, result = pcall(function()
    return HttpService:RequestAsync({
        Url = API_URL,
        Method = "POST",
        Headers = {
            ["Content-Type"] = "application/json"
        },
        Body = HttpService:JSONEncode(payload)
    })
end)

if ok and result.Success then
    print("Message posted")
else
    warn("Message post failed:", ok and result.StatusCode or result)
end
```

`game.JobId` identifies the Roblox server instance, not an individual player. All players in the same server share that JobId.
