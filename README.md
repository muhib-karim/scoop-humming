# Scoop bucket for Humming

The Scoop manifest for [Humming](https://muhib-karim.github.io/humming-keyboard/) — offline voice typing for Windows.

```powershell
scoop bucket add humming https://github.com/muhib-karim/scoop-humming
scoop install humming
```

`bucket/humming.json` is synced hourly from the latest [Humming release](https://github.com/muhib-karim/humming-keyboard/releases) by `.github/workflows/sync.yml`, so `scoop update` always sees the newest version.
