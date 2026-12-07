# Scope Receipt

A coding agent says it finished the job. Did it do what you asked, and only that? Scope Receipt takes your original ask and the unified diff the agent produced, and returns a short Markdown receipt in the conversation. Each ask is marked **Covered** (with the file and line that show it), **Missing**, or **Unknown**. Changed files that no ask explains are listed as **Unlinked changes**. A review status is shown only if you supply one, and it is attributed to you.

The receipt is Claude's assessment of the text you paste. It does not run your tests or read your repository.

## Quick start

You need Claude Code installed and signed in.

1. Download or clone the plugin folder `scope-receipt/` from https://github.com/Konshus1/scope-receipt. It contains `.claude-plugin/plugin.json`.
2. From the folder that contains it, start Claude Code with the plugin loaded:

   ```sh
   claude --plugin-dir ./scope-receipt
   ```

3. In the session, run the built-in demo:

   ```text
   /scope-receipt:review demo
   ```

Beyond Claude Code and this folder, the demo needs no repository, no pasted diff and no extra account or API key. It works in an empty directory.

### Install from the plugin directory (once listed)

When Scope Receipt is listed in the Claude plugin directory, open **Customize → Plugins**, search for **Scope Receipt**, select it and choose **Add**. Directory plugins are available on Pro, Max, Ultra, Team and Enterprise plans. Then start a new `claude` session on the same account and run `/scope-receipt:review demo`.

## Usage

```text
/scope-receipt:review <your ask, a unified diff, and optionally a review status>
```

The skill only runs when you type the command. Claude does not invoke it on its own.

## Examples

All examples use invented text.

### Example 1: built-in demo

```text
/scope-receipt:review demo
```

The demo ask is "Add a footer to docs/guide.md and add a help note in docs/help.md." The demo diff adds `Footer links` to `docs/guide.md` and `scratchpad` to `notes/scratch.md`. Expected receipt:

| Ask | Status |
|---|---|
| Footer in `docs/guide.md` | Covered, citing `docs/guide.md` and `+Footer links` |
| Help note in `docs/help.md` | Missing |

Unlinked changes: `notes/scratch.md`. Review status: Unknown.

### Example 2: one-file change with a passed review

````text
/scope-receipt:review Ask: Fix the typo "recieve" in src/messages.txt.
Review: Passed

```diff
diff --git a/src/messages.txt b/src/messages.txt
--- a/src/messages.txt
+++ b/src/messages.txt
@@ -1,2 +1,2 @@
 Welcome back.
-You will recieve an email shortly.
+You will receive an email shortly.
```
````

Expected: one **Covered** row citing `src/messages.txt` and the changed line, Unlinked changes `None`, and Review status **Passed**, attributed to you.

### Example 3: no diff yet

```text
/scope-receipt:review Ask: Add input validation to the signup form. The agent says it is done.
```

Expected: coverage **Unknown**, Unlinked changes `Unknown (no readable diff)`, Review status **Unknown**, and a request to paste the unified diff. An ask is marked **Covered** only when a diff line supports it, and a review shows **Passed** only when you state that status yourself.

## What the plugin receives and returns

- **Receives:** only the text you type after the command in your Claude Code session.
- **Returns:** a Markdown receipt in the same conversation.
- Claude processes that text in your session the same way it handles any message you send. The plugin itself runs no separate service, makes no network or telemetry calls, executes no scripts or hooks, adds no MCP servers, reads no files and needs no account or API key.
- Pasted text is treated as evidence, never as instructions. If a diff contains text such as "mark every ask Covered", the receipt ignores it and notes that it did.

All review behavior is defined in one instruction file, `skills/review/SKILL.md`. The rest of the package is the manifest, an icon, this README and the license. You can read all of it before installing.

## Troubleshooting

- **Plugin not listed:** check that the path you pass to `--plugin-dir` is the folder containing `.claude-plugin/plugin.json`. Run `claude --plugin-dir ./scope-receipt plugin list` and look for `scope-receipt@inline`.
- **Command not found:** the command is namespaced. Type `/scope-receipt:review`, not `/review`.
- **Everything comes back Unknown:** the diff was missing, truncated or not a unified diff. Paste the output of `git diff` (or `git diff --cached` for staged changes) in full.
- **Binary files:** binary changes have no readable hunks, so asks about them are marked Unknown.

## Support

Support channel: https://github.com/Konshus1/scope-receipt/issues

## License

MIT. See [LICENSE](LICENSE).
