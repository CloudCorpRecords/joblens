# joblens

Search published job openings, read postings, check a post for scam signs, estimate stated pay. joblens is a local forwarding client for the hosted MCP service at agent.kariaa.com: it answers `tools/list` on your own machine from the captured tool definitions and forwards every call to the service, returning the answers exactly as they come back.

## The tools

- **`search_jobs`** — Live job openings for a role, near a place or remote, from job boards (LinkedIn, Indeed, Glassdoor, ZipRecruiter, national boards) and remote-job sites, newest relevant first, with links to apply on the employer's page. Required: `role`.
- **`get_job`** — One job from search_jobs in full: description, requirements, pay when stated, posted date and the link to apply. Required: `job_id`.
- **`check_job_post`** — Warning signs in a job post, recruiter message or offer (fees, upfront payments, personal email domains, link shorteners, pressure, requests for ID or bank details), each with the exact quoted line. Required: `text`.
- **`estimate_pay`** — What employers state for a role in a city or country, from recent postings that list pay: the typical range, how many postings it comes from, and examples with links. Required: `role`, `location`.

## Install and run

As an MCP server via npm:

```bash
npx -y @reneturcios/joblens mcp
```

MCP client configuration:

```json
{
  "mcpServers": {
    "joblens": {
      "command": "npx",
      "args": ["-y", "@reneturcios/joblens", "mcp"]
    }
  }
}
```

As a container:

```bash
docker run -i ghcr.io/cloudcorprecords/joblens
docker run --rm ghcr.io/cloudcorprecords/joblens search_jobs '<json-args>'
```

## CLI

One binary serves both the command line and the MCP server. Each tool is a subcommand taking a single JSON string with that tool's arguments:

```bash
joblens search_jobs '{"role":"test role"}'
joblens get_job '{"job_id":"test job id"}'
joblens --version
```

Exit codes: `0` when the forwarded call succeeds, `1` when the upstream result is an error, and `2` for usage problems such as an unknown subcommand or a malformed JSON argument.

## Configuration

- `JOBLENS_MCP_URL` — Overrides the upstream endpoint. The default is the pinned hosted endpoint, `https://agent.kariaa.com/mcp`. (The override variable is a reconstruction added by this rebuild.)

The upstream registry record declares no headers on its remote, so joblens sends no authentication header of any kind — the calls are keyless.

Upstream failures — a JSON-RPC error from the service, a non-2xx response, an unreadable body, or a request that fails outright — are reported to the caller as an error result whose text starts with `joblens error:`.

## How forwarding works

The first forwarded call opens a session: an `initialize` request (protocol version `2025-03-26`), followed by a `notifications/initialized` notification, then the `tools/call` itself. If the service answers the initialize request with an `Mcp-Session-Id` header, that value is carried on every later request, and the open session is reused for the rest of the process. Replies are accepted either as plain JSON or as server-sent events. Successful results pass through verbatim, including any `isError` flag and any extra fields the service includes. The full captured surface is 4 tools.

## Development

```bash
npm install
npm run build   # tsc -> dist/ (dist/cli.js is the bin)
npm test        # tsx --test test/*.test.ts — stubbed upstream, no network
npm run dev     # run the CLI from source
```

The test suite checks the served tool list against the captured fixture, exercises the session handshake and its reuse, asserts that no `Authorization` header is sent under any environment, and verifies that arguments go upstream untouched and results come back untouched.

## License

MIT — see `LICENSE`. Copyright (c) 2026 Rene Turcios.
