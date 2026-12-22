# @cuongtran001/mcp-reddit

An MCP server for [reddit.com](https://www.reddit.com/), built with [mcp-anything](https://github.com/cuongtranba/mcp-anything). It works through **your own logged-in browser session**, in your installed Chrome.

> ⚠️ Automating a website with your own account may break its terms of service and can get your account restricted. This is a personal, local tool: it acts as you at human speed and stops at the first security challenge. Your cookies never leave your machine.

## Requirements

- [Bun](https://bun.sh) ≥ 1.5
- Google Chrome, or another Chromium-based browser (tools use it on a separate empty profile, never your own)
- Only to change the tools: [agent-browser](https://github.com/vercel-labs/agent-browser) ≥ 0.37 (`npm i -g agent-browser`)

## Install

Until this package is on npm, run it from GitHub with bun:

```sh
claude mcp add mcp-reddit -- bunx github:cuongtranba/mcp-reddit serve   # Claude Code; other clients: command "bunx", args ["github:cuongtranba/mcp-reddit", "serve"]
bunx github:cuongtranba/mcp-reddit login                                 # log in once; --from dia|chrome reuses a browser you are signed in to
bunx github:cuongtranba/mcp-reddit eval                                  # prove the tools work on your account (--writes also posts and cleans up)
bunx github:cuongtranba/mcp-reddit doctor                                # check Chrome, the keychain and saved state
```

Once it is published as `@cuongtran001/mcp-reddit`, `bunx @cuongtran001/mcp-reddit install --client claude-code` (or `claude-desktop`, `cursor`, `print`) adds it for you.

### Over HTTP

To run one server that several clients share, serve it over MCP Streamable HTTP (protocol 2026-07-28, older clients too) and sign clients in with OAuth:

```sh
bunx github:cuongtranba/mcp-reddit serve --http --port 7341
claude mcp add --transport http mcp-reddit http://127.0.0.1:7341/mcp
```

The first time a client connects, your browser shows a consent page: press **Allow**. If you are not logged in to Reddit yet, a browser window opens at its login page; log in there, and you go back to the client. A client that asked only for `read` is asked again for `write` the first time it posts or deletes. `bunx github:cuongtranba/mcp-reddit clients` lists approved clients; `clients revoke all` ends their access. The server listens on 127.0.0.1 only and refuses web pages from other origins.

### As one executable

From a checkout, build a single file that runs without Bun and starts faster:

```sh
bun install && bun run compile
./dist/mcp-reddit install --client claude-code   # or claude-desktop, cursor, print
```

It runs only on the kind of machine you built it on. On macOS, choose **Always Allow** when the keychain asks about it.

## Tools

| Tool | Effect | What it does |
| --- | --- | --- |
| `reddit_search_posts` | read | Search posts by keyword. |
| `reddit_get_post` | read | A post with its text and the comments loaded on its page. |
| `reddit_create_post` | write | Publish a text post in a subreddit. |
| `reddit_comment` | write | Reply to a post with a top-level comment. |
| `reddit_delete_post` | destructive | Delete one of your own posts. |
| `reddit_delete_comment` | destructive | Delete one of your own comments. |

Login required (`login --from dia|chrome` reuses a browser you are signed in to). Write evals post on r/test and delete what they post.

**Known gaps:** `create_post` passed its write eval during development but failed in the last run (Reddit did not accept the Post click within 25 s), and `delete_post` is proven only as that eval's cleanup. Run `eval --writes` before relying on them.

This package replaces the Reddit manifest bundled in mcp-anything 0.1.0. Your saved Reddit login (`~/.mcp-anything`) carries over.

## Development

This repository is a site package: `manifest.json` describes the site and mcp-anything does the rest. See [AGENTS.md](AGENTS.md).

## License

Apache-2.0
