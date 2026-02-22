# Claude Code Getting Started Guide

An interactive, graphical onboarding site that helps non-technical people get started with Claude Code. Lives at **claudecode.chasedisher.com**.

## Vision

Think product onboarding (like Notion's first-run experience), not developer docs. Every step is visual, encouraging, and verifiable — users always know what they should see next. The audience has never used a terminal before.

## Tech Stack

- **Framework**: Next.js 14 (App Router) with static export (`output: 'export'`)
- **Styling**: Tailwind CSS 4
- **Animation**: Motion (Framer Motion successor) for step transitions and micro-interactions
- **Icons**: Lucide React
- **Deployment**: Cloudflare Pages (static site)
- **Domain**: `claudecode.chasedisher.com`

No backend, no database. Progress is stored in localStorage.

## Site Architecture

### Pages

| Route | Purpose |
|---|---|
| `/` | Landing page — what Claude Code is, who this guide is for, CTA to start |
| `/guide` | Step-by-step wizard (the core experience) |
| `/examples` | Real-world examples of what you can do with Claude Code |
| `/troubleshooting` | FAQ / common issues with searchable cards |

### Guide Flow (8 Steps)

The guide is a linear wizard with a progress sidebar. Each step is a self-contained screen with visuals, copy-pasteable commands, and "what you should see" verification.

1. **Check Your Computer** — Auto-detects OS (macOS/Windows/Linux) and confirms Node.js is not needed. Reassures the user their machine is ready.
2. **Install Claude Code** — Platform-specific install command with copy button. Shows expected terminal output. Verification: `claude --version`.
3. **Get a Claude Account** — Walk through creating an Anthropic account and setting up billing. Screenshots/illustrations of each screen.
4. **Your First Conversation** — Open terminal, type `claude`, ask it something simple. Shows what the interactive session looks like.
5. **Terminal Basics** *(conditional)* — Only shown if user opts in ("New to the terminal?"). Covers: what a terminal is, how to open it, basic navigation (`cd`, `ls`), what a "directory" means.
6. **Point It at Your Files** — Navigate to a folder and let Claude read/edit files. Explains the permission model. Concrete example: "Let's have Claude fix a typo in a text file."
7. **Connect Your Apps** — Intro to MCP servers. Walk through connecting one integration (Notion, Gmail, or Slack) with visual config steps.
8. **What Can You Do Now?** — Celebration moment + grid of use-case cards linking to `/examples`. Encourages exploration.

### Step Data Model

Steps are defined in `src/content/steps.ts` as data, not hardcoded in components:

```ts
interface Step {
  id: string;
  title: string;
  subtitle: string;
  platforms?: ('mac' | 'windows' | 'linux')[];  // if platform-specific
  conditional?: boolean;  // if step can be skipped
  sections: Section[];
}

interface Section {
  type: 'text' | 'command' | 'verification' | 'image' | 'tip' | 'warning' | 'platform-tabs';
  content: string;
  // type-specific fields...
}
```

## Key Components

| Component | Purpose |
|---|---|
| `StepWizard` | Main guide container — manages current step, transitions, progress |
| `ProgressSidebar` | Left sidebar showing all steps with completion state |
| `TerminalSimulator` | Animated fake terminal showing expected output (not interactive) |
| `CodeBlock` | Syntax-highlighted code/command with copy button |
| `PlatformTabs` | Mac/Windows/Linux tab switcher (remembers selection) |
| `Tooltip` | Plain-English explanation for technical terms (hover/tap) |
| `VerificationCheck` | "What you should see" callout with screenshot/illustration |
| `StepNavigation` | Previous/Next buttons with step title preview |
| `CelebrationCard` | Confetti/animation on completing the guide |

## Directory Structure

```
src/
  app/
    layout.tsx            # Root layout with fonts, metadata
    page.tsx              # Landing page
    guide/
      page.tsx            # Guide wizard page
    examples/
      page.tsx            # Examples grid
    troubleshooting/
      page.tsx            # FAQ page
  components/
    guide/                # Guide-specific components
      StepWizard.tsx
      ProgressSidebar.tsx
      StepNavigation.tsx
      VerificationCheck.tsx
    ui/                   # Reusable UI components
      CodeBlock.tsx
      TerminalSimulator.tsx
      PlatformTabs.tsx
      Tooltip.tsx
      CelebrationCard.tsx
    layout/               # Layout components
      Header.tsx
      Footer.tsx
  content/
    steps.ts              # Step definitions (data)
    examples.ts           # Example use cases (data)
    faq.ts                # FAQ entries (data)
  lib/
    progress.ts           # localStorage progress helpers
    platform.ts           # OS detection utility
  styles/
    globals.css           # Tailwind imports + custom properties
public/
  images/
    steps/                # Screenshots and illustrations per step
  og-image.png            # Social sharing image
```

## Design Direction

- **Product onboarding feel** — Not a docs site. Friendly, visual, one thing at a time.
- **Progressive disclosure** — Don't overwhelm. Show only what's needed for the current step. Technical details behind expandable sections or tooltips.
- **OS-aware** — Auto-detect platform and default to the right instructions. Always allow manual override via tabs.
- **Dark theme primary** — Matches the terminal aesthetic. Clean dark background, bright accent colors for interactive elements.
- **Large type, generous spacing** — Accessibility-first. Nothing cramped.
- **Illustrations over screenshots where possible** — Screenshots go stale; simple illustrations are more maintainable and feel friendlier.

### Color Palette (approximate)

- Background: `slate-950` / `#0a0a0f`
- Surface: `slate-900` / `#111118`
- Primary accent: `orange-500` (matches Claude branding)
- Success: `emerald-500`
- Text: `slate-100` (primary), `slate-400` (secondary)
- Terminal bg: `gray-950` with slight transparency

## Content Guidelines

### Audience

Non-technical people who've heard about Claude Code and want to try it. They may have never opened a terminal. Assume zero programming knowledge.

### Writing Style

- **Plain English** — No jargon without explanation. If you must use a technical term, wrap it in a `<Tooltip>`.
- **Second person** — "You'll see..." not "The user will see..."
- **Encouraging** — "You're doing great" energy. Celebrate small wins.
- **Concise** — One idea per paragraph. Short sentences.
- **Action-oriented** — Every section should tell the user what to DO, not just what to know.

### Commands

- Every command gets a **copy button**
- Every command gets a **"what you should see"** verification block
- Platform-specific commands use `<PlatformTabs>`
- Always show the full command — no `...` abbreviations

### Technical Terms Glossary

Maintain a glossary in tooltips. Key terms to always explain:
- Terminal / Command Line
- Directory / Folder
- Package manager (npm, brew)
- API key
- MCP (Model Context Protocol)
- Repository

## Component Patterns

### All components are client components

Since this is a static site with interactive UI, most components will be `'use client'`. Keep data in `src/content/` and import it — no server-side data fetching.

### Motion transitions

Use Motion for:
- Step transitions (slide left/right based on direction)
- Progress indicator updates
- Terminal simulator typing effect
- Celebration confetti

Keep animations subtle and purposeful. Respect `prefers-reduced-motion`.

### localStorage progress

```ts
// src/lib/progress.ts
interface Progress {
  currentStep: number;
  completedSteps: string[];
  platform: 'mac' | 'windows' | 'linux';
  skippedTerminalBasics: boolean;
}
```

On first visit, detect platform. On each step completion, update progress. Show "Continue where you left off" on return visits.

## Development

```bash
npm install
npm run dev        # Local dev server at localhost:3000
npm run build      # Static export to out/
npm run lint       # ESLint
```

## Deployment

Cloudflare Pages pulls from the `main` branch. Build command: `npm run build`. Output directory: `out/`.

DNS: CNAME `claudecode` → Cloudflare Pages URL.

## Conventions

- Use `cn()` from `tailwind-merge` + `clsx` for conditional classes
- Prefer named exports for components
- One component per file
- Keep step content in data files, not inline JSX
- Use `motion.div` (from Motion library) not `framer-motion` imports
- Commit messages: imperative mood, lowercase, no period
