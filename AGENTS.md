# How to Implement Local File Storage in Wearable Apps

HarmonyOS smart watch codelab for Core File Kit: a one-tap quick notes app that stores each note as a `.txt` file in the app sandbox. The list screen (`ArcList`) creates notes from fixed templates, shows partial-read previews and toggles sort order; a detail page reads and deletes a note; a storage page shows app and file system space with a ring gauge, clears the index cache and writes a batch of sample notes on a TaskPool worker. Built as MVVM with State Management V2. Part of the [Explore-In-HMOS sample catalog](https://github.com/Explore-In-HMOS/hmos-index).

## Project

| | |
|---|---|
| Platform | Smart wearable (HarmonyOS watch), `deviceTypes: ["wearable"]` |
| Language | ArkTS with ArkUI, Stage model, `@ComponentV2`, `Navigation` with a `navDestination` builder |
| SDK | HarmonyOS 6.0.1(21), target and compatible (`build-profile.json5`); hvigor model 6.0.1 |
| Kits | Core File Kit (`fileIo`, `statfs`, `storageStatistics`), ArkTS (`taskpool`, `util`), ArkUI (`ArcList`, `ArcButton`, `PersistenceV2`, `AppStorageV2`), Ability Kit, Basic Services Kit |
| Permissions | None (sandbox files need none) |
| Third-party packages | None |
| Tested on | Huawei Watch 5 (README) |

## Layout

| Path | Role |
|---|---|
| `entry/src/main/ets/pages/Index.ets` | `Navigation` host, routes `detail` and `storage`, creates and loads the shared ViewModel |
| `entry/src/main/ets/viewmodel/NotesViewModel.ets` | Single ViewModel shared through `AppStorageV2` (`VM_KEY`); settings via `PersistenceV2`; `@Monitor('storage.freeBytes')` low-storage warning; TaskPool batch |
| `entry/src/main/ets/service/FileService.ets` | Notes in `filesDir/notes/note_*.txt`; atomic write (`.tmp`, `fsync`, `rename`); partial reads; index cache `notes_index.json` in `cacheDir` |
| `entry/src/main/ets/service/BatchWriter.ets` | `@Concurrent` sync writer for sample notes |
| `entry/src/main/ets/service/StorageService.ets` | `storageStatistics.getCurrentBundleStats`, `statfs.getFreeSize`/`getTotalSize` |
| `entry/src/main/ets/model/` | `NoteFile`, `StorageInfo` (`@ObservedV2`/`@Trace`), `AppSettings` (persisted preferences) |
| `entry/src/main/ets/view/` | `NoteListView`, `NoteDetailPage`, `StoragePage`, and `components/` (`ActionChip`, `NoteListItem`, `StatRow`, `StorageGauge`) |
| `entry/src/main/ets/common/AppConstants.ets` | Keys, routes, file names, limits (`MAX_NOTE_BYTES` 4 KB, `PREVIEW_BYTES` 48, `LOW_STORAGE_BYTES` 50 MB, `SAMPLE_BATCH_SIZE` 20), quick templates |

## Storage rules in this app

- Notes are user content and live in `filesDir`; the index in `cacheDir` is rebuildable because the system may clear it.
- Every note write goes to a `.tmp` file, is `fsync`ed and then renamed over the target; keep that order so an interrupted write never corrupts a note.
- The list shows the cached index first, then refreshes from disk.
- Views never call `fileIo`; they go through the ViewModel. Small UI state goes to `PersistenceV2`, not to files.

## Build and run

1. Open the repository root in DevEco Studio 6.0 or later; the first sync runs `ohpm install`.
2. Signing: `signingConfigs` in `build-profile.json5` is empty on purpose. Use File > Project Structure > Signing Configs > Automatically generate signature, or a manual profile with the watch UDID.
3. Build: Build > Build Hap(s), or `hvigorw assembleHap --mode module -p product=default` with the DevEco command line tools.
4. Run on a watch or the emulator. Device setup: [Run on a Smart Wearable](https://github.com/Explore-In-HMOS/hmos-index/blob/main/docs/GETTING_STARTED.md#5-run-on-a-smart-wearable).

## Conventions

- Write "HarmonyOS", never "HarmonyOS NEXT" or "Harmony OS", in code, strings and docs.
- The first line of `README.md` is the catalog index note; keep it first. README titles use "How To ..." with every word capitalized.
- Never commit signing material (`*.p12`, `*.cer`, `*.p7b`).
- License: MIT, `Copyright (c) <year> Explore-In-HMOS`.
