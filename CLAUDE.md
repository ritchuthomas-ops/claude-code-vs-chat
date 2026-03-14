# CLAUDE.md

## Project Overview
Static HTML page comparing Claude Code vs Claude Chat, deployed on Vercel.

## Stack
- Pure HTML/CSS/JS (single `index.html`, no framework, no build step)
- Hosted on Vercel (static deployment)
- Source on GitHub: `ritchuthomas-ops/claude-code-vs-chat`

## Design System
- **Left side (Claude Code):** Dark terminal aesthetic, `JetBrains Mono`, green `#00ff6a`
- **Right side (Claude Chat):** Warm editorial, `Cormorant Garamond`, amber `#c8601a`
- CSS custom properties defined in `:root` — always use those, never hardcode colors

## Deployment
- Vercel team: `ritchuthomas-7284s-projects`
- Project: `claude-code-vs-chat`
- Deploy command: `vercel --token=<token> --yes --prod --scope ritchuthomas-7284s-projects`
- Node.js portable install at: `C:/Users/ritch/AppData/Local/Programs/nodejs/node-v22.14.0-win-x64`
- Add to PATH before running: `export PATH="/c/Users/ritch/AppData/Local/Programs/nodejs/node-v22.14.0-win-x64:$PATH"`

## GitHub
- Remote: `https://github.com/ritchuthomas-ops/claude-code-vs-chat.git`
- Branch: `main`
- Push: `git push origin main`

## Key Conventions
- Keep it a single `index.html` file — do not split into multiple files
- All fonts loaded from Google Fonts (JetBrains Mono + Cormorant Garamond)
- Scroll reveal uses `IntersectionObserver` — add class `reveal` to animate sections in
- Responsive breakpoint at `768px`
