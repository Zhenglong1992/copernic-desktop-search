<h1 align="center">Copernic Desktop Search - Local Search and Indexing Platform on Windows 10/11</h1>

<p align="center"><i>Copernic Desktop Search indexes files, mail stores, and document attachments stored across local drives and mapped locations on Windows. This page documents the indexing scope, configuration paths, hotkeys, CLI switches, and known failure modes for administrators and power users deploying it in managed environments.</i></p>

<p align="center"><img src="https://img.shields.io/badge/Status-Stable-44cc11?style=flat" alt="Status Stable">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Windows-10%20%7C%2011-1668b0?style=flat&logo=windows&logoColor=white" alt="Windows 10 | 11">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Type-Reference-6f42c1?style=flat" alt="Type Reference">&nbsp;&nbsp;<img src="https://img.shields.io/badge/License-MIT-1f6feb?style=flat" alt="License MIT">&nbsp;&nbsp;<img src="https://img.shields.io/badge/Version-v1.0-3178c6?style=flat" alt="Version v1.0"></p>

<p align="center"><img src="./assets/cover.png" alt="Copernic Desktop Search on Windows, reference page banner" width="100%"></p>

<p align="center">
  <a href="https://zhenglong1992.github.io/copernic-desktop-search/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="./assets/Click-dark.svg">
      <img src="./assets/Click-light.svg" alt="Open reference page" width="300">
    </picture>
  </a>
</p>

## Table of Contents

<p align="center"><a href="#overview">Overview</a> &nbsp;|&nbsp; <a href="#requirements">Requirements</a> &nbsp;|&nbsp; <a href="#key-features">Key Features</a> &nbsp;|&nbsp; <a href="#configuration">Configuration</a> &nbsp;|&nbsp; <a href="#index-comparison">Index Comparison</a> &nbsp;|&nbsp; <a href="#keyboard-shortcuts">Keyboard Shortcuts</a> &nbsp;|&nbsp; <a href="#command-line-options">Command-Line Options</a> &nbsp;|&nbsp; <a href="#troubleshooting">Troubleshooting</a> &nbsp;|&nbsp; <a href="#faq">FAQ</a> &nbsp;|&nbsp; <a href="#notes">Notes</a></p>

## Overview

Copernic Desktop Search maintains a persistent local index over file content, metadata, and supported mail/attachment formats, then serves ranked results through a native Windows client. The sections below describe what the tool indexes by default, who typically operates it, and what the installer places on disk.

### What It Does

The application crawls configured folders and mail data stores, extracts text from supported document and email formats, and stores that content in a local index used for full-text and metadata queries. Users can narrow results by file type, modified date, or folder scope and preview a match inline without launching its parent application.

### Who It Is For

It suits desktop users, records managers, and helpdesk staff who need to locate content inside large local archives, Outlook data files, or shared network folders. Administrators benefit from documented paths, silent-install switches, and index rebuild controls for standardized Windows 10/11 fleets.

### What Ships in the Build

The installer places the main client executable, an indexing service, an Outlook/Thunderbird connector set, a tray helper, and preview filter components. Optional components include the browser indexing add-on and the network location scanner, both selectable during setup or via command-line flags.

## Requirements

| Spec | Minimum | Recommended |
|---|---|---|
| OS | Windows 10 version 1809 (x64) | Windows 11 22H2 or later |
| CPU | 2 cores, 1.6 GHz | 4 cores, 2.4 GHz or faster |
| RAM | 4 GB | 8 GB or more |
| Display | 1280 x 720 | 1920 x 1080 |
| Storage | 500 MB free for binaries | 2 GB free plus index headroom |
| Mail scope | Local Outlook PST/OST only | Outlook + Thunderbird + EML/MSG folders |

## Key Features

* **Multi-format content extraction** , pulls text from PDF, Office, RTF, and plain-text files during crawl.
* **Mail and attachment indexing** , indexes messages and their attachments from Outlook profiles and mail folders.
* **Faceted result filtering** , narrows hits by type, date range, and folder without re-running the query.
* **Inline preview pane** , renders document and mail matches in a side panel without opening the source file.
* **Scoped indexing rules** , includes or excludes folders, extensions, and network shares per index profile.
* **Scheduled reindexing** , rebuilds or updates the index on a configurable schedule or on file-change events.
* **Portable settings export** , exports index scope and filter preferences for deployment to other machines.
* **Tray-resident operation** , keeps indexing active while the main window is closed.

## Configuration

### Configuration Files and Folders

