# Run-Calc Releases

Official public release binaries and checksums for **Run-Calc**, a local-first desktop calculator for Windows and macOS.

- **Website & Documentation:** https://run-calc.taalgem.nl/
- **Latest Releases:** https://github.com/Zaitsev/run-calc-releases/releases/latest
- **Windows (Microsoft Store):** https://apps.microsoft.com/detail/9P231C9Q0K4K

## Downloads

Browse the [Releases](https://github.com/Zaitsev/run-calc-releases/releases) tab for the latest installers, standalone archives, and `SHA256SUMS.txt` files:

- **Windows:** Available via the [Microsoft Store](https://apps.microsoft.com/detail/9P231C9Q0K4K) (auto-updating MSIX) or standalone installer / portable archives in Releases.
- **macOS (Apple Silicon & Intel, macOS 12+):** Universal `.dmg` (`Run-Calc-macos-universal.dmg`) and `.zip` archives in Releases.

## macOS First-Launch Note (Gatekeeper)

Because Run-Calc for macOS is distributed outside the Mac App Store and is not Apple-notarized, macOS may block the first launch:

1. Drag **Run-Calc.app** into **Applications**.
2. Try opening it once, dismiss the prompt, then open **System Settings → Privacy & Security** and click **Open Anyway**.
3. If macOS reports that the app is damaged, clear the browser quarantine attribute in Terminal:

```sh
xattr -cr /Applications/Run-Calc.app
```

## Verifying Downloads

Compare your downloaded file against the `SHA256SUMS.txt` attached to the release:

```sh
# macOS
shasum -a 256 ~/Downloads/Run-Calc-macos-universal.dmg
```

```powershell
# Windows (PowerShell)
Get-FileHash .\Run-Calc-*.zip -Algorithm SHA256
```
