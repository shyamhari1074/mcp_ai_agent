# MCP AI Agent

A multi-agent technical blog generator built with Google ADK. The root `Blogger` agent uses a local Google Trends MCP server to research a topic, then delegates planning and writing to loop-based sub-agents that validate their results.

## Features

- Google Trends research through an MCP stdio server
- Planner, writer, and validation loops with up to three iterations
- Automatic fallback to daily/realtime trending searches
- Optional interest-over-time data for slower, detailed reports
- Markdown-only article outlines and drafts
- ADK web interface for local interaction

## Architecture

```text
User topic
    |
    v
Blogger (root agent)
    |-- trends MCP tool --> Google Trends via pytrends
    |-- RobustBlogPlanner --> BlogPlanner + validation loop
    `-- RobustBlogWriter  --> BlogWriter + validation loop
```

The entry point is [`src/agent.py`](src/agent.py). It starts the MCP server defined in [`src/server.py`](src/server.py), configures two loop agents, and exposes the planner and writer as tools.

## MCP Trends Tool

Tool name: `trends`

| Parameter | Type | Default | Description |
|---|---|---|---|
| `keyword` | string | required | Topic or keyword to research |
| `geo` | string | `US` | ISO-2 country code, or `""` for worldwide |
| `timeframe` | string | `now 7-d` | Google Trends time range |
| `hl` | string | `en-US` | Language/host locale |
| `quick` | boolean | `true` | Skip interest-over-time data when enabled |

The server first queries related top/rising searches. If those are unavailable, it falls back to daily trends, realtime trends, or an echo of the input keyword.

## Requirements

- Python 3.10 or newer
- A Google Gemini API key
- Internet access for Google Trends and Gemini

## Setup

Windows PowerShell:

```powershell
cd MCP_AI_AGENT
python -m venv .venv
.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
pip install -r requirements.txt
```

Create `src/.env` or a project-level `.env`:

```dotenv
GOOGLE_API_KEY=your_api_key_here
MODEL=gemini-flash-latest
```

Never commit API keys or the `.env` file.

## Run

Start the ADK web interface from the project directory:

```powershell
adk web
```

Open the URL printed by ADK, select the `Blogger` agent, and enter a topic such as:

```text
Write a technical blog post about MCP servers in Python.
```

The agent calls the Trends tool, creates an outline, writes the post, validates the result, and ends with three alternate titles and two tweet-length hooks.

## Optional Configuration

The MCP server supports these environment variables:

```dotenv
TRENDS_CONNECT_TIMEOUT_S=3.05
TRENDS_READ_TIMEOUT_S=8.0
TRENDS_RETRIES=0
TRENDS_BACKOFF=0
```

These control the `pytrends` request behavior.

## Project Structure

```text
MCP_AI_AGENT/
├── README.md
├── requirements.txt
├── src/
│   ├── agent.py       # Google ADK root agent and sub-agents
│   └── server.py      # Local MCP stdio server for Google Trends
└── output/            # Generated content (ignored by Git)
```

## Dependencies

- `google-adk` - agent framework and local web interface
- `python-dotenv` - environment variable loading
- `mcp` - MCP stdio server support
- `pytrends` - Google Trends API client
- `pandas` - response and data handling

## Notes

- Google Trends and Gemini availability may vary by region or API quota.
- Results are time-sensitive and should be fact-checked before publication.
- `output/`, `.env`, `.venv/`, and runtime cache files are excluded by Git.

## License

Add a license file before publishing this repository for public reuse.