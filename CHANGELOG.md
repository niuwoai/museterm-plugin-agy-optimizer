# Changelog

## 0.5.0

- Support `approvalKind: "file"` for `agy` file edit and file creation approval prompts (`Accept this file edit?`, `Create this file?`, etc.).
- Enable `galleryUploadPreview: true` on `agy-image-paste` (`Option+V`) and `agy-command-image-paste` (`Command+V`) so MuseTerm shows the pasted clipboard image in the right gallery column with an uploading indicator until `agy` finishes attaching it in the TUI.

## 0.4.0

- Add `attentionHooks` (`agy-approval-reminder`) to delay or suppress notification and desktop pet alerts while auto-respond is active.
- Add `Command+V` to `Ctrl+V` clipboard image paste remapping alongside `Option+V`.
