# Valord

After-match review for VALORANT, from your replays or your own recordings.

## Download

Get `Valord-<version>-windows.zip` from the
[latest release](https://github.com/DarksightKellar/valord-releases/releases/latest).
Windows 10 or 11, 64-bit.

1. Unzip it anywhere.
2. Run `valord.exe` in the `Valord` folder. Windows may say it protected your
   PC, because the download isn't signed yet: click **More info**, then
   **Run anyway**.

## Review a match

**From a replay (easiest):** in VALORANT, open **Career**, pick a match and
download its replay. In Valord, open the **Replays** tab and click
**Analyze**. You get the whole match on the map: all ten players, every kill,
and the abilities where they landed.

**From a recording:** on the **Recordings** tab, click **Change**, pick the
folder your recordings are saved in, then click **Analyze** on one.

For AI notes on each round, connect OpenRouter at the top of the page. With
the default model they cost about 5 cents a match from a replay and about 11
cents from a recording, paid to OpenRouter.

After a new VALORANT patch, replays may show players only roughly, and no
abilities, until Valord has an update for that patch.

## Updating

When a newer version is out, the page shows **Update to …** next to the logo.
Click it: Valord downloads the new version, installs it and restarts by
itself. Your matches and settings are kept.

On 0.1.0 or 0.1.1, do it by hand this once: close Valord, download the new zip
and unzip it over the old folder.

## Beta logging

During the beta, Valord sends which buttons are used, what each analysis
found (map, agent, round and kill counts), the cost of notes, and errors. If a
replay holds an ability Valord doesn't know yet, it sends the game's internal
name for it and the game version. It never sends video, frames, notes, chat,
keys or file paths. Turn it off with **Send usage and errors** at the bottom
of the recordings page.
