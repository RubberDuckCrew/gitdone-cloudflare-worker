# gitdone-cloudflare-worker

Cloudflare Worker for the login flow of [GitDone](https://github.com/RubberDuckCrew/gitdone). The worker accepts an OAuth callback POST request, validates the payload, rate-limits requests per IP, and exchanges the `code` for a GitHub access token.

## Required secrets

The worker expects these environment values:

- `CLIENT_ID`
- `CLIENT_SECRET`

## API

### Request

- **Method:** `POST`
- **Content-Type:** `application/json`

Example body:

```json
{
	"code": "oauth_code_from_callback",
	"code_verifier": "pkce_verifier"
}
```

### Responses

- `200 OK` – GitHub OAuth response returned as JSON
- `400 Bad Request` – invalid JSON or missing fields
- `405 Method Not Allowed` – when the request is not `POST`
- `429 Too Many Requests` – rate limit exceeded
- `500 Internal Server Error` – missing GitHub credentials

## Rate limiting

- Counted per IP address using `CF-Connecting-IP`
- Window: **10 minutes**
- Maximum: **10 requests** per IP per window
- Best effort: the counter is kept in memory per worker instance

## Development

```sh
npm install
npm run dev
npm run lint
npm test
```

For local requests, put `CLIENT_ID` and `CLIENT_SECRET` of a GitHub OAuth app into `.dev.vars`.

## Deployment

GitHub Actions deploys the worker on every push to `main` and on every published release. The workflow needs the repository secrets `CLOUDFLARE_API_TOKEN` and `CLOUDFLARE_ACCOUNT_ID`. `CLIENT_ID` and `CLIENT_SECRET` are secrets of the worker itself, set once with `npx wrangler secret put <NAME>`.
