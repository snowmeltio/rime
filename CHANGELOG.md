# Changelog

## 1.3.0 (unreleased)

- Rime is no longer in active maintenance. The Claude desktop app now opens markdown files already rendered, which covers most of what we built Rime for. This is the last planned release. The extension's code is unchanged from 1.2.11.
- Update development dependencies. Rime ships with no third-party runtime dependencies.

## 1.2.11

- Fix the preview opening in a background tab when the Claude Code chat lives in the sidebar. With the chat out of the editor area there is usually one editor group, so the source and preview are tabs in the same group, and `rime.focusBehaviour: "source"` re-fronted the source tab straight after the preview opened, burying it. Rime always opens the preview in the source's own group, so `source` now behaves like `preview` (it would only refocus the source if the preview ever landed in a different group). The bug was latent in every layout and surfaced once the chat left the editor area. `preserve` now only bounces focus when the chat occupies its own editor group, so it no longer wraps onto the preview's group or jumps into an unrelated pane such as Serac's. The focus decision lives in one pure, tested function (`planFocus`).
- Log every decision to the Rime output channel, not just reveals and skips: `[settle]`, `[bail]` (with the reason), `[swallow]`, `[ignore]`, `[sniff]`, `[focus]`, and an `[after]` line recording which tab actually ended up in front. An empty trace previously could not tell "no markdown opened" from "Rime gave up".

## 1.2.10

- Stack on Serac's agents panel instead of opening a new pane. Serac's detail view (viewType `seracDetail`) counted as a protected webview, the same as the chat, so a window holding only the chat and Serac had no group Rime would stack on, and every `.md` link clicked in the chat opened a fresh column. Serac's panel is now on a small allowlist of stackable webviews (`STACKABLE_WEBVIEW_TYPES`); the preview lands in its pane like any other working pane. The Rime output channel tags these tabs `(stackable)`.

## 1.2.9

- Stacking tabs now beats minting panes. A new editor column is the last resort, used only when every existing group hosts a foreign webview (in practice: the chat is the only pane). When the source's group holds other content and no markdown pane exists elsewhere, the preview stacks in place — backgrounding a tab is recoverable with a click, while pane proliferation was the standing complaint. A source that lands in the chat's group evacuates to the working pane instead of a fresh column. Routing decisions live in one pure, tested function (`planReveal`).
- Tighten preview-tab matching. The old label heuristic (`/preview/i` anywhere) classified a chat conversation titled "Fix RIME preview overlay" as a markdown preview, which under stacking rules could have made the chat group a routing target. The label fallback is now anchored to the built-in's exact `Preview <name>` shape; viewType matching now also accepts preview-typed webviews (e.g. a plan preview), so panes holding those are stackable rather than protected.

## 1.2.8

- Never evacuate a group that already holds a preview. A live trace showed reveals minting a new column while the source's group already had the file's own preview up — made "unsafe" by Claude Code artefacts sharing the pane (tool-output documents, plan-preview webviews). Foregrounding a preview where one is already up buries nothing new, so Rime now stays in place; the old behaviour also left duplicate previews across columns.

## 1.2.7

- Reuse the existing view pane instead of minting new columns. Two fixes: a sniffed extensionless markdown file no longer poisons its own pane against the safety check (markdown-ness now also checked via the open document's language, not just the file extension), and target selection prefers a pane already hosting a preview — even mixed with other tabs — over opening a fresh column.
- Add a "Rime" output channel (Output panel → Rime) logging every reveal/skip decision with a per-group tab inventory and safety verdict, so routing issues are diagnosable from a live trace.

## 1.2.6

- Fix the preview inconsistently landing in the secondary pane. v1.2.3/1.2.4's safe-target routing only ran when the source landed directly in the chat's own editor group — the one path that had actually been clicked through (a `.md` link inside the chat). Any other way of opening a markdown file (Explorer, Quick Open, switching to an already-open tab) skipped that routing entirely, since `markdown.showPreview` always opens the preview in whatever column is currently active (never "beside," that's a different command), so the source — and preview with it — stayed wherever VS Code's own open command happened to land it, including on top of a group showing real code. Evacuation now checks the source's own group against `isSafeTarget` directly, which naturally covers the chat case too (its webview tab always fails the check) as well as landing in any other unsafe group.

## 1.2.5

- Fix `isPreviewTabFor` mistaking one file's preview for another's when one basename is a substring of the other (e.g. a `shared-notes.md` preview was matched as `notes.md`'s own). The basename match is now anchored to a word/path boundary at the end of the tab label instead of a plain substring test. Added a starter unit test suite (`test/extension.test.js`, via Node's built-in test runner) covering the pure predicate/routing-decision helpers, and a GitHub Actions CI workflow that runs it plus a packaging smoke test on every push/PR.

## 1.2.4

- Fix the preview landing on top of active code in windows with 3+ editor groups. v1.2.3's chat-routing picked "the first non-chat editor group" as the safe secondary pane with no check on what it actually held — in a layout with more than one other pane, that could be the code file you were working in, and the preview (or the source moved ahead of it) would open right over it. Target selection is now content-aware: it only lands in a group that's empty or already all markdown (`isSafeTarget`), and opens a fresh column when no existing group qualifies, rather than barging into occupied code or falling back to burying the chat again. Relocation now opens the document directly at the verified-safe column and closes the leftover chat-group tab, instead of delegating to `workbench.action.moveEditorTo{Right,Left}Group`, whose own grid-relative destination resolution could diverge from the group Rime had already checked was safe.

## 1.2.3

- Keep markdown out of the Claude Code chat pane. When you click a `.md` link inside the chat, VS Code opens the source into the chat's own editor group, and the preview followed it there — burying the chat. Rime now detects when the source has landed in the chat group (any non-preview webview editor) and moves it into the other editor group, the "secondary pane", before opening the preview, so both sit beside the chat instead of on top of it. With no chat webview open, behaviour is unchanged (the preview opens in the source's own column).

## 1.2.2

- Don't pull focus back to the preview when you switch to the markdown source to edit it. The preview still foregrounds when you open or activate a markdown file, but if its preview is already visible beside the editor — or stacked as a tab in the same pane — clicking into the source now leaves focus there. A preview that's been closed or backgrounded in another group is still brought forward, and `Cmd+Shift+M` foregrounds on demand.

## 1.2.1

- Harden the re-entrancy clear: the `revealingKey` guard now clears on a tracked trailing timer that a rapid re-reveal can cancel, so it can't null the key mid-reveal. Scope the disk-change refresh watcher to the file currently in the preview, so unrelated writes never flicker it.

## 1.2.0

- Foreground the preview on every markdown activation (not just once per session), so re-opening a file always brings its preview forward.
- Refresh the preview when the underlying file changes on disk, working around VS Code's unreliable refresh on external overwrite.
- New `rime.focusBehaviour` setting (`preview` / `source` / `preserve`) controlling where focus lands after the preview opens.

## 1.1.3

- Fix flaky auto-preview introduced in 1.1.2. The unconditional `showTextDocument` refocus call was stealing focus back to the markdown source even when the user had navigated away during the 150 ms settle delay, and it operated on a possibly-stale `viewColumn` captured before the delay. The refocus now (a) re-resolves the live editor by URI, (b) bails if the active editor has moved to a different document, and (c) uses the live `viewColumn`. The Claude-Code-panel hijacking fix from 1.1.2 is preserved.

## 1.1.2

- Refocus source editor before opening preview, so the preview lands in the source column instead of whichever webview (e.g. Claude Code) currently holds focus.

## 1.0.0

- Auto-opens markdown preview when a markdown file is opened.
- Bundled reading stylesheet: serif body, sans-serif headings, clean tables, dark mode support.
- Smart skip: no preview for git diffs, PR reviews, merge conflicts.
- Session tracking: each file previewed once per session.
- Manual command: `Cmd+Shift+M` / `Ctrl+Shift+M`.
