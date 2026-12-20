# MCP Docs Server

A sample [Model Context Protocol](https://modelcontextprotocol.io/) server built with FastMCP for the [MCP crash course](https://github.com/emarco177/mcp-crash-course). Use it to see how a client finds a documentation page, reads it, and answers a question using two Python tools.

Try asking **In MCP 2026-07-28, how does a Streamable HTTP client cancel a request? Quote and link the transports spec.**

| Tool | Example input | What comes back |
| --- | --- | --- |
| `search_docs` | `{"query": "transports/streamable-http"}` | A list of matching documentation URLs |
| `read_doc` | `{"url": "https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http"}` | The page text, including the Cancellation section |

Pass a URL returned by the first tool to the second. The server reads only from its index. It never fetches an arbitrary URL supplied by a caller.

## Run locally

With [uv](https://docs.astral.sh/uv/) installed, run these commands from a terminal.

```sh
git clone https://github.com/emarco177/mcp-docs-server.git
cd mcp-docs-server
uv sync --locked
uv run --locked fastmcp inspect docs.py:server
```

The project selects Python 3.12. [pyproject.toml](pyproject.toml) declares FastMCP and HTTPX. [uv.lock](uv.lock) pins the resolved packages. The inspection should list both tools. To serve them over Streamable HTTP, run the following and leave the terminal open.

```sh
uv run --locked fastmcp run docs.py:server --transport http --host 127.0.0.1 --port 8000
```

Connect your MCP client to `http://127.0.0.1:8000/mcp`. For a client that launches its own stdio process, use `uv run --locked python docs.py` from the repository root.

## Deploy from GitHub

1. Fork this repository and sign in to [FastMCP Gateway](https://horizon.prefect.io/).
2. Choose **MCP Servers → Add server → Hosted**. Review the GitHub app permissions and grant access to your fork.
3. Select the fork on `main`. Choose a unique server name. The server and its dependencies are at the repository root.
4. Use `docs.py:server` as the entry point. Here, `server` is the FastMCP instance in [docs.py](docs.py). Under **Use a different file**, enter [uv.lock](uv.lock) for dependencies. Keep [pyproject.toml](pyproject.toml) beside it. The server needs no API keys or environment variables.
5. Review the hosting plan, then choose **Deploy Server**. When the deployment is live, copy the full URL ending in `/mcp`. Keep Gateway authentication enabled and check **Access → Members** and **Permissions** before sharing.

## Connect Deep Agents Code

Save the following in a local `.mcp.json` file. Replace the URL with the one from your deployment.

```json
{
  "mcpServers": {
    "mydocs": {
      "type": "http",
      "url": "https://YOUR-SERVER.fastmcp.app/mcp",
      "auth": "oauth"
    }
  }
}
```

With [Deep Agents Code](https://docs.langchain.com/oss/deepagents/code/overview) configured, run `dcode mcp login mydocs --mcp-config .mcp.json`. Verify the client, callback and permissions before approving. Start `dcode`, open `/mcp` and check for both tools. Ask the question above and compare the answer with the [Streamable HTTP spec](https://modelcontextprotocol.io/specification/2026-07-28/basic/transports/streamable-http#cancellation).

## Why the server uses memory

At startup, [docs.py](docs.py) downloads the [MCP documentation export](https://modelcontextprotocol.io/llms-full.txt) and indexes the pages in memory. Writing a cache beside the Python file failed on a read-only cloud filesystem. This version needs outbound network access at startup and refreshes the index when the process restarts.

## Clean up

When you finish, delete the deployment in FastMCP Gateway under the server's **Settings**, and remove the `mydocs` entry from your local `.mcp.json`.
