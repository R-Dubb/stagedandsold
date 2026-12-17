# Staged and Sold

## Content skills (Blotato)

`.claude/skills/` holds the writing and scheduling skills from Blotato ContentSkills
(https://github.com/blotato/contentskills, MIT, see `.claude/skills/LICENSE-blotato-contentskills`),
adapted to run without the local ContentSkills server:

- `content-coach`: "help me post something", blank page to scheduled post
- `brand-brief`: "set up my brand"; saved to `brand/brand-brief.md`
- `post-writer`, `post-grader`, `viral-hooks`: write, grade and hook a post
- `repurpose`: one long piece into LinkedIn posts, X threads and video scripts
- `post-scheduler`, `automate-twitter`: schedule through Blotato

Scheduling uses the Blotato MCP server in `.mcp.json` (`https://mcp.blotato.com/mcp`).
Nothing is scheduled or published without the user's explicit yes to that exact post.