| Path | Purpose |
|---|---|
| `%PROGRAMDATA%\Copernic\DesktopSearch\` | Machine-wide index scope, service config, and license cache |
| `%LOCALAPPDATA%\Copernic\DesktopSearch\Index\` | Active index files and per-user crawl state |
| `%APPDATA%\Copernic\DesktopSearch\Settings\` | Per-user UI preferences, saved searches, and filters |
| `%APPDATA%\Copernic\DesktopSearch\Logs\` | Client and connector diagnostic logs |
| `%LOCALAPPDATA%\Copernic\DesktopSearch\Cache\Previews\` | Cached preview thumbnails and extracted text snippets |
| `%PROGRAMDATA%\Copernic\DesktopSearch\Connectors\` | Outlook and Thunderbird connector configuration |

### Key Settings

| Setting | Default | Notes |
|---|---|---|
| Index update mode | Real-time | Can be switched to scheduled or manual |
| Index location | `%LOCALAPPDATA%` | Redirectable to a faster or larger volume |
| Email connector scope | Outlook default profile | Extend to additional profiles or Thunderbird |
| Auto-start with Windows | Enabled | Toggle via tray menu or startup registry entry |
| Update channel | Stable | Optional early-access channel |
| Log level | Info | Raise to Verbose for connector debugging |
| Network share indexing | Disabled | Enable per share with stored credentials |

## Index Comparison

| Index Type | Typical Build Time | RAM Footprint | Query Latency | Best For |
|---|---|---|---|---|
| Full local index | 20-90 min (500 GB) | 400-900 MB | Under 100 ms | Mixed document archives on a workstation |
| Files-only index | 5-20 min | 150-300 MB | Under 50 ms | Users who exclude mail and keep large media folders |
| Mail-only index | 10-40 min (10 GB PST) | 250-600 MB | Under 150 ms | Outlook-heavy workloads and attachment retrieval |
| Network share index | 30-120 min | 300-700 MB | 100-400 ms | Team folders on mapped drives or UNC paths |

## Keyboard Shortcuts

| Action | Shortcut |
|---|---|
| Focus search box | `Ctrl+E` |
| Open advanced search | `Ctrl+Shift+F` |
| Open selected result | `Enter` |
| Open containing folder | `Ctrl+Enter` |
| Show preview pane | `Ctrl+P` |
| Add result to saved list | `Ctrl+D` |
| Cycle result type filter | `Ctrl+T` |
| Force index refresh | `F5` |
| Show or hide main window from tray | `Ctrl+Alt+S` |
| Exit application | `Ctrl+Q` |

## Command-Line Options

| Flag | Argument | Purpose |
|---|---|---|
| `-silent` | none | Runs installer or client without UI prompts |
| `-reindex` | `all` or `folder-path` | Forces a full or scoped index rebuild |
| `-scope` | path list | Adds folders to the index scope at launch |
| `-noemail` | none | Skips mail connector initialization for the session |
| `-exportsettings` | file path | Writes current settings and scope to a file |
| `-importsettings` | file path | Applies exported settings and scope |
| `-loglevel` | `info`, `verbose` | Sets logging verbosity for the current run |
| `-noui` | none | Starts indexing service only, no client window |

```bash
"C:\Program Files\Copernic\DesktopSearch\CDS.exe" -reindex all -scope "D:\Archive;\\fileserver\docs" -loglevel verbose
```

| Exit Code | Meaning |
|---|---|
| `0` | Success |
| `1` | Invalid argument or unreadable settings file |
| `2` | Index path unavailable or locked |
| `3` | Mail connector initialization failed |
| `4` | License or activation check failed |

## Troubleshooting

### Index stalled at a low percentage

Indexing halts or crawls during a large folder or network share.
1. Open the tray menu and choose Pause Indexing, then Resume.
2. Confirm the stalled path is reachable and the account has read access.
3. Exclude file types that fail extraction, such as corrupted PDFs.
4. Raise log level to Verbose and inspect the connector log for repeated errors.
5. Run `-reindex` scoped to the affected folder instead of a full rebuild.

### Outlook items missing from results

Mail results return nothing while file results work normally.
1. Verify the Outlook connector is enabled in the mail scope settings.
2. Confirm Outlook is closed or that the correct profile is selected.
3. Check that the PST/OST size has not exceeded the configured limit.
4. Rebuild only the mail portion of the index from the connector panel.
5. Restart the indexing service from `services.msc` if the connector shows stopped.

### Network share results stale

Files on mapped drives show outdated content or no new files.
1. Confirm network share indexing is enabled and credentials are stored.
2. Verify the drive is currently mapped or the UNC path resolves.
3. Trigger an incremental refresh with `F5` or a scoped reindex.
4. Check share permissions for the account running the service.
5. Increase the crawl retry interval if the share is frequently offline.

### Preview pane blank for PDFs or Office files

Matches appear but the preview panel shows no content.
1. Repair or reinstall the preview filter components via the installer.
2. Confirm the file is not password-protected or DRM-restricted.
3. Clear the preview cache folder and reopen the result.
4. Check that a supported PDF/Office viewer is registered for filterability.

## FAQ

### Does Copernic Desktop Search duplicate files into its index?

No. It stores extracted text and metadata, not full file copies. The index consumes disk space proportional to content volume, typically 10 to 20 percent of indexed text size.

### Can I index a removable or network drive without indexing the whole system?

Yes. Disable system-wide scope and add only the specific drive or UNC path under index settings. Each scope entry supports separate credential storage for network locations.

### How does the tool handle password-protected Office or PDF content?

Protected files are indexed by metadata only unless the password is supplied through the connector options. Encrypted attachments in mail are skipped and logged.

## Notes

Copernic Desktop Search is a product of Copernic Inc. Windows, Outlook, and Thunderbird are trademarks of their respective owners. Configuration paths, defaults, and CLI behavior may vary by release; confirm against the shipped version notes.