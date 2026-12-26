# repo-sileo

APT-репозиторий для Sileo, собирается автоматически из [`ayonelnx/tweaks`](https://github.com/ayonelnx/tweaks).

> **Источник для Sileo:** `https://ayonelnx.github.io/repo-sileo/`

## Как это устроено

1. [`ayonelnx/tweaks`](https://github.com/ayonelnx/tweaks) собирает все твики (rootless + rootful) и кладёт готовый репозиторий в GitHub Release [`apt`](https://github.com/ayonelnx/tweaks/releases/tag/apt).
2. Workflow этого репозитория (`sync.yml`) раз в 5 минут забирает `apt-repo.zip`, обновляет содержимое `main` и публикует его на GitHub Pages.
3. Никаких секретов и CNAME не используется: релиз публичен, а `GITHUB_TOKEN` пишет только в этот репозиторий.

Ручная синхронизация: **Actions → Sync APT repo → Run workflow**.

Структура содержимого:

```
debs/*.deb        # rootless (iphoneos-arm64) и rootful (iphoneos-arm)
Packages          # метаданные APT
Packages.bz2
Packages.gz
```
