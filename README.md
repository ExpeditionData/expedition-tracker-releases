# expedition-tracker-releases

Public release artifacts for the [Expedition Tracker](https://tracker.expedition-data.com) desktop app.

Source code lives in the private `expedition-tracker` repository. This repo hosts only the signed `.msi` installers and the Tauri auto-updater manifest (`latest.json`) — the updater plugin fetches the manifest over an unauthenticated HTTPS request, which only works against a public repo.

See the [latest release](https://github.com/ExpeditionData/expedition-tracker-releases/releases/latest) for the current installer.
