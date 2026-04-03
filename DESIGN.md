# Design Direction

Visual and UX design direction for the Claude Code Getting Started Guide. Complements `CLAUDE.md` (technical blueprint) — this doc covers how it should look and feel.

## Design Philosophy

- **Product onboarding, not developer docs** — Think Notion's first-run experience. Friendly, visual, guided. Not a reference manual.
- **One thing at a time** — Progressive disclosure. Each screen has one job. Technical details hide behind expandable sections or tooltips.
- **Show what success looks like** — Every action has a verification block. Users always know if they did it right.
- **Celebrate progress** — Small wins matter. Acknowledge completion of each step. Confetti at the finish line.
- **Accessible by default** — Large type, generous spacing, high contrast, motion respects `prefers-reduced-motion`.

## Visual Direction

### Theme

Dark theme primary. Matches the terminal aesthetic users are about to enter. Clean, not gloomy.

### Color Palette

| Role | Token | Value |
|---|---|---|
| Background | `slate-950` | `#0a0a0f` |
| Surface | `slate-900` | `#111118` |
| Primary accent | `orange-500` | Claude branding, CTAs, active states |
| Success | `emerald-500` | Verification checks, completed steps |
| Text (primary) | `slate-100` | Body copy |
| Text (secondary) | `slate-400` | Labels, hints |
| Terminal bg | `gray-950` | Slight transparency |

### Typography

- Large body text — nothing below 16px
- Generous line height and spacing
- Readable at a glance; scannable headings
- Monospace for commands and terminal output only

### Imagery

- Illustrations over screenshots — screenshots go stale, illustrations stay friendly and maintainable
- Simple, flat style that matches the dark theme
- Use diagrams to explain concepts (what a terminal is, what a directory looks like)

## Animation & Motion Patterns

All animations use the Motion library (`motion.div`).

- **Step transitions** — Slide left/right based on navigation direction. Quick and smooth, not bouncy.
- **Terminal typing effect** — Characters appear one at a time in the `TerminalSimulator`. Feels real without being slow.
- **Progress indicators** — Sidebar checkmarks and progress bar animate on completion.
- **Celebration** — Confetti or equivalent on finishing the final step. One moment of delight.
- **Reduced motion** — All animations respect `prefers-reduced-motion`. Instant transitions, no typing effect, static confetti.

Keep animations subtle and purposeful. If an animation doesn't help the user understand where they are or what changed, remove it.

## UX Patterns

### Navigation

- **Sidebar progress nav** — Always visible on desktop. Shows all steps, highlights current, marks completed. Collapsible on mobile.
- **Previous / Next buttons** — Bottom of each step. Show the title of the adjacent step as a preview.
- **Resume on return** — localStorage tracks progress. Returning visitors see "Continue where you left off."

### Platform Awareness

- Auto-detect OS on first visit (macOS / Windows / Linux)
- Default to detected platform; always allow manual override via tabs
- Remember selection across steps

### Commands & Verification

- **Copy button** on every command block — one click, copied
- **"What you should see"** verification block after every action — shows expected output or a visual
- Full commands only — never abbreviate with `...`

### Jargon Handling

- Technical terms get a `<Tooltip>` with a plain-English definition
- Built-in glossary covers: terminal, directory, package manager, API key, MCP, repository
- If a term can't be explained in one sentence, it needs its own section

### Conditional Content

- Terminal basics step is opt-in ("New to the terminal?")
- Platform-specific content uses tabs, not separate pages

## Reference Sites

| Site | What to borrow |
|---|---|
| **Notion onboarding** | Learn by doing, no blank states, guided first actions |
| **Linear** | Visual polish, minimal UI, confidence in every interaction |
| **Stripe docs** | Dark theme, platform tabs, copy buttons, code blocks |
| **clig.dev** | CLI UX principles, progressive complexity |

## Anti-Patterns

Things this site should never do:

- **Wall of text** — If a section is more than a short paragraph, break it up or hide details
- **Jargon without explanation** — Every technical term gets a tooltip or inline definition
- **Screenshots that go stale** — Use illustrations; only screenshot when absolutely necessary
- **More than one action per screen** — Each step asks the user to do one thing
- **Skipping verification** — Never tell the user to run something without showing what success looks like
- **Assuming terminal knowledge** — The audience has never opened a terminal; write accordingly
