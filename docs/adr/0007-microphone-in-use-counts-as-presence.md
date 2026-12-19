# ADR-0007: Microphone in use counts as presence, whichever app holds it

- **Status:** Accepted
- **Date:** 2026-12-19
- **Deciders:** Vincent Verweij
- **Resolves:** [#148](https://github.com/VincentVerweij/tracey/issues/148), under map [#146](https://github.com/VincentVerweij/tracey/issues/146)
- **Relates to:** [ADR-0005](0005-timeline-shows-presence-not-suspension.md), [ADR-0006](0006-presence-is-recorded-as-heartbeat-extended-spans.md)
- **Vocabulary:** [`GLOSSARY.md` § Microphone in use](../../GLOSSARY.md#microphone-in-use)
- **Research:** [call detection](https://github.com/VincentVerweij/tracey/blob/research/call-detection/docs/research/2026-12-19-call-detection.md) (#147)

## Context

During a Teams call the user gives no keyboard or mouse input. Idle detection, which runs on `GetLastInputInfo`, then paints an `Away` span and raises the idle prompt in the middle of the meeting. Research (#147) found one documented, app-agnostic signal that needs no admin rights: Core Audio capture sessions, each with a state and an owning process. Windows has no API that says "this is a call". A rule has to infer it from audio capture.

## Decision

1. **The rule.** The microphone is in use while at least one audio session on any active capture endpoint is in `AudioSessionStateActive`, and its owning process is neither Tracey nor the system session (PID 0). This includes virtual capture devices. There is no allowlist of call apps, no camera check and no minimum duration.
2. **It ends on the first observation with nothing qualifying.** There is no grace period or hysteresis. A flicker (for example, a device switch) moves the end by about a tick, and idle thresholds are measured in minutes.
3. **The domain term is "microphone in use", not "call".** Dictation, voice recorders and an open voice channel count too. The name says what is observed, so nobody later "fixes" the code to match the word "call".
4. **Muted calls: decided ahead of the check.** It is not documented whether Teams and Meet keep the capture stream running while muted. A manual check decides between two rules that are both agreed now:
   - The capture session stays Active while muted: rule 1 stands unchanged.
   - It drops to Inactive: a process also counts while it holds an *Inactive* capture session **and** an *Active* render session. That is, it is open on the microphone and playing audio.
5. **Accepted false "Active".** A false "Active" costs less than a false "Away" (a standing decision of map #146). Some apps keep a capture session Active for hours: virtual-mic routers (NVIDIA Broadcast, Voicemeeter, Wave Link), OBS, an idle Discord voice channel. For a user who runs one, idle never starts. This is accepted. Instead of a built-in exclusion list, the owning process is logged when microphone use starts and ends, so a wrong "Active" can be diagnosed. A user preference stays deferred until false positives show up.

## Considered options

- **Allowlist of call apps.** Rejected: a browser call shows up only as `chrome.exe`/`msedge.exe`, so a list would include every browser anyway, and it is never complete.
- **Microphone plus camera.** Rejected: no documented API reads camera use, and audio-only calls are common.
- **Minimum duration (e.g. 30 s).** Rejected: someone dictating is at the device, so counting it is correct, and a short burst only moves the idle start a little.
- **Built-in exclusion list or a cap on duration.** Rejected: both are guesses that will never be complete. Logging makes the failure visible instead.
