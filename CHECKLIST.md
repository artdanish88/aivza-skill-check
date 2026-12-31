# Four steps before you install a skill

1. **Empty folder.** Put the downloaded skill into an empty folder. Not into `~/.claude/skills` and not into `.claude/skills`: Claude Code loads skills from there. Start Claude Code in the empty folder.
2. **Manual mode.** Press **Shift+Tab** until you see manual mode. Then Claude Code asks before it edits a file or runs a command (a set of commands that only read is excepted).
3. **Message.** Say which folder you mean and paste the [message](MESSAGE.md). Read the list. Is there anything on it that you did not ask for? Do not install the skill, and ask where it came from.
4. **Your own eyes.** Open the files in a text editor and look for:
   - [ ] script files
   - [ ] a line with `allowed-tools` (Claude may use those tools without asking you)
   - [ ] lines that start with an exclamation mark and a command
   - [ ] a second file that the first one points to
   - [ ] a normal looking step without a reason

You do not need to understand everything. If you cannot tell why something is there, leave the skill alone.

**Why before?** A skill can hold commands that run before Claude sees its text. That is in Anthropic's documentation: https://code.claude.com/docs/en/skills

**Already installed?** If a skill is removed from a website, your copy stays on your computer. Look into the two folders from step 1.

Steps 1, 2 and 4 follow Anthropic's pages; we did not test them. We tested the message in step 3.
