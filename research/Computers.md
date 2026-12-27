# Three-computer check

## Observed inventory

| Item | Snowball | SayuriDucktop | MacBook Pro |
|---|---|---|---|
| Ketch | 0.22.1 | 0.22.1 | 0.22.1 |
| fastCRW command | 0.61.0 | 0.61.0 | 0.61.0 |
| yt-dlp | 2026.12.12 | 2026.12.12 | 2026.12.12 |
| Claude and Codex prompted research checks | Passed | Passed | Passed |
| Shared skills compared to local master | Match | Match | Match |
| Claude synced files / unique names | 29 / 17 | 19 / 17 | 19 / 17 |
| Codex built-in names | 7 | 7 | 7 |

The two shared skills are match-computers and move-chat. All three of their files match the local source on each computer. Skill names do not prove equal contents for third-party copies. The saved comparison ignores the synced folder, so a separate live inventory mattered here.

The earlier Ducktop theme warning was stale. All three now use gray-replies. Ducktop's python shortcut failed but py works. Its new yt-dlp hardlink may need refreshing if WinGet replaces the file. Snowball retains its separate Claude fastCRW 0.60.1 connector and inactive trial files. Saved reports also show different versions of Python, Git, GitHub CLI, Node, Ollama and Claude Code. The Mac report does not show ffmpeg, an allowed difference. No global upgrades or deletions.

## Existing options

- [Skillshare](https://github.com/runkids/skillshare) (MIT) has an [existing skill](skillshare-review.txt), version 0.38.9, and [cross-machine instructions](https://skillshare.runkids.cc/docs/how-to/recipes/cross-machine-sync-recipe/). A good candidate for reviewing skill changes before syncing. Repository transfers exclude connection, hook and plugin settings held in local configuration. Do not let two systems own the same files.
- [chezmoi](https://www.chezmoi.io/reference/commands/verify/) (MIT) checks managed settings files against the expected state on each machine. It does not inventory running app versions.
- [Skill Sync](https://github.com/TreatTrick/skill-sync) (MIT) is a narrower desktop option for reviewing skill conflicts on Windows and Apple Silicon.
- [mise](https://mise.jdx.dev/cli/ls.html) can compare selected developer tools against pinned versions. It does not cover installed Claude skills or T3 preferences.

Keep ai-setup as the single owner of shared files. For monitoring, the missing check is a per-machine list of active third-party skills and versions, distinguishing stale copies from active ones. Do not sync login files or whole user profiles.

## Fresh chat verification

After commit 219abba, all six fresh chats independently chose Ketch search and fastCRW for a Python documentation question. No tool names or research rule were in their prompt. Snowball Codex used the connected FastCRW app, which may consume hosted credits. Claude on both Windows machines chose the configured connector. The other three used the command. All six answered correctly with a direct source. No cost or universal routing guarantee follows from one question. All temporary projects were deleted.
