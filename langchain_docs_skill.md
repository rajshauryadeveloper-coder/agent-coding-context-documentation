---
name: langchain-docs-skill
description: >-
  Use whenever writing, reviewing, debugging, planning, or answering questions about code or systems
  built on LangChain, LangGraph, LangSmith, Deep Agents (deepagents / Deep Agents Code), LangSmith
  Fleet, or OpenWiki. Trigger on imports like `langchain`, `langgraph`, `langchain_core`,
  `langchain_community`, `deepagents`; on mentions of chains, agents, tools, runnables, StateGraph,
  checkpointers, MessagesState, create_react_agent, middleware, LangSmith tracing/evaluation, or Fleet;
  and on error messages or stack traces referencing these packages — even if the user never says
  "LangChain" by name. Consult this skill BEFORE writing any non-trivial LangChain/LangGraph/LangSmith/
  Deep Agents code from memory, because these APIs move fast and change across versions, so
  memorized/training-data knowledge of them goes stale quickly and is a common source of broken code.
---

# LangChain Documentation Lookup

LangChain's ecosystem (LangChain, LangGraph, LangSmith, Deep Agents, Fleet, OpenWiki) ships frequent breaking changes — legacy `Chain` classes gave way to LCEL, `create_react_agent` moved into `langgraph.prebuilt`, checkpointer APIs have been reworked, and Deep Agents' middleware API is still evolving. Writing non-trivial code from memory risks targeting APIs that no longer exist. Ground anything beyond trivial, stable basics in the live documentation below, in order of preference.

## Step 1 — Prefer the official MCP servers, if available

Two complementary MCP servers expose the docs for live, structured queries:

| Server | URL | Covers |
|---|---|---|
| `docs-langchain` | `https://docs.langchain.com/mcp` | Conceptual guides, how-tos, tutorials, product docs — LangChain, LangGraph, LangSmith, Deep Agents, Fleet, OpenWiki |
| `reference-langchain` | `https://reference.langchain.com/mcp` | API reference — exact classes, methods, parameters, signatures for every LangChain package |

Check your current tool/connector list first. If neither is connected but your environment supports adding MCP servers, add both (connecting just one gives an incomplete picture):

- **Claude Code**: `claude mcp add --transport http docs-langchain https://docs.langchain.com/mcp` and the same command with `reference-langchain https://reference.langchain.com/mcp`. Add `--scope user` to make them available in every project instead of just the current one.
- **Claude Desktop**: Settings → Connectors → add both URLs.
- **Codex CLI**: `codex mcp add langchain-docs --url https://docs.langchain.com/mcp` and `codex mcp add langchain-reference --url https://reference.langchain.com/mcp`.
- **Cursor / VS Code**: add both URLs to the MCP settings JSON (`"mcpServers"` in Cursor, `"servers"` in VS Code — each entry is just `{ "url": "..." }`).
- **Deep Agents Code**: add both to `~/.deepagents/.mcp.json` (user-level) or a project `.mcp.json`, each as `{ "type": "http", "url": "..." }`, then restart `dcode` (or run `/mcp` in an interactive session to check status).
- **Antigravity**: add both URLs to the MCP settings JSON as `{ "serverUrl": "..." }`.
- **Any other MCP-capable agent**: the same two URLs work as standard HTTP MCP servers — adapt the JSON key names (`url` / `serverUrl` / `type`+`url`) to whatever that tool expects.

Once connected, use `reference-langchain` when you need an exact signature, parameter list, or class definition, and `docs-langchain` when you need conceptual or how-to guidance — check both when in doubt, before writing code.

## Step 2 — No MCP support? Fetch the docs directly over the web

If your environment only has web fetch/browse/search (no MCP), work from the plain-text doc tree instead:

1. Fetch `https://docs.langchain.com/llms.txt` — the root index. It lists every section's own sub-index (with page counts) plus top-level pages.
2. Jump straight to the section index that matches the topic rather than paging through the root index:
   - LangChain, Python: `https://docs.langchain.com/oss/python/langchain/llms.txt`
   - LangGraph, Python: `https://docs.langchain.com/oss/python/langgraph/llms.txt`
   - Deep Agents (SDK), Python: `https://docs.langchain.com/oss/python/deepagents/llms.txt`
   - All Python OSS docs (superset of the three above): `https://docs.langchain.com/oss/python/llms.txt`
   - All JavaScript/TypeScript OSS docs: `https://docs.langchain.com/oss/javascript/llms.txt`
   - LangSmith platform: `https://docs.langchain.com/langsmith/llms.txt` (Python/JS SDK reference subsets live at `.../langsmith/python/llms.txt` and `.../langsmith/javascript/llms.txt`; the REST API reference is under `.../langsmith/smith-api/`)
   - LangSmith Fleet (no-code agent platform): pages under `https://docs.langchain.com/langsmith/fleet/`
   - Deep Agents Code (terminal coding agent product, not the SDK): pages under `https://docs.langchain.com/oss/deepagents/code/`
   - OpenWiki: pages under `https://docs.langchain.com/oss/openwiki/`
3. Fetch the specific page. Any page under `docs.langchain.com` renders as clean markdown when you append `.md` to its URL — e.g. `https://docs.langchain.com/oss/python/langgraph/graph-api.md`.
4. For exact API signatures, prefer the corresponding page under `https://reference.langchain.com` (same `.md`-suffix trick applies there).
5. If it's unclear which page covers a topic, web search `site:docs.langchain.com <topic>` or `site:reference.langchain.com <topic>` rather than guessing.

## Step 3 — Working with the code

- Don't guess at import paths, class names, function signatures, or config keys for `langchain`, `langchain_core`, `langchain_community`, `langgraph`, `langsmith`, or `deepagents` — verify via Step 1 or 2 first.
- Note when a lookup changed what you would have written from memory — e.g. "confirmed via the LangGraph docs that `create_react_agent` now lives in `langgraph.prebuilt`, not `langgraph.graph`." This is a common source of breakage worth flagging.
- If a docs lookup fails or is inconclusive, say so explicitly rather than silently falling back to memorized, possibly-outdated APIs.
- Pay extra attention to version-sensitive areas: LCEL vs. legacy `Chain` classes, LangGraph checkpointer APIs, `StateGraph` / `MessagesState` patterns, and Deep Agents' agent/tool/middleware APIs — all have changed materially across releases.

## Quick reference

| Need | Use |
|---|---|
| Full doc index | `https://docs.langchain.com/llms.txt` |
| Conceptual/how-to docs (MCP) | `docs-langchain` → `https://docs.langchain.com/mcp` |
| API reference (MCP) | `reference-langchain` → `https://reference.langchain.com/mcp` |
| Any docs page as clean markdown | append `.md` to its `docs.langchain.com` or `reference.langchain.com` URL |
| MCP setup instructions for other tools | `https://docs.langchain.com/use-these-docs` |