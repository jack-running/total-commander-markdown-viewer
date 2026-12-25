# Total Commander — Markdown viewer (F3 / Ctrl+Q)

> Reusable installer + docs for Markdown preview in Total Commander.
> Run `Install-MarkdownViewerTC.ps1` from this repo — details below.

Markdown preview inside Total Commander with a **renderer choice**:
Edge Viewer by default (rich GitHub-style rendering with working `Esc` and
`PgUp`/`PgDn`), or three alternatives.

- **Script:** `Install-MarkdownViewerTC.ps1` (same folder as this doc)
- **Target layout:** Total Commander installed at `C:\Utils\TotalCmd`
  (override with `-TcPath` for other locations)
- **Result:** `F3` on any `.md` / `.markdown` file renders a formatted page;
  `Ctrl+Q` shows the same live in the opposite panel.

## Renderers

| | `MDView` | `GitHubStyle` | `EdgeViewer` (default) | `BlitzMD` (on trial) |
|---|---|---|---|---|
| Plugin | [`rweijnen/MDView`](https://github.com/rweijnen/MDView) v0.2.4 | [Serg2000Mr `wlx-markdown-viewer-github-style`](https://github.com/Serg2000Mr/wlx-markdown-viewer-github-style) v1.3.1 | [rg-software `wlx-edge-viewer`](https://github.com/rg-software/wlx-edge-viewer) v1.2.11 | [`mpegeev/blitzmd`](https://github.com/mpegeev/blitzmd) v1.0.0 |
| Engine | pulldown-cmark + WebView2 | Markdig (GFM) + WebView2, Native AOT (no .NET install) | marked.js + WebView2 | md4c + Direct2D/DirectWrite, native: **no WebView2** |
| `Esc` closes Lister | **yes** (page → WebMessage → `WM_CLOSE`) | **no** — WebView2 runs out-of-process, the plugin's `WH_KEYBOARD` hook never sees Esc (upstream PR #7 closed unmerged) | **yes** (WebView2 accelerator keys are posted to Lister) | **yes** (no browser process: TC sees the key first and closes Lister) |
| `PgUp`/`PgDn` right after `F3` | probably not until you click into the page (focus stays outside the WebView2) | yes (focus moved into the page) | yes (focus moved into the page) | yes in `F3`; v1.0.0 ignores the scroll keys in Quick View (`Ctrl+Q`), [issue 229](https://github.com/mpegeev/blitzmd/issues/229) |
| Extras | dark mode follows TC's dark mode, clickable `.md` links, standalone `mdview.exe` | Mermaid diagrams, LaTeX math, emoji shortcodes, code copy button, 6 CSS themes | GitHub CSS light/dark, highlight.js, MathJax, Mermaid, alerts — all bundled, offline by default | GitHub look light/dark, highlighting, math, Mermaid, alerts, footnotes, emoji; settings window; loads remote images by default |
| Extensions claimed | `MD MARKDOWN` | `MD MARKDOWN MDOWN MDTEXT MDTXT MDWN MK MKD MKDN MKDOWN MDC` | `MD MARKDOWN` | `MD MARKDOWN MDOWN MKD MKDN MDWN MDTXT MDTEXT RMD` |

Only one Markdown WLX is active at a time — switching renderers retires the
others' registrations automatically. EdgeViewer is a general-purpose viewer
(HTML, PDF, images, …); the script registers it for Markdown only. If you
registered EdgeViewer yourself for other file types, that entry is kept.

## Requirements

- Windows 10/11 + Total Commander 9.0 or newer (32-bit, 64-bit, or both).
  BlitzMD needs Windows 10 version 1703 or later.
- Microsoft Edge **WebView2 Runtime** (not for BlitzMD) — preinstalled on current Windows 10/11.
  The script only *warns* if it is missing (checked per machine and per user); if previews render blank, install it from
  <https://developer.microsoft.com/en-us/microsoft-edge/webview2/>.
- PowerShell 5.1+ with permission to write into the Total Commander folder
  (run elevated if TC lives under `Program Files`).
- Internet access to `github.com` for the plugin download
  (or pre-place the zips — see “Offline use”).

## Quick start

```powershell
# 1. Close Total Commander (important — it rewrites wincmd.ini on exit).
# 2. From this folder, run:
.\Install-MarkdownViewerTC.ps1                        # EdgeViewer: rich rendering, Esc + PgUp/PgDn work
.\Install-MarkdownViewerTC.ps1 -Renderer MDView       # lighter, plain GFM, Esc works
.\Install-MarkdownViewerTC.ps1 -Renderer GitHubStyle  # rich rendering, Esc broken
.\Install-MarkdownViewerTC.ps1 -Renderer BlitzMD      # native, no WebView2, rich rendering (new, on trial)
```

Custom TC location, or TC already closed manually:

```powershell
.\Install-MarkdownViewerTC.ps1 -TcPath 'D:\Portable\TotalCmd'
.\Install-MarkdownViewerTC.ps1 -TcPath 'D:\Portable\TotalCmd' -LeaveRunning
```

| Parameter      | Default              | Meaning                                                      |
|----------------|----------------------|--------------------------------------------------------------|
| `-Renderer`    | `EdgeViewer`         | `EdgeViewer` (rich rendering, working Esc), `MDView` (plain GFM, working Esc), `GitHubStyle` (rich rendering, Esc broken) or `BlitzMD` (rich rendering without WebView2, on trial) |
| `-TcPath`      | `C:\Utils\TotalCmd`  | TC folder (must contain `TOTALCMD.EXE`/`TOTALCMD64.EXE`)     |
| `-IniPath`     | auto-detected        | `wincmd.ini` to edit, used as given; needed only when TC is started with `/i=<file>` |
| `-Version`     | per renderer         | Release tag (`v0.2.4` / `v1.3.1` / `v1.2.11` / `v1.0.0`); custom tags skip the hash check with a warning |
| `-LeaveRunning`| off                  | Skip the close/restart of TC (you closed it yourself; the script stops if TC still runs) |

The script is **idempotent** — safe to re-run and to switch renderers back and
forth; it removes only its own plus the other renderers' registration lines and
re-adds its entry as plugin `0`, so TC tries it before any other lister plugin.

## What the script does

1. **Preconditions** — checks the TC folder, finds the `wincmd.ini` TC really
   uses (`UseIniInProgramDir` in `<TcPath>\wincmd.ini`, else the registry value
   `HKCU`/`HKLM\Software\Ghisler\Total Commander\IniFileName`, else
   `<TcPath>\wincmd.ini`, else `%APPDATA%\GHISLER\wincmd.ini`; `AlternateUserIni`
   is followed), and checks the WebView2 Runtime (EdgeUpdate client
   `{F3017226-FE2A-4295-8BDF-00C3A9A7E4C5}`, per machine or per user; skipped for
   BlitzMD).
2. **Closes TC** (`TOTALCMD64`/`TOTALCMD`) normally, so it saves its own settings
   (tabs, history) first; it is forced closed only if it has not exited after
   20 s. Skipped with `-LeaveRunning`. This matters: TC rewrites `wincmd.ini` on
   exit and would silently drop the edit.
3. **Downloads** the release zip(s) (via a `.part` file, so an interrupted
   download is never cached) and verifies SHA-256 (pinned versions); a cached
   zip with the wrong hash is downloaded again once:
   - MDView `MDView-v0.2.4.zip`
     `A1EDFFFB810FED3821C283BEF66027CF70DDDE65D0380EDFB6FC535D523F4170`
   - GitHubStyle `wlx-markdown-viewer-github-style-release-x64.zip`
     `D38BEFBAD0D70507CD131E3D1E4C624AABA89196BF53B6832379EBE83AFDAE88`
   - GitHubStyle `wlx-markdown-viewer-github-style-release-x86.zip`
     `2B3105BEC6E972FB6C13640B97190C5E92E5AE58030F315F1C3A3DFD6C72D4B0`
   - EdgeViewer `wlx-edge-viewer-v1.2.11-Windows.zip`
     `1AB56C88FC2DECD1304797C5DE81663B27FBE20514FABF10D40620B894BDAF80`
   - BlitzMD `blitzmd.zip`
     `9808DF1AB29D3F4AD613B1E924340F410A0A5BDEE2A8827CE786B0C692D13068`
4. **Installs files** — MDView to `<TcPath>\plugins\wlx\mdview\`
   (`.wlx` + `.wlx64` + standalone `mdview.exe`); GitHubStyle to
   `<TcPath>\plugins\wlx\MarkdownViewGitHubStyle\` (x64 set plus side-by-side
   x86 `.wlx`/bridge/`dotnet-x86` runtime and `runtimes\win-x86`, without
   overwriting the x64 root files). GitHubStyle additionally patches
   `MarkdownView.ini` (leading-space ` MarkdownExtensions` typo fix,
   `[Translate] Enabled=0`; GitHub CSS stays default). EdgeViewer to
   `<TcPath>\plugins\wlx\EdgeViewer\` (`.wlx` + `.wlx64` + `assets\` +
   `edgeviewer.ini.sample`); an existing `edgeviewer.ini` is never touched, and
   the plugin creates one from the sample on first use. BlitzMD to
   `<TcPath>\plugins\wlx\blitzmd\` (`.wlx` + `.wlx64`, nothing else needed); it
   keeps its settings in `blitzmd.ini` next to `wincmd.ini`.
5. **Registers the lister plugin** — backs up `wincmd.ini`
   (`wincmd.ini.backup-<timestamp>` + first-run `wincmd.ini.pre-md-plugin.bak`),
   retires the other renderers' lines, then puts the plugin as entry `0` into
   `[ListerPlugins]` (32-bit TC) and `[ListerPlugins64]` (64-bit TC), each with a
   markdown-only `0_detect` filter — never `.txt`. Other lister plugins keep their
   order and are renumbered `1..n`. A section moved elsewhere with
   `RedirectSection=` is edited in that file (backed up the same way). The file's
   encoding (ANSI, or UTF-16/UTF-8 with BOM) is kept.
6. **Verifies** — files present, plugin is entry `0` with its detect filter,
   indices contiguous, other renderers gone, and `ListLoad` (+ `ListGetDetectString`
   for MDView/EdgeViewer/BlitzMD, `ListLoadNext` for EdgeViewer/BlitzMD) exported from the DLL matching *this* PowerShell's bitness (64-bit PS → `.wlx64`; to check
   the 32-bit `.wlx`, run from
   `C:\Windows\SysWOW64\WindowsPowerShell\v1.0\powershell.exe`).
7. **Restarts TC** — the edition that was running (unless `-LeaveRunning`).

## Verify it works

- `F3` on any `.md` file → formatted page (MDView: tables, task lists,
  strikethrough, code blocks, clickable `.md` links; GitHubStyle additionally:
  Mermaid, math, emoji, copy button; EdgeViewer: highlighted code, Mermaid,
  math, `> [!NOTE]` alerts; BlitzMD: the same plus emoji and footnotes).
- `Ctrl+Q` on the same file → same rendering live in the opposite panel.
- MDView, EdgeViewer and BlitzMD: **`Esc` closes the viewer**. GitHubStyle: close with Lister `X` or
  `Alt+F4` (Esc is swallowed — known limitation). In Quick View (`Ctrl+Q`) the
  file panel keeps the focus, so Esc and PgUp/PgDn act on the panel there.
- `PgUp`/`PgDn` scroll the page. GitHubStyle and EdgeViewer move keyboard focus
  into the page as soon as it opens; MDView does not, so it may need one click
  into the page before PgUp/PgDn scroll (Esc works either way). BlitzMD gets the
  keys directly in the `F3` window, but v1.0.0 ignores them in Quick View even
  after you click into it; use the mouse wheel there.
- EdgeViewer also posts every key (PgUp/PgDn included) to Lister, while the page
  scrolls as well. Check once on a long file that `PgDn` only scrolls and does
  not also jump to the next file.
- `4` in Lister → cycles plugins (the script makes the Markdown plugin entry `0`,
  so it is tried first).
- Negative check: rename a copy to `.txt` → the plugin must *not* claim it
  (extension scoping intact).

## Resulting configuration (reference)

MDView (`-Renderer MDView`):

```ini
[ListerPlugins]
0=C:\Utils\TotalCmd\plugins\wlx\mdview\mdview.wlx
0_detect="EXT="MD" | EXT="MARKDOWN""
[ListerPlugins64]
0=C:\Utils\TotalCmd\plugins\wlx\mdview\mdview.wlx64
0_detect="EXT="MD" | EXT="MARKDOWN""
```

GitHubStyle (`-Renderer GitHubStyle`):

```ini
[ListerPlugins]
0=C:\Utils\TotalCmd\plugins\wlx\MarkdownViewGitHubStyle\MarkdownView.wlx
0_detect="EXT="MD" | EXT="MARKDOWN" | EXT="MDOWN" | EXT="MDTEXT" | EXT="MDTXT" | EXT="MDWN" | EXT="MK" | EXT="MKD" | EXT="MKDN" | EXT="MKDOWN" | EXT="MDC""
[ListerPlugins64]
0=C:\Utils\TotalCmd\plugins\wlx\MarkdownViewGitHubStyle\MarkdownView.wlx64
0_detect="EXT="MD" | EXT="MARKDOWN" | EXT="MDOWN" | EXT="MDTEXT" | EXT="MDTXT" | EXT="MDWN" | EXT="MK" | EXT="MKD" | EXT="MKDN" | EXT="MKDOWN" | EXT="MDC""
```

EdgeViewer (`-Renderer EdgeViewer`):

```ini
[ListerPlugins]
0=C:\Utils\TotalCmd\plugins\wlx\EdgeViewer\EdgeViewer.wlx
0_detect="EXT="MD" | EXT="MARKDOWN""
[ListerPlugins64]
0=C:\Utils\TotalCmd\plugins\wlx\EdgeViewer\EdgeViewer.wlx64
0_detect="EXT="MD" | EXT="MARKDOWN""
```

BlitzMD (`-Renderer BlitzMD`):

```ini
[ListerPlugins]
0=C:\Utils\TotalCmd\plugins\wlx\blitzmd\blitzmd.wlx
0_detect="EXT="MD" | EXT="MARKDOWN" | EXT="MDOWN" | EXT="MKD" | EXT="MKDN" | EXT="MDWN" | EXT="MDTXT" | EXT="MDTEXT" | EXT="RMD""
[ListerPlugins64]
0=C:\Utils\TotalCmd\plugins\wlx\blitzmd\blitzmd.wlx64
0_detect="EXT="MD" | EXT="MARKDOWN" | EXT="MDOWN" | EXT="MKD" | EXT="MKDN" | EXT="MDWN" | EXT="MDTXT" | EXT="MDTEXT" | EXT="RMD""
```

(The Markdown plugin is always `0`; other lister plugins follow as `1..n` in
their previous order.
`$checksum$` lines are TC's own bookkeeping — leave them alone.
GitHubStyle's `MarkdownView.ini`: `[Renderer] CustomCSS=css\github.css`,
`CustomCSSDark=css\github.dark.css`, `[Translate] Enabled=0`,
`[FastFont] Enabled=1`.)

## Troubleshooting

| Symptom | Cause / fix |
|---|---|
| Blank preview | WebView2 Runtime missing → install from the link above, restart TC; or use `-Renderer BlitzMD`, which does not need it. |
| Registration “vanishes” | TC was running during install and rewrote `wincmd.ini` on exit → re-run without `-LeaveRunning`. If TC is started with `/i=<file>`, pass that file with `-IniPath`. |
| Plugin not picked for `.md` | Another plugin was moved back in front (e.g. via Configuration → Plugins) → re-run the script, or press `4` in Lister to cycle. |
| Esc doesn't close (GitHubStyle) | Expected — upstream limitation, not a config error. Switch back to the default with `.\Install-MarkdownViewerTC.ps1` (EdgeViewer), or use `-Renderer MDView`. |
| EdgeViewer: remote images missing | Its `[WebView] OfflineMode=1` default blocks all network requests; set `OfflineMode=0` in `plugins\wlx\EdgeViewer\edgeviewer.ini`. |
| BlitzMD: remote images should not load | On by default; turn it off in its context menu, or set `RemoteImages=0` under `[blitzmd]` in `blitzmd.ini` next to `wincmd.ini`. |
| Roll back | Restore `wincmd.ini.pre-md-plugin.bak` (TC closed), optionally delete `plugins\wlx\mdview\`, `plugins\wlx\MarkdownViewGitHubStyle\`, `plugins\wlx\EdgeViewer\` and/or `plugins\wlx\blitzmd\`. |

## Offline use

Pre-download the zip(s) into `$env:TEMP\mdview-tc\`
(`MDView-v0.2.4.zip`, the two `wlx-markdown-viewer-github-style-*.zip` files,
`wlx-edge-viewer-v1.2.11-Windows.zip`, or `blitzmd.zip`);
the script skips downloading files that are already there (hash still verified
for pinned versions). With a custom `-Version`, the GitHubStyle and BlitzMD zips
(whose names carry no version) are cached as `<version>-<name>`, e.g.
`v1.1.0-blitzmd.zip`.

## Why four renderers

First pick was Serg2000Mr `wlx-markdown-viewer-github-style` v1.3.1 for its
faithful GitHub rendering — but it **swallows Esc** (separate Chromium process,
unmerged upstream PR #7; verified absent from the shipped binary and its HTML),
which broke the close-L popped-viewer habit. MDView handles Esc properly via
page → WebMessage → `WM_CLOSE`. Since the rendering difference is real
(Mermaid/math/emoji vs. plain GFM), both stay one `-Renderer` flag apart instead
of forcing the trade-off.

EdgeViewer (rg-software, author of the original HTMLView-based Markdown viewer
GitHubStyle descends from) was added after a survey of the current lister
plugins in November 2026: it moves keyboard focus into the WebView2 on
`WM_SETFOCUS` and relays accelerator keys (Esc included) to Lister, so it gets
GitHubStyle-level rendering without the Esc problem. After an install on a real
Total Commander it became the default in December 2026.

BlitzMD was added on trial in December 2026. It draws the page itself instead of
embedding a browser, which removes the cause of the Esc and focus problems and
the WebView2 dependency. It is young, though (one release, October 2026, few
users), so EdgeViewer stays the default until BlitzMD has proved itself on a
real install.

Upstream status (December 2026): PR #7 in
`Serg2000Mr/wlx-markdown-viewer-github-style` ("Fix hotkey handling within
WebView frame", opened April 2026), which forwarded Esc and other TC hotkeys
from WebView2 to the plugin window, was closed without being merged, so no
GitHubStyle release with working Esc is in sight.
