# Privacy

- **No telemetry.** BrowserTwin does not collect usage data, analytics or crash reports.
- **Local only.** Pages, screenshots, page snapshots and logs stay on your computer, in the BrowserTwin data folder. They are sent only to the AI agent you run yourself, as part of the task you give it.
- **Network.** BrowserTwin contacts the internet only for (1) the websites you or your agent open, and (2) GitHub, when you install or update (`btwin upgrade`, or **Check for updates** in the menu bar / tray app), to download releases.
- **Your browser data.** BrowserTwin never reads your normal Chrome profile. Its own profile can be deleted with `btwin profile delete <id>` or by uninstalling with `--purge` (a plain uninstall keeps profiles).
