# TTech API

Connects Claude Code to the TTech API server at `https://mcp.ttechapi.com/mcp`, so Claude can read YouTube, stock market, movie and quote data as tools.

## What the plugin adds

- **The TTech API server**: a remote MCP server over HTTP. You sign in with your TTech account through OAuth. No API key goes into any file.
- **Skills**:
  - `youtube-research`: search, video details, transcripts and comments, with paging and credit use in mind.
  - `contact-finder`: find channels by keyword, then look up their public contact details.

## Tools

All tools are read-only.

| Area | Tools |
| --- | --- |
| YouTube | `youtube_search`, `youtube_video`, `youtube_channel`, `youtube_transcript`, `youtube_comments`, `youtube_playlist` |
| YouTube creator contacts | `youtube_contact_search`, `youtube_channel_contact` |
| Stock market | `stocks_search`, `stocks_quotes`, `stocks_history`, `stocks_financials`, `stocks_news` |
| Movies and TV shows | `movies_search`, `movies_title`, `movies_person`, `movies_discover` |
| Quotes | `quotes_search`, `quotes_random` |

## Install and sign in

1. Install the plugin. In your shell:

   ```sh
   claude plugin marketplace add <owner>/<repo>
   claude plugin install ttech@ttech
   ```

   Or, inside a Claude Code session (v2.1.275 or later): `/plugin install ttech --marketplace <owner>/<repo>`
2. In Claude Code, run `/mcp`, choose the `ttech` server and sign in.
3. A TTech page opens in your browser. Sign in with your TTech account and press Allow.

## Credits

Each tool call spends credits from your TTech balance. Each tool's description shows its cost per call.

## Privacy

Claude sends the arguments of each tool call (for example a search query or a video ID) to the TTech API, which answers with public third-party data. How TTech handles data is described in the [privacy policy](https://ttechapi.com/privacy). Use of the service is covered by the [terms](https://ttechapi.com/terms).

## Links

- Documentation: https://ttechapi.com/ai-agents
- Privacy policy: https://ttechapi.com/privacy
- Terms: https://ttechapi.com/terms
- Support: hello@ttechapi.com
