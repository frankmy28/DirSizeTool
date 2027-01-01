# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project

"Directory Size Tool": a sandboxed SwiftUI macOS app that scans a folder, shows a live tree of allocated disk sizes, and moves directories and files to the Trash. It has no external dependencies. Requires macOS 27 and Xcode 27 or later.

## Commands

Build (the app lands in `build/Build/Products/Debug/Directory Size Tool.app`; `build/` is not in `.gitignore`, so use a path outside the repo if you don't want it to show up in git):

```bash
xcodebuild -project DirSizeTool.xcodeproj -scheme DirSizeTool -configuration Debug -derivedDataPath build build
```

Pass `-configuration` explicitly; the project default is Release. There is no test target and no linter configuration.

The project uses the newer `project.xcproj` format (JSON-like), not `project.pbxproj`. The `DirSizeTool/` folder is referenced as a whole, so new source files need no project entry. Info.plist is generated, and the sandbox entitlements come from build settings (`ENABLE_APP_SANDBOX`, `ENABLE_USER_SELECTED_FILES`).

## Architecture

**Flow:** `ContentView` (main window: recent folders, folder picker) → `openWindow` with a `ScanRequest` → `ScanView` (one window per scan) owns a `ScanSession` → `DirectoryScanner` walks the disk in the background → the session applies event batches to a tree of `DirectoryNode`s.

**Concurrency:** Default actor isolation is `MainActor` (build setting), so background code has to opt out with `nonisolated` types and `@concurrent` functions (`DirectoryScanner.scan`, `FileLister.files`). The scanner never touches `DirectoryNode`s. It sends `ScanEvent`s that refer to directories by integer ID, batched about every 200 ms, and `ScanSession.apply` maps the IDs to nodes and re-sorts each affected parent once per batch.

**Sizes:** `DirectoryNode.size` is cumulative. `add(bytes:touching:)` propagates changes to all ancestors and collects the parents that need re-sorting; deletions use the same path with negative bytes. After any size change, sort the collected parents with the session's `sortOrder`.

**Files are not kept in the tree.** The scanner only reports a byte total per directory. `FileListView` reads the selected directory on demand through `FileLister`. Both must measure size the same way (total allocated size, symlinks skipped), or deleting a file would subtract the wrong amount. For the same reason, file deletion is disabled until the directory has been scanned (`isScanned`).

**What the scanner leaves out:**
- Other volumes' mount points are always shown as "Skipped". iCloud and network directories are too, if the user's setting is on, except that a check is turned off when the chosen root is itself in iCloud or on a network volume.
- `/.nofollow`, `/.resolve` and `/.vol` are omitted entirely, since listing them can hang or count the file system twice.

**Sandbox access:** `RecentFolderStore` keeps security-scoped bookmarks in `UserDefaults` and deliberately never stops accessing the resources, because scan windows rely on that access for the app's lifetime. Folders whose bookmark can't be resolved stay in the list as unavailable.

**Windows:** Closing the main window terminates the app. Scan windows must not survive a relaunch: besides `.restorationBehavior(.disabled)`, `ScanRequest` carries a per-launch UUID, and windows from an earlier launch close themselves (`StaleScanWindow`).

**Table redraws:** `SizeCell` is a separate view on purpose. `Table` doesn't reliably re-evaluate column closures when only a row object's properties change, so cells showing live node state must read it in their own `body`.

**Platforms:** The code has `#if os(macOS)` branches with fallbacks, and the project lists iOS and visionOS as supported platforms, but macOS is the only documented target.
