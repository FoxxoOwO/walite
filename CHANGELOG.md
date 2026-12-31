# Changelog

All notable changes to **WaLite** (formerly Warust) are recorded here. The format
follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project
uses [semantic versioning](https://semver.org/). Release notes for every version
are also published on the [Releases page](https://github.com/FoxxoOwO/walite/releases).

## [Unreleased]

## [1.0.11] - 2026-12-31

### Fixed
- **Duplicate Captions Under Images & Media**: Added `_bubbleBodyText()` and `_documentCardLabel()` in `gui/lib/widgets/conversation_view.dart` so captioned images, videos, and documents render a single caption instead of rendering both `msg.text` and `msg.caption` (and stop repeating document filenames already shown in the document card); deduplicated `compute_chat_gallery_json()` link extraction in `src/ws_bridge.rs` when `media_caption` matches `m.text`.

## [1.0.10] - 2026-12-13

### Fixed
- **Ghost `[Unknown]` Bubbles Around Images & Media**: Changed `extract_message_text()` in `src/backend.rs` to return `Option<&str>` instead of `"[Unknown]"` so non-displayable/control stanzas (album containers, HD/companion media-association frames, empty context-only payloads, `poll_update_message`, `pin_in_chat_message`) are skipped in both live message handling and history sync without creating bubbles, unread counts, notifications, or read receipts; added `ptv_message` (round video note) support in `extract_media_info()` and `extract_message_text()`; pruned already-persisted `[Unknown]` ghost messages on startup in `Store::load()` (`src/storage/mod.rs`) and refreshed affected chat `last_message` previews.

## [1.0.9] - 2026-12-02

### Fixed
- **Link Opening & Attachment/Export Paths (`open_file` / `show_in_folder`)**: Added `is_allowed_url()` in `src/ws_bridge.rs` so `http://`, `https://`, and `mailto:` links open normally again instead of failing local filesystem canonicalization (`file://`, `javascript:`, and arbitrary paths remain blocked); extended `is_allowed_local_path_for_state()` to also permit files exported to custom directories (`ALLOWED_EXPORT_PATHS`) and sent attachments referenced in message history (`referenced_media_paths`); used macOS `open` instead of `xdg-open` in `src/media.rs`.

## [1.0.8] - 2026-11-27

### Security
- **WebSocket Bridge Auth & Path Containment**: Added per-session token authentication (`warust/bridge.token`) and `Origin` header rejection (`403 Forbidden` / `401 Unauthorized` via `accept_hdr_async` + `authorize_handshake`) in `src/ws_bridge.rs` and `gui/lib/bridge.dart`, blocking cross-site WebSocket hijacking (CSWSH) and unauthorized local clients; restricted `open_file` and `show_in_folder` to canonicalized paths under the media and export directories (`is_allowed_local_path`).
- **Updater Path Sanitization & Shell Quoting**: Sanitized the downloaded update filename via `Path::file_name()` in `src/updater.rs` and escaped shell-quoted variables in `unix_update_script`.

### Fixed
- **Audio Transcode Races**: Added playback generation tracking (`PLAY_GEN`) and generation-scoped temp WAV filenames in `src/audio.rs` so rapid track switches never clobber or double-start playback.
- **Mentions, Export Paths, Notifications & Fallbacks**: Updated `message_mentions_me` (`src/backend.rs`) to strip `:device` suffixes and match mapped `lid_to_pn` aliases; switched `open_in_file_manager` (`src/export.rs`) to `.raw_arg()` for paths containing spaces; cleared `pending_read_receipts` on disconnect; capped concurrent Windows toast activation listener threads at `16`; replaced unsafe `current_dir().unwrap()` and `.chars().next().unwrap()` fallbacks; cleaned up deprecated `egui::Id::new` calls and unused imports.

### Performance
- **Idle Snapshot Skipping & Streaming WAV**: Added `snapshot_fingerprint()` in `src/ws_bridge.rs` to skip full JSON snapshot serialization on idle 200 ms ticks; streamed PCM WAV writes via `BufWriter` in `src/recorder.rs`; cleared `_msgKeys` on chat switch in `gui/lib/widgets/conversation_view.dart`.

## [1.0.7] - 2026-11-20

### Fixed
- **Read Receipts & Unread Counts When Window Is Closed/Unfocused**: Stopped `handle_incoming_message` from unconditionally sending `<receipt type="read">` (`client.mark_as_read`) on arrival when the window is hidden in the system tray, minimized, unfocused, or viewing a different chat; ensured incoming messages to the last-selected chat still increment `unread_count` while the window is unfocused/closed; queued unread message IDs in `pending_read_receipts` and flushed read receipts only when the chat is actively viewed in a focused window; made native Win32 visibility/foreground state (`_nativeWindowFocused`) authoritative over Flutter `AppLifecycleState.resumed` when hidden to tray (`SW_HIDE`).

## [1.0.6] - 2026-11-20

### Added
- **Monochrome System Tray Icon (Windows Style)**: Added a `monochrome_tray_icon` preference in **Settings → System & startup → System Tray** (`Monochromatická ikona v oznamovací oblasti (Windows styl)`) that renders a 4×4 supersampled single-color speech-bubble + phone silhouette on a transparent background, automatically adapts to dark (`#FFFFFF`) or light (`#181818`) Windows taskbars (`SystemUsesLightTheme` / `WM_SETTINGCHANGE`), and preserves the unread badge indicator.

## [1.0.5] - 2026-11-19

### Fixed
- **Duplicate Unread Badge Counts**: Removed the duplicate `BotBuilder::on_message` registration in `src/backend.rs` (incoming messages were already dispatched through `Event::Messages(batch)` in `handle_event`), and updated `AppState::add_message` to return whether a message was newly inserted so duplicate deliveries or reaction-only text never increment `unread_count` or trigger duplicate notifications.
- **WhatsApp Stories / Status Filtering**: Ignored incoming WhatsApp Status/Story updates (`status@broadcast`, group status / status mention / notification wrappers, and `ContextInfo.is_group_status`) in both live message handling and history sync so they never create chats, unread badges, notifications, or read receipts, and pruned any already-persisted `status@broadcast` entries on load.

## [1.0.4] - 2026-11-19

### Fixed
- **Windows Runner & Process Handling**: Switched `IsBridgePortOpen()` to a non-blocking socket check with a 100 ms timeout, fixed `HICON` handle leaks in the tray and taskbar overlay updater, null-guarded `WM_FONTCHANGE`, hid console windows (`CREATE_NO_WINDOW`) for `ffmpeg`/`ffprobe`/`reg` subprocesses, ensured COM MTA initialization before capture/playback, and fixed `show_in_folder` paths containing spaces.
- **State, Storage & Notifications**: Merged `unread_count`, `is_archived`, `drafts`, `pinned`, and `ephemeral` from LID to canonical PN in `consolidate_canonical_chats`; fixed `ClearChat`, `DeleteChat`, and `Disconnect` cleanup (`data_dir/messages` + cache clearing); added `play_sound_if_unfocused()` respecting focus and the rate limiter; resolved `SearchScope::CurrentChat` canonical JIDs and local `SearchDateRange::Today` dates; fixed `start_chat` canonicalization/`dirty` marking, `select(null)`, `clean_media` freed-byte accounting, and `export_chat` error reporting.
- **Flutter GUI & Lifecycle**: Ignored `:device` suffixes via `sameJidUser()` in group admin checks, mentions, and participant lists; added `Bridge._disposed` and malformed-frame guards; completed cross-window `jumpToMessage` scrolling when older snapshots arrive; cancelled active timers/recording/poll drafts on chat switch; prevented stale draft wipes when canceling `ScheduleMessageDialog` or `ExportChatDialog`; fixed the 24 px `RenderFlex` overflow in `ScheduleMessageDialog`, `TapGestureRecognizer` leaks in rich text, and async/init disposal safety in video players.

### Performance
- **Backend & Persistence**: Serialized `Store::persist` through `PERSIST_LOCK` with borrowed message snapshots and `spawn_blocking` JSON encoding; avoided idle write locks in the scheduled dispatcher; indexed `add_messages_batch` deduplication; added zero-alloc ASCII link matching; offloaded blocking WebSocket bridge handlers (`clipboard`, `audio`, `recorder`, `export`, `media_stats`, `clean_media`, notifications) off the async loop; cached sticker listings (including empty directories), 5-second media file existence checks, and thumbnail base64 strings; switched snapshots to typed `Serialize` structs.
- **Flutter Rendering**: Eliminated synchronous `existsSync()` and repeated `base64Decode()` calls from bubble/avatar/wallpaper/gallery builds via cached `Msg.thumbBytes` and `cacheWidth`/`errorBuilder`; added `O(1)` lookup maps on `Snapshot`; hoisted `RegExp` patterns; isolated wallpaper doodles in a `RepaintBoundary`; scoped composer updates with `ValueListenableBuilder`; switched `ChatListPanel` to `ListView.builder` with 120 ms search debouncing; deferred `requestMediaStats()` until opening the storage tab.

## [1.0.3] - 2026-11-19

### Fixed
- **Ctrl+V Text Paste**: Replaced `CallbackShortcuts` in the message composer with a `Focus.onKeyEvent` handler that lets `TextField` process normal text paste while still triggering clipboard image paste.
- **Windows COM MTA Stability**: Pinned the Windows COM Multi-Threaded Apartment refcount via `CoIncrementMTAUsage` (`ensure_com_mta`) at startup, before toast notifications, and before WASAPI audio playback so exiting audio threads never unload cached WinRT DLLs (`Windows.Data.Xml.Dom.dll`).
- **Backend Auto-Restart Watchdog**: Added a 3-second watchdog in the Flutter GUI (`ensureBackend`) and dead-process cleanup in `FlutterWindow::EnsureBackendRunning()` to automatically relaunch `warust.exe` if the backend disconnects or exits unexpectedly.
- **Windows Auto-Updater Process Cleanup**: Updated the PowerShell self-updater script to terminate both `warust_gui` and `warust` in the install folder before extracting and replacing files.

## [1.0.2] - 2026-11-17

### Fixed
- **Windows Auto-Updater**: Replaced the `.cmd` batch updater with a UTF-8 BOM PowerShell script (`warust-update.ps1`) and enabled `JOB_OBJECT_LIMIT_BREAKAWAY_OK` / `CREATE_BREAKAWAY_FROM_JOB`, fixing non-ASCII folder paths (e.g. `Stažené soubory`), properly closing and updating `warust_gui.exe` + all runtime assets, and relaunching `warust_gui.exe` instead of headless `warust.exe`.
- **Notification Sound Clicks**: Replaced abrupt note cut-offs with a 48 kHz raised-cosine attack/release envelope (`generate_tone_samples`) and a 50 ms sink drain delay, eliminating audible pops/crackles at the end of notification tones.

## [1.0.1] - 2026-11-17

### Added
- **Customizable Notification Sounds**: Choose between built-in notification sound presets (*Default*, *Chime*, *Pop*, *Ping*, *Bell*, *Silent*) or select a custom audio file from *Settings → Notifications*, complete with a live preview button.
- **Windows Installer**: Added an Inno Setup installer script (`installer/walite.iss`) and now ship `WaLite-v1.0.1-windows-x86_64-setup.exe` alongside the portable ZIP archive.

### Fixed
- **Stale Chat Drafts After Sending**: Fixed a race condition where sending a message within 350 ms of the last keystroke could leave the sent text behind as a chat draft (`_draftTimer` is now cancelled and cleared on submit, and `send_media` clears any active draft as well).

## [1.0.0] - 2026-11-16

First **1.0.0** release under the **WaLite** brand, featuring the Flutter desktop
front end backed by the Rust `whatsapp-rust` engine over a local WebSocket
bridge, deep Windows shell integration, inline video/GIF playback, and full
day-to-day WhatsApp desktop workflows.

### Added
- **Flutter Desktop Front End & WebSocket Bridge (`ws_bridge`)**: Full
  three-column WhatsApp layout (`WaNavRail`, `ChatListPanel`,
  `ConversationView`, `ChatInfoPanel`), command palette (`Ctrl+K`), poll
  creation & voting, scheduled messages, multi-format export (`TXT`/`JSON`/`HTML`),
  voice recording/playback, clipboard image paste (`Ctrl+V`), and CS/EN localization.
- **Single-Process Windows Launcher (`warust_gui.exe`)**: Automatically spawns
  the headless Rust backend (`warust.exe --ui ws`) without a console window,
  binds it to a Windows Job Object (`JOB_OBJECT_LIMIT_KILL_ON_JOB_CLOSE`) to
  prevent orphan processes, and supports `--tray` / `--minimized` startup flags.
- **Interactive Windows Toast Notifications & Badges**: Clicking a message or
  incoming-call toast brings WaLite out of the system tray and opens the target
  chat directly; taskbar (`ITaskbarList3`) and tray icons display live unread
  count badges.
- **Profile Photo & "About" Status Editing**: Edit push name, *About / Status*
  text (`maxLength: 139`), and upload/remove your profile picture (auto center-cropped
  and resized to `640×640` JPEG) from *Settings → Account & profile*, synced on
  connect and via live `UserAboutUpdate` events.
- **Drag & Drop Attachments**: Native Win32 `WM_DROPFILES` support lets users
  drop one or multiple files directly into a conversation with preview and
  caption support.
- **Starred Messages**: Star or unstar messages from the bubble context menu,
  view starred indicators on bubbles, inspect chat-level starred messages in
  `ChatInfoPanel`, or browse all starred messages via the navigation rail.
- **Built-in Video & MP4-GIF Playback**: Powered by `media_kit` (`libmpv`),
  with an in-app `VideoLightboxDialog` and silent looping playback (`PlaylistMode.single`)
  for WhatsApp MP4-GIF messages.
- **Search Match Highlighting & Extended Filters**: Added *Polls*, *With reactions*,
  and *Starred* search filters plus query matching inside polls/contacts and
  case-insensitive text match highlighting after jumping to a search hit.
- **Interactive vCard Contact Cards**: Parsed `ContactMessage` and
  `ContactsArrayMessage` payloads render as contact cards with *Message*
  (`Start chat`) and *Copy number* buttons.
- **Custom Chat Wallpapers**: Added per-app dark background color presets, custom
  wallpaper image selection, and an optional doodle-pattern toggle in *Settings → Appearance*.

### Changed
- Rebranded application UI, Windows runner metadata, system tray tooltips/menus,
  autostart registry entry (`WaLite`), Web manifest, and desktop notification
  AUMID to **WaLite** while preserving existing `%APPDATA%\warust` data.
- Updated autostart integration (`autostart.rs`) to target `warust_gui.exe --tray`.

### Fixed
- Enabled `/utf-8` compilation in `gui/windows/runner/CMakeLists.txt` so MSVC on
  non-English Windows locales renders Czech tray menu strings cleanly instead of
  Windows-1250 mojibake.
- Fixed avatar `FileImage` cache invalidation on avatar changes via `avatar_rev`
  tracking and fixed `Command::StarMessage` / `UnstarMessage` canonical JID
  resolution and state persistence.

## [0.3.5] - 2026-11-15

Messages show up again in long chats, quit means quit, the built-in updater can
download its own package, and the interface speaks English.

### Fixed
- A chat with a long history drew nothing at all after 0.3.4: the visible window
  was computed by subtracting a content-space row offset from a screen-space
  cursor, so scrolling down pushed the window past the end of the history (a 1901
  message chat scrolled to the bottom asked for a start roughly twice the length
  of the whole history and drew zero rows). The window is now computed in one
  coordinate system and its start is clamped to the end of the history.
- "Quit Warust" in the notification area only hid the window: the close-to-tray
  rule cancelled the close request, so the process kept running and never logged
  a shutdown. A tray quit now carries a flag that the rule respects.
- "Download and install" always failed with "the response body is larger than
  request limit: 10485760": the package is 144 241 688 bytes, but the body was
  read into memory through an API capped at 10 MiB. The body now streams straight
  to disk, a partial file is deleted after a failure instead of being left to look
  like a valid package, and an empty response is rejected.

### Added
- English interface: Settings → Appearance → Interface language switches between
  Čeština and English and applies immediately (the notification-area icon follows
  after a restart). Czech strings stay the translation keys, so a missing English
  text falls back to Czech instead of disappearing, and a test fails the build when
  a `tr!` string has no English counterpart or a translation is unused.
- A jump-to-newest-messages button appears above the composer while you are
  reading older history, and hides again once the tail is on screen.

### Changed
- The update dialog and update statuses are translated, and the dialog reports a
  failed download where you can see it instead of closing silently.

## [0.3.4] - 2026-11-15

Scrolls smoothly in long chats: the message panel no longer draws, nor copies, the
whole history every frame.

### Changed
- The message list draws only the messages around the viewport. Heights measured
  while drawing are cached per message, so the rows above and below are replaced by
  blank space of the right height — the scrollbar and "stick to bottom" stay honest.
- The panel takes the history out of the app state for the duration of the frame
  and puts it back, instead of cloning it (a clone of 2000 messages with thumbnails
  cost 1.9 ms per frame).
- Jumping to a message from search or the info panel now computes the scroll offset
  from the row model, because the target may not be drawn yet.

### Fixed
- A 2000-message chat spent 4.67 ms per frame just laying out rows nobody could
  see; it now spends 0.08 ms and the cost no longer grows with history length
  (measured by `bench_conversation_frames`).

## [0.3.3] - 2026-11-14

Saves work on this machine, lighter idle rendering, and a log file to attach to a
bug report.

### Fixed
- Long links and document names in the chat info panel pushed the whole row past
  the panel width and squeezed the conversation next to it. Rows now fit the panel
  and the name is truncated instead of stretched.
- The window asked the compositor for a new frame ten times a second even when
  nothing was happening (typing indicator, jump flash, queue drain). Repaints are
  now driven by actual animation state with a one second fallback, so an idle
  window costs almost nothing.
- Revoking an admin message could panic on `client.lid().unwrap()` when the client
  had no linked-device identity; it now tries the original sender, PN, then LID and
  returns a clear error instead of panicking.
- A failed state save was silently dropped at 26 call sites (`let _ =`), which on a
  full disk means a sent message disappears after a restart with no trace. The
  error is logged now, and so is a failed `current_session.txt` write.

### Added
- `%APPDATA%\warust\warust.log`: the app logs to a file next to the session
  database and rotates at 2 MB to `warust.1.log`, so a window that was never
  attached to a console still leaves evidence behind.
- `warust.exe --test-update`: downloads the latest package and unpacks it with the
  system tar into a temporary folder without installing anything, checks that a
  runnable `warust.exe` came out of it, then cleans up. This tests the installer
  path on a machine that has nothing newer to install.

### Changed
- Message list work per frame is smaller: one arrival-window snapshot per frame
  instead of three map lookups per visible bubble, and only the newest 30 messages
  are tracked for fade-in instead of the whole history.
- `docs/QA-PLAN.md` (verification steps, smoke matrix, bug capture protocol) and
  `docs/BUG-PLAN.md` (findings log, fix and verification protocol) are now part of
  the repository.

## [0.3.2] - 2026-11-14

The built-in updater actually installs the update now.

### Fixed
- "Download and install" did nothing: the update script called `tar` from `PATH`,
  which on Windows resolves to the GNU tar shipped with Git. Tar archives only, no
  zip, so extraction failed silently, the app exited and came back as the old
  version. The script now uses `%SystemRoot%\System32\tar.exe` and falls back to
  PowerShell `Expand-Archive`.
- The package is unpacked into a temporary folder first, so a failed extraction
  leaves the previous version in place instead of a half-written install, and why
  it failed is recorded in `%TEMP%\warust-update.log`.
- The update dialog stays open while downloading, shows progress and reports a
  failed download instead of closing as if nothing happened.

## [0.3.1] - 2026-11-14

Updates arrive on their own from this version on, and the interface finally
moves instead of snapping.

### Added — updates
- Automatic update checks against the GitHub releases API: a background check
  every six hours, a manual "Check for updates" button and an update dialog with
  the release notes.
- Self-update: the app downloads the platform package, replaces its own
  executable through a detached script, and restarts.
- Update preferences: background checking and silent auto-install.

### Added — interface
- Animation pass across the main surfaces. Chat list rows cross-fade on hover and
  selection and grow an accent bar; switching chats fades the whole conversation
  in; messages that arrive fade in with a short stagger; the history scrolls
  smoothly; and the jump-to-message highlight now fades in and back out instead of
  blinking off after two seconds.

### Fixed
- Faded accent colours no longer darken towards black while they lose opacity.
- The message history no longer paints over the composer.

## [0.2.0] - 2026-11-14

A large feature jump since 0.1.2: the whole November 2026 development wave.

### Added — messaging
- Edit sent messages in place.
- Multi-select and forwarding, including forwarding to several chats at once.
- Pinned messages: a banner above the conversation, with 24 h, 7 day and 30 day
  durations, mirrored from server pin updates.
- View-once media: photos and videos open exactly once and are deleted locally
  afterwards; a "view once" toggle while sending.
- Per-chat drafts, preserved across chat switches and restarts.
- Media gallery in the chat info panel, split into photos and videos, documents
  and links.
- Jump to a message from the search results, with a short highlight.

### Added — groups
- Group creation, member management, admin promotion and removal.
- Joining groups by invite link, including groups that require approval.
- Admin-only toggles for posting and for editing group information.
- `@mentions` with member autocomplete, highlighted names in bubbles and a
  "Mention" prefix in desktop notifications.
- Contact sharing as vCard and sticker sending (WebP).

### Added — voice and media
- Voice notes with a waveform, recorded and converted to Opus with the bundled
  ffmpeg.
- Pasting images from the clipboard: Ctrl+V turns a screenshot into an
  attachment.
- Attachment previews, thumbnails and a local media cache.

### Added — UI and controls
- Polls: creation, voting, live tallies and quiz mode.
- Archived chats rendered as their own collapsible section.
- Jump to the next unread chat with Alt+Down.
- Keyboard shortcuts: Ctrl+K chat switcher, Ctrl+F message search, Esc closes the
  topmost window.
- Chat info panel, mute durations and disappearing messages.

### Added — maintenance
- Storage tab with media folder statistics and cleanup of files no message
  references any more.

### Changed
- Application state is split into a core file plus one message file per chat,
  which makes startup and writes considerably cheaper.

## [0.1.2] - 2026-11-13

- Desktop notifications, system tray behaviour and background startup.
- Message scheduling, chat export and global message search.

Earlier versions: see the [Releases page](https://github.com/FoxxoOwO/warust/releases).
