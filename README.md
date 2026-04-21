# Claulog — Support

**Claulog** is a native macOS app for browsing, searching, and reviewing your Claude CLI conversation history.

## Get Help

If you run into a bug or have a question, please [open an issue](https://github.com/zhuhuihuihui/claulog-support/issues) and we'll get back to you as soon as possible.

## FAQ

**Where does Claulog read data from?**
Claulog reads JSONL session files from `~/.claude/projects/` on your Mac. You grant access once via a folder picker; no data ever leaves your device.

**Does Claulog upload or share my conversations?**
No. All data stays on your Mac. Claulog is a read-only local viewer.

**How do I reset folder access?**
Go to System Settings → Privacy & Security → Files and Folders, find Claulog, and remove its access. On next launch you'll be prompted to grant access again.

**The app shows no conversations — what's wrong?**
Make sure you have used the Claude CLI at least once so that session files exist in `~/.claude/projects/`. Then relaunch Claulog and grant folder access when prompted.

## Privacy Policy

Claulog does not collect, transmit, or store any personal data. All processing happens locally on your device. No analytics, no crash reporting, no network requests.

## Contact

For support, please use the [Issues](https://github.com/zhuhuihuihui/claulog-support/issues) tab above.
