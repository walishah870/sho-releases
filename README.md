# sho-releases

Public release mirror for the **SkillsHeaven Outreach** desktop app.

CI in the private source repo builds the macOS + Windows bundles and publishes
the installers, signed updater artifacts, and `latest.json` here so the Tauri
auto-updater can reach them without authentication.

Do not commit source here — this repo only holds release assets.
