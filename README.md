# Remote Job Boards Feed MCP Server

[![Glama score](https://glama.ai/mcp/servers/mambalabsdev/mcp-remote-job-boards-feed/badges/score.svg)](https://glama.ai/mcp/servers/mambalabsdev/mcp-remote-job-boards-feed) [![MCP Registry](https://img.shields.io/badge/dynamic/json?url=https%3A%2F%2Fregistry.modelcontextprotocol.io%2Fv0%2Fservers%3Fsearch%3Dcom.mambabuilt%252Fmcp-remote-job-boards-feed%26limit%3D1&query=%24.servers%5B0%5D._meta%5B%22io.modelcontextprotocol.registry%2Fofficial%22%5D.status&label=mcp%20registry&color=blue)](https://registry.modelcontextprotocol.io/v0/servers?search=com.mambabuilt/mcp-remote-job-boards-feed&limit=1) [![npm version](https://img.shields.io/npm/v/@mambalabsdev/mcp-remote-job-boards-feed)](https://www.npmjs.com/package/@mambalabsdev/mcp-remote-job-boards-feed) [![npm downloads](https://img.shields.io/npm/dm/@mambalabsdev/mcp-remote-job-boards-feed)](https://www.npmjs.com/package/@mambalabsdev/mcp-remote-job-boards-feed) [![license](https://img.shields.io/github/license/mambalabsdev/mcp-remote-job-boards-feed)](https://github.com/mambalabsdev/mcp-remote-job-boards-feed/blob/main/LICENSE) [![mcpservers.org](https://img.shields.io/badge/mcpservers.org-listed-blue)](https://mcpservers.org/servers/mambalabsdev/mcp-remote-job-boards-feed) <a href="https://serverdex.io/server/com-mambabuilt-mcp-remote-job-boards-feed?utm_source=badge"><img src="https://serverdex.io/brand/badge.svg" alt="Remote Job Boards Feed: listed on Serverdex" width="123" height="40" loading="lazy"></a>

An MCP server for the Mamba Labs Remote Job Boards Feed actor on Apify. Remote job boards as rows.

![Remote Job Boards Feed output sample](docs/screenshots/remote-job-boards-feed.png)

## What's Inside

- [What it does](#what-it-does)
- [Quick start](#quick-start)
- [Prerequisites](#prerequisites)
- [Example prompts](#example-prompts)
- [Tool](#tool)
- [Inputs](#inputs)
- [Pricing](#pricing)
- [Full actor documentation](#full-actor-documentation)
- [License](#license)

## What it does

Takes keywords, or none for the newest jobs, and returns one row per remote job from Remote OK, Himalayas, and We Work Remotely with title, company, location, who can apply (country and region codes, a worldwide flag, and any time zone rule), salary when given, posted date, apply link, and source link.

All of the work runs on Apify. This package is a thin client that starts the actor run, waits for it, and hands back the dataset rows.

## Quick start

You need Node.js 18 or newer and an Apify account with an API token.

Add this to your Claude Desktop config (`claude_desktop_config.json`), Cursor, or any MCP client:

```json
{
  "mcpServers": {
    "mamba-remote-job-boards-feed": {
      "command": "npx",
      "args": [
        "-y",
        "@mambalabsdev/mcp-remote-job-boards-feed"
      ],
      "env": {
        "APIFY_TOKEN": "your-apify-token"
      }
    }
  }
}
```

Restart the client. The `search_remote_job_boards` tool appears.

## Prerequisites

- Node.js 18 or newer.
- An Apify API token from [console.apify.com/account/integrations](https://console.apify.com/account/integrations), set as `APIFY_TOKEN`. The server lists its tool without a token; a call needs one.

## Example prompts

- "Find remote sales development jobs posted this month."
- "List the newest remote DevOps jobs with salaries."

## Tool

`search_remote_job_boards`. One tool. Example arguments:

```json
{
  "keywords": [
    "sales"
  ],
  "max_jobs_per_source": 20,
  "posted_within_days": 30
}
```

## Inputs

Every buyer facing input of the actor. Omitted inputs take the actor's own defaults.

| Input | Type | Required | Description |
|---|---|---|---|
| `keywords` | array | no | Role or skill keywords, for example sales, devops, or product designer. On Remote OK and We Work Remotely a job matches when every word of the keyword is in its title, company, or the board's tags; Himalayas uses its own search. From Clay, wrap a column in a one item list. |
| `newest_jobs` | boolean | no | yes returns the newest jobs on each board when keywords is empty. Default no. |
| `sources` | array | no | Boards to read: remoteok, himalayas, weworkremotely. Leave empty for all three. |
| `max_jobs_per_source` | number | no | Jobs to return per board and keyword, 1 to 200. Remote OK's feed carries its newest jobs (about 100 per tag), and We Work Remotely's feeds carry their recent jobs per category. |
| `posted_within_days` | number | no | Keep only jobs posted in the last N days, 1 to 365. Leave empty for no limit. Older jobs are not charged. |
| `match_description` | boolean | no | yes also matches a keyword in the job description, which finds more jobs and more loose matches. Default no. |
| `include_description` | boolean | no | yes adds the job description as plain text. The price is the same either way. Default no. |
| `dedupe` | boolean | no | yes (default) returns a job once per run even when several keywords match it. Repeats are not charged. |
| `max_charge_usd` | number | no | Optional. The run stops before a charge that would pass this amount. Summary rows are always returned. |

## Pricing

Pay per event on Apify, billed to your Apify account. Prices in USD.

| Event | Free plan | Bronze | Silver | Gold |
|---|---|---|---|---|
| `job-row`, one job | $0.002 | $0.0019 | $0.0018 | $0.0017 |
| `apify-actor-start`, per run start | $0.005 | $0.005 | $0.005 | $0.005 |

Repeats, older jobs, summaries, and refused input are free. Mamba Labs pays the platform costs of the run, Apify proxy traffic included.

## Full actor documentation

[apify.com/mambalabs/remote-job-boards-feed](https://apify.com/mambalabs/remote-job-boards-feed)

## License

MIT. See [LICENSE](LICENSE).
