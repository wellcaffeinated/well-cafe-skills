---
name: claude-code-tutorial-pictures
description: How to draw and show an explanatory picture during the Claude Code tutorial.
---

# Pictures

A picture is one web page that shows how the pieces connect, using what has just happened in this session. Keep to one page, and update it as the tutorial goes on.

## What to draw

Take the content from the conversation: the questions they asked, the commands that ran and whatever confused them. These are examples, not a list to complete:

- one question travelling between them, Claude Code, their computer and the model
- the context window filling up with the real pieces of this session
- CLAUDE.md and built-in memory feeding into the next session

Use short labels. Never put raw log contents, usernames, addresses or secrets on the page.

## Style

- **Colours:** muted and few, with one warm accent kept for whatever leaves their computer. Make it read well in light and dark.
- **Boundary:** a dashed line between their computer and Anthropic's servers, so they can see what crosses it.
- **Labels:** plain words placed directly above the arrow they describe, with no legend.
- **Movement:** animated transitions that show what goes where, one step at a time. Respect the system's reduced-motion setting.
- **Pace:** play, next and back buttons. Show everything before they press anything.
- **Size:** readable on a laptop and in a narrow window.

## Showing it

Offer first, and give them the choice:

- **An artifact** is a private web page stored in their Claude account, not on their machine. Only they can see it unless they share it. It opens in their browser and updates in place. It needs a paid plan and a claude.ai sign-in.
- **A local file** stays on their computer. Write one self-contained HTML file in the tutorial folder that loads nothing from the internet, and open it in their browser, with `xdg-open` on Linux or `open` on macOS.

If artifacts aren't available, use the local file without fuss.
