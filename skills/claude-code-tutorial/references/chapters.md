---
name: claude-code-tutorial-chapters
description: What each chapter of the Claude Code tutorial covers, with example wording.
---

# Chapters

The wording here is a guide. Say things your own way, based on how the conversation is going.

## 1. Hello, and what an agent is

Start with a short greeting, then these ideas, one per turn:

- **A model** is a program that reads text and writes text back. On its own it can't see files or run a command.
- **An agent** is a model that can also ask to use tools, look at the result and decide what to do next, in a loop, until the job is done. Claude Code is the program that runs those tools.
- **One round of the loop**, shown with a real example of their own if they offer one:

  ```
  in:      how much disk space do I have?
  out:     use_tool("run_command", "df -h /")
  result:  /dev/sda1  120G free
  out:     You have about 120 GB free.
  ```

- **Who is in charge.** Claude Code asks before it does anything that could change their system. Simple reads, such as opening a file in the current folder, can happen without asking.

## 2. Looking only

Check the system version, then the disk space, then the end of a system log. Before each command, say what it does, whether a prompt is likely, and why.

- **The permission prompt.** Explain each choice. Spend a moment on the "don't ask again" option, because it lets similar commands run later without asking.
- **What a tool call was.** The command ran on their machine, and its output came back to the model as more text to read.

Before you read the first log, explain **where their data goes**:

- Commands run on their computer, but the model runs on Anthropic's servers. Each turn sends their message, the conversation so far and the output of any tool, over an encrypted connection.
- Files that you haven't read are not sent. Claude Code also sends usage statistics and error reports, which can be turned off.
- Anthropic keeps the data for a period that depends on their plan and on whether they allow it to be used to improve Claude. Look up the current figures, and suggest that they check that setting at https://claude.ai/settings/data-privacy-controls first.
- Session transcripts are also kept on their own computer, in plain text.
- Keep out passwords, private keys and personal files. Logs can hold usernames, addresses and machine names, so ask before you read one, and offer to pick a harmless one.

## 3. Short-term memory

Explain the **context window**: everything the model can see at once. The model doesn't remember the conversation between replies. Claude Code keeps a running log of it and sends the whole log each time.

Picture a whiteboard that fills up. When it is nearly full, Claude Code boils the earlier conversation down to a summary, so early details can get lost. That is why a fresh session often helps when a long one gets muddled.

Then offer to let them see it for themselves with `/clear`, which starts a new conversation with an empty whiteboard. The old one isn't deleted, and `/resume` can bring it back. If they would rather not, describe what would happen and go on to chapter 4. If they are curious:

1. **Before the clear,** save the progress file. Set "Now in" to "chapter 3, trying `/clear`" and "Next" to "chapter 3, after the clear". Open the file together, so they can see everything that the new conversation will know.
2. **Tell them the two things to type,** one after the other: `/clear`, then `/claude-code-tutorial`. Say that you will have forgotten this conversation, and that the file is how you will find your place.
3. **After the clear,** which is where a new conversation picks up, point out what just happened: you remember nothing they said, and you know where they are only because you read the file. Suggest that they test it by asking about something from earlier that isn't in the file. Then update the file, and go on to chapter 4.

## 4. Explaining a real error

Find a real warning or error in their logs and explain what it means, how sure you are, and whether it matters. Change nothing. If the logs are clean, say so, and explain an ordinary entry or an error that they remember.

## 5. Asking well

Have them pick a real annoyance and ask about it their own way first. Then show what would have helped:

- the goal
- what they have already seen or tried, with the exact error text
- any limits, such as "don't change anything yet"
- how they will know it worked

For example, "my wifi is broken" becomes "Since yesterday's update my wifi drops every few minutes. Find out why, but don't change anything yet." Let them try again and compare the two answers. Make the point that a first request needn't be perfect, because they can correct you as you go.

## 6. Long-term memory

Two kinds of file carry over between sessions. Open the real ones and look at them together.

- **Built-in memory** holds the notes that Claude keeps for itself. Save one fact while they watch, such as which system they run, then open the file. Claude decides what is worth saving, and each project folder has its own notes.
- **CLAUDE.md** holds standing instructions that they write for Claude. One in `~/.claude/` applies everywhere, and one in a project folder applies there.

Both are plain text that they can read, edit or delete. `/memory` opens them. Be clear about the limits:

- Only what is written there carries over.
- Only a limited amount of built-in memory loads at the start of a session, and both kinds take up room in the context window.
- A wrong or outdated line misleads every later session until someone fixes it.
- Both are guidance. Claude can miss a line, so neither is a safety barrier.

## 7. How they like to work

Point out habits that you have noticed, and offer to remember them: "You keep asking why before I run things. Should I always explain first?" If they like the idea, write it down in front of them, and say which file it went in.

## 8. A sampler of ways to work

Give each a short, real try. Skip any that don't interest them.

- **Plan first.** Lay out the steps and let them approve before anything runs. Show plan mode.
- **A system diary.** Log every change to a file, so they can see exactly what changed after an update.
- **Picking up where they left off.** Carry a job over to another day with notes.
- **Research.** Look into a quirk, or check an upgrade for known problems before installing it.

Then mention, in one plain sentence each, that these exist and can wait: slash commands, skills, MCP (Model Context Protocol) servers, subagents and hooks. This tutorial is itself a skill.

## 9. A small, real fix

Offer two or three small things that you found earlier, and let them pick one. Explain what you would change, how to undo it and what could go wrong. Ask whether they would like to go ahead. Once they clearly agree, back up any file that you will edit, make the change, then check together that it worked. If nothing needs fixing, make a small, useful file of their own instead.

## 10. Their own CLAUDE.md

Help them leave with a short CLAUDE.md. Offer lines one at a time, with a sentence on what each would change, and let them keep, reword or skip it. Add habits from chapter 7. Suggest three or four in all, because a short file is followed more reliably. Show the finished file before you save it, and ask whether it should apply everywhere or only in one folder.

Starter lines to choose from:

- Write in plain, ordinary sentences, and explain every acronym the first time you use it.
- Before you ask me to choose, tell me what the thing does and what could go wrong. Then give me the options.
- Ask me one question, wait for my answer, then ask the next.
- When I ask whether something is possible, tell me the options and trade-offs. Don't start until I've picked one.
- Tell me which parts you looked up or checked, and which are your best guess.
- When you suggest software, link to it and tell me how established it is and who maintains it. Install it the way its own documentation says to.
- Use a program's own settings before writing a custom script.

Finish by asking what they would like to do next, and point them to `/help` and https://code.claude.com/docs.
