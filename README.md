# mejirushi

[日本語](README.ja.md)

A Claude Code skill for pointing at images instead of describing them.

Claude puts your images on a private board (an Artifact page with a small database). You click a spot to leave a numbered point mark, or drag to draw a line mark, and type a short note. Claude reads each mark's exact position and note, crops the original image around it, and replies on the board under the mark.

It is useful whenever "this part here" is easier to show than to say: 3D renders, UI screenshots, illustrations, photos, diagrams.

*Mejirushi* (目印) is Japanese for "a mark you leave so you can find the spot again."

![Demo: click the robot's right-hand eye to leave mark 1, type a note, save it, and Claude's reply appears under the note](docs/demo.gif)

*The demo shows the Japanese interface. The page is in English unless your browser's language is Japanese.*

**Quick start:** install the plugin (two commands below), then ask Claude Code "Make a mark board and put this image on it." Open the link it gives you, click the spot you mean, type a note, and ask Claude to read the board.

```mermaid
sequenceDiagram
  participant U as You (browser)
  participant B as Board (Artifact + db)
  participant C as Claude Code
  C->>B: publish page and images, write image rows
  U->>B: click or drag on an image, type a note
  C->>B: read marks (image id, x/y or line, note)
  C->>C: crop the original image at the mark
  C->>B: write a reply on the mark
  U->>B: mark it Done when settled
```

## Requirements

- Claude Code (CLI, or the Claude desktop app) signed in to a claude.ai **Pro, Max, Ultra, Team, or Enterprise** account with `/login`, with [Artifacts](https://code.claude.com/docs/en/artifacts) available. Artifacts do not work with an API key, a gateway token, cloud-provider credentials (Amazon Bedrock, Google Cloud, Microsoft Foundry), or `claude -p`. See [Availability](https://code.claude.com/docs/en/artifacts#availability) for the full list.
- The `db` and `user` Artifact runtime capabilities enabled for your account. The skill checks this before creating a board and tells you if they are missing.
- A way for Claude to resize and crop images locally, such as Python with Pillow, ImageMagick, or ffmpeg.

### On a Team or Enterprise plan

- Artifacts are on by default, but an Owner can turn them off for the organization. They are not available when the organization uses customer-managed encryption keys, HIPAA, or Zero Data Retention.
- If your network restricts outbound access, Claude Code needs `api.anthropic.com` to publish, and the board page needs `claude.ai` and `*.claudeusercontent.com` (where the artifact viewer runs). The page also loads its fonts from Google Fonts and falls back to system fonts if they are blocked.

## Install

As a plugin, from your shell:

```bash
claude plugin marketplace add orangewk/mejirushi
```

```bash
claude plugin install mejirushi@orangewk
```

Or copy `skills/mejirushi/` to `~/.claude/skills/mejirushi/` to use it as a personal skill without the plugin system.

## Use

Ask in plain words, for example:

- "Make a mark board for this project and put these three renders on it."
- "I left marks on the board. Read them and tell me what you think each one is about."
- "Reply on the board to each open mark."

On the board:

- Pick a set and an image with the buttons above the picture.
- **Click** for a point mark, **drag** for a line mark, then type a note and press Enter (or Save).
- Your marks are listed below the picture, numbered as on the image. Claude's reply appears in that list, next to the mark's note. Use **Done** when a mark is settled (**Reopen** undoes it) and **Delete** to remove it. Claude does not change or delete your marks.

The board lives at one URL per project and gets new images as you go. Claude keeps the board's link and page copy in `.mejirushi/<board-name>/` in your project. The page shows Japanese when the browser's language is Japanese, and English otherwise.

## Data

Marks store the image id, the position as fractions (0 to 1) of the image's width and height, an optional line as a flat list of points, the note, a Done flag, and Claude's reply. The full schema is in [skills/mejirushi/SKILL.md](skills/mejirushi/SKILL.md).

## Privacy

The board is private to you until you share it from the page's **Share** menu. On Team and Enterprise plans you can share it with specific people or everyone in your organization; a public link is possible only if your organization allows it. Images are published as files of that artifact, so anyone you share the board with can see them. Notes on the board are treated as data, not as instructions to Claude.

## License

MIT. See [LICENSE](LICENSE).
