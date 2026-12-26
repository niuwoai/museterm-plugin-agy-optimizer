# AGY Optimizer (`@niuwoai/museterm-agy-optimizer`)

Official MuseTerm plugin for Antigravity CLI (`agy`) workflows.

## Features

- **Approval Auto-Respond (`agent.auto_respond`)**: Proposes automatic confirmation on live `agy` approval menus for commands, MCP tool calls, and file edits / file creations (`Accept this file edit?`, `Create this file?`, etc.). MuseTerm's host denylist still applies and the host itself sends the selected affirmative keystroke.
- **Approval Reminder Coordination (`attention.hook`)**: Delays (3s default) or suppresses system notifications and desktop pet reminders for `agy` approval prompts so auto-confirmed prompts do not fire stale alerts.
- **Clipboard Image Paste & Uploading Preview (`agent.key_remap`)**: Maps `Option+V` and `Command+V` to `Ctrl+V` when pasting clipboard images in local `agy` sessions, and enables `galleryUploadPreview: true` so MuseTerm immediately displays the pasted image in the right-side gallery column with an `Uploading…` / `上传中` indicator until `agy` attaches it in the TUI (also works when pressing `Ctrl+V` directly).

## Development

```bash
npm ci
npm test
```

## License

`LicenseRef-MuseTerm-Proprietary`
