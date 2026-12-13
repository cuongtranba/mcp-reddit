# @cuongtran001/mcp-reddit

An MCP server for [reddit.com](https://www.reddit.com/), built with [mcp-anything](https://github.com/cuongtranba/mcp-anything). It works through **your own logged-in browser session**, driven by [agent-browser](https://github.com/vercel-labs/agent-browser).

> ⚠️ Automating a website with your own account may break its terms of service and can get your account restricted. This is a personal, local tool: it acts as you at human speed and stops at the first security challenge. Your cookies never leave your machine.

## Requirements

- [Bun](https://bun.sh) ≥ 1.4
- [agent-browser](https://github.com/vercel-labs/agent-browser) ≥ 0.37 (`npm i -g agent-browser && agent-browser install`)

## Install

```sh
bunx @cuongtran001/mcp-reddit install --client claude-code   # or claude-desktop, cursor, print
bunx @cuongtran001/mcp-reddit login                          # log in once; --from dia|chrome reuses a browser you are signed in to
bunx @cuongtran001/mcp-reddit eval                           # prove the tools work on your account
```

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
