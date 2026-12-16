# MangaGen MCP Server

[![Indexed on TensorBlock MCP Index](https://mcp-index.tensorblock.co/v1/servers/github-mangagen-io-mangagen-mcp-e07f5000/badge.svg)](https://www.tensorblock.co/mcp/servers/github-mangagen-io-mangagen-mcp-e07f5000)

Turn a script into manga and comic pages and voiced anime clips, with consistent characters across a whole chapter, from inside Claude, Cursor, VS Code or any MCP client.

MangaGen's MCP server is hosted. There is nothing to install or run: add the URL below to your client and sign in.

```
https://api.mangagen.io/api/creator/mcp/
```

- **Transport:** Streamable HTTP
- **Auth:** OAuth 2.1 with dynamic client registration. Your client opens a MangaGen page where you approve the connection with your Google account.
- **Official MCP Registry:** `io.mangagen/mangagen`
- **Website:** https://www.mangagen.io
- **Docs:** https://www.mangagen.io/guides/how-to-use-mangagen-mcp

## What it does

- **Script to comic:** create a chapter from a script. Your assistant extracts every character, prop and location and writes the page plan with its own model; MangaGen draws reference sheets and full pages with your dialogue lettered into speech bubbles.
- **Consistent characters:** every recurring character, prop and place gets a reference sheet that is attached to every page it appears on. Outfit changes are versions with the same face.
- **Edit and redo:** redraw or edit any single page with a text instruction, restructure a page, or refresh references. The rest of the chapter stays unchanged.
- **Anime video:** turn pages into voiced 768p anime clips (4–12 seconds each), with a voice per character and optional lip sync. Each clip continues from the last frame of the previous one.
- **Finish and share:** export a chapter as a PDF and publish it in the MangaGen reader.

Art styles include Shonen, Shoujo and Seinen (black and white), Anime, Webtoon (manhwa), American comic, Realistic, Pixar-style 3D, Ghibli-inspired and Chibi.

## Connect

### Claude (web and desktop)

Settings → Connectors → Add custom connector. Name it MangaGen and paste the server URL. Full walkthrough: [How to make comics in Claude](https://www.mangagen.io/guides/how-to-make-comics-in-claude).

### Claude Code

```bash
claude mcp add --transport http mangagen https://api.mangagen.io/api/creator/mcp/
```

Add `--scope user` to make it available in every project.

### Cursor

[Add to Cursor](cursor://anysphere.cursor-deeplink/mcp/install?name=mangagen&config=eyJ1cmwiOiAiaHR0cHM6Ly9hcGkubWFuZ2FnZW4uaW8vYXBpL2NyZWF0b3IvbWNwLyJ9), or add this to `~/.cursor/mcp.json`:

```json
{
  "mcpServers": {
    "mangagen": { "url": "https://api.mangagen.io/api/creator/mcp/" }
  }
}
```

### VS Code

```bash
code --add-mcp '{"name":"mangagen","type":"http","url":"https://api.mangagen.io/api/creator/mcp/"}'
```

### Other clients

Any client that supports remote MCP servers over Streamable HTTP with OAuth works. Point it at the server URL.

## Example prompts

1. "Check my MangaGen credit balance."
2. "Create a new MangaGen comic in the Shonen style from this script. Show me the characters, props and backgrounds before generating anything."
3. "Generate the reference sheets, then plan the pages with speech bubbles and show me the plan for pages 1–3."
4. "Generate page images for the whole chapter and show me pages 1–3."
5. "On page 2, make Kai look more tired."
6. "Make videos of pages 1–3 with automatic duration. Tell me the cost first."
7. "Export the chapter as a PDF and publish it. Give me the link."

## Tools

About 40 tools, grouped by what they do. Read-only tools are annotated `readOnlyHint`; tools that delete or overwrite are annotated `destructiveHint`.

| Area | Tools |
|---|---|
| Account | `get_credit_balance`, `get_media_pricing`, `buy_credits` |
| Stories and chapters | `create_chapter_from_script`, `replace_chapter_script`, `client_llm_steps`, `find_resources`, `get_resource`, `update_resource_metadata`, `delete_resources`, `get_comic_agent_state`, `open_comic_workspace` |
| Characters, props and places | `list_assets`, `create_asset`, `create_asset_version`, `generate_character_version_prompt`, `start_asset_sheet_generation`, `generate_asset_image`, `get_asset_image_status`, `upload_asset_reference_image`, `set_chapter_asset_membership`, `refresh_chapter_references` |
| Pages | `plan_pages`, `save_page_prompt`, `search_pages_reference_map`, `restructure_page`, `generate_images`, `edit_page_image`, `show_images` |
| Video and voice | `prepare_video_prompt`, `generate_videos`, `enhance_chapter_videos`, `manage_character_voices`, `generate_dialogue_audio`, `lip_sync_character` |
| Jobs | `get_media_batch_status`, `control_media_work` |
| Finish | `prepare_chapter_pdf_export`, `set_chapter_publication` |
| Sign-in | `approve_browser_sign_in` |

## Pricing

Connecting, browsing your work and checking prices are free. Generation uses MangaGen credits from one-time packs (from $5 for 300 credits, no subscription): for example 4 credits per reference sheet or page and 2 credits per second of video. Paid actions are quoted before they run. See [pricing](https://www.mangagen.io/pricing).

## How consistency works

MangaGen plans the whole chapter as one continuous sequence, tracks positions, facing and held objects from panel to panel, keeps left and right consistent with fixed landmarks, and checks each page against the page before. Details: [How MangaGen works](https://www.mangagen.io/guides/how-mangagen-works).

## Support

mangagen.io@gmail.com · [Privacy policy](https://www.mangagen.io/privacy) · [Terms](https://www.mangagen.io/terms)

This repository documents the hosted server. The server itself is operated by MangaGen and is not open source.
