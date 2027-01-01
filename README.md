# Delinio Projector 1.16

A Windows desktop app for running many projects at once. One portfolio
file holds every project; each project is a list of tasks, groups,
milestones and gates, scheduled automatically from lengths in working
days, dependencies, typed dates, what an item waits on, and the working
calendar, and drawn as a Gantt chart or a calendar beside its table.
Around it: a portfolio view, a Tasks tab with a list and a board,
people, a history with undo, and export to PDF and Excel.

It tracks dates. It gives no advice on any deal, and nothing in it is
legal, tax, investment or brokerage advice.

This is the single-user version: one person, one machine, files on
your own disk. The app makes no network connection of any kind. There
is no account, no sign-in, no update check, and no telemetry.

![A project on the timeline, Dark theme](images/timeline.png)

## Requirements

- 64-bit Windows. It is built and tested on Windows 11; no other
  version of Windows was tried.
- Nothing else to install. The installer carries the .NET runtime the
  app runs on.
- No administrator rights. It installs for your Windows user only.
- About 145 MB of disk for the installed program.

## Download and install

1. Download `DelinioProjector-Setup-1.16.exe` (46,176,088 bytes). It
   is not among this repository's files; it is attached to release
   1.16 on the repository's Releases page, which the repository's
   main page links to.
2. Check the download. In PowerShell, in the folder you downloaded it
   to, this line answers `True` when the file is the one described
   here:

       (Get-FileHash .\DelinioProjector-Setup-1.16.exe -Algorithm SHA256).Hash -eq "1d339ba5595076b9532278cd8d338614724fc8ec7f7521f96471ee48ed5cc7ac"

   The same SHA-256 is in [SHA256SUMS.txt](SHA256SUMS.txt).
3. Run the installer.
4. Start Delinio Projector from the Start Menu.

**Windows may warn you first.** The installer is not signed with a
code-signing certificate. When you run a downloaded copy, Windows
SmartScreen may show "Windows protected your PC". Choose More info,
then Run anyway. Do the check in step 2 before you do.

The installer writes four things, all for your own Windows user:

- the program, in `%LOCALAPPDATA%\Programs\Delinio Projector`;
- one Start Menu shortcut;
- an uninstall entry, so that Windows Settings can remove it;
- the `.pjtr` file type, so that a portfolio file shows the app's
  icon and opens in Delinio Projector by a double click.

**Coming from 1.15 or 1.14.** Close Delinio Projector, then run the
1.16 installer; there is no need to uninstall the one you have first.
It replaces it where it is installed. Your portfolio files, your
settings and your hot keys are left as they are, and a portfolio saved
by either opens in 1.16.

## What is new in 1.16

- Critical marks the next step. A task or a milestone is outlined
  when it is the next step in a series of linked items: it is open,
  it is linked to another item, and everything it waits on is done.
  Until now every open item on the longest chain to the project's
  finish was outlined. The outline is blue, the color of a group's
  bracket.
- The project's table has no Float column. The Excel workbook still
  gives each item's float.
- Item Details... is named Details.... Ctrl+I opens it, as it did.
- An Owner, a Depends on and a Waiting on cell of the table carries a
  caret at its right end. Click it for the list the item's page
  offers for that field, with New... for a person, a task, a
  milestone or an impediment.
- A click on a Days or a Done cell opens a small slider under the
  cell. The middle button pressed on the cell and dragged sideways
  moves the value directly. A double click still types.
- From whom, on the impediment's form, and the list of projects at
  the top of the Project tab each end with New....

[GUIDE.md](GUIDE.md) has the detail: Lists and sliders in the table,
The next step, and float, and Timeline and calendar.

## First steps

1. Help, Open the Sample Portfolio shows a filled-in portfolio to look
   around in. Everything in the sample is invented and says so.
2. Project, New Project... (Ctrl+Shift+N) starts a project of your
   own, empty or from a template.
3. File, Save (Ctrl+S) keeps your portfolio as one `.pjtr` file,
   wherever you choose.
4. [GUIDE.md](GUIDE.md) is the user guide: the first ten minutes, the
   five tabs, how the schedule is computed, files and safety, the
   exports, and the known limits.

![The same project as a calendar, Light theme](images/calendar.png)

![The Tasks tab as a board](images/board.png)

## Where your work is kept

- **Your portfolios** are the `.pjtr` files you save, wherever you put
  them. The first save over an existing file in a session keeps the
  previous one beside it as `name.pjtr.bak`.
- **Your settings** (theme, hot keys, window size, column widths) are
  in `%APPDATA%\Delinio Projector`.
- **A recovery copy** of work not yet saved is kept in
  `%LOCALAPPDATA%\Delinio Projector` while you work. If the app did
  not close cleanly, the next start offers it.

Nothing is sent anywhere.

## Uninstall

Windows Settings, Apps: find Delinio Projector in the list and choose
Uninstall. That removes the program, the shortcut and the `.pjtr` file
type. Your portfolio files are left alone, and so are the two folders
named above; delete those by hand if you want the settings gone as
well.

## What is in this repository

| File | What |
|---|---|
| `SHA256SUMS.txt` | The installer's SHA-256. |
| `README.md` | This page. |
| `GUIDE.md` | The user guide. |
| `LICENSE` | The MIT License. |
| `third-party` | Microsoft's license and notice files for the .NET runtime the installer carries. |
| `images` | The three pictures on this page, taken of the sample portfolio. |

The installer, `DelinioProjector-Setup-1.16.exe`, is attached to
release 1.16 on the Releases page.

## License

Delinio Projector is released under the MIT License; see
[LICENSE](LICENSE).

The installer also carries Microsoft's .NET runtime and Windows
Desktop runtime, version 10.0.15, which Microsoft publishes under the
MIT License. Microsoft's own license and notice files for the two are
in `third-party`, byte for byte as Microsoft ships them:

| File | What |
|---|---|
| [third-party/dotnet-runtime/LICENSE.TXT](third-party/dotnet-runtime/LICENSE.TXT) | The license of the .NET runtime. |
| [third-party/dotnet-runtime/THIRD-PARTY-NOTICES.TXT](third-party/dotnet-runtime/THIRD-PARTY-NOTICES.TXT) | Microsoft's notices for the third-party work the .NET runtime uses. |
| [third-party/windows-desktop-runtime/LICENSE](third-party/windows-desktop-runtime/LICENSE) | The license of the Windows Desktop runtime. |
