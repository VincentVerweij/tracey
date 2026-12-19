# How Tracey can detect, on Windows, that a call is active in another app

Research for [#147](https://github.com/VincentVerweij/tracey/issues/147), part of map [#146](https://github.com/VincentVerweij/tracey/issues/146).
Date: 2026-12-19. Research only. No production code was touched.

**Question.** What can an unpackaged Tauri app (Rust, `windows` crate, normal user rights) observe
that reliably means *the user is in a call*, without being tied to one app?

**Source policy.** Microsoft Learn (Win32 reference, Core Audio guides, powercfg reference),
Microsoft Support (privacy pages), and the vendored source of the `windows` crate version this
repo resolves (`windows 0.62.2`, from `~/.cargo/registry`). Local checks were read-only and ran on
the developer machine (Windows 11 Pro 10.0.26300, non-elevated). Claims that could not be traced
to a primary source or a local check are marked **OPEN** and left unanswered.

---

## TL;DR / recommendation

Use **Core Audio capture sessions**: every 1 s, enumerate the audio sessions on every *active
capture endpoint* (`IMMDeviceEnumerator::EnumAudioEndpoints(eCapture, DEVICE_STATE_ACTIVE)` ->
`IMMDevice::Activate::<IAudioSessionManager2>` -> `GetSessionEnumerator`) and treat "a call is
active" as **at least one session in `AudioSessionStateActive` whose process is not Tracey and
not the system session (PID 0)**. It is a documented, supported Win32 API since Windows 7, needs
no elevation, is app-agnostic (Teams classic/new, browsers, Zoom, Discord all capture through
WASAPI), names the process (`IAudioSessionControl2::GetProcessId`), and a full scan measured
~8 ms locally even through PowerShell interop.

Do **not** build on the CapabilityAccessManager registry (undocumented) or power requests (no
non-admin API). The ducking notification is documented but narrower (default communication device
only, communication-category streams only) and harder to wire; keep it as an idea, not a base.

Accept these known gaps (all lean toward false "Active", which the map says is cheaper than false
"Away"): dictation tools and voice recorders count as a call while they capture; an idle Discord
voice channel counts. Whether the session stays Active while **muted in Teams** is the main
**OPEN** question and needs a manual check during a real call.

---

## 1. Candidates

### 1.1 CapabilityAccessManager consent store (registry)

**What it is.** Per-user keys under
`HKCU\Software\Microsoft\Windows\CurrentVersion\CapabilityAccessManager\ConsentStore\microphone`
(and `\webcam`). Packaged apps get a subkey named by package family name; unpackaged apps live
under `\NonPackaged`, one subkey per executable path with `\` replaced by `#`. Each subkey can hold
`LastUsedTimeStart` / `LastUsedTimeStop` (FILETIME, QWORD).

**Is it documented?** No. A Microsoft Learn search finds only Q&A threads and third-party write-ups
for these values; no Win32 or WinRT reference page describes `LastUsedTimeStart`/`Stop` or the
`NonPackaged` layout. The Settings page that surfaces this data is a user-facing view, not an API
([Windows camera, microphone, and privacy](https://support.microsoft.com/windows/privacy/windows-camera-microphone-and-privacy)).
The convention widely reported by third parties is that `LastUsedTimeStop == 0` means "in use now";
**OPEN**: not verified locally (no app was capturing during the check, and the check did not start
a capture to avoid writing new privacy history).

**Is it stable?** Not guaranteed: undocumented layout can change with any Windows build. Microsoft
Learn Q&A threads also report the backing `CapabilityAccessManager.db-wal` growing very large,
which suggests the store is an implementation detail in flux (secondary, Q&A).

**Local check (read-only, this machine).**
- `ConsentStore\microphone` `Value = Allow` (HKCU and HKLM).
- Packaged subkeys include `MSTeams_8wekyb3d8bbwe` (new Teams) with **no** `LastUsed*` values,
  i.e. new Teams has never been seen capturing on this machine; **OPEN** whether new Teams' capture
  is attributed to its package key or to a helper (e.g. a WebView2 process) when it does.
- `NonPackaged` has entries for `chrome.exe`, `firefox.exe`, `Discord.exe` (one key **per Discord
  version folder**, `app-1.0.9210` ... `app-1.0.9257`), `obs64.exe`, games with voice chat
  (`bf6.exe`, `cod.exe`, `WorldOfTanks.exe`), `handy.exe` (dictation), `SpeechUXWiz.exe`. So browsers
  are attributed to the browser binary, not the site; and keys multiply with app updates.

**Desktop-app caveat (primary).** Microsoft says "Desktop apps may not always appear in the list of
apps available on the Camera and Microphone settings pages" and "might still be able to access your
camera or microphone even when these settings are turned off"
([source](https://support.microsoft.com/windows/privacy/windows-camera-microphone-and-privacy)).
So the store is not guaranteed complete for unpackaged apps.

**Cost at 1 s.** Enumerating `NonPackaged` means opening dozens of subkeys (49 here) every tick;
cheap in absolute terms (registry reads), but unbounded growth over time. Could be replaced by
`RegNotifyChangeKeyValue` on the tree to avoid polling.

**Verdict:** rejected as the base. Undocumented, explicitly incomplete for desktop apps, layout may
change.

### 1.2 Core Audio capture sessions (`IAudioSessionManager2`) — recommended

**Documented facts.**
- `IAudioSessionManager2` is obtained with `IMMDevice::Activate(IID_IAudioSessionManager2)`; it can
  "Enumerate sessions on the audio device that was used to get the interface pointer". The calling
  thread "must be initialized for COM". Minimum client: Windows 7 desktop apps
  ([IAudioSessionManager2](https://learn.microsoft.com/en-us/windows/win32/api/audiopolicy/nn-audiopolicy-iaudiosessionmanager2)).
- Sessions are system-wide per endpoint: "The global mix combines all of the sessions from all of
  the applications that share the device"; Sndvol enumerates other apps' sessions the same way
  ([Audio Sessions](https://learn.microsoft.com/en-us/windows/win32/coreaudio/audio-sessions)).
  "An audio session contains either rendering streams or capture streams, but not both", and each
  session belongs to exactly one endpoint, so scanning capture endpoints sees capture only.
- `AudioSessionStateActive`: "At least one of the streams in the session is running."
  `Inactive`: streams exist but none running (after `IAudioClient::Stop`). `Expired`: no streams
  ([AudioSessionState](https://learn.microsoft.com/en-us/windows/win32/api/audiosessiontypes/ne-audiosessiontypes-audiosessionstate)).
- `IAudioSessionControl2::GetProcessId` returns the owning PID; for a cross-process session it
  returns `AUDCLNT_S_NO_SINGLE_PROCESS` and the creator's PID
  ([GetProcessId](https://learn.microsoft.com/en-us/windows/win32/api/audiopolicy/nf-audiopolicy-iaudiosessioncontrol2-getprocessid)).
- `windows 0.62.2` (vendored source) exposes `IAudioSessionManager2::GetSessionEnumerator`,
  `IAudioSessionControl::GetState`, `IAudioSessionControl2::GetProcessId` in
  `windows::Win32::Media::Audio`; features needed: `Win32_Media_Audio` and `Win32_System_Com`
  (for `CoInitializeEx`/`CoCreateInstance`). Neither is enabled in `src-tauri/Cargo.toml` today.

**Local check (read-only).** A PowerShell/C# COM-interop script enumerated all active capture
endpoints and their sessions without elevation:
```
dev=…f4e874a67f5} state=Inactive pid=0     proc=Idle       (system session)
dev=…f4e874a67f5} state=Inactive pid=14700 proc=Wispr Flow (dictation app, holding a stream)
avg ms per full scan (20 runs): 8.17
```
The 8 ms includes re-creating the enumerator and .NET interop each run; a Rust implementation that
keeps the enumerator alive should be cheaper (**OPEN**: not measured in Rust). It also shows that a
dictation app keeps an *Inactive* session open while not dictating, so the `Active` filter matters.

**Coverage.** Any app that captures audio in shared mode goes through WASAPI and gets a session:
classic Teams, new Teams, Zoom, Discord, browsers. For browsers, capture runs in a browser process,
so the PID resolves to `chrome`/`msedge`, not the site (consistent with the registry attribution
above). **OPEN**: not observed live for new Teams or Meet-in-Edge/Chrome on this machine (no call was
running); verify in a real call. **OPEN**: exclusive-mode capture streams are not documented here as
creating visible sessions; call apps use shared mode in practice.

**Muted in the call.** **OPEN.** Session state tracks whether the app's stream is *running*
(`IAudioClient::Start`/`Stop`), not whether audio is non-silent. If Teams mutes by discarding
samples while the stream keeps running, the session stays Active; if it stops the stream, it goes
Inactive. Not documented by Microsoft for Teams; must be checked by hand during a muted Teams call
(and a muted Meet call). Fallback if muted calls drop to Inactive: also scan *render* endpoints for
the same PID (call audio playing) — but that broadens false positives to any media playback.

**Privacy settings / group policy off.** If microphone access is denied, the call app cannot open
a capture stream, so there is nothing to see; Tracey itself needs no microphone permission to
*enumerate* sessions (the scan above ran without capturing). **OPEN**: not verified with "Let
desktop apps access your microphone" turned off (not changed, per the no-settings-change rule).
The failure mode is therefore "no call detected" -> today's input-only idle, which is a safe
degradation.

**False positives.** Any running capture stream: dictation tools (Wispr Flow, handy, Windows voice
typing), voice recorders, OBS recording, game voice chat, an idle Discord voice channel (Discord
keeps capturing for voice activity detection). Mitigations later tickets can choose from:
exclude Tracey's own PID and PID 0; optionally an exclude-list by process name. The map's lean
(false Active is cheaper than false Away) means shipping without an exclude-list is defensible.

**Can it name the app?** Yes: PID -> process image path, the same way
`get_foreground_window_info` in `platform/windows.rs` already does (`OpenProcess` +
`GetModuleFileNameExW`). Browser calls name only the browser.

### 1.3 Power requests held by call apps

Call apps typically hold a display/system-required power request (`PowerSetRequest`). But the only
documented way to *read other processes'* requests is `powercfg /requests`
([powercfg options](https://learn.microsoft.com/en-us/windows-hardware/design/device-experiences/powercfg-command-line-options)),
and locally, non-elevated, it fails:
```
This command requires administrator privileges and must be executed from an elevated command prompt.
```
There is no documented Win32 API to enumerate other processes' power requests. Also noisy: video
players and presentation apps hold the same requests. **Verdict:** rejected.

### 1.4 Ducking notifications (`IAudioVolumeDuckNotification`)

Documented: "The audio system generates ducking events when a communication stream is opened or
closed for rendering or capturing streams"; "The operating system considers the stream opened on a
communication device to be a *communication stream*"
([Using a Communication Device](https://learn.microsoft.com/en-us/windows/win32/coreaudio/using-the-communication-device)).
Register via `IAudioSessionManager2::RegisterDuckNotification(sessionID, client)`; the callback
`OnVolumeDuckNotification(sessionID, countCommunicationSessions)` gives "The number of active
communications sessions"
([OnVolumeDuckNotification](https://learn.microsoft.com/en-us/windows/win32/api/audiopolicy/nf-audiopolicy-iaudiovolumeducknotification-onvolumeducknotification),
[Getting Ducking Events](https://learn.microsoft.com/en-us/windows/win32/coreaudio/getting-ducking-events-from-a-communication-device)).

This is the closest thing to a semantic "a call started" signal, but:
- It fires only for streams on the **default communication device**; a user whose headset is not
  the default communication device gets nothing.
- The documented registration flow is for a *media app* passing its own session instance ID; Tracey
  has no audio stream. **OPEN**: whether a process with no streams can register and receive events.
- It is push-only (COM callback on an MTA thread), which fits the 1 s polling loop worse than a scan.
**Verdict:** not the base; possibly a future precision filter ("call" vs "dictation").

### 1.5 Newer official "mic in use" API

None found. Searches of Microsoft Learn turned up no public API that reports which apps are using
the microphone; `Windows.Security.Authorization.AppCapabilityAccess.AppCapability` reports *access
status* (allowed/denied), not usage. Microsoft Learn Q&A notes that Media Foundation's sensor
activity monitor covers cameras, not microphones (secondary). **Verdict:** nothing to build on.

---

## 2. Comparison

| Criterion | Consent store | Capture sessions | Power requests | Ducking |
|---|---|---|---|---|
| Documented / supported | No | Yes (Win7+) | Only via admin CLI | Yes (Win7+) |
| Normal user rights | Yes | Yes (verified) | **No** (verified) | Yes |
| New Teams (MSIX) | Key exists; **OPEN** | Expected; **OPEN** live | n/a | Default comm device only |
| Classic Teams | Expected | Expected | n/a | Default comm device only |
| Browser calls | Yes, as browser exe (verified) | Yes, as browser PID | n/a | Same limit |
| Holds while muted | **OPEN** | **OPEN** (stream running?) | n/a | **OPEN** |
| Names the app | Exe path / package | PID -> exe | n/a | Session ID -> PID |
| Cost at 1 s | Dozens of key reads | ~8 ms via PS interop | n/a | Push callback |
| Mic access disabled | Nothing recorded | Nothing to see -> input-only | n/a | Nothing to see |
| False positives | Any mic user | Any running capture (dictation, recorder, Discord idle) | Video, slides | Fewer (comm streams only) |

## 3. Open, to verify by hand in a real call

1. Teams (new, MSIX) call, unmuted and **muted**: is a capture session `Active`, and which PID?
2. Google Meet in Edge and in Chrome, unmuted and muted: same.
3. Teams with the headset *not* the default communication device (only matters for ducking).
4. "Let desktop apps access your microphone" off: does the scan still run cleanly (empty result)?
5. Cost of the scan in Rust with a long-lived enumerator, on the 1 s tick.
6. Whether `ConsentStore` `LastUsedTimeStop` is 0 while capturing (only relevant if the registry is
   ever revisited).
