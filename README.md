# Pipes and Profiles — Workshop Cutting Plan

![Pipes and Profiles — workshop cutting plan](<app zip/screenshot.png>)

**Pipes and Profiles** (Serbian: *Cevi i profili*) is a small, fully offline Windows application for metal workshops that cut pipes and profiles. It answers one practical question: *given the finished dimensions from the workshop, how do I cut them out of the pipes I actually have, and what do I still need to buy?*

There is exactly one workflow — **finished dimensions → cutting plan**. No 3D modelling, no shelf templates, no extra modules.

> **Version 1.5.0** · Windows desktop app · works without an internet connection · data stays on your computer

---

## Features

- **Cutting plan from finished dimensions** — enter label, name, profile, length and quantity; the app lays out every part on real pipes.
- **Clear answers, not guesses**
  - Do all parts fit? If not, it names the exact labels and pieces that are missing, and why.
  - What to buy — profile, factory length, number of pieces and price (when known).
  - Every physical pipe gets an ID (`C-01`, `C-02`, …), a diagram and a numbered cut sequence.
  - What is left over — green is a reusable remnant, red is waste.
- **Real stock, not theory** — whole pipes, measured offcuts from the workshop and job-only material are tracked separately. Calculation and printing never consume stock; only *Record cut* and *Receive* change it, and repeating either does not double-post.
- **Two utilization figures** — *opened pipes* for this job, and *total including unopened pipes*, so an untouched 6 m pipe is not reported as waste.
- **Angled cuts (optional)** — per part, for the start and/or finish end: table angle, head tilt, and warnings when the angle exceeds the limits of your saw.
- **A4 print / PDF** — print the whole worksheet or a single pipe; readable in black and white (light parts, black cuts, hatched remnants).
- **Procurement planning** — plan against your own pipes plus purchasing, optimizing for a complete layout, then the fewest new pipes, least waste and longer remnants.
- **Projects, CSV and JSON** — paste rows straight from Excel, import/export CSV with a preview and row validation, save and reopen whole projects as JSON on another computer.
- **Backup and restore** — one-click `.db` backup; restore verifies integrity and foreign keys first and keeps the current state as a safety copy.
- **11 languages** — Serbian Latin, Serbian Cyrillic, English, German, French, Danish, Dutch, Hungarian, Italian, Spanish and Croatian. Translations are plain JSON files and can be edited or added.
- **Portable and private** — no account, no cloud, no network traffic. The database is a local SQLite file.

## Requirements

- Windows 10 or Windows 11 (64-bit)
- Microsoft Edge WebView2 Runtime (normally preinstalled on Windows 10/11)

## Getting started

1. Download the release archive and **extract the whole folder** to your computer or a USB drive — the app must be able to write next to itself.
2. *(Optional, recommended once)* Run `Instaliraj-sertifikat.bat` as administrator to trust the included self-signed certificate and remove the "downloaded from the internet" mark.
3. Run **`CeviIPProfili.exe`**.
4. If Windows SmartScreen appears, choose **More info → Run anyway**. A self-signed certificate does not give the executable SmartScreen reputation, so this warning can persist until the app has been run many times.

## Quick start

1. Click **New calculation**.
2. In **Parts**, add rows: *Label, Name, Profile, Length, Quantity* — e.g. `S1 / post / Steel 40 × 20 × 2 / 1800 / 4`. Paste multiple rows from Excel or import a CSV. Decimal comma and decimal point are both accepted; precision is 0.1 mm.
3. In **Available pipes**, add the pipes you really have:
   - **Pipe** — a whole pipe (e.g. 6000 mm, quantity 3)
   - **Offcut** — a single measured piece from the workshop
   - *Material only for this job* — the pipe is not taken from global stock
4. Check the cutting settings: kerf width, start/end preparation, remnant threshold. The trim is the **total** loss at that end, including the cut.
5. Open **Cutting plan** and click **Calculate plan**.

A sample file, `primer-gotove-mere.json`, is included so you can try **Import project** immediately.

### Reading the plan

Dimensions in the table run from the **start of the pipe to the start of the part**. The finished size of the part is a separate **Measure** column — the two values are not the same.

Utilization is intentionally reported twice, for example:

- all four parts fit into one 6 m pipe → **opened pipe utilization 76 %**, **total including the second pipe 38 %**
- the second pipe is still in stock and is **not waste**

## Language files

Translations live next to the application in `podaci/lang/<code>/`, each folder holding `app.json` and `help.json`. To add or change a language, copy an existing folder, translate only the **values** (never the keys), keep the files in UTF-8, then use **Settings → Languages and translations → Refresh translations**.

## Data and privacy

- The application creates a `podaci` folder next to the executable; the SQLite database and backups live there.
- If the program sits in a folder it may not write to (for example `Program Files`), data goes to `%LOCALAPPDATA%\CeviIProfili`. The exact path is shown in **Settings**.
- Nothing is uploaded and no account is required. Back up the `.db` file regularly to another disk or USB drive.
- Do not run two copies of the application against the same database while editing the same project.

## Limitations

- No 3D design, shelf templates, DXF/STEP export or CNC connection.
- No structural or load-bearing calculation — the finished structure must be checked by a responsible person.
- Windows only.

## Troubleshooting

| Problem | Solution |
| --- | --- |
| Blank window or app does not start | Install Microsoft Edge WebView2 Runtime. |
| Database cannot be opened | Check the `podaci` folder and restore a backup from **Settings**. |
| Settings say data is in `%LOCALAPPDATA%` | The folder next to the executable is read-only; this is expected. |
| SmartScreen keeps warning | Expected with a self-signed certificate — use **More info → Run anyway**. |
| Downloaded files are marked as unsafe | Run `Instaliraj-sertifikat.bat` as administrator. |

## Repository contents

```
README.md                  this file
screenshot.png             application screenshot
PIPES AND PROFILES.zip     ready-to-run application build
```

Inside the ZIP: `CeviIPProfili.exe`, the certificate files (`CeviIPProfili.cer` / `.cert`), `Instaliraj-sertifikat.bat`, the language files in `podaci/lang`, the sample project `primer-gotove-mere.json`, and the full manual (`UPUTSTVO.txt`, Serbian — also available in English as `PIPES AND PROFILES.txt` inside the app folder).

## Author and disclaimer

Developed by **Cico Željko**. The full manual is available in the application under **Help**, directly below **Settings** in the left-hand menu.

Use the application at your own risk. The author disclaims responsibility for any damage, loss of material, injury or other consequences resulting from the use of this application.
