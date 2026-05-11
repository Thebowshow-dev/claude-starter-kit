# When You Need a Vault (and When You Don't)

A vault is a knowledge base. Obsidian, Notion, Logseq, whatever flavor. It sits next to your workspace and holds the durable stuff: research notes, reading highlights, frameworks, daily logs, evergreen notes you'll reference months from now.

Most people don't need one. A few people absolutely do. Here's how to tell which one you are.

## The frame

**PARA is the workspace. The vault is the library.**

The workspace is where work happens. Projects start, projects finish, projects archive. It's organized around action.

The library is where knowledge lives. It's organized around topics and ideas, not deadlines. You revisit it. You query it. It compounds.

You can have a workspace without a library. You can't have a useful library without a workspace to feed it.

## The decision

Answer these honestly:

1. **Do you accumulate reference material you want to query later?** Research papers, transcripts of conversations, deep technical docs, reading highlights, meeting notes that aren't tied to a single project.

2. **Do you do the same kind of intellectual work repeatedly, where durable knowledge compounds?** Examples: a researcher building up a literature base, a writer with a topic they write about often, a product manager tracking the same competitors over years, an investor tracking the same markets.

3. **Have you ever thought "I know I read about this six months ago, where did I put it?"** more than once a month?

If you answered no to all three: you don't need a vault. PARA plus RPI is enough. Adding a vault on top is overhead with no payoff.

If you answered yes to one: a vault is optional. You'd benefit, but it's not urgent.

If you answered yes to two or three: you need a vault. The pain you're feeling is the pain a vault solves.

## Two example users

**Josh (no vault needed for most of his work):** Product manager. Projects start, projects finish. His reference material is light (a few templates, a few research files). PARA + RPI handles 95% of his work. He does have a personal Obsidian vault for life knowledge and content, but his daily Cowork work runs fine without it.

**Tyler (vault is the unlock):** Researcher (think academic or industry research). Downloads hundreds of papers a year. Constantly needs to ask "what did I conclude about X last year?" His PARA folders fill up with active projects, but the underlying research lives in a queryable vault. Without one, he's burying papers in a Downloads folder he never opens.

If you sound more like Tyler, build the vault. If you sound more like Josh, don't.

## How to add a vault if you need one

You don't restructure your workspace. You add the vault as a peer folder, not nested inside PARA.

```
CLAUDE.md
MEMORY.md
Projects/          <- PARA
Areas/             <- PARA
Resources/         <- PARA
Archive/           <- PARA
vault/             <- The library (new)
  context/         <- Who you are, key people, tools, goals
  daily/           <- Daily notes (YYYY-MM-DD.md)
  intelligence/    <- Deep research, synthesized
  inbox/           <- Unprocessed captures, brain dumps
```

Then update the knowledge routing table in your `CLAUDE.md` so Claude knows the vault exists:

```markdown
| If you need to know... | Go here |
|---|---|
| Who I am and how I work | `vault/context/about-me.md` |
| What happened recently | `vault/daily/` (most recent first) |
| Deep research on a topic | `vault/intelligence/` |
| Unprocessed thoughts | `vault/inbox/brain-dump.md` |
```

That's it. The vault is now part of your workspace context. Your AI knows to look there when the routing table says so.

## Tools

You don't have to pick a specific tool. The vault is just folders and markdown files. But here's the lay of the land:

- **Obsidian** - Free, local-first, very fast, plugin ecosystem is enormous, markdown files live on disk so an AI can read them directly. Best for solo use, power-user friendly. Has a learning curve.
- **Notion** - Cloud-first, beautiful, easy onboarding, great for shared teams. Files don't live as plain markdown on disk, so AI integration is API-driven (more setup than Obsidian).
- **Logseq** - Free, local-first, outliner-style (every note is a bullet tree). Great for daily logging, less great for long-form research notes.
- **Plain folders with markdown files** - Boring but real. If you don't need bidirectional links or fancy graph views, a folder of `.md` files works fine. Many people start here and graduate to Obsidian when they need more.

I use Obsidian for my personal vault. It's the path of least resistance if you're already comfortable with files and folders.

## What goes in the vault, not in PARA

A useful rule of thumb:

- **Goes in Projects/** - "I'm working on X right now, it has a clear end date."
- **Goes in Areas/** - "I'm responsible for X on an ongoing basis."
- **Goes in Resources/** - "I'll reference X across multiple projects."
- **Goes in the vault** - "X is a piece of durable knowledge I might query in any future context, not tied to a specific project or area."

The vault is for things you want to find by topic, not by project. If you'd struggle to decide which project a note belongs to, that note probably belongs in the vault.

## The honest tradeoff

Adding a vault costs you:

- Setup time (a few hours to get the structure right).
- Daily discipline (capturing notes to the inbox, processing them on some cadence).
- A new tool to learn if you pick Obsidian or Notion.

It gives you:

- A queryable knowledge base that compounds over years.
- The ability to ask AI questions like "what have I read about X?" and get useful answers.
- A second brain that survives job changes, tool changes, and your own forgetting.

If you'd use it, build it. If you wouldn't, don't.

## Where this came from

The "second brain" idea is Tiago Forte's. The PARA-plus-vault setup is a common pattern in the Obsidian community. I learned the hard way that nesting the vault inside PARA folders is a bad idea (you end up with the same hierarchy problem you flattened away). Keep them as peers.
