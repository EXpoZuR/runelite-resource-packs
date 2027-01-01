# EXpoZuR — RuneLite Resource Packs

Two custom variants of 0 Dark for Fish and Kevin. The downloads contain only runtime assets, not original layered artwork.

## Download your updater

- [Fish — Windows updater](https://github.com/EXpoZuR/runelite-resource-packs/raw/refs/heads/main/FishUpdater.exe)
- [Kevin — Windows updater](https://github.com/EXpoZuR/runelite-resource-packs/raw/refs/heads/main/KevinUpdater.exe)

1. Open your updater. If RuneLite is running, turn the Resource Packs plugin off first, then confirm the manual update prompt.
2. Confirm or choose your existing custom resource pack folder (the folder with `pack.properties`).
3. Click **Update now**. Your RuneLite settings and the folder name stay unchanged.
4. Turn the Resource Packs plugin back on (or reopen RuneLite). The updater keeps a timestamped backup beside the original pack folder.

**Optional automatic updates:** Enable the checkbox in the updater to check GitHub once a day at noon (local time) while you're signed in. It waits until RuneLite (and other Java processes, as a precaution) are closed to install. If RuneLite is open or your PC is off at noon, that day’s check is skipped; manual updates remain available at any time. Uncheck it at any time. No admin access or GitHub account is needed.

If you've never installed a pack, download [Fish.zip](Fish.zip) or [Kevin.zip](Kevin.zip), extract it into a folder outside RuneLite's managed `resource-packs-repository`, then select that folder in the Resource Packs plugin. [Plugin documentation](https://github.com/melkypie/resource-packs/wiki/Using-a-custom-pack-(not-from-the-hub)).

The executables are unsigned personal tools, not official RuneLite software. Review the [updater source](UpdaterSource.zip) if desired. They only download and validate game asset ZIPs, never execute downloadable content.

## Publishing a new pack (Jeremy)

Keep the ZIP names stable: `Fish.zip` and `Kevin.zip`. Do not upload your original ZIP containing PSDs or edit the separate private project. For each new export, extract `UpdaterSource.zip` and run:

```
python package_packs.py "path/to/Fish.zip" "clean/Fish.zip"
python package_packs.py "path/to/Kevin.zip" "clean/Kevin.zip"
```

The packager removes PSDs, source-art folders and other non-runtime files, flattens the outer versioned folder, checks every ZIP entry, and produces standalone archives. Upload the new clean ZIP(s) to this repository's `main` branch using **Add file → Upload files**. The updater compares the SHA-256 of the downloaded ZIP to its last installed archive, so no version file or updater changes are required when the pack changes.
