<div align="center">

# Lesson Notes to Notion

**A Claude skill that turns quick class notes into study sheets in Notion.**

[![Release](https://img.shields.io/github/v/release/D-henrique/fichamento-aula-notion?label=release&color=3346E0)](https://github.com/D-henrique/fichamento-aula-notion/releases/latest)
[![License: MIT](https://img.shields.io/badge/license-MIT-0C8467)](LICENSE)

**English** · [Português](README.pt-BR.md)

</div>

## About

You paste your notes and the link to the lesson page. Claude builds the study sheet and writes it straight into Notion, with no copy and paste. It works for any course: college, graduate programs, online or short courses.

The skill is written in Brazilian Portuguese and writes its sheets in Portuguese by default. To get another language, ask for it in your message.

## Features

- **A fixed structure:** objective, summary, key concepts, step by step, practical example, watch-outs, connections and quick review.
- **Real Notion callouts**, with an icon and a color for each kind of highlight.
- **Faithful to your notes:** it adds explanations, then tells you in the chat what it added and what is worth checking.
- **Nothing gets erased:** if the page already has content, the sheet goes at the end.

## Requirements

1. **Claude** (app, claude.ai or Claude Code).
2. **A Notion account connected to Claude** ([how to connect](#connecting-notion)).
3. **A lesson database in Notion** that Claude can access ([how to set it up](#the-lesson-database)). This is what gives the best results.

## The lesson database

Create a Notion database where **each lesson is a page**. With it, Claude knows which course and subject a lesson belongs to, finds the page by its title and connects it to lessons you have already written up.

For a quick start, [duplicate the database template in Notion](https://carpal-science-b5a.notion.site/Fichamento-de-Aulas-Modelo-448f187894c281fd8e51dc163564836e). The template is in Portuguese. To build your own instead, here is a simple model:

| Property | Type | Purpose |
|---|---|---|
| Lesson | Title | Lesson name |
| Course or subject | Select | Group and relate lessons |
| Module | Text or select | Optional |
| Date | Date | Optional |

The database can be a page of its own or sit inside another page (a "Class Journal", for example). Organize it however you like: the skill does not depend on these names. Just make sure Claude's connection can access it.

The skill also works with a link to a standalone page, but without the context of your other lessons.

## Installation

Pick **one** option.

### Claude app or claude.ai

1. Download [fichamento-aula-notion.zip](https://github.com/D-henrique/fichamento-aula-notion/releases/latest/download/fichamento-aula-notion.zip).
2. In **Settings > Capabilities**, turn on code execution and file creation.
3. Open **Customize > Skills**, click **+** and upload the .zip. In newer versions the path is **Plugins > Add**.

Menu names change over time; if you can't find them, see the [official guide](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

> **Claude Code requires a paid plan** (Pro, Max, Team or Enterprise) or a Claude Console account. The free claude.ai plan does not include Claude Code.

### Claude Code, as a plugin

```bash
claude plugin marketplace add D-henrique/fichamento-aula-notion
```

```bash
claude plugin install fichamento-aula-notion@fichamento-aula-notion
```

### Claude Code, copying the folder

```bash
git clone https://github.com/D-henrique/fichamento-aula-notion.git
```

macOS and Linux:

```bash
mkdir -p ~/.claude/skills && cp -r fichamento-aula-notion/skills/fichamento-aula-notion ~/.claude/skills/
```

Windows (PowerShell):

```powershell
New-Item -ItemType Directory -Force "$HOME\.claude\skills" | Out-Null
Copy-Item -Recurse -Force fichamento-aula-notion\skills\fichamento-aula-notion "$HOME\.claude\skills\"
```

## Connecting Notion

**App or claude.ai:** in the connector settings, search for **Notion**, connect it and authorize your workspace.

**Claude Code:**

```bash
claude mcp add --scope user --transport http notion https://mcp.notion.com/mcp
```

Then, inside Claude Code, run `/mcp` and finish signing in.

## Usage

1. Create the lesson page in your database (it can be blank).
2. In Claude, paste your notes and the page link:

```text
Write up this lesson in English: https://www.notion.so/your-page

shapiro-wilk test - normality. h0 = data is normal. p<0.05 rejects.
only for small/medium samples. use before student's t.
```

3. Claude writes the sheet into the page and replies in the chat with what it added and what to check against the lesson.

## Customize

The skill is a single text file: [`SKILL.md`](skills/fichamento-aula-notion/SKILL.md). Edit it freely:

- **Sheet template:** add, remove or reorder sections.
- **Callouts:** change icons, colors and how many go in each sheet.
- **Language and tone:** the default is Brazilian Portuguese.
- **Your course:** describe your subjects, teachers or database name so Claude gets it right more often.

If you installed from the .zip, edit the file, zip the `fichamento-aula-notion` folder again and upload it.

## Good to know

- Your notes and the content of the pages Claude opens are processed by Claude. Don't include sensitive data.
- The sheet expands your notes with explanations and examples. Check the important points against your course material.

## Contributing

Suggestions and problems: open an [issue](https://github.com/D-henrique/fichamento-aula-notion/issues) or a pull request.

## License

[MIT](LICENSE)
