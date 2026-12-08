# Enter the Wired

## Install

### Full (ACCELA + SLSsteam)
```bash
curl -fsSL https://raw.githubusercontent.com/ciscosweater/enter-the-wired/main/enter-the-wired | bash
```

### SLSsteam + Lua Plugins
```bash
curl -fsSL https://raw.githubusercontent.com/ciscosweater/enter-the-wired/main/install-plugins | bash
```

## Fix "content still encrypted" games

If Steam blocks an ACCELA-installed game with *"content still encrypted"* /
*"Missing decryption key"*, its update scheduler has mangled the app manifest
while chasing depot keys it cannot get for out-of-band installs. Repair the
manifests (preview first, quit Steam to apply):

```bash
bash <(curl -fsSL https://raw.githubusercontent.com/ciscosweater/enter-the-wired/main/fix-manifests) --dry-run
```

Only manifests whose deployed game folder is intact are rewritten
(`StateFlags` back to fully installed, the failed `UpdateResult` cleared);
each repair leaves a timestamped backup next to the original. Regular
updates on owned games are never touched.

## Credits

- **Deadboy666** — Headcrab (h3adcr-b)
- **AceSLS** — SLSsteam
