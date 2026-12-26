📻 RadioAndroid PRO
> 📄 **License:** This documentation is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to read, share and reuse with attribution. This repository is documentation only and contains no application source code.
---
> 🌐 **[Project Website & Google Play → tmfgroup.dev/RadioAndroidPro](https://tmfgroup.dev/RadioAndroidPro/)**
--- 

## Get it

| Platform | Where |
|---|---|
| **Android** (phone, tablet, Android Auto) | [![Get it on Google Play](https://img.shields.io/badge/Google_Play-get_it-34A853?style=for-the-badge&logo=googleplay&logoColor=white)](https://play.google.com/store/apps/details?id=com.tmfgroup.radioandroid) |
| **Windows 11** (x64) — RadioA for Windows | [![Get it from the Microsoft Store](https://img.shields.io/badge/Microsoft_Store-get_it-0078D4?style=for-the-badge&logo=microsoft&logoColor=white)](https://apps.microsoft.com/detail/9NJPCB908XPS) |
| **Linux** (amd64, `.deb`) — RadioA for Linux | [![Download from GitHub Releases](https://img.shields.io/badge/GitHub_Releases-download_.deb-2E9E5B?style=for-the-badge&logo=linux&logoColor=white)](https://github.com/toevi/RadioA-Linux/releases/latest) |

The Windows edition is called **RadioA for Windows** in the Microsoft Store, the only place to get it. Its page: <https://tmfgroup.dev/RadioAndroid-Windows/>

The Linux edition is called **RadioA for Linux**, first installed as a `.deb` package from its GitHub Releases, then updated through its own APT repository. Its page: <https://tmfgroup.dev/RadioA-Linux/>

---

**Internet radio player for Android — app written in C# and .NET MAUI, powered by the native LibVLC engine via C# bindings.**

No Kotlin. No Gradle plugins. Pure C# from UI to audio engine integration — the playback engine is LibVLC, a battle-tested open-source media engine, not something written from scratch.

> **PRO** stands for **P**atched, **R**efined & **O**ptimized —
> not a marketing badge, but an honest description of the development process:
> bugs patched, code refined through six months of testing, VLC engine optimized for live network streams.

---

**The UI is five pages. It looks like any other radio app. It is not.**

The interface is intentionally minimal — a remote control, nothing more. That simplicity is deliberate. The engineering that makes it work reliably is anything but simple.

Behind the play button: a native LibVLC audio engine wrapped in C# bindings, running inside an Android foreground service, connected to Android Auto, Bluetooth media session, system notifications, and a multi-surface state synchronization layer — all built in .NET MAUI, a framework that was never designed to go this deep into Android internals. No LiveData. No ViewModel. No Kotlin platform tooling. Every native integration — audio focus, media session, foreground service timing, cellular fallback, native memory safety — implemented from scratch.

This README is not a feature list. It is a technical account of what went wrong and how it was fixed.

---

> *The real work happens in the background services: audio engine management, stream recovery, Android Auto integration, Bluetooth session handling, and state synchronization across the app. Getting all of this to work reliably in C# and .NET MAUI — a non-native layer on top of Android — was significantly harder than the equivalent in Kotlin, where the platform APIs are first-class citizens. MAUI abstracts the platform, which is convenient until you need to go deep into Android internals. Then you're fighting the framework as much as the problem. The result: a single C# codebase that runs on phones, tablets, Android Desktop, Android Auto, Android Automotive OS, Bluetooth devices, and ChromeOS — tested and working on all of them.*

> *Why C# and .NET MAUI? Because MAUI is a cross-platform UI framework — the same codebase can target Android, Windows, and macOS without rewriting the application layer. Kotlin and Gradle are Android-only; there is no migration path from there. With C# and MAUI that argument has now been proven: **the Windows desktop port is done** — the same C# codebase running on Windows 11 with the same LibVLC engine, available now in the Microsoft Store as [RadioA for Windows](https://apps.microsoft.com/detail/9NJPCB908XPS). A macOS port follows the same logic. Linux went a different way: MAUI has no official Linux backend, so the engine stayed and the interface was rewritten in Avalonia.*

> *This app navigates uncharted waters. There are very few examples of .NET MAUI + C# + LibVLC on Android pushed this far — into native audio focus, background services, Android Auto, and deep platform integration. Some things did not work on the first attempt, or the second. The solutions in this README are the result of that process — not a straight line from idea to working code, but a map drawn while sailing.*

---

## Table of Contents

This document covers the app from two angles: what it does, and what it took to make it work. The second part is longer. If you are a developer building anything with LibVLCSharp, .NET MAUI, Android Auto, or Android background audio — the sections below are the part that does not exist in any official documentation.

- Two-layer stream protection (VLC engine + app logic)
- Reconnecting: what it has to survive, and why it exists
- Station list over 10: pagination and Android Auto handling
- **All Platforms: Android, Windows and Linux compared, MAUI vs Avalonia, and which bugs each one had**
- **Why LibVLC and Not ExoPlayer (sound quality, real 10-band EQ, the metadata trade-off, and the HLS defect that forced a second engine)**
- Stream Stability: The Hard Problem
- Technical Deep Dives (VLC deadlocks, native memory, Android foreground service, Android Auto integration)
- Station Edit, Add, Delete — Service Must Be Stopped First
- AudioFocus and UI/Service State Synchronization
- Favorites — Multi-Surface State Synchronization
- Android Auto + Favorites — Synchronization Problem and Solution
- Reconstructor PLS — merging playlists, CollectionView reorder, and the Switch echo trap
- VLC Equalizer in .NET MAUI (LibVLCSharp)
- AAOS Album Art: Bitmap vs URI (porting from AA/BT to Automotive)
- **Google Play AAOS Distribution: Why the APK works but the store rejects it**
- **Android Automotive OS — Why the Port Was Abandoned (Automotive Content Policy)**
- LibVLCSharp Memory Safety Checklist (what breaks it, which symptom points where)
- **Blocking libvlc calls off the main thread (ANR)**
- **HLS Packet-Loss Freeze — when Stop never returns**
- **Bluetooth AVRCP Metadata — blank display on older head units**
- **System Font-Scale ANR**
- **How the App Is Driven — one control model for phone, car head unit, Android Auto and Bluetooth (why gestures, why the window can close while the radio plays)**
- **Field Notes — Traps That Cost Days (16 platform traps: HLS `abort()`, R8 vs JNI, a poisoned `obj`, a missing ABI, wake locks, `BECOMING_NOISY`, `launchIntent`, Android Auto position, voice search, fonts missing from an AAB, theme fan-out crash, Play's DEX obfuscation)**
- System Architecture & Protection Layers
- AndroidManifest.xml — Permissions Overview
- **Android 8–12 Compatibility: Notifications, Storage, Directory Access**
- Key Dependencies
- **Pictures and Playlists — logos, covers, PLS and JSON (block diagrams)**
- **Background Skins — Architecture Guide (gradient and dot pattern)**
- **VU Meter — Architecture Guide (a simulation on a timer + IDrawable modes)**
- **What Changed After 6.6.7**
- Development Environment
- License & Author

---

### This is not Spotify, YouTube or RadioTunes

Services like Spotify, YouTube, or RadioTunes are stable because they own and control the entire stack — the server infrastructure, the streaming protocol, the content delivery network, and the client app. Every component is designed to work with every other component. If something breaks, they fix both ends. Reliability is engineered into a closed system.

RadioAndroid is only the client. It has no control over the server side. It must handle hundreds of different radio servers, streaming protocols (HTTP, HLS, AAC, MP3, Ogg, DASH, ICY, and more), server configurations, and network conditions — none of which were designed with this client in mind. Every station is a different unknown. The server can drop the connection without warning, send malformed headers, change bitrate mid-stream, or simply go offline. The client has to survive all of it gracefully.

That is the real technical challenge — and the reason stream stability required the depth of work documented in this README. Every reconnect loop, every watchdog timer, every threading workaround, every native memory guard exists because there is no cooperative server on the other end. Just an unknown stream, an unknown protocol, and a client that has to stay alive regardless.

### Supported platforms

| Platform | Notes |
|---|---|
| 📱 Android phones & tablets | Android 8 and newer (API 26+), `targetSdk` 36; the test matrix runs Android 8, 9, 10, 11, 12, 16 and 17 |
| 📺 TV | Not an Android TV app: there is no TV launcher entry. A TV works as a sound output through Chromecast, the way a Bluetooth speaker does; it plays the sound and shows the logo, station, song and cover, and the phone stays the player |
| 🖥 Android Desktop | Supported — large-screen layout scales correctly |
| 🪟 Windows 11 only (x64) | **Port done** — same C# / .NET MAUI codebase with the LibVLC engine: 10-band equalizer, ICY metadata, cover art, skins, sleep timer and a real VU meter that measures the sound the app plays. Windows 10 is not supported. The Android car and phone layer (Android Auto, Bluetooth media session, cellular fallback) does not apply on the desktop. **In the Microsoft Store as RadioA for Windows** — [get it](https://apps.microsoft.com/detail/9NJPCB908XPS) · [Windows page](https://tmfgroup.dev/RadioAndroid-Windows/). |
| 🐧 Linux (amd64, `.deb`) | **Released** — the same playback engine with its own desktop interface (Avalonia) and LibVLC from the system repositories: 10-band equalizer, ICY metadata, cover art, skins, sleep timer and a real VU meter that measures the sound the app plays. Tested on Linux Mint 22.3. The Android car and phone layer does not apply on the desktop. **RadioA for Linux** — [download](https://github.com/toevi/RadioA-Linux/releases/latest) · [Linux page](https://tmfgroup.dev/RadioA-Linux/). |
| 🚗 Android Auto | Tested and passed Google Play AA review |
| 🚙 Android Automotive OS | Port abandoned — technical implementation complete but incompatible with Google Play Automotive Android content policy (see section below) |
| 🎵 Bluetooth devices | Headphones, speakers, car head units, steering wheel controls, HiFi receivers — any BT device that uses Android media session. A Hi-Fi amplifier with built-in Bluetooth controls the app the same way as headphones or the steering-wheel buttons in a car, so its **remote control** does next / previous station and play / stop. Wear OS watches not supported. |

---

> **Note:** The app works fully and without any restrictions on native Android tablets (including factory-installed in-car units), Android Auto, Bluetooth car/head units, and Android Automotive OS in mobile mode (installed on a tablet or emulator). Full station management — add, edit, delete — works in all of these configurations. However, after complete AAOS adaptation, the app was rejected on Google Play for that platform: AAOS policy prohibits station management (adding stations) on the car screen, even though the feature works correctly outside the store's restrictions. This limitation does not affect Android Auto, Bluetooth, or native Android tablets.

---


## 🌍 All Platforms — Android, Windows, Linux

One project, three apps. Windows started from the Android code in September 2026. Linux took the Windows
playback engine unchanged and got its own interface. The sections after this one tell the Android story; this
one shows where the platforms differ, and which bugs each of them had.

### Technology

| Area | Android | Windows | Linux |
|---|---|---|---|
| App name | RadioAndroid | RadioA for Windows | RadioA for Linux |
| Distribution | Google Play (AAB) | Microsoft Store (MSIX) | GitHub Releases (signed `.deb`), then its APT repository |
| Systems | Android 8+ | Windows 11 x64 only | amd64; tested on Linux Mint 22.3 only |
| UI | .NET MAUI, XAML | .NET MAUI (WinUI 3), XAML shared with Android | Avalonia 12, views written from scratch |
| Engine | LibVLC + ExoPlayer for HLS | LibVLC only | LibVLC only |
| Where libvlc comes from | `VideoLAN.LibVLC.Android` 3.7.0-beta | `VideoLAN.LibVLC.Windows` 3.0.23.1, trimmed plugins | **the system's** `libvlc5`, version depends on the distribution |
| Controls | MediaSession, Android Auto, Bluetooth AVRCP, notification | SMTC, notification area | MPRIS 2, system tray |
| Running in the background | foreground service | process with its window hidden in the notification area | same, if the desktop has a tray |
| One instance | the system | single-instance guard | a name on the D-Bus |
| Network awareness | ConnectivityManager, mobile data fallback | MAUI Connectivity | netlink |
| VU meter | simulation | measured, WASAPI loopback | measured, PulseAudio (`pactl` + `parec`) |
| User files | `Download/RadioAndroid` | `Documents\RadioA` | `~/Documents/RadioA` |
| App data | app's private folder | `%LOCALAPPDATA%` | XDG folders |

PLS playlists and equalizer presets use the same file format on all three.

### MAUI vs Avalonia: what had to be replaced on Linux

MAUI has no official Linux backend, so the UI moved to Avalonia. The engine stayed a copy of the Windows one, so
fixes can still be carried over as a diff.

| MAUI (Android, Windows) | Avalonia (Linux) | What to watch for |
|---|---|---|
| `MainThread` | `Dispatcher.UIThread` | Avalonia throws on a state change from another thread; MAUI tolerated it |
| `Microsoft.Maui.Graphics` | a small compatibility layer | VU drawing code carried over 1:1 |
| `FileSystem.*Directory` | XDG paths | |
| `Connectivity` | netlink | a working interface does not mean there is internet |
| `DisplayAlertAsync` | own dialogs | |
| Share sheet | open the PLS folder | Linux has no share sheet |
| `DragGestureRecognizer` | own drag handling | the list takes the pointer, only after 8 px of movement |

### What each app does differently

| Feature | Android | Windows | Linux |
|---|---|---|---|
| Android Auto, Bluetooth AVRCP | ✅ | ➖ | ➖ |
| Equalizer on/off and favourite star in Android Auto | from Android 13 | ➖ | ➖ |
| HLS through ExoPlayer | ✅ | ➖ libvlc | ➖ libvlc |
| Mobile data fallback | ✅ | ➖ | ➖ |
| Real VU measurement | ❌ simulation | ✅ | ✅ needs `pulseaudio-utils` |
| Sharing a playlist | share sheet | share sheet | open the folder |
| Reconstructor PLS: reordering | drag | drag | up / down keys |
| Starting with the system, tray | ➖ | ✅ | ✅ |
| Self-signed certificate, per station | ❌ use the `http` address | ✅ | ✅ |

### Bugs across the platforms

✅ fixed · ➖ does not apply · ❔ not checked.

**Fixed on all three**

| Problem | Android | Windows | Linux |
|---|---|---|---|
| Station editor: "Overwrite?" about the station itself; renaming onto another left a duplicate | ✅ | ✅ | ✅ |
| A truncated station file wiped the list | ✅ | ✅ | ✅ |
| No network: five attempts gone in five seconds | ✅ | ✅ | ✅ |
| Switching station with no network resumed the old one | ✅ | ✅ | ✅ |
| A `.pls` / `.m3u` link retried forever | ✅ | ✅ | ✅ |
| Retries ending in silence, with no message | ✅ | ✅ | ✅ |
| Cover downloads with no size limit | ✅ | ✅ | ✅ |
| `Stop()` on a stalled stream blocking every later command | ✅ | ✅ | ✅ |
| Calling libvlc from its own event handler; Play→Stop→Play order | ✅ | ✅ | ✅ |
| Reordering a filtered list lost stations | ✅ blocked | ✅ blocked | ✅ blocked |

**Different per platform**

| Problem | Android | Windows | Linux |
|---|---|---|---|
| HLS: a damaged playlist ends the process | ✅ played by ExoPlayer | ✅ not in this build | depends on the system's libvlc |
| Short network blip restarting the stream | ✅ | ❔ | ❔ |

**Looks shared, but belongs to one platform**

| Problem | Android | Windows | Linux | Why |
|---|---|---|---|---|
| SIGSEGV on every stream error | ➖ dialogs not registered | ➖ | ✅ | the LibVLCSharp declaration fits the Windows ABI, not SysV |
| Notification tone on every title change | ✅ | ➖ | ❔ | Android notification channel |
| Whole activity leaked on Back | ✅ | ➖ | ❔ | Android window lifecycle |
| A second copy running at once | ➖ | ✅ | ✅ | on Linux it took over the D-Bus name |
| `DllNotFoundException` on a clean system | ➖ | ➖ | ✅ | `libvlc.so` ships only in `libvlc-dev` |

---

## 🔊 Why LibVLC and Not ExoPlayer

The obvious choice for an Android audio app is **ExoPlayer** (Media3). It is Google's own player, it is written for Android, and its Android Auto / MediaSession / metadata integration is first-class and well-documented. Choosing it would have made most of this README unnecessary — no native-thread deadlocks, no SIGSEGV cleanup rules, no `vlc_join` ANRs. So why fight LibVLC instead?

**Two reasons, and both are deliberate trade-offs — harder to build, better to listen to.**

### 1. Sound quality and a real 10-band equalizer

This is the whole point of the app. LibVLC decodes and renders audio through the same battle-tested engine that powers desktop VLC, and — crucially — it exposes a **true 10-band parametric equalizer** that operates on the decoded audio signal itself. The bands do what they say: real gain applied at real frequencies, the same DSP a desktop media player uses.

ExoPlayer's built-in options are, by comparison, a **cosmetic "sound enhancer"** — presets and loudness tricks layered on top, not genuine per-band control of the signal. On paper both "have an equalizer." In the ear they are not the same thing. On good headphones or a real car system the difference is **audible and tangible** — which is exactly the audience this app is built for.

Everything hard in this README — Android Auto, Bluetooth, MediaSession, foreground-service timing, native memory safety — is the price paid for that engine. It is a price worth paying, because the payoff is the one thing a radio app is actually *for*: how it sounds.

### 2. VLC treats metadata as an afterthought — so the app builds its own

Here the trade-off runs the other way, and it is the hidden cost nobody warns you about.

ExoPlayer treats stream metadata as a **first-class feature**: ICY titles, timed metadata, artist/title parsing arrive through a clean, documented API. LibVLC treats metadata as a **side dish**. It is built to *play* the stream; pulling artist, title, and cover art out of it is best-effort and inconsistent. For some streams VLC surfaces the ICY title cleanly; for many others it exposes nothing usable at all, or exposes it late, or changes it without notifying reliably.

That gap had to be filled by hand, with **two cooperating subsystems**:

- **A layer that normalizes what LibVLC *does* give us** — reconciling VLC's inconsistent metadata events into a single, stable "now playing" state the UI, notification, Android Auto, and Bluetooth session can all trust, without the flicker and stale-value problems VLC's raw events produce.
- **A second, independent layer that extracts metadata VLC cannot** — reaching into the stream directly to recover the station/track information LibVLC leaves on the table, and (for the cover-art feature) resolving artwork separately rather than depending on the engine to provide it.

This is the inverse of the ExoPlayer world: there, playback is hard-won and metadata is free; here, **the sound is world-class and the metadata is the part you have to engineer yourself.** The metadata deep-dives later in this document (`§7 AAOS Album Art`, and the AVRCP metadata section) are downstream of exactly this decision.

> **The summary:** ExoPlayer would have been easier everywhere except the two things that matter most for *this* app — the quality of the sound and the fidelity of the equalizer. LibVLC wins those decisively. The cost is that platform integration and metadata both had to be built from scratch. That cost is what the rest of this README documents.

### 3. The one thing that broke the trade-off: libvlc aborts the process on HLS

Everything above still holds — **except for `.m3u8` streams**, where libvlc turned out to have a defect the app cannot defend against at all.

**The symptom (reported from the car, only ever on HLS stations):** the app "closes itself". No dialog, no crash report, nothing in the app's own log. Android Auto and Bluetooth keep playing, but the UI is gone; reopening the app brings it back as if nothing happened.

**The cause, captured on an emulator** (a test proxy reproducing a cellular packet-loss stall against a real HLS station):

```
signal 6 (SIGABRT), code -1 (SI_QUEUE)
Abort message: '../../modules/demux/adaptive/playlist/SegmentList.cpp:133:
   virtual void adaptive::playlist::SegmentList::updateWith(
       AbstractMultipleSegmentBaseType *, bool): assertion "duration" failed'
backtrace: libvlc.so   (modules/demux/adaptive — the HLS module)
```

A malformed or truncated HLS playlist update — precisely what a tower handover produces — makes libvlc's adaptive demuxer hit an `assert()` and call **`abort()`**, which kills the whole process. Android then restarts the sticky foreground service without the Activity, which is exactly why the car keeps playing while the UI disappears.

**Why the app cannot fix this:**

| | |
|---|---|
| **Catch it?** | No. `abort()` in native code is not an exception — no C# handler, no watchdog can intercept it. The process simply ceases to exist. |
| **Change libvlc version?** | No. The assertion string is compiled into **both** shipped binaries (3.6.5 and 3.7.0-beta) — VideoLAN ships libvlc with assertions **enabled**, so network data can kill the process. It is data-dependent, not version-dependent. |
| **Move to libvlc 4?** | No. The same `assert(duration)` is still present in VLC's `master` branch. |
| **Stay on 3.7.0-beta?** | Yes — it is the only build with **16 KB ELF page alignment**, which Google Play requires (3.6.5 is 4 KB). |

### The hybrid engine

**Why the app has two audio engines at all.** The *libvlc aborts the process on HLS* section above documents the defect that forced this: on HLS (`.m3u8`) streams, a malformed playlist update — exactly what a cell-tower handover produces — trips an `assert()` inside libvlc's adaptive demuxer and calls `abort()`. That is a SIGABRT: it kills the entire process. It cannot be caught from C#, it is present in every shipped libvlc build including VLC 4's `master`, and it is data-dependent rather than version-dependent. There is no workaround inside libvlc. A second engine was not a preference — it was the only remaining option.

**The split.** URLs containing `.m3u8` play through **ExoPlayer (Media3)**. Everything else — the overwhelming majority of stations, all ICY/Shoutcast/Icecast streams — stays on **libvlc**, unchanged. ExoPlayer was chosen for the HLS half specifically because its HTTP layer has a **socket read timeout** (a dead socket surfaces as a load error and its own retry policy recovers, instead of the stream wedging silently with the kernel retransmitting forever) and because nothing in it can abort the process.

Both engines feed the same app: the same media session, the same notification, the same Android Auto queue, the same metadata and cover-art pipeline, the same reconnect logic. The engine boundary is invisible from the outside. Only one engine ever holds the audio output at a time — leaving an HLS station parks ExoPlayer and hands the output back to libvlc, and vice versa.

---

## 🛡 Stream Stability — The Hard Problem

**This is where RadioAndroid differs from most hobby radio apps.**

The app is designed to work in a car. In a car, losing network connection is not an edge case — it is routine. Tunnels, dead zones, hand-off between cell towers, switching from Wi-Fi to LTE when leaving home, brief GPS-triggered data bursts that starve the audio buffer. A radio app that can't survive these is useless as a car app. Handling disconnects gracefully is not a bonus feature — it is the baseline requirement.

Internet radio streaming on Android is deceptively simple — until it isn't. Most apps play fine for a few minutes, then silently die when the network hiccups, the server drops the connection, or the phone switches from Wi-Fi to mobile data. The stream just… stops. No error, no recovery, no sound.

### Why this happens

LibVLC is a powerful audio engine, but out of the box it treats every URL like a local file. No network buffering, no auto-reconnect, no tolerance for clock drift on live streams. The first micro-interruption in the network = stream lost.

On top of that, VLC fires its events (Stopped, EndReached, Error) on **native threads**. Calling VLC methods (Stop, Play) from inside those callbacks causes **native mutex deadlocks** — the audio engine freezes permanently with no way to recover except killing the process.

These are not theoretical problems. They are behind the usual complaints about radio apps: "the stream stops after a few minutes", "the app freezes at random".

### What RadioAndroid does about it

Protection has two layers. The engine is set up for live streams instead of local files, and above it the app has its own recovery for everything the engine cannot repair alone.

```
        ┌────────────────────────────────────────────┐
        │ engine: small gaps, handled inside         │
        └─────────────────────┬──────────────────────┘
                              │ not enough
                              ▼
        ┌────────────────────────────────────────────┐
        │ app: lost network, silent engine, dead     │
        │ stream, Wi-Fi without internet             │
        └──────────┬──────────────────────┬──────────┘
                   ▼                      ▼
          radio plays again      clear message, on the
          without a tap          phone and in the car
```

This part of the app was designed here and tuned on real roads for months, so the README says what it is for, not how it is built:

| Part | Why it exists |
|---|---|
| Reconnecting | In a car a lost network is routine, and nobody should reach for the phone |
| Watchdog | An engine can say "playing" while nothing is heard |
| Mobile data fallback | The router is there, its internet is not |
| Engine reset | Some failures inside the engine cannot be repaired from outside |

Two conclusions that apply to any radio app:

- **A bigger buffer is not better protection.** Our first versions used large buffers to hide the lack of recovery. They only made stations start later.
- **HLS and ICY / Shoutcast fail in different ways.** One set of settings for both is wrong for one of them.

If everything fails, playback stops cleanly with a status message. Press Play to try again.

### User Stop = Stop

When you press Stop or Pause, the app **stays stopped**. Network changes (switching Wi-Fi, entering home) will not trigger unwanted auto-play. The reconnect system is only active while the app is actually trying to play.

> Since version 6.9 a play or stop from the car, a lost audio route and a pause while connecting also end the reconnecting for good.

### Swiping the app away does not stop the radio — by design

Removing RadioAndroid from the recent-apps list closes the screen, not the radio. Playback runs in a foreground service, the way most music and podcast players on Android work, so the radio keeps playing in the car, with the screen locked or with the phone in a pocket.

**To end playback:** press **Stop** in the app, or Stop on the head unit / in Android Auto. The notification and the lock-screen card pause it.

A setting that would make a swipe stop playback was considered and rejected:
- an accidental swipe while driving would cut the radio, in exactly the situation the app is built for;
- off by default, it would never reach the people who expect a swipe to close the app, and anyone who finds it already knows the Stop button;
- it would change the service's lifecycle, the area where the hardest crashes of this project once lived, for a gain that one sentence of explanation gives for free.

> *This is a project, not a finished product. Bugs are fixed continuously as they surface — driven by a growing number of users, devices, and platforms. Every new device, every new Android version, every new head unit is a potential new edge case. That is the nature of a universal client running on hardware it has never seen before.*

---

## 🔧 Technical Deep Dives

Building a radio app sounds straightforward. Play a URL. Show a title. Stop when asked.

It is not straightforward. Not on Android, not with LibVLC, not in .NET MAUI, and not when the app needs to survive real-world conditions: network drops, phone calls, Bluetooth reconnects, Android Auto on a car head unit, and a native audio engine that deadlocks permanently if you call it from the wrong thread.

This section documents the problems that had no answer in any official documentation — only in crash logs, native debugger sessions, and LibVLC C source code. Each section is a problem that was hit in production, diagnosed, and fixed.

If you are building a radio or audio app with this stack and hitting walls, this is for you.

---

### 1. LibVLC Native Thread Deadlock

**The symptom**

The app freezes completely. No crash, no exception, no log output. The audio engine hangs permanently and the only recovery is killing the process. This happens seemingly at random — often after a network event, a stream error, or a station switch.

**The root cause**

VLC fires its playback events (`EndReached`, `Stopped`, `EncounteredError`, `Playing`) on **native C threads** — not on the managed .NET thread pool, not on the Android main thread. These are raw pthreads inside the VLC engine.

The VLC native engine holds internal mutexes while dispatching these events. If you call **any** VLC method (including `Stop()`, `Play()`, `Media = null`) from inside an event handler, VLC tries to acquire the same mutexes that are already held by the event dispatch. Classic deadlock. The audio thread waits forever. The engine is frozen.

This is mentioned in one sentence in the LibVLCSharp docs. There are no examples showing the correct pattern for a production app.

**What helped**

Leave the callback first, act later. The event handler should only pass the information on; everything that touches the player happens elsewhere, after the callback has returned. Moving the work to the UI thread is not a substitute: it can still meet the engine in the middle of the event.

The usual examples stop or restart the player right inside the handler. That works in a demo where a person clicks buttons, and freezes in production, where the network decides when events arrive.

**The wrong pattern — do not do this**

```csharp
_mediaPlayer.EndReached += (sender, e) =>
{
    // ❌ DEADLOCK — this runs on a native VLC thread
    // VLC holds internal mutexes while firing this event
    _mediaPlayer.Stop();       // tries to acquire the same mutexes → freeze
    _mediaPlayer.Media = null; // same problem
    StartReconnect();          // if this calls Play() → freeze
};
```

**The correct pattern**

```csharp
_mediaPlayer.EndReached += (sender, e) =>
{
    // ✅ Get off the native thread immediately — no VLC calls here
    Task.Run(() => HandleEndReached());
};

_mediaPlayer.EncounteredError += (sender, e) =>
{
    Task.Run(() => HandleError());
};

_mediaPlayer.Stopped += (sender, e) =>
{
    Task.Run(() => HandleStopped());
};

private void HandleEndReached()
{
    // ✅ Now on thread pool — safe to call VLC methods
    _mediaPlayer.Stop();
    _mediaPlayer.Media = null;
    StartReconnect();
}
```

---

### 2. SIGSEGV from LibVLCSharp Native Memory

**The symptom**

The app crashes with `SIGSEGV` (signal 11) — a native segmentation fault. It appears in the crash log as a crash inside native LibVLC code, not in your C# code. The stack trace points to VLC internals. It is intermittent and difficult to reproduce consistently. It often happens during station switches, rapid play/stop sequences, or when the app is backgrounded.

**The root cause**

LibVLCSharp wraps native C objects (`libvlc_media_t`, `libvlc_media_player_t`) behind C# handles. The critical point: **when you set `MediaPlayer.Media = null`, the native memory for the previous `Media` object is freed immediately**.

But "freed" at the native level does not mean "freed" at the C# level. Any C# code still holding a reference to the old `Media` — event handlers, background polling loops, metadata readers — now holds a pointer to freed native memory. The next access is a use-after-free crash at the C level, which surfaces as SIGSEGV.

This is the native/managed boundary problem. The GC manages C# objects, but it has no visibility into native memory. Native memory is freed when LibVLC decides to free it, not when the GC collects the C# wrapper.

**What helped**

Discipline about what may still use a stream when the player lets go of it, in every path and not only in the obvious one. A null check does not help: the C# object can look healthy while the memory behind it is already gone.

A second lesson came with it: a "stopped" event from the previous station can arrive after the next one has started. An app that believes it shows the wrong state.

**The crash scenario**

```csharp
// Background metadata polling — runs every 2 seconds
private async Task PollMetadataAsync()
{
    while (true)
    {
        await Task.Delay(2000);
        // ❌ If Media was set to null between the delay and this line,
        // native memory is already freed → SIGSEGV
        var title = _mediaPlayer.Media?.Meta(MetadataType.Title);
    }
}

// Meanwhile, on station switch:
private void SwitchStation(string url)
{
    _mediaPlayer.Stop();
    _mediaPlayer.Media = null; // ← native memory freed here
    _mediaPlayer.Media = new Media(_libVlc, new Uri(url));
    _mediaPlayer.Play();
}
```

**The correct pattern**

```csharp
private CancellationTokenSource _metadataCts;
private volatile bool _mediaReleasing = false;

private async Task PollMetadataAsync(CancellationToken ct)
{
    while (!ct.IsCancellationRequested)
    {
        await Task.Delay(2000, ct);

        // ✅ Check guard before touching native objects
        if (_mediaReleasing) break;

        try
        {
            var title = _mediaPlayer.Media?.Meta(MetadataType.Title);
            UpdateUI(title);
        }
        catch (Exception)
        {
            // Native boundary — exceptions here can indicate freed memory
            break;
        }
    }
}

private void SwitchStation(string url)
{
    // ✅ Step 1: Signal all consumers to stop
    _mediaReleasing = true;

    // ✅ Step 2: Cancel and wait for polling to stop
    _metadataCts?.Cancel();
    _metadataCts?.Dispose();

    // ✅ Step 3: Give background tasks a moment to exit
    // Thread.Sleep(50) is intentional here — not a hack.
    // LibVLC has a known internal micro-freeze during media teardown on the native side.
    // Without this pause, the cancellation token is set but the polling loop hasn't had
    // a chance to observe it and exit before native memory is freed below.
    // 50ms is the minimum reliable window; removing it reintroduces SIGSEGV crashes.
    Thread.Sleep(50);

    // ✅ Step 4: Now safe to free native memory
    _mediaPlayer.Stop();
    var oldMedia = _mediaPlayer.Media;
    _mediaPlayer.Media = null;
    oldMedia?.Dispose();

    // ✅ Step 5: Reset guard and start new media
    _mediaReleasing = false;
    _metadataCts = new CancellationTokenSource();

    var newMedia = new Media(_libVlc, new Uri(url));
    newMedia.AddOption(":network-caching=5000");
    newMedia.AddOption(":live-caching=5000");
    newMedia.AddOption(":http-reconnect");
    _mediaPlayer.Media = newMedia;

    _ = PollMetadataAsync(_metadataCts.Token);
    _mediaPlayer.Play();
}
```

---

### 3. Foreground Service Crash on Android 12 / 12.1 (API 31–32)

**The symptom**

The app crashes on Android 12 and 12.1 devices specifically. The crash is a `ForegroundServiceDidNotStartInTimeException` or a `RemoteServiceException`. It happens when switching stations, not just on initial start. On Android 13+ (API 33+) the same code works fine. On Android 11 and below it also works fine.

**The root cause**

Android 12 introduced a strict rule: after calling `startForegroundService()`, the service must call `startForeground()` **within 5 seconds**, or the system kills it with an ANR-style crash.

This rule is well documented. What is not documented: **it applies to every intent delivered to the service**, not just the initial start. When you switch stations, you typically send a new intent to the running service with the new URL. The service receives this intent via `OnStartCommand()`. On Android 12, the 5-second clock restarts on every such intent. If your `OnStartCommand()` does any async work before calling `startForeground()` again, you hit the timeout.

Additionally, `API 31–32` has a broken interaction with `StopForeground()`. Calling `StopForeground(true)` on API 31–32 in certain sequences can cause `IllegalArgumentException`. Hiding the notification needs its own path on those versions.

**What helped**

Show the notification first, at once, on **every** command the service receives, and do the real work afterwards. The rule is easy to follow at the first start and easy to forget at a station change.

**The crash sequence on API 31–32**

```csharp
// ❌ This works on API 33+, crashes on API 31-32
[return: GeneratedEnum]
public override StartCommandResult OnStartCommand(Intent intent, StartCommandFlags flags, int startId)
{
    var url = intent.GetStringExtra("station_url");

    // Some async prep work here...
    Task.Run(async () =>
    {
        await PrepareMediaAsync(url); // ← async gap here
        StartForeground(NotificationId, BuildNotification()); // ← too late on API 31-32
        _mediaPlayer.Play();
    });

    return StartCommandResult.Sticky;
}
```

**The correct pattern for API 31–32**

```csharp
[return: GeneratedEnum]
public override StartCommandResult OnStartCommand(Intent intent, StartCommandFlags flags, int startId)
{
    // ✅ Call StartForeground immediately — before any async work
    StartForeground(NotificationId, BuildNotification());

    var action = intent?.Action;
    var url = intent?.GetStringExtra("station_url");

    Task.Run(async () =>
    {
        switch (action)
        {
            case "ACTION_PLAY":
                await StartPlaybackAsync(url);
                break;
            case "ACTION_STOP":
                StopPlayback();
                StopForegroundCompat(); // ← compatibility shim
                break;
        }
        UpdateNotification();
    });

    return StartCommandResult.Sticky;
}

private void StopForegroundCompat()
{
    if (Build.VERSION.SdkInt >= BuildVersionCodes.N)
    {
        if (Build.VERSION.SdkInt >= BuildVersionCodes.S &&
            Build.VERSION.SdkInt <= (BuildVersionCodes)32)
        {
            StopForeground(true); // bool overload still works on 31-32
        }
        else
        {
            StopForeground(StopForegroundFlags.Remove);
        }
    }
    else
    {
        StopForeground(true);
    }
}
```

> **Testing tip:** use an API 31 or 32 image. Newer versions do not show this fault.

---

### 3.1. Station Edit, Add, Delete — Service Must Be Stopped First

> **Note:** This is a constraint specific to this application's architecture, discovered through real-device testing. It is not documented anywhere in MAUI or LibVLCSharp guides because it emerges from the combination of a live VLC stream, an Android foreground service holding a native media player instance in memory, and a flat JSON file used as the station store.

**Why JSON, not a database**

The station list is stored as a plain JSON file — one file, no schema, no migrations, no extra libraries. This was a deliberate design choice: the file is small, human-readable, directly editable, and trivially serialized with the built-in .NET JSON APIs. There is no SQLite dependency, no ORM, no database engine to initialize or version. For a list of internet radio URLs, a database would add complexity without adding value. The trade-off is that the file is read once at startup — it is not watched for changes at runtime. That constraint is what makes the rule below necessary.

**The symptom**

If you add, edit, or delete a station while the service is running and a stream is playing, the change is written to the station file — but the service is unaware of it. The service holds its own in-memory copy of the URL it received when playback started. That URL is also held inside the native LibVLC media player instance.

The most visible case: deleting a station that is currently playing. After deletion the station no longer exists in the list or on disk, but VLC continues playing it from the URL it already has in memory. The stream does not stop. The station is gone from the UI but still audible. This was verified on a real device — the deleted station kept playing until the service was manually stopped.

**Why this happens**

The background service is a separate component with its own life. It keeps what it received when playback started and does not watch the file.

**The rule**

Station data is changed only when nothing plays it. The edit screens ask the user to stop first. Changing a running native engine underneath would amount to a stop and a start anyway.

---

### 4. MediaBrowserServiceCompat and Android Auto

**The symptom**

The app passes AA certification on paper but behaves unexpectedly on head units: station list is cut off at 10 items, navigation wraps around unexpectedly, metadata updates lag, or the media session stops responding to hardware controls after a period of inactivity.

**The root cause (multiple issues)**

Android Auto requires a working `MediaBrowserServiceCompat` implementation. The Xamarin/MAUI C# bindings for `androidx.media` are incomplete and poorly documented. Problems compound: several behaviors that work correctly in the Java/Kotlin world simply do not have complete C# examples anywhere.

#### Issue A: Station list limit — why stations above 10 disappear

With 20 or 30 stations only the first 10 appeared in the car. No error, no "more" button: the list was cut silently. Many head units, and Google's Desktop Head Unit, load a level in pages of ten, and a flat list at the top level loses the rest.

**What helped:** a tree with two levels. The top level holds a few tabs, today **All stations**, **★ Favorites** and **Presets EQU** (equalizer presets); the stations sit below them as tiles with their logos.

When the head unit supports pagination, it calls the **three-argument** overload of `OnLoadChildren` and passes a `Bundle` with two keys:

```csharp
// These constants are in MediaBrowserCompat:
// MediaBrowserCompat.ExtraPage      — zero-based page index (0 = first page)
// MediaBrowserCompat.ExtraPageSize  — how many items per page
```

**The wrong pattern — flat list at root**

```csharp
// ❌ Flat list — works fine with 8 stations, silently loses stations 11+ on most head units
public override void OnLoadChildren(string parentId, Result result)
{
    var items = new List<MediaBrowserCompat.MediaItem>();
    foreach (var station in _stations)
        items.Add(CreateStation(station.Id, station.Name, station.Url));

    var javaList = new ArrayList();
    foreach (var item in items) javaList.Add(item);
    result.SendResult(javaList);
}
```

**The recommended pattern — two-level browse hierarchy**

```csharp
private const string BrowseIdAllStations = "__ALL_STATIONS__";

public override void OnLoadChildren(string parentId, Result result)
{
    var mediaItems = new List<MediaBrowserCompat.MediaItem>();

    if (parentId == "__ROOT__")
    {
        // ✅ Root: one browsable folder — always visible regardless of page size
        var iconUri = Android.Net.Uri.Parse($"android.resource://{PackageName}/drawable/radio1");
        var categoryDesc = new MediaDescriptionCompat.Builder()
            .SetMediaId(BrowseIdAllStations)
            .SetTitle("All Stations")
            .SetSubtitle("Browse all radio stations")
            .SetIconUri(iconUri)
            .Build();
        mediaItems.Add(new MediaBrowserCompat.MediaItem(
            categoryDesc,
            MediaBrowserCompat.MediaItem.FlagBrowsable));
    }
    else if (parentId == BrowseIdAllStations)
    {
        // ✅ Category: all stations — returned in full; head unit pages them as needed
        lock (_queueGate)
        {
            _stations = LoadStationsFromFile();
            try { _mediaSession.SetQueue(BuildQueueItems(_stations)); } catch { }
        }
        for (int i = 0; i < _stations.Count; i++)
            mediaItems.Add(CreateStation(ToMediaId(i), _stations[i].Name, _stations[i].Url));
    }

    var javaList = new ArrayList();
    foreach (var item in mediaItems) javaList.Add(item);
    result.SendResult(javaList);
}
```

**Implementing the three-argument overload for head units that request explicit pagination**

Some head units call the three-argument version directly. To handle those correctly, override it and respect the page/size parameters:

```csharp
public override void OnLoadChildren(string parentId, Result result, Bundle options)
{
    int page = options?.GetInt(MediaBrowserCompat.ExtraPage, 0) ?? 0;
    int pageSize = options?.GetInt(MediaBrowserCompat.ExtraPageSize, int.MaxValue) ?? int.MaxValue;

    if (parentId == BrowseIdAllStations)
    {
        var allStations = LoadStationsFromFile();
        var paged = allStations
            .Skip(page * pageSize)
            .Take(pageSize)
            .ToList();

        var mediaItems = new List<MediaBrowserCompat.MediaItem>();
        for (int i = 0; i < paged.Count; i++)
        {
            int globalIndex = page * pageSize + i;
            mediaItems.Add(CreateStation(ToMediaId(globalIndex), paged[i].Name, paged[i].Url));
        }

        var javaList = new ArrayList();
        foreach (var item in mediaItems) javaList.Add(item);
        result.SendResult(javaList);
        return;
    }

    // Fall back to non-paginated overload for root and unknown IDs
    OnLoadChildren(parentId, result);
}
```

**Content style hints — grid vs list display**

Android Auto and AAOS support display hints that control whether items are shown as a grid (tiles) or a list. These are set via extras on the `BrowserRoot` returned from `OnGetRoot()`:

```csharp
// Values: 1 = list, 2 = grid
private const int ContentStyleList = 1;
private const int ContentStyleGrid = 2;

public override BrowserRoot OnGetRoot(string clientPackageName, int clientUid, Bundle rootHints)
{
    var extras = new Bundle();
    // Show browsable items (folders) as a list
    extras.PutInt("android.media.browse.CONTENT_STYLE_BROWSABLE_HINT", ContentStyleList);
    // Show playable items (stations) as a list
    extras.PutInt("android.media.browse.CONTENT_STYLE_PLAYABLE_HINT", ContentStyleList);
    return new BrowserRoot("__ROOT__", extras);
}
```

> **Testing tip:** test with more than ten stations in the Desktop Head Unit. A short test list never shows the fault.

#### Issue B: Circular navigation on Next/Previous

In the Android Auto interface, there is no visible end-of-list indicator. When your Next/Previous logic wraps from the last station back to the first (or vice versa), users have no way to know they've cycled. This is intentional app behavior for in-car use but non-obvious in the AA interface.

Write it down for whoever maintains the code next, or somebody will "fix" it.

```csharp
private int GetNextStationIndex(int currentIndex)
{
    // Intentional circular wrap — there is no end-of-list indicator in Android Auto
    // Last station → wraps to first; First station ← wraps to last
    return (currentIndex + 1) % _stations.Count;
}
```

#### Issue C: AndroidX.Lifecycle version pinning

`MediaBrowserServiceCompat` via `Xamarin.AndroidX.Media` has deep transitive dependencies on AndroidX Lifecycle. NuGet's default dependency resolution pulls in conflicting versions of the Lifecycle sub-packages, causing build failures that look like `Duplicate class kotlin.collections.jdk8.*` or `Cannot resolve symbol 'LifecycleOwner'`.

The fix is to explicitly pin all Lifecycle packages in your `.csproj`. The full list of required package references with the correct versions is documented in the **Key Dependencies** section below.

#### Issue D: Media session stops responding

When the media session and the browser service are not connected to each other, steering-wheel and Bluetooth buttons work at first and stop after a period of inactivity. Because it works at first, it passes a short test.

```csharp
public override void OnCreate()
{
    base.OnCreate();

    _mediaSession = new MediaSessionCompat(this, "RadioAndroidPRO");
    _mediaSession.SetCallback(new MediaSessionCallback(this));
    _mediaSession.SetFlags(
        MediaSessionCompat.FlagHandlesMediaButtons |
        MediaSessionCompat.FlagHandlesTransportControls);

    // ✅ This line is mandatory — connects session to browser service
    // Without it, AA and Bluetooth controls work initially but stop after inactivity
    SessionToken = _mediaSession.SessionToken;

    _mediaSession.Active = true;
}
```

---

### 5. VLC Equalizer in .NET MAUI (LibVLCSharp)

**Equalizer support in LibVLCSharp is functional but not fully documented.**
These are the points that were not obvious.

#### How it works

LibVLC exposes the equalizer API via the `Equalizer` and `MediaPlayer` classes. You can create an equalizer, set band gains, and assign it to the player.

#### Example: Configuring the equalizer (10 bands in the UI)

```csharp
using LibVLCSharp.Shared;

// Create equalizer instance
var equalizer = new Equalizer();

// Set gain for each band (example values) - the gain comes first, then the band
equalizer.SetAmp(3.0f, 0); // Band 0: +3dB
equalizer.SetAmp(-2.0f, 1); // Band 1: -2dB
// ... repeat for other bands as needed

// Optionally set preamp
equalizer.SetPreamp(0.0f);

// Assign equalizer to MediaPlayer
mediaPlayer.SetEqualizer(equalizer);

// To disable equalizer:
mediaPlayer.UnsetEqualizer();
```

#### Practical notes

- Ask the library for its bands and frequencies instead of assuming them.
- Changes work at once, during playback.
- The setting belongs to the player: after the engine is rebuilt it has to be applied again.
- With two engines, the same slider has to sound the same in both. That took more work than the screen itself.

#### Example: Displaying band frequencies

```csharp
using var equalizer = new Equalizer();
for (uint i = 0; i < equalizer.BandCount; i++)
{
    float freq = equalizer.BandFrequency(i);
    Console.WriteLine($"Band {i}: {freq} Hz");
}
```

**Reference:** [LibVLCSharp Equalizer API](https://code.videolan.org/videolan/LibVLCSharp/-/blob/3.x/src/LibVLCSharp/Shared/Equalizer.cs)

---

### 6. AudioFocus and UI/Service State Synchronization

This is one of the hardest problems in Android audio development in general — and significantly harder in .NET MAUI than in Kotlin, where the platform provides first-class tools for exactly this scenario.

**The problem**

A radio app does not live in isolation. Android is a multitasking system and audio focus is a shared resource. At any moment, another app or the system itself can interrupt playback: an incoming SMS triggers a notification sound, Android Auto navigation starts speaking turn-by-turn directions, the user opens YouTube or another media player, a phone call arrives. Each of these events sends an AudioFocus signal to the app. The app must react correctly — pause or duck the volume — and then know when and whether to resume.

On top of that, the UI and the background service are separate components with separate lifecycles. The service runs continuously in the background. The UI can be destroyed and recreated at any time — the user switches to another app, the system kills the UI to reclaim memory, the screen rotates, the user taps the notification and returns to the app. Every time the UI comes back, it must reconnect to the service and restore the exact current state: which station is playing, whether it is paused, what the stream metadata shows. A stale or ghost UI state — showing "playing" when the service is paused, or the wrong station name — is a real bug that confuses users.

In Kotlin this is solved with LiveData, ViewModel, and the Android lifecycle architecture components — all designed to survive UI recreation and bind automatically to the service state. In MAUI none of this exists. The framework abstracts the platform, which means it also abstracts away these tools. Everything has to be built manually.

**AudioFocus handling — what must be covered**

Android sends different AudioFocus events depending on what is happening, and each requires a different response:

- `AUDIOFOCUS_LOSS` — another app has taken focus permanently (user started YouTube, a media player). The app must stop playback and not resume automatically. Resuming uninvited after the user chose another app is a serious UX violation.
- `AUDIOFOCUS_LOSS_TRANSIENT` — focus lost temporarily (phone call, navigation announcement). The app must pause and resume automatically when focus returns.
- `AUDIOFOCUS_LOSS_TRANSIENT_CAN_DUCK` — another app needs audio briefly at low volume (notification sound). The app can reduce volume instead of pausing, then restore it.
- `AUDIOFOCUS_GAIN` — focus returned. The app must resume if it was paused due to a transient loss, but must not resume if the user stopped playback manually or if focus was lost permanently.

The critical distinction is between a user-initiated stop and a system-initiated pause. The reconnect logic and AudioFocus resume logic must never overlap — a user pressing Stop must always win, regardless of what AudioFocus signals arrive afterward.

**UI/Service synchronization — what must be covered**

When the UI is recreated or the user returns to the app, the following must all be restored correctly and instantly:

- Current playback state (playing, paused, stopped, reconnecting)
- Current station name and metadata (stream title, artist if available)
- Correct visual state of all controls (play button, station name, status text)
- Android Auto interface state — if the car head unit is connected, it has its own UI that must also reflect the current state

The synchronization must work in all entry points: the user taps the app icon, the user taps the persistent notification, the user returns from Android Auto, the user returns from another app. Each of these can trigger UI recreation with a different back stack state.

In MAUI the solution requires a shared state service that acts as the single source of truth. The background service writes to it, the UI reads from it. The connection between the two must survive UI recreation without leaking memory or creating duplicate subscriptions. This means careful management of event subscriptions — subscribing when the page appears, unsubscribing when it disappears — and ensuring the state service itself is a singleton that outlives any individual page.

**Why this took a long time**

The interactions between AudioFocus events, reconnect logic, user-initiated stops, and UI lifecycle are a matrix of edge cases. Each combination has to behave correctly:

- User stops → navigation speaks → AudioFocus gain arrives → app must not resume
- Stream drops → reconnect starts → phone call arrives → reconnect must pause → call ends → reconnect resumes
- User pauses → switches to AA → AA shows paused state → user returns to phone → phone UI shows paused state
- App is in background → system kills UI → user taps notification → UI recreates → shows correct state immediately

None of these are handled by the framework. Each one is a deliberate decision in code.

---

### 6.1. Favorites — Multi-Surface State Synchronization

> **Status: shipped — favorites are a standard feature of the app.**
>
> Favorites were tested for a long time precisely because of the synchronization complexity documented in this section and section 6.2 — five separate surfaces that must all agree on the same state, across a background service, system notification, Android Auto queue, Bluetooth media session, and two UI pages, with no built-in platform mechanism to coordinate them. What looks like a simple star button required a significant amount of careful engineering to get right on every surface. It is now stable and enabled by default.

Favorites look simple from the outside: mark a station with a star, filter to show only favorites, navigate between them. The implementation turned out to be one of the more subtle synchronization problems in the app — touching five separate surfaces that all need to agree on the same state. This pattern applies to any MAUI app where a shared boolean state must be reflected across a background service, system notifications, and multiple UI pages simultaneously — and where the platform provides no built-in mechanism (like LiveData or ViewModel) to do it automatically.

**The five surfaces that consume favorite state**

| Surface | What it shows |
|---|---|
| Radio Page (player UI) | `★` indicator next to the station name when current station is a favorite; `☆/★` filter button to toggle favorites-only navigation |
| Stations List tab | Per-station `★` toggle button — the only place where favorites are added or removed |
| System notification popup | Station title prefixed with `★` when the currently playing station is a favorite |
| Android Auto queue | Queue filtered to favorites-only when the filter is active; falls back to full list if no favorites exist |
| Bluetooth / lockscreen media session | Title metadata prefixed with `★` |

**The split of responsibilities — why it matters**

The player UI star button is **filter-only** — it controls whether Prev and Next navigate only through favorite stations. It does **not** add or remove favorites. That action lives exclusively in the station list, where each station has its own toggle. This separation was a deliberate UX decision: conflating "filter" and "edit" into the same button on the player screen caused confusion about what the button actually did.

The consequence: when the filter is ON, drag-and-drop reordering in the station list is disabled. Reordering while filtered would save stations in filtered order, destroying the positions of non-favorite stations.

**Stale state problem**

The station list lives both in the screens and in the background service. Without care one of them shows a star the other has already forgotten. Most of the work on favorites went into making all surfaces agree, not into the star itself.

**Empty favorites fallback**

When the filter is ON but no station is marked as a favorite, Prev/Next fall back silently to the full list. Without this fallback, enabling the filter with zero favorites would produce a dead end the user could not escape without turning the filter off.

The filter is remembered between app starts.

---

### 6.2. Android Auto + Favorites — Synchronization Problem and Solution

Android Auto is the surface where the favorites filter was hardest to get right. Unlike the phone UI — where toggling the filter simply re-filters an in-memory list — AA has its own lifecycle and its own model for displaying and highlighting media content. Every surface involved (queue list, active item highlight, filter toggle) required a separate fix.

**Why AA is different from Bluetooth and system notification**

Bluetooth metadata and the system notification popup are push-only: the app sets the value once and the system renders it. If you call `SetMetadata()` or rebuild the notification, the change appears immediately.

Android Auto is pull-based: AA requests the queue by calling `OnLoadChildren()`, and it requests the active item from `PlaybackState.activeQueueItemId`. The app cannot push content into AA directly — it can only tell AA that something changed and wait for AA to pull the new state. This distinction is what caused the symptoms: Bluetooth and the notification reflected favorites changes instantly, while AA remained stale because no one told it to re-request the queue.

**Three bugs found and fixed**

**Bug 1 — `OnLoadChildren` ignored the favorites filter**

`OnLoadChildren` is called by AA when it opens or refreshes the station list. The original implementation always returned the full list of stations, regardless of whether the favorites filter was on. AA would show all stations even when the filter was active.

Fix: `OnLoadChildren` now respects the filter state and returns only favorite stations when the filter is on. Fallback to the full list if the filter is on but no stations are favorited (same rule as the phone UI).

**Bug 2 — active item highlight used the wrong index**

AA highlights the currently playing row using an item ID from `PlaybackState`. The original code passed the station's position in the full list. When the favorites filter was on, the displayed queue had fewer items — AA could not find the full-list index in the shorter queue and showed no highlight at all.

Fix: the active item ID is now always computed relative to the *displayed* (filtered or full) queue — not the full station list. It is recalculated in every place that builds the queue so it stays correct across navigation and filter changes.

**Bug 3 — filter toggle did not notify AA to re-request the queue**

When the user toggled the favorites filter, the phone UI re-filtered correctly. But AA was not told to call `OnLoadChildren` again. The result: AA kept showing the old queue until the user navigated away and back.

Fix: every filter toggle and every favorites add/remove now sends a signal to the foreground service, which calls `NotifyChildrenChanged()`. AA receives this signal and re-requests the queue, now getting the correctly filtered list.

**Scenario table**

| Scenario | Before fix | After fix |
|---|---|---|
| Open AA with filter ON | Full list shown | Filtered list shown |
| Toggle filter ON from player screen | AA still shows full list | AA refreshes and shows filtered list |
| Toggle filter ON from station list | AA still shows full list | AA refreshes and shows filtered list |
| Add a station to favorites while filter is ON | AA list does not update | AA refreshes and shows updated filtered list |
| Remove a station from favorites while filter is ON | AA list does not update | AA refreshes, station disappears from list |
| Play station, then toggle filter | Active highlight disappears or points to wrong row | Active highlight stays on the correct row |
| Skip Next/Previous via AA while filter is ON | Active highlight shows wrong station | Active highlight moves to the correct next/previous station |
| Tap a station in AA list while filter is ON | Correct station plays but wrong row highlighted | Correct station plays and correct row highlighted |
| Filter ON but no favorites exist | AA shows empty queue | AA falls back to full list (same as phone UI) |

---

### 6.3. Reconstructor PLS — CollectionView Reorder & the Switch Echo Trap

**What it is**

Reconstructor PLS (PLS tab → Reconstructor) builds a brand-new playlist out of stations that already live inside playlists the user saved earlier. It does not create stations from scratch — it reuses streams. The user can load **several** saved `.json`/`.pls` files at once; all their streams are merged into one list, duplicates by name are dropped, the user ticks the ones to keep, drags them into any order, and saves the result as one file, PLS or JSON (since 6.11.0; before that a `.json` + `.pls` pair). JSON also carries favourites and own station logos. The practical value: receive playlists from other people via share, then recombine them freely. This section documents two MAUI gotchas that surfaced while building it.

**Gotcha 1 — drag-to-reorder needs an `ObservableCollection`, and no auto-sorting**

`CollectionView` supports native drag reordering via `CanReorderItems="True"` — but only when the bound source is an `ObservableCollection<T>` (a plain `List<T>` will not reorder in place).

A deliberate product decision compounds this: the merged list is **never sorted automatically** (not alphabetically, not by source). The load order is preserved and the user arranges everything by hand. The app's guiding principle is "no restrictions — the user decides the order." Because the export step writes items in their current collection order, the user's arrangement flows into the saved file for free.

```csharp
// Skeleton — structure only
private ObservableCollection<SelectableStacja> _items = new();   // not List<T>

// XAML: <CollectionView CanReorderItems="True" ItemsSource="{...}">
// On load: merge files, dedup by name, NO OrderBy — keep load order.
```

**Gotcha 2 — the `Switch` echo trap (a master "Select all" toggle)**

A single `Switch` acts as a master "select all / clear all". The naive implementation — flip every item in the `Toggled` handler, and write the switch back to reflect "are all selected?" — creates a feedback loop, because **setting `Switch.IsToggled` in code raises the `Toggled` event again**. On Android this echo can fire **asynchronously**, so a synchronous "suppress" flag set around the assignment is already cleared by the time the echo arrives. The echoed `Toggled(false)` is then treated as a real user command and clears the whole selection — the switch visibly "springs back and deselects everything."

The robust fix does not rely on timing. The handler acts **only when the requested value differs from the current reality**; any echo (where the value already matches reality) is ignored. This is immune to whether `Toggled` fires synchronously or asynchronously.

```csharp
// Skeleton — the echo-proof master toggle
private void OnSelectAllToggled(object sender, ToggledEventArgs e)
{
    bool allSelected = _items.Count > 0 && _items.All(s => s.IsSelected);
    if (e.Value == allSelected) return;   // echo from programmatic sync → ignore

    foreach (var it in _items) it.IsSelected = e.Value;   // real user intent
    UpdateSelCount();                                     // refresh label + switch
}
```

> **The general lesson:** any time you write a control's value back to "reflect state" while the same control raises an event on change, assume the event can re-enter — and on Android, assume it can re-enter *asynchronously*. Guard by comparing intent to reality, not with a synchronous suppress flag.

---

### 7. AAOS Album Art

**The symptom**

The app shows the default album art icon correctly on Bluetooth devices (car head units, speakers, headphones) and on Android Auto. The same icon is completely missing on Android Automotive OS — the media card shows a blank/placeholder image instead of the app icon. No crash, no error in logs. The icon is simply not displayed.

**The root cause**

Bluetooth and Android Auto read album art from `MediaMetadataCompat` using the **Bitmap** fields — `MetadataKeyAlbumArt` and `MetadataKeyDisplayIcon`. You set a `Bitmap` object via `PutBitmap()`, and both BT and AA render it correctly. This is the pattern shown in every MediaSession example online.

AAOS ignores Bitmap fields entirely. The AAOS media UI runs in a separate system process (`com.android.car.media`) and resolves album art exclusively through **URI fields** — `MetadataKeyAlbumArtUri`, `MetadataKeyArtUri`, `MetadataKeyDisplayIconUri`. If no URI is set, AAOS shows nothing, regardless of how many Bitmap fields you populate.

This is not documented in a single clear place. The Android developer docs mention URI-based metadata as an alternative, but do not state that AAOS requires it. If you are porting a working AA/BT app to Automotive and your album art disappears, this is almost certainly the reason.

**What helped**

Give both: the picture itself for Bluetooth and Android Auto, and an address of the picture for AAOS. The same applies to the station list and the queue, not only to the "now playing" card, and the address has to use the resource's name rather than its number, which some builds do not resolve.

**The wrong pattern — works on BT and AA, fails on AAOS**

```csharp
// ❌ Bitmap-only — BT and AA display it, AAOS ignores it
var bitmap = BitmapFactory.DecodeResource(Resources, Resource.Drawable.radio1);
var metadata = new MediaMetadataCompat.Builder()
    .PutString(MediaMetadataCompat.MetadataKeyTitle, stationName)
    .PutString(MediaMetadataCompat.MetadataKeyArtist, artist)
    .PutBitmap(MediaMetadataCompat.MetadataKeyAlbumArt, bitmap)
    .Build();
_mediaSession.SetMetadata(metadata);
```

**The correct pattern — works on BT, AA, and AAOS**

```csharp
// ✅ Bitmap + URI — covers all three platforms
var bitmap = BitmapFactory.DecodeResource(Resources, Resource.Drawable.radio1);
var artUri = $"android.resource://{PackageName}/drawable/radio1";

var metadata = new MediaMetadataCompat.Builder()
    .PutString(MediaMetadataCompat.MetadataKeyTitle, stationName)
    .PutString(MediaMetadataCompat.MetadataKeyArtist, artist)
    // Bitmap — for Bluetooth and Android Auto (keep it small, see §13)
    .PutBitmap(MediaMetadataCompat.MetadataKeyAlbumArt, bitmap)
    .PutBitmap(MediaMetadataCompat.MetadataKeyDisplayIcon, bitmap)
    // URI — for AAOS (resolves cross-process via ContentResolver)
    .PutString(MediaMetadataCompat.MetadataKeyAlbumArtUri, artUri)
    .PutString(MediaMetadataCompat.MetadataKeyArtUri, artUri)
    .PutString(MediaMetadataCompat.MetadataKeyDisplayIconUri, artUri)
    .Build();
_mediaSession.SetMetadata(metadata);
```

**Browse tree and queue — also need URIs**

```csharp
// Browse tree items (OnLoadChildren → CreateStation)
var iconUri = $"android.resource://{PackageName}/drawable/radio1";
var metadata = new MediaMetadataCompat.Builder()
    .PutString(MediaMetadataCompat.MetadataKeyMediaId, id)
    .PutString(MediaMetadataCompat.MetadataKeyTitle, name)
    .PutString(MediaMetadataCompat.MetadataKeyMediaUri, url)
    .PutString(MediaMetadataCompat.MetadataKeyAlbumArtUri, iconUri)
    .PutString(MediaMetadataCompat.MetadataKeyDisplayIconUri, iconUri)
    .Build();
return new MediaBrowserCompat.MediaItem(
    metadata.Description,
    MediaBrowserCompat.MediaItem.FlagPlayable);

// Queue items (BuildQueueItems)
var iconAndroidUri = Android.Net.Uri.Parse(
    $"android.resource://{PackageName}/drawable/radio1");
var desc = new MediaDescriptionCompat.Builder()
    .SetMediaId(mediaId)
    .SetTitle(stationName)
    .SetMediaUri(Android.Net.Uri.Parse(streamUrl))
    .SetIconUri(iconAndroidUri)
    .Build();
```

**Notification large icon**

```csharp
var builder = new Notification.Builder(this, channelId)
    .SetContentTitle(title)
    .SetSmallIcon(Resource.Drawable.ic_notification)  // one colour; a colour app icon shows as a blank disc
    .SetLargeIcon(bitmap)  // ← AAOS fallback
    .SetStyle(new Notification.MediaStyle()
        .SetMediaSession(sessionToken));
```

> **If you are porting from Android Auto to AAOS:** artwork that works in one does not have to work in the other.

---

### 8. Google Play AAOS Distribution — Why the APK Works but the Store Rejects It

**The situation**

The app runs correctly on an AAOS emulator and a sideloaded APK works on a real car head unit — yet Google Play Console rejects the submission. No crash, no runtime error; just a blocked listing. The reason: **Google Play validates the AAB against a separate checklist of automotive metadata, manifest declarations, and structural requirements before it is ever installed.** If any item is missing, the submission is rejected silently or never appears on the automotive track. This section documents every requirement a .NET MAUI media app must satisfy to pass that review.

---

#### Requirement 1: `automotive_app_desc.xml` — the mandatory automotive descriptor

Google Play requires a descriptor XML file that explicitly declares the app as an automotive media app. Without this file, the app will not be approved for the automotive track regardless of how well it works.

Create `Platforms/Android/Resources/xml/automotive_app_desc.xml`:

```xml
<automotiveApp>
    <uses name="media" />
</automotiveApp>
```

In .NET MAUI this file must be placed under `Platforms/Android/Resources/xml/`. The build system will package it as `res/xml/automotive_app_desc.xml` in the APK/AAB. Verify it is present in the output APK by unpacking it with `apktool` or inspecting the AAB with `bundletool`.

---

#### Requirement 2: `AndroidManifest.xml` — the full set of automotive declarations

A functioning manifest for phone-only AA is not sufficient for AAOS Play distribution. The following additions are all required:

**a) `<meta-data>` linking to the automotive descriptor**

Inside the `<application>` element:

```xml
<meta-data
    android:name="com.google.android.gms.car.application"
    android:resource="@xml/automotive_app_desc" />
```

This is the entry point Google Play uses to identify and validate the automotive descriptor. If this `<meta-data>` is missing, the store treats the app as non-automotive regardless of any other declarations.

**b) `<uses-feature>` for the automotive hardware type**

```xml
<uses-feature
    android:name="android.hardware.type.automotive"
    android:required="false" />
```

`required="false"` is mandatory if the same APK/AAB targets both phones and cars. Setting `required="true"` restricts the app to automotive devices only — which is intentional only if you publish a separate automotive-only build. For a universal build, always use `false`.

**c) `MediaBrowserService` intent filter — the correct form**

The service declaration must include the `android.media.browse.MediaBrowserService` action. This is what the AAOS media framework uses to discover your service. A service that only has the AA intent filter (`android.media.browse.MediaBrowserService` was historically sometimes listed differently) will be found by Android Auto but silently ignored by AAOS.

```xml
<service
    android:name="com.yourpackage.PlaybackService"
    android:exported="true"
    android:foregroundServiceType="mediaPlayback"
    android:permission="android.permission.BIND_MEDIA_BROWSER_SERVICE">
    <intent-filter>
        <action android:name="android.media.browse.MediaBrowserService" />
    </intent-filter>
</service>
```

The `android:permission="android.permission.BIND_MEDIA_BROWSER_SERVICE"` attribute is required — it ensures only the system and authorized callers can bind to your service. Without it, the AAOS system media framework may refuse the binding.

**d) Complete manifest example with all automotive additions**

```xml
<manifest ...>

    <uses-feature
        android:name="android.hardware.type.automotive"
        android:required="false" />

    <application ...>

        <!-- Automotive descriptor link — required by Google Play -->
        <meta-data
            android:name="com.google.android.gms.car.application"
            android:resource="@xml/automotive_app_desc" />

        <!-- MediaBrowserService — required for AAOS + Android Auto -->
        <service
            android:name="com.yourpackage.PlaybackService"
            android:exported="true"
            android:foregroundServiceType="mediaPlayback"
            android:permission="android.permission.BIND_MEDIA_BROWSER_SERVICE">
            <intent-filter>
                <action android:name="android.media.browse.MediaBrowserService" />
            </intent-filter>
        </service>

    </application>
</manifest>
```

---

#### Requirement 3: AAB (Android App Bundle) — not APK

Google Play requires AAB format for new submissions since August 2021. Sideloaded APKs bypass this — which is why the APK works but the Play submission fails.

In Visual Studio / .NET MAUI, publish as AAB:

```
dotnet publish -f net10.0-android -c Release /p:AndroidPackageFormat=aab
```

Or set in the `.csproj`:

```xml
<PropertyGroup Condition="'$(Configuration)' == 'Release'">
    <AndroidPackageFormat>aab</AndroidPackageFormat>
</PropertyGroup>
```

Verify the AAB contains the automotive resources by inspecting it with `bundletool`:

```bash
bundletool dump resources --bundle=app.aab --resource=xml/automotive_app_desc
```

---

#### Requirement 4: `targetSdkVersion` and `minSdkVersion`

For AAOS distribution, Google Play enforces:

- `targetSdkVersion` must be recent — currently 33 or higher is required for new submissions (Google advances this annually; check the Play Console for the current requirement)
- `minSdkVersion` for AAOS: the minimum API level for AAOS is **23** (Android 6.0), but practical AAOS devices start at **API 28** (Android 9). Setting `minSdkVersion="28"` covers all real AAOS hardware while keeping the app installable on phones running Android 9+.

In `.csproj`:

```xml
<PropertyGroup>
    <ApplicationId>com.yourpackage.radioandroid</ApplicationId>
    <SupportedOSPlatformVersion>28</SupportedOSPlatformVersion>
    <TargetSdkVersion>35</TargetSdkVersion>
</PropertyGroup>
```

---

#### Requirement 5: `onGetRoot()` must handle AAOS callers

Google Play's pre-launch robot connects to the `MediaBrowserService` programmatically and calls `onGetRoot()`. If your implementation denies unknown package names or returns `null` for AAOS system packages, the automated review fails.

The review tool and the car's system connect under their own names, so the answer must be valid for them as well, never `null`.

```csharp
public override BrowserRoot OnGetRoot(string clientPackageName, int clientUid, Bundle rootHints)
{
    // Allow AAOS media framework and Android Auto
    // Do not whitelist-only known packages — the review robot uses its own package name
    return new BrowserRoot(MediaRoot, null);
}
```

---

#### Requirement 6: `OnLoadChildren()` must return results synchronously (or signal completion)

The Play review robot calls `OnLoadChildren()` and expects a result within a timeout. If your implementation defers the result and never calls `result.SendResult()` (or calls it too late), the review times out and the submission fails.

Every path has to end with an answer, also the one with an error. An empty list is a valid answer; silence is not.

```csharp
public override void OnLoadChildren(string parentId, Result result)
{
    var items = BuildStationList(); // synchronous preferred
    result.SendResult(new JavaList<MediaBrowserCompat.MediaItem>(items));
}
```

---

#### Requirement 7: Separate AAOS track in Play Console (optional but recommended)

Google Play Console supports a dedicated **Automotive OS** track separate from the phone track. Publishing to this track allows Google's team to test the automotive-specific flows without impacting the phone release. For a media app, this also unlocks the AAOS-specific pre-launch report which shows detailed results from the AAOS emulator.

To target this track, the AAB must have `android.hardware.type.automotive` declared (Requirement 2b) and the automotive descriptor (Requirement 1). A single universal AAB can cover both tracks — the same binary is distributed to phones and cars.

---

#### Why this is harder in .NET MAUI than in Kotlin

In a native Kotlin/Gradle project, the Android Studio "Automotive" template adds all of the above automatically and warns at build time if anything is missing. In .NET MAUI none of this is automated — every manifest entry, XML resource, and packaging flag is the developer's responsibility, with no template, no lint warning, and no IDE validation. The first sign something is missing is a Play Console rejection, after the upload and review-queue wait. The requirements in this section were discovered through that process, not through documentation.

---

#### AAOS Distribution Checklist

| # | Requirement | File / Location | Common mistake |
|---|---|---|---|
| 1 | `automotive_app_desc.xml` exists | `Platforms/Android/Resources/xml/` | Missing entirely — not generated by MAUI tooling |
| 2a | `<meta-data com.google.android.gms.car.application>` | `AndroidManifest.xml` → `<application>` | Missing `<meta-data>` even when XML exists |
| 2b | `<uses-feature android.hardware.type.automotive required="false">` | `AndroidManifest.xml` | `required="true"` blocks phone installs |
| 2c | `MediaBrowserService` has `BIND_MEDIA_BROWSER_SERVICE` permission | `AndroidManifest.xml` → `<service>` | Permission omitted — AAOS refuses binding |
| 3 | Published as AAB, not APK | `.csproj` / publish command | APK works locally, AAB required for Play |
| 4 | `targetSdkVersion` ≥ 33 | `.csproj` | Outdated target SDK blocks submission |
| 5 | The browser service answers the car and the review tool | playback service | `null` for an unknown caller |
| 6 | `OnLoadChildren()` always sends a result | playback service | Deferred result times out in review |
| 7 | Automotive track created in Play Console | Google Play Console | App published only to phone track |

---

### 9. Android Automotive OS — Why the Port Was Abandoned (Automotive Content Policy)

Meeting all the technical requirements documented in section 8 above — the descriptor file, the manifest declarations, the correct `MediaBrowserService` binding, the AAB format, the URI-based album art — is necessary but not sufficient for passing Google Play's AAOS certification.

**The blocking constraint is not technical. It is a UI policy requirement specific to Automotive OS.**

#### Why Android Auto passes but AAOS does not

Android Auto runs the media app on the **user's phone**, with the head unit as a display client. Content management — adding stations, editing URLs — happens on the phone screen, outside driving mode, which AA policy allows. The five built-in starter stations also keep the browse tree non-empty, so the review robot finds content in `OnLoadChildren` and the AA review passes.

Android Automotive OS is a **standalone system** built into the car — no companion phone. Every interaction happens on the car's screen, subject to the Automotive UI restrictions that apply while the vehicle is in motion.

#### The blocking AAOS UI policy

Google's Automotive UI guidelines prohibit, while the vehicle is moving:

- **Text input of any kind** — no keyboards, no URL fields, no search boxes
- **Complex navigation flows** — no action that requires more than two taps to reach
- **Setup or configuration actions** — no flows that require the user to provide data

Adding a station in RadioAndroid requires typing a station name and a stream URL. This is the core user action the app is built around. On AAOS, this action is categorically prohibited by policy. There is no compliant way to implement it on the car's screen.

#### Why the five starter stations do not solve it

The five default stations satisfy the "content present at install" requirement and are enough to pass the AA review. They do not satisfy the AAOS requirement because:

- AAOS certification reviewers evaluate whether the app's primary functionality is accessible on the car screen in a policy-compliant way — not just whether something plays
- A user who wants to listen to any station outside those five defaults has no compliant path to add it on AAOS
- The app's value proposition — *play any internet radio stream you choose* — is irreconcilable with a policy that prohibits the input actions needed to choose a stream

**Conclusion: the port to Android Automotive OS was abandoned.**

The app functions correctly on AAOS at a technical level — playback, media session, browse tree, album art, notifications all work. A sideloaded APK runs on a real car head unit without issues. But the app cannot be published to the Google Play Automotive track because the Automotive Android content policy makes the app's core feature — adding user-defined stations — impossible to implement in a compliant way on the car screen.

| Requirement | Android Auto | Android Automotive OS |
|---|---|---|
| Browsable content present at install | ✅ Five starter stations | ✅ Five starter stations |
| Content management (adding stations) | ✅ Done on phone screen — outside driving mode | ❌ Must happen on car screen — text input prohibited |
| User can access any stream they choose | ✅ Add stations on phone, play in car | ❌ No compliant way to add stations on AAOS screen |
| Certification result | ✅ Passed Google Play AA review | ❌ Port abandoned — policy incompatibility |

The AAOS-specific technical work documented in sections 7 and 8 of this README — Album Art URI handling, automotive descriptor, `OnGetRoot()` and `OnLoadChildren()` implementation — remains in the codebase and functions correctly. The blocker is not the code. It is the policy.

A workaround would require either a server-side station catalog (turning the app into a service with its own backend) or restricting the app to a fixed built-in list with no user additions. Both fundamentally change what the app is. That trade-off was not accepted.

---

### 10. LibVLCSharp Memory Safety Checklist

A short list for code reviews. Every line has a crash or a freeze behind it.

| Fact | Consequence |
|---|---|
| The engine holds its own locks while it sends an event | Calling the player from inside the event freezes it |
| Native memory has its own lifetime | Reading a released stream ends the process |
| The garbage collector does not see native memory | Forgotten native objects add up |
| Events can arrive late | They may describe the previous station |
| A stop can wait for the network | On the main thread the system calls it "not responding" |
| "Buffering" can be reported forever | It does not prove that anything plays |

**Cleanup ordering — must be followed in every reset path**

```
1. _metaPollCts?.Cancel()                    ← stop polling
2. _currentMediaForMeta.MetaChanged -= ...   ← detach handler
3. _currentMediaForMeta = null               ← clear cached ref
4. Thread.Sleep(50)                          ← wait for native teardown
5. MediaPlayer.Stop()                        ← stop engine
6. var old = MediaPlayer.Media
7. MediaPlayer.Media = null                  ← free native memory
8. old?.Dispose()                            ← explicit native dispose
```

**Quick diagnostic: which symptom points where**

| Symptom | Likely cause | Section |
|---|---|---|
| App freezes, no crash, no log | Player called inside its own event | §1 |
| `SIGSEGV` now and then | Stream data read after release | §2 |
| `ForegroundServiceDidNotStartInTimeException` on Android 12 | Notification shown too late | §3 |
| Second Play shows "stopped" | Late event from the previous station | §2 |
| Buttons dead on an HLS station in weak signal | A stop that never returns | §11 / §12 |
| "Not responding" after a font size change | Work on the main thread at the wrong moment | §11 / §14 |
| No text on an older car display | Cover too large for the metadata packet | §13 |

---

### 11. Blocking libvlc Calls on the Main Thread → ANR

**The symptom**

The app freezes and Android shows the "RadioAndroid isn't responding" ANR dialog. The trace points at the **main (UI) thread**, stuck deep inside native VLC code — typically `input_Close` / `vlc_join`. It happens on a station switch, a Stop, or a hard reset, and almost always when the network is bad.

**The root cause**

`libvlc_media_player_stop()` is **synchronous**. It does not return until the VLC input thread has actually exited — and that thread may be blocked in a socket read waiting for data that will never come (dead cell, dropped server). On a good network the call returns in milliseconds, so during desktop/Wi-Fi testing it looks instant. On a dying network it blocks for **many seconds**.

Section §1 covers the *native-thread deadlock* (calling VLC from inside a VLC event callback). This is a different failure with the same root discipline: here the danger is calling a **blocking** VLC method (`Stop()`, `Dispose()`) from the **Android main thread**. The main thread is where Android draws frames and dispatches input; block it for ~5 s and the system raises an ANR and may kill the app.

**What helped**

Keeping the engine away from the main thread, so the screen never waits for the network. It has a price: a stuck engine can then block other things, which is the next chapter.

```csharp
// A BlockingCollection<Action> consumed by one long-lived background thread.
private static readonly BlockingCollection<Action> _vlcCommandQueue = new();
private static Thread? _vlcCommandThread;   // Name = "VlcCommandThread", IsBackground

private static void RunOnVlcThread(Action action)
{
    EnsureVlcCommandThread();
    _vlcCommandQueue.Add(action);   // enqueue; the loop drains it in order
}
```

---

### 12. HLS Packet-Loss Freeze — When Stop Never Returns

**The symptom**

Playing an HLS (`.m3u8`) station in a moving car — tower handovers, weak LTE — the audio goes silent and the app stops responding to **everything**: on-screen buttons, Android Auto controls, Bluetooth steering-wheel buttons. No sound, no recovery, no crash. Only a force-stop brings it back.

**The root cause**

When HLS loses segments, VLC's input thread gets stuck in a blocking network read. Two properties of the engine turn that into a dead app:

1. **`Stop()` has no time limit.** It waits for the input thread, and that thread waits for data that will never come. Anything that waits for `Stop()` waits too.
2. **A stalled HLS stream reports `Buffering` endlessly.** From the outside it looks alive, so anything that watches events believes the stream is fine.

**What helped**

The app no longer depends on the engine's good will: a stuck engine cannot take the buttons away, and silence is recognised as silence. This was one of the longest investigations in the project, because the obvious ways out crashed the app a moment later.

```csharp
private bool StopPlayerBounded(string caller)
{
    var player = MediaPlayerInstance;
    if (player == null) return false;

    var stopTask = Task.Run(() => { try { player.Stop(); } catch { } });
    if (stopTask.Wait(StopVlcTimeoutMs))   // 6 s cap
        return false;                       // completed normally

    // Stop() is still blocked in a stuck network read — abandon the player,
    // build a fresh one, dispose the wedged one only after its own Stop() has returned.
    RecoverFromWedgedPlayer(player);
    return true;
}
```

> **If you test HLS:** a stream that is slowly starved of packets is a different test from a cut connection. Do both.

---

### 13. Bluetooth AVRCP Metadata — Blank Display on Older Car Head Units

**The symptom**

On an older car head unit (Bluetooth **AVRCP 1.3**, ~2014) RadioAndroid showed a **blank display** — no station name, no track title, just a generic music glyph. Another radio app showed full text on the *same* unit. That was the proof: the missing text is **app-side, not a hardware limit**.

**The root cause**

The app put a **full-size album-art bitmap** into `MediaMetadataCompat` with no scaling — covers are often 600×600 or larger. Session metadata is delivered to the Bluetooth AVRCP service **over Binder**, and Binder has a per-transaction size limit. On an old AVRCP 1.3 stack an oversized bitmap can exceed that limit, and when it does the head unit drops the **entire metadata packet — including the station name and track text.** The phone and Android Auto use a different path with a larger limit, so the problem was invisible in every test that didn't involve that specific car. The other app sent only a tiny picture, so its packet always got through.

Two separate things, only one of them fixable:

| Element | Depends on | Fixable in-app? |
|---|---|---|
| **Album artwork** (the image) | Hardware — needs AVRCP **1.6** (BIP/cover-art); this unit is 1.3 | ❌ No |
| **Text** (station name, track) | App — delivered via MediaSession metadata | ✅ Yes |

**What helped**

Make every picture small before it enters the media session, and repeat the station name in a second text field, in plain letters, because old displays differ in which field they show and which symbols they know.

An emulator cannot check this. Only a real car or another real Bluetooth display can.

---

### 14. System Font-Scale ANR

**The symptom**

The app freezes / ANRs when the **system font size** is changed while it is running (or launches into a bad state on a device with a non-default font scale).

**The root cause**

`FontScale` is **not** listed in the activity's `ConfigurationChanges`, so a system font-size change forces Android to tear down and recreate the activity. Reading the scaled configuration back through the live `Resources` getter during that window can stall the main thread. This is the same class of problem as the others: heavy work landing on the UI thread at the wrong moment.

**What helped**

Settle the font scale before the screen is built, not while it is being rebuilt. The app sizes its own text, so it does not need the system multiplier.

```csharp
protected override void AttachBaseContext(Context? @base)
{
    // FontScale isn't in ConfigurationChanges, so pin it to 1.0 at the base
    // context rather than reading it back through the live Resources getter.
    if (@base?.Resources?.Configuration is { } baseConfig && baseConfig.FontScale != 1.0f)
    {
        var cfg = new Configuration(baseConfig) { FontScale = 1.0f };
        @base = @base.CreateConfigurationContext(cfg);
    }
    base.AttachBaseContext(@base);
}
```

---

## 🏗 Architecture

### System Layers

```
┌───────────────────────────────────────────────────────────────────┐
│ Screens                                                           │
│ player · station list · Find Stations · equalizer · playlists     │
│ own station logo · skins · Help                                   │
└─────────────────────────────────┬─────────────────────────────────┘
                                  │  commands ↓   state ↑
┌───────────────────────────────────────────────────────────────────┐
│ Shared state and settings                                         │
│ what is playing · favourites · station list · looks               │
└─────────────────────────────────┬─────────────────────────────────┘
                                  │  commands ↓   titles, pictures ↑
┌───────────────────────────────────────────────────────────────────┐
│ Playback service (runs in the background)                         │
│ engine choice · watchdog · reconnecting                           │
│ mobile data fallback · sleep timer · notification                 │
│ media session → Android Auto, Bluetooth, Chromecast               │
└──────────┬──────────────────────┬──────────────────────┬──────────┘
           ▼                      ▼                      ▼
┌────────────────────┐ ┌────────────────────┐ ┌─────────────────────┐
│ LibVLC             │ │ ExoPlayer          │ │ Titles and pictures │
│ almost everything  │ │ HLS (.m3u8)        │ │ track titles,       │
│ 10-band equalizer  │ │ same equalizer     │ │ covers, logos       │
└────────────────────┘ └────────────────────┘ └─────────────────────┘
```

**Why the third box is there.** Neither engine hands over a complete "now playing". Many servers send titles that never reach the app through the engine, HLS carries them in a different way, and neither engine knows what the cover or the station logo looks like. So titles and pictures are a separate part of the app, next to the two engines. Whatever it finds goes to the screen, the notification, the car and Bluetooth together.

### Stability & Protection Mechanisms

| Mechanism | What it protects against |
|---|---|
| **Watchdog** | An engine that claims to play while nothing is heard |
| **Reconnecting** | Loss of the network |
| **Two engines** | LibVLC ending the process on HLS |
| **Mobile data fallback** | Wi-Fi without internet |
| **Engine kept apart from the screen** | A frozen screen, and one stuck stream blocking everything |
| **Care for native memory** | Crashes inside the engine |
| **Immediate notification** | Android 12 killing the service |
| **Small session pictures** | An empty Bluetooth display |
| **One shared state** | A screen that shows something else than what is playing |

### One Service, Many Files

The playback service is split into many files by responsibility instead of one large class.

Splitting the service was not just an organizational choice — it was a response to a real problem. A single large service class with all responsibilities mixed together made it extremely difficult to track object lifetimes and spot memory leaks. Background services on Android are long-lived; they run for hours. Any object that is not properly disposed, any event subscription that is not unsubscribed, any reference that is held longer than necessary will accumulate. In a long-running audio service this shows up as gradual memory growth, eventually causing the system to kill the process.

Separating the responsibilities made it possible to reason about each layer independently — what it owns, what it subscribes to, and what it must clean up when the state changes. Memory leaks in this codebase were found and fixed precisely because the separation made them visible.

---

### AndroidManifest.xml — Permissions Overview

| Permission | Purpose | Required for |
|---|---|---|
| `android.permission.INTERNET` | Allows the app to access the internet for streaming radio. | All streaming functionality |
| `android.permission.ACCESS_NETWORK_STATE` | Allows the app to check network connectivity (Wi-Fi, LTE, offline). | Reconnect loop, cellular fallback |
| `android.permission.WAKE_LOCK` | Keeps the CPU awake during background playback. | Prevents stream from stopping when device sleeps |
| `android.permission.FOREGROUND_SERVICE` | Allows running foreground services (required for Android 8+). | Background playback, notifications |
| `android.permission.FOREGROUND_SERVICE_MEDIA_PLAYBACK` | Allows foreground service for media playback (Android 14+). | Compliance with Android 14+ media rules |
| `android.permission.POST_NOTIFICATIONS` | Allows posting notifications (Android 13+). | Playback notifications, media controls |

**Note:**
- Permissions are requested in the manifest and some (like POST_NOTIFICATIONS) require runtime consent on Android 13+.
- Without these permissions, the app cannot stream, play in the background, or show notifications.

---

### Android 8–12 Compatibility: Notifications, Storage, Directory Access

Building a single APK that targets Android 8 through 16 requires handling two areas that changed significantly between API versions: notification permission prompts and public file storage. Android 13+ standardized both; Android 8–12 require different code paths.

#### Notifications — no permission prompt before Android 13

On Android 13+ (API 33+), `POST_NOTIFICATIONS` is a runtime permission that must be requested explicitly. The user sees a system dialog and can deny it. The app requests it in `MainActivity.OnCreate()` only when running on API 33 or higher.

On Android 8–12 (API 26–32), posting notifications does not require any runtime permission. The manifest declaration of `android.permission.POST_NOTIFICATIONS` is sufficient. Asking the user for permission on these versions would be incorrect — the API did not exist, the system would ignore the request, and the dialog would confuse users or never appear at all.

The rule: gate the runtime permission request on the API level.

```csharp
// Only prompt for notification permission on Android 13+
if (Build.VERSION.SdkInt >= BuildVersionCodes.Tiramisu)
{
    if (ContextCompat.CheckSelfPermission(this, Manifest.Permission.PostNotifications)
        != Permission.Granted)
    {
        ActivityCompat.RequestPermissions(this,
            new[] { Manifest.Permission.PostNotifications }, 0);
    }
}
// Android 8–12: notifications work without any runtime prompt
```

The foreground service and media session notifications — used for background playback, Android Auto controls, and Bluetooth media buttons — work on all API levels from 26 onward without any user interaction, as long as the app has `FOREGROUND_SERVICE` in the manifest.

#### Storage and directory access — three different behaviors

Android storage access has gone through three distinct models across the supported API range:

| API level | Android version | Storage model |
|---|---|---|
| 26–28 | Android 8.0–9 | Legacy storage — `WRITE_EXTERNAL_STORAGE` / `READ_EXTERNAL_STORAGE` required for public directories |
| 29 | Android 10 | Scoped storage transition — `WRITE_EXTERNAL_STORAGE` no longer grants public write; MediaStore API required |
| 30+ | Android 11–16 | Scoped storage enforced — MediaStore for public files; app-private directories need no permission |

**Android 8–9 (API 26–28): runtime storage permissions required for public Downloads**

Writing files to `Downloads/RadioAndroid/` on Android 8–9 requires `WRITE_EXTERNAL_STORAGE` to be both declared in the manifest and granted at runtime. Without this, `File.Create()` on a public path silently fails or throws.

Manifest:

```xml
<uses-permission android:name="android.permission.WRITE_EXTERNAL_STORAGE"
    android:maxSdkVersion="28" />
<uses-permission android:name="android.permission.READ_EXTERNAL_STORAGE"
    android:maxSdkVersion="28" />
```

Runtime request in `MainActivity.OnCreate()`:

```csharp
if (Build.VERSION.SdkInt <= BuildVersionCodes.P) // API 28 = Android 9
{
    var permissions = new[]
    {
        Manifest.Permission.WriteExternalStorage,
        Manifest.Permission.ReadExternalStorage
    };
    if (permissions.Any(p =>
        ContextCompat.CheckSelfPermission(this, p) != Permission.Granted))
    {
        ActivityCompat.RequestPermissions(this, permissions, 0);
    }
}
```

**Android 10+ (API 29+): MediaStore replaces direct file writes**

On Android 10 and above, writing to public directories (`Downloads`, `Music`, etc.) requires using the `MediaStore` API. Direct `File.Create()` on those paths fails even with the old permission declared.

```csharp
// Android 10+ — write via MediaStore
var contentValues = new ContentValues();
contentValues.Put(MediaStore.IMediaColumns.DisplayName, fileName);
contentValues.Put(MediaStore.IMediaColumns.MimeType, "text/plain");
contentValues.Put(MediaStore.IMediaColumns.RelativePath,
    Android.OS.Environment.DirectoryDownloads + "/RadioAndroid/PLS");

var uri = ContentResolver!.Insert(
    MediaStore.Downloads.ExternalContentUri, contentValues)!;

using var stream = ContentResolver.OpenOutputStream(uri);
// write content to stream
```

**Creating the `Downloads/RadioAndroid/` folder structure**

On Android 8–9, folders must be created explicitly with `Directory.CreateDirectory()` after storage permission is granted. On Android 10+, MediaStore creates the target path automatically when the first file is inserted.

```csharp
private static void EnsureAppFolders()
{
    if (Build.VERSION.SdkInt > BuildVersionCodes.P) return; // API 29+ uses MediaStore

    var root = Path.Combine(
        Android.OS.Environment.GetExternalStoragePublicDirectory(
            Android.OS.Environment.DirectoryDownloads)!.AbsolutePath,
        "RadioAndroid");

    Directory.CreateDirectory(Path.Combine(root, "PLS")); // playlist files
    Directory.CreateDirectory(Path.Combine(root, "EQ"));  // equalizer presets
}
```

**Why not use app-private storage on all versions?**

App-private storage (`Android.App.Application.Context.FilesDir`) requires no permissions and works identically on all API levels. The trade-off: files written there are invisible to the user — they cannot be opened by a file manager, shared via email, or backed up manually. For playlist (`.pls`) and equalizer preset files that users are expected to copy between devices or share, public `Downloads` storage is the correct choice.

**Summary — API-level behavior table**

| Feature | Android 8–9 (API 26–28) | Android 10–12 (API 29–31) | Android 13–16 (API 33–35) |
|---|---|---|---|
| Notification permission prompt | ❌ Not needed — works without prompt | ❌ Not needed — works without prompt | ✅ Runtime prompt required (`POST_NOTIFICATIONS`) |
| Write to public Downloads | Runtime permission required (`WRITE_EXTERNAL_STORAGE`) | MediaStore API required | MediaStore API required |
| Create app subdirectory in Downloads | `Directory.CreateDirectory()` after permission granted | Automatic via MediaStore insert | Automatic via MediaStore insert |
| Read from public Downloads | Runtime permission required (`READ_EXTERNAL_STORAGE`) | File picker / MediaStore query | File picker / MediaStore query |
| App-private storage | No permission needed | No permission needed | No permission needed |

> **Testing tip:** Android 8 (API 26) and Android 9 (API 28) emulators are reliable for reproducing storage permission behavior. The storage permission dialog appears on these versions; it does not appear on API 29+. Android 13 (API 33) is the first version where the notification permission dialog appears. Always test a fresh install on each API boundary (28, 29, 33) to verify the correct dialog sequence.

---

## 🛠 Development Environment

The app was built entirely in **Visual Studio 2026** using the latest Microsoft frameworks available at the time of development. This setup is sufficient for building, running, and testing this kind of app.

**Building and basic testing:**
Visual Studio 2026 with the .NET MAUI workload covers everything needed — building, deploying to physical devices, and running on the built-in Android emulator for phones and tablets.

**Extended platform testing:**
Some targets are not available in Visual Studio's built-in emulator and require **Android Studio**:

- **Android Auto** — tested using the Android Auto Desktop Head Unit (DHU) emulator, available only through Android Studio's SDK tools
- **Android Desktop / ChromeOS** — tested using the large-screen Android emulator in Android Studio
- **Android Automotive OS** — tested using the AAOS emulator (AVD Manager in Android Studio), which simulates a car with a built-in Android system and no phone

Physical devices tested: Android phones, Android TV boxes (used as dedicated in-car players), Bluetooth speakers and car head units.

Between Visual Studio 2026 for development and Android Studio for extended emulator targets, the full platform matrix is covered. No other tooling is required.

---

## 📱 Requirements

- **Android 8 and newer (API 26+)**, `targetSdk` 36
- .NET 10
- Internet connection (Wi-Fi, 4G, 5G)

## 📦 Key Dependencies

### Core (all platforms)

*Versions as of update 6.10.x (6.10.3 onwards); 6.9.3 and older were built on MAUI 10.0.100, CommunityToolkit 15.0.1, LibVLCSharp 3.10.1 and Media3 1.10.1.1.*

| Package | Version | Purpose |
|---|---|---|
| `Microsoft.Maui.Controls` | 10.0.130 | .NET MAUI UI framework |
| `Microsoft.Maui.Essentials` | 10.0.130 | Platform APIs (Connectivity, Preferences, etc.) |
| `Microsoft.Maui.Graphics` | 10.0.130 | Drawing and graphics primitives |
| `Microsoft.Maui.Resizetizer` | 10.0.130 | SVG → platform icon/splash generation |
| `Microsoft.Extensions.Logging.Debug` | 10.0.16 | Debug logging |
| `CommunityToolkit.Maui` | 16.0.0 | MAUI community extensions |
| `LibVLCSharp` | 3.10.2 | C# bindings for LibVLC audio engine |

### Android-only

| Package | Version | Purpose |
|---|---|---|
| `VideoLAN.LibVLC.Android` | 3.7.0-beta | Native LibVLC library (`.so` binaries for ARM and x86_64). **Beta is intentional** — it is the only build with the 16 KB ELF page alignment Google Play requires; 3.6.5 is 4 KB. Google Play accepts and distributes it without issues. |
| `LibVLCSharp` | 3.10.2 | C# bindings for LibVLC — the only VLC wrapper used in this project |
| `LibVLCSharp.Android.AWindowModern` | 3.10.2 | Android surface/window integration for LibVLC |
| `Xamarin.AndroidX.Media3.ExoPlayer` + `.Hls` | 1.11.1 | Plays HLS (`.m3u8`) streams — see the hybrid engine above |
| `Xamarin.AndroidX.Media` | 1.8.0.1 | `MediaBrowserServiceCompat` — required for Android Auto |
| `Xamarin.AndroidX.Lifecycle.*` | 2.11.0.1 | Must be explicitly pinned — see below  Stays on 2.11.0.1 on purpose: 2.11.1 pulls in kotlinx-serialization 1.13.0, on which the SDK's R8 9.4.17 fails on Windows (`InvalidPathException`) |
| `Xamarin.AndroidX.SavedState.SavedState.Ktx` | 1.5.0.1 | SavedState Kotlin extensions (AndroidX dependency) |

> ⚠️ **AndroidX.Lifecycle version pinning — required for build**
>
> `Xamarin.AndroidX.Media` has deep transitive dependencies on AndroidX Lifecycle. Without explicit version pins, NuGet pulls in conflicting versions and the build fails with errors like `Duplicate class kotlin.collections.jdk8.*` or `Cannot resolve symbol 'LifecycleOwner'`.
>
> Add these to your `.csproj`:

```xml
<PackageReference Include="Xamarin.AndroidX.Lifecycle.Common" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.Common.Jvm" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.LiveData" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.LiveData.Core" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.LiveData.Core.Ktx" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.LiveData.Ktx" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.Process" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.Runtime" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.Runtime.Ktx" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.ViewModel" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.ViewModel.Ktx" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.Lifecycle.ViewModelSavedState" Version="2.11.0.1" />
<PackageReference Include="Xamarin.AndroidX.SavedState" Version="1.4.0.2" />
<PackageReference Include="Xamarin.AndroidX.SavedState.SavedState.Ktx" Version="1.5.0.1" />
```

---


## 🖼 Pictures and Playlists — Logos, Covers, PLS and JSON

New in 6.11. The outline below shows how the parts fit together, without the implementation.

### Where the picture comes from

A station needs a picture on the player, the list, the notification, the car screen, the Bluetooth display and the TV. There are several possible sources, so the order matters:

```
            station starts                               new title arrives
                  │                                             │
                  ▼                                             ▼
     ┌─────────────────────────┐                  ┌──────────────────────────┐
     │ own logo set by user?   │── yes ──┐        │ advert, talk, empty?     │── yes ──┐
     └────────────┬────────────┘         │        └────────────┬─────────────┘         │
                  │ no                   │                     │ no                    │
                  ▼                      │                     ▼                       │
     ┌─────────────────────────┐         │        ┌──────────────────────────┐         │
     │ logo found on the web?  │── yes ──┤        │ cover of the right       │── no ───┤
     └────────────┬────────────┘         │        │ record found?            │         │
                  │ no                   │        └────────────┬─────────────┘         │
                  ▼                      ▼                     │ yes                   ▼
     ┌─────────────────────────┐   ┌───────────┐               ▼                 ┌───────────┐
     │ RadioAndroid picture    │   │ that logo │        ┌─────────────┐          │ back to   │
     └─────────────────────────┘   └───────────┘        │ track cover │          │ the logo  │
                                                        └─────────────┘          └───────────┘
```

Two switches change it: **Station logos** off shows the RadioAndroid picture instead of any logo, **Track covers** off keeps the logo while music plays.

### Own station logos

This is an extra: the app looks for logos by itself, and an own picture helps where it finds none or a poor one. The user picks a picture from the phone, the app makes a square copy of it and keeps the copy in its own folder. The picture belongs to the station, so it stays with it when the list is reordered or the station renamed.

What was worth learning:

- **Refuse what cannot look right.** An upright photo loses most of itself in a square, so the app says so instead of cropping it. Fit / fill options were built and removed the same day: they gave users nothing.
- **A transparent logo needs a background,** and one colour does not suit all logos.
- **Old Android versions read photos differently.** Test with large rotated photos on Android 8 and 9.
- **A car takes limited messages.** Many stations with many pictures can exceed what Android Auto accepts at once.

### Why the TV showed the wrong logo

A Chromecast redraws the picture only when the text changes. When the station name went out first and its picture followed a moment later, the TV ignored the picture and kept the previous station's logo, although the phone and the car were right. Since 6.11 the TV follows the station and the song.

> **If your app casts metadata:** check the television itself. The phone shows no sign of this fault.

### Playlist files: PLS or JSON

```
                       ┌──────────────────┐
                       │   Station list   │
                       └────────┬─────────┘
                                │  Save: one file, the user picks the format
                ┌───────────────┴───────────────┐
                ▼                               ▼
     ┌─────────────────────┐        ┌───────────────────────────┐
     │ PLS                 │        │ JSON                      │
     │ names, addresses    │        │ names, addresses,         │
     │                     │        │ favourites, own logos     │
     │ → other players     │        │ → RadioAndroid and RadioA │
     └──────────┬──────────┘        └─────────────┬─────────────┘
                └───────────────┬─────────────────┘
                                ▼
          Load (replaces the list)  ·  Share  ·  Reconstructor PLS (merges several)
```

- **The JSON carries the picture itself, not a path.** A path means nothing on another phone.
- **Loading a PLS does not throw away what it cannot hold:** stations with the same address keep the logo they had. The app asks before a list that would lose favourites or own logos replaces the current one.
- **Android 11 accepts the PLS file type only in its music folders,** so saving to Downloads failed without a message. The JSON written next to it had hidden the fault for a long time.
- **Say when a file fails.** Save, Load and Share used to end in silence; now each error has a message, and only cancelling is silent.

---

## 🎨 Background Skins — Architecture Guide

### What it is

The app ships with six preset background colour skins plus a fully user-designed custom skin. Every skin is a linear gradient (two colours, diagonal direction) layered under a semi-transparent dot pattern. The user switches between them instantly in a side drawer; the custom skin is built live using RGB sliders.

### Why it is built this way

- **Changes are seen at once.** The sliders colour the real screen while they move, so there is nothing to confirm and nothing to guess.
- **The dots have their own transparency.** The same pattern has to stay visible on a light and on a dark gradient.
- **A skin is a small readable file** in the public `Downloads` folder, so it can be kept, copied and shared like a playlist.
- **One place knows the current skin.** Pages come and go in MAUI, and each new one has to look right from its first frame.

MAUI gives the building blocks: `LinearGradientBrush` for the background, `GraphicsView` with `IDrawable` for the pattern.

### How the gradient is applied

```csharp
// Skeleton — structure only, no implementation details

// 1. Data model stored as JSON
record SkinPreset(string StartHex, string EndHex, string DotsArgbHex /*, optional VU block */);

// 2. Singleton service — survives page navigation
class SkinService
{
    public static SkinService Instance { get; } = new();
    public SkinPreset Current { get; private set; } = /* default */;

    // Called by every page on OnAppearing and by the slider handlers
    public void Apply(SkinPreset preset, ContentPage target) { /* ... */ }

    // Persist / restore
    public Task SavePresetAsync(string name, SkinPreset preset) { /* ... */ }
    public Task<SkinPreset?> LoadPresetAsync() { /* ... */ }
}

// 3. Dot-pattern drawable — registered as a static singleton in XAML
class BgDotsDrawable : IDrawable
{
    public static readonly BgDotsDrawable Instance = new();
    public Color DotsColor { get; set; }   // set by SkinService

    public void Draw(ICanvas canvas, RectF dirtyRect)
    {
        // iterate grid positions, canvas.FillCircle(...)
    }
}

// 4. Applying a skin at runtime (called from SkinService.Apply)
void ApplySkin(ContentPage page, SkinPreset preset)
{
    page.Background = new LinearGradientBrush
    {
        StartPoint = new Point(0, 0),
        EndPoint   = new Point(1, 1),
        GradientStops =
        {
            new GradientStop { Color = Color.FromArgb(preset.StartHex), Offset = 0f },
            new GradientStop { Color = Color.FromArgb(preset.EndHex),   Offset = 1f },
        }
    };
    BgDotsDrawable.Instance.DotsColor = /* parse preset.DotsArgbHex */;
    // trigger redraw of GraphicsView
}
```

### Custom skin editor flow

```csharp
// Skeleton — slider handler, no implementation details
void OnCustomSkinSliderChanged(object sender, ValueChangedEventArgs e)
{
    if (_suppressSliderUpdate) return;  // guard during preset load

    var preset = BuildPresetFromSliders();  // read all 10 slider values
    SkinService.Instance.Apply(preset, this);
    RefreshPreviewStrip(preset);            // live preview Border
}
```

---

## 📊 VU Meter — Architecture Guide

### What it is

The VU meter is a real-time audio visualiser rendered entirely in .NET MAUI using `GraphicsView` and `IDrawable`. On Android it is an animation that follows the system volume, not a measurement; RadioA for Windows and Linux measure the real sound. Five independent display styles are available; the user cycles through them with a left/right swipe. Nine colour themes are available; a tap cycles through them.

### Audio data source: there is none

On Android the meter is a simulation. It moves while a station plays and rests when it does not. It never touches the audio path, so it cannot cost a crash.

### Why Android simulates and the desktop versions measure

The difference is not code that was never written. It is what each system asks in return for letting an app
listen to its own sound.

- **Android.** The only public way for an app to read the level of the sound it plays is the `Visualizer`
  API, and `Visualizer` requires the **`RECORD_AUDIO`** permission — the microphone permission — even when it
  is attached to the app's own audio session and never touches the microphone. A radio app would have to show
  the system's "allow this app to record audio?" prompt and declare microphone access on Google Play, where it
  is reviewed as a sensitive permission. For a meter that is decoration, that is the wrong trade: it costs the
  listener's trust and puts the store review at risk. So the store version asks for no such permission and the
  meter is an animation that follows the playback and the volume. Measuring inside the app instead would mean
  an audio callback on both engines (libvlc and ExoPlayer) for the same visual result.
- **Windows.** WASAPI process loopback hands an app a copy of its own output with no permission and no prompt,
  so RadioA for Windows measures the real sound — left and right, five bands.
- **Linux.** PulseAudio (and PipeWire's PulseAudio layer) lets an app read the monitor of its own stream with
  `parec`, again with no permission, so RadioA for Linux measures too.

The Help screen in the Android app says the same in one line: the meter shows that a station is playing, it
does not measure the sound.

### Display modes and colours

Horizontal bars, vertical bars, oscilloscope, LED graph and LED banner, each in nine colour themes. A swipe across the meter changes the style, a tap changes the colours, and a switch in the drawer turns the meter off.

```csharp
// Skeleton — IDrawable contract for any VU mode
class VuHorizontalDrawable : IDrawable
{
    public float[] Bands { get; set; } = new float[5];
    public int ThemeIndex { get; set; }

    public void Draw(ICanvas canvas, RectF rect)
    {
        var palette = VuPalettes.Get(ThemeIndex);  // returns low/mid/high Colors
        for (int i = 0; i < Bands.Length; i++)
        {
            var color = palette.Lerp(Bands[i]);    // map 0..1 energy → Color
            // canvas.FillRectangle(...)            // draw one band bar
        }
    }
}

// Switching modes (swipe handler)
void SetVuMode(int modeIndex)
{
    VuHorizontalLayout.IsVisible   = modeIndex == 0;
    VuVerticalView.IsVisible       = modeIndex == 1;
    VuOscilloscopeView.IsVisible   = modeIndex == 2;
    VuLedView.IsVisible            = modeIndex == 3;
    VuBannerView.IsVisible         = modeIndex == 4;
    _settings.VuMode = modeIndex;
}
```

Everything is drawn with MAUI's own `GraphicsView` and `IDrawable`, without images and without a graphics library. The meter is decoration, so it must stay cheap: no extra package, no extra permission, no effect on the sound.

**Colour themes**

```csharp
// Skeleton — palette lookup only
static class VuPalettes
{
    // 9 palettes × 3 stops each — actual colour values not published
    static readonly Color[][] _palettes = { /* ... */ };

    public static VuPalette Get(int index) => new(_palettes[index % _palettes.Length]);
}

struct VuPalette(Color[] stops)
{
    // Returns interpolated Color for a normalised energy level 0..1
    public Color Lerp(float t) { /* linear blend between stops */ }
}
```

---

## 🎮 How the App Is Driven — One Control Model for Four Surfaces

People ask why a radio app has gestures, and why closing its window does not stop the music. Both
answers come from the same place: where this app actually runs.

**Four surfaces, and only one of them is a phone in your hand.**

- The phone — often with the screen off, in a pocket or strapped to an arm while walking or running.
- An **aftermarket Android tablet bolted into a dashboard** — the 2-DIN head units this app's users
  buy. Not Play-certified, at arm's length, used while the car is moving.
- **Android Auto** — the car draws the interface itself from the app's media browse tree.
- **A Chromecast** on the home network — the television plays the sound and shows the station, and the only
  thing anyone holds is the phone, so the app is both the remote and the player.
- **Bluetooth**, in two flavours. A head unit that sends media keys drives everything from its own
  buttons and the steering wheel, with the text on its display. Cheap units and speakers often pair
  for audio only, with no working transport keys at all — and then the app's own screen is the
  control surface, on a phone or tablet on the dashboard, in a moving car.

**Why big targets and gestures instead of small precise buttons.** That last case decides it: when the
head unit sends no media keys, the driver is aiming at this app's screen, at arm's length, in a moving
car — where a standard 42 dp button is about five millimetres of real target and the hand reaching for
it is not steady. So the whole surface becomes the target instead:

- **double tap on the cover or on a station tile** — play or stop;
- **swipe left or right across the cover or the station card** — previous or next station;
- **swipe across the VU meter** — changes the meter's display mode only, never playback;
- **a tile grid in the station list**, not just rows — a tile can be hit without aiming.

Double tap, not single: a resting hand or a bump in the road must not stop the music.

**In the car, the interface is not the app's at all.** Over Android Auto and Bluetooth, control
arrives through the media session — the car's buttons, the steering wheel, voice search. Nobody
touches the app's own screen there. The same is true of a headset: whatever buttons it has work, so a
phone on an armband never has to come off. And of a Hi-Fi amplifier with built-in Bluetooth: it sends
the same media keys as headphones or the steering-wheel buttons in a car, so the amplifier's own
remote control does next / previous station and play / stop from the sofa.

**And that is why closing the window does not stop the radio.** Playback lives in a foreground
service, so leaving the screen, pressing Back or switching apps only puts the interface away. Tying
playback to the window would mean silence the moment the car switches to navigation or the screen
locks — and worse, a touch through a trouser pocket could start or stop the music.

**So how do you end it?** There is exactly one command that does, and three things worth knowing:

- **Stop in the app** — the red square. It ends the session and lets the service shut down.
- **In the car** — a Stop from the head unit or from Android Auto does the same, through the media
  session.
- **From the lock screen, the notification or a headset button you can pause**, not stop. The card
  carries Previous / Play-Pause / Next on purpose: a fourth action is the kind of growth that once
  pushed session metadata past the Binder limit on older AVRCP head units, and blanked their displays.
- **Swiping the app out of the recent-apps list does not end playback.** The foreground service has no
  `stopWithTask` and no `onTaskRemoved`, so a task swipe leaves the radio playing — which is what a
  car wants, and what a phone in a pocket wants too.

There is deliberately no "Exit" button; on Android it would duplicate Stop and invite exactly the
accident this design avoids.

---

## 🧭 Field Notes — Traps That Cost Days

The deep dives above are the architecture. This part is the opposite: sixteen things that behaved as
if the code were fine. Every one of them was found on a device or in Play Console rather than in a
compiler message, most cost days, and none of them appears in official documentation. They are
written for the next person building Android background audio in .NET MAUI, with or without LibVLC —
the lesson usually outlives the specific API.

A seventeenth, the system font-scale ANR, is already covered above in *Technical Deep Dives § 14*.

---

### 1. libvlc kills the whole process on a malformed HLS playlist

Symptom from the road: the app "closes itself in the car", while Android Auto and Bluetooth keep
showing a playing session, because the sticky foreground service is resurrected while the Activity
is gone. There is no exception to catch — `abort()` inside native code is a SIGABRT, not something
managed code can intercept:

```
adaptive/playlist/SegmentList.cpp:133 assertion "duration" failed
```

It is data-dependent, not version-dependent, and it is **not** a bug in these bindings or in this
app: VLC for Android 3.7.1 installed from Google Play dies with the identical assertion against the
same stream, after the same silent wedge (audio stopped, demux time frozen, no error). Checked
statically too — the Play build's `libvlc.so` carries the same assert string.

**What to do.** There is no libvlc build to move to, so the only answer is to not send `.m3u8` there.
This app became a hybrid: ExoPlayer plays HLS, libvlc plays everything else, and libvlc's 10-band
equalizer was ported into the ExoPlayer path 1:1 so the sound does not change with the engine.

---

### 2. R8 removes the Java that only JNI calls — and video goes black in silence

Enabling `AndroidLinkTool=r8` cut the dex from 21.7 MB to 10.3 MB and broke nothing a smoke test
would notice: playback, Android Auto and Bluetooth metadata all worked. Video did not. The surface
rendered black with no exception and no log line.

**Cause.** libvlc's audio path is pure P/Invoke, so no Java is involved and nothing showed. The video
output is the opposite: it reaches back up into `org.videolan.libvlc.AWindow` **by name at runtime**,
and a JNI lookup by name is invisible to R8. The generated keep rules cover only what the *managed*
binding touches, so `AWindowNativeHandler`, `setBuffersGeometry`, `registerNative` and
`unregisterNative` were all stripped.

**What to do.** Keep the native-facing package wholesale, and verify against R8's `mapping.txt`
rather than by eye (2 surviving `org.videolan` classes before the rule, 26 after):

```proguard
-keep class org.videolan.** { *; }
-keepclassmembers class org.videolan.** { *; }
```

**Lesson:** after enabling a shrinker, test the paths that only native code or the system calls.
Those are exactly the ones no unit test and no quick manual pass will reach.

---

### 3. A poisoned `obj`/`bin` can fake a rendering bug for three days

Every station tile lost its rounded corners. Nothing in the XAML had been touched for three weeks.
`uiautomator` showed the platform view at the right size, but the paint starting 24 px inside it on
every edge — so the measurement agreed that something was clipping, and the code said nothing was.

Eliminated by measurement, one at a time: the item template, the `CollectionView` build, shadows,
hardware layers, density, styles, the pinned AndroidX versions, the source generator, orientation
locking and recycling. The answer came from building a **fresh clone of the same commit in a
different directory**: healthy on the first try. The working directory was healthy again after
`rm -rf obj bin`, and the fault came back when the old `obj` was restored on the same emulator.

**What to do.** When a rendering symptom contradicts the code, build a clean clone in a separate
directory *before* bisecting. `dotnet clean` and "Clean Solution" are not enough — delete the
directories physically. Do not rename `obj` to `obj_old` inside the project, either: the `**/*.cs`
globs will pick it up and the build dies with CS0579.

---

### 4. A missing 32-bit ABI makes the app vanish from the Store — with no error anywhere

Not a crash, not a bug report: on cheap Android 8 tablets — the kind people bolt into a dashboard —
the app **did not appear in Play Store search at all**. No "incompatible" notice. From the developer
side everything is green: published, installs fine on every phone you own.

**Cause.** .NET MAUI's Release default is 64-bit only (`android-arm64;android-x64`), so a 32-bit ARM
device gets no `libvlc.so`, the bundle has no `armeabi-v7a` slice, and Play filters the listing out
entirely.

**What to do.** Ship the 32-bit ARM slice as well and check the ABI splits of the AAB (bundletool or
Play Console → device catalogue) rather than trusting "it installs here". Related, and in the same
family of invisible store rules: Play requires native libraries aligned to **16 KB pages**, which is
why this app ships a deliberately *beta* native dependency — it is the only build that satisfies it.

---

### 5. Pause that never releases the wake lock

The app kept a wake lock for longer than it should. The lock was released on stop, but a pause
released nothing.
A pause is not a stop: the service stays alive and foreground, so the CPU stayed pinned awake with no
audio coming out, for as long as the user left it paused. Every pause path was affected, including
audio-focus loss and a connectivity drop.

**What to do.** Tie wake-lock ownership to *audio actually playing*, not to the service's lifetime,
and check every path where the service outlives playback. Verified with `dumpsys power` across both engines:
acquire on play → release on pause → acquire on resume, with the service still alive and the active
wake-lock list empty.

---

### 6. No `ACTION_AUDIO_BECOMING_NOISY` — the stream plays on to an empty room

Unplug headphones or drop a Bluetooth headset and the route falls back to the phone speaker with the
stream still running, out loud, from a pocket. The app never listened for the broadcast at all.
Nothing crashes, nothing is logged; it is simply rude, and you only notice it on a real device.

**What to do.** Register a receiver, pause, and report `StatePaused` — never `StateStopped`, because
head units drop the play button on STOPPED. Deliberately **no auto-resume** when the route returns:
an earlier build resumed on network/focus and misfired in the obvious place — the driver parked,
walked into the house, the phone joined home Wi-Fi, and the radio started playing on its own.

---

### 7. A media session without `launchIntent` opens somebody else's app

The session was correct in every way that gets checked: active, holding media-button focus, correct
`PlaybackState`, correct metadata, working transport buttons. But tapping the media card in the
notification shade opened a *different* media app. The tempting conclusion — that a MAUI app is
simply less well wired into the system than a Gradle/Kotlin one — was wrong, and expensive.

**Cause and tell.** `dumpsys media_session` showed `launchIntent=null`. With no activity attached to
the session (and no `contentIntent` on the notification), the system card has nowhere to send the
tap and falls back to whatever else is around.

**What to do.** Set the session activity and the notification's content intent, and read
`dumpsys media_session` before theorising: everything else in that dump can be perfect while the one
field that matters is empty.

---

### 8. Android Auto reads position `0` as "draw the progress row at all"

Google reshaped the Android Auto now-playing screen. This app came through unchanged; a test build
with one different value came out with cover art grown to the full height of the card and no progress
row.

**Cause.** The difference was the playback position. For a live stream "unknown" looks more honest, but
Android Auto does not read that field to learn where playback is; it reads it to decide **whether to draw
the progress row**. "Unknown" means "no row", and the freed strip goes to the artwork.

**What to do.** Report a known, standing position. There is a second reason: Bluetooth reads the same
state, and an old head unit can drop the whole status packet when the position is unknown.

---

### 9. Track time on a live stream — built, verified, removed

A real elapsed-time counter was built, worked on every surface, and was deleted again. A live stream
never tells you how far into the song you joined, so after a station switch or a stop/play the bar
could only start from zero on a track that is already half over. Two rescue attempts were rejected
for the same reason, and the standing zero of the previous note is the answer rather than a
placeholder waiting to be improved.

**Lesson worth more than the feature:** a progress bar is a promise about *position*. If the source
cannot supply one, the honest UI is the one that does not pretend.

---

### 10. Voice search: the intent that replays itself, and filler words that cost a threshold

No language model is involved: the assistant does the speech-to-text, strips the app name, and hands
over a bare query through `onPlayFromSearch` / `MEDIA_PLAY_FROM_SEARCH`. Two traps live on the app
side.

**The command that replayed itself.** `OnCreate` handled the intent unconditionally, and a recreated
activity is handed back its **original** intent — so a voice request from an hour ago replays itself
when the system recreates the activity after killing the process. A command has to be
obeyed once, when it is really new. Changing the system font scale is a quick way to reproduce it.

**Filler words are not free.** A loose match counts how many of the spoken words find a counterpart,
so every word the assistant forwards but the user did not mean is an active cost. In the car people
avoid the word "station" (it makes head units hunt for a petrol station) and say "play the **track**
Groove Salad" instead, and the extra word was enough to match nothing with
the name pronounced perfectly. The same words have to be ignored on both sides.
**Articles are the exception:** La Mega, El Dorado, Das Ding and The Beat are *names*, not filler.

---

### 11. The car cannot start the app on its own without a RECENT root

In the car the app had to be opened by hand before anything worked; once running, browsing, transport
and voice were all fine. `OnGetRoot` ignored its `rootHints` and always returned the browse root.

When the system — or a head unit after a restart — wants to know what an app *would* resume, it does
not launch it. It binds to the `MediaBrowserService` with `android.service.media.extra.RECENT` in the
root hints and reads the answer. Ignore the hint and there is nothing to resume, so there is no
session for the car to act on.

**What to do.** Treat that question separately and answer it with the last played station, or with nothing
when there is none. An empty entry would advertise something dead. Test it after a restart of the phone,
and on the shrunk Release build too: only the system calls this path, so a shrinker may remove it.

---

### 12. A stale Resizetizer stamp ships an AAB with no fonts at all

An update built with 0 errors reached Play, and on the devices that installed it every icon was an
empty box and all text had fallen back to Roboto. The package contained no `.ttf` at all; the
previous one contained three. Nothing in the source had changed.

**Cause.** `ProcessMauiFonts` (Microsoft.Maui.Resizetizer) declares **only its stamp file** as
`Outputs`. If the intermediate font folder is gone while `mauifont.stamp` survives — a partial clean,
a design-time build from the IDE — MSBuild finds the target up to date, skips it, and no font ever
becomes an `AndroidAsset`. Images are immune because their target also lists an outputs file.

**What to do.** Guard it in the project file: delete the stale stamp when a font is missing from the
intermediate folder, and fail the build if one is still missing afterwards. More generally — **diff
every release artifact against the previous one** (the `base/assets`, `base/res` and `base/lib`
listings) and account for every difference with a commit. A clean build log proves the build ran, not
that the package is complete.

---

### 13. Setting `UserAppTheme` fans out — and one subscriber can take the process down

Tapping a theme button occasionally closed the app: no dialog, no error, playback gone, seemingly at
random.

```
FATAL EXCEPTION: main
TargetInvocationException
  at Microsoft.Maui.WeakEventManager.HandleEvent
  at Microsoft.Maui.Controls.Application.TriggerThemeChangedActual
  at Microsoft.Maui.Controls.Application.set_UserAppTheme
```

Assigning `UserAppTheme` makes MAUI notify every live `AppThemeBinding` synchronously through
`WeakEventManager`. One subscriber that throws takes the process with it — and the randomness is
simply which bindings happen to be alive, which depends on the pages the user has visited. The exact subscriber is hard to name, because
Release builds trim exception messages.

**What to do.** Bound the assignment and log the whole chain, so a cosmetic tap cannot kill playback
and the next occurrence names the culprit. If you need the inner exception from a Release build, one
build with `-p:UseSystemResourceKeys=false` restores readable messages.

---

### 14. Play's "DEX obfuscation 0%" is written by the .NET SDK, not by your project

Play Console now asks for at least 25% optimisation, shrinking and obfuscation of DEX code, with a
February 2027 deadline. A .NET for Android app reports **0% obfuscation** no matter what the project
says, and nothing in the project can change it: the SDK writes `-dontobfuscate` as the first line of
the R8 configuration it generates (the string is inside `Xamarin.Android.Build.Tasks.dll`). R8 still
shrinks; only renaming is off. The reason is sound — JNI binds managed peers to Java classes **by
name**, so renaming a callable wrapper breaks lookups at runtime.

**Do not strip that line by hand.** The generated keep rules do not cover every field bindings read
by name, and apps that have tried it crash at startup. For a .NET app the payoff would be a console
metric anyway: your own logic ships as IL, not as DEX.

**What to do.** Wait for `AndroidR8ObfuscationMode=private-members`, which renames private and
package-private members only and leaves JNI-visible names alone — merged into `dotnet/android` in
September 2026, default in .NET 11, backported to .NET 10 servicing with `disabled` as the default,
so it has to be set explicitly. Then smoke-test on a device before uploading.

**Update, October 2026.** The switch arrived with .NET for Android SDK 36.1.118 and is set to
`private-members`. Google spelled the requirement out as at least 25 % in **each** of optimisation,
obfuscation and shrinking for an app with more than 10 MB of DEX, so 6.7.6 also turned R8 optimisation back
on, after the same scripted matrix (Android 8, 9, 10, 11, 12, 16, 17) ran clean.

**Update, December 2026.** The console may show a very low figure for a build that meets the requirement.
Run Google's `android analyze <your.aab>` first: if it reports at least 25 % in each column, the build is
fine and the reading is on the console's side. Do not edit build metadata to coax it. The same happens to
native Kotlin apps and is tracked publicly in
[dotnet/android#14211](https://github.com/dotnet/android/issues/14211).

---

### 15. A singleton subscription leaks the whole previous activity

Back exits the app while the foreground service keeps playing, so the process survives; reopening
builds a new Shell and a new page. A singleton service held every previous page through an event
subscription that was taken out once and never removed — and with the page came its native views and
the destroyed activity. Fifteen cycles: activities 4 → 18, views 1160 → 4962, PSS 291 → 365 MB.

**Two things the audit taught beyond the fix.** Unsubscribe in `Window.Destroying`, not in
`Unloaded` — the latter fires on ordinary tab switches and breaks playback started from the list. And
measure with **forced collection**: without it the numbers lie in both directions. On a Release build
on a real phone the fix was working (one live activity in a probe with forced GC) while the heap
still showed eight destroyed activities and 2261 views, because the app on its own only runs small
collections that never reach them.

---

### 16. A deleted asset survives an incremental build — and ships

An unused 13.8 MB video was removed, and the APK built straight afterwards
**still contained it**: a deleted asset lives on in the old `obj` and is packaged again. Nothing in
the build output mentions that a file which no longer exists in the project went into the package.
It disappeared only after `obj` and `bin` were deleted by hand — the same class of failure as note 3.

Worth knowing what it was worth: that one file was ~25% of the download on arm64, more than the Help
screen, every screenshot and the app's own code combined. **Measure what is actually in the package
before guessing where the size went**, and build every release artifact from a clean `obj`.

---

## 👤 Author

**Tomek Masłowski / tmfgroup**
2025–2026

Support the author: [buycoffee.to/toevi](https://buycoffee.to/toevi)
🌐 [tmfgroup.dev/RadioAndroidPro](https://tmfgroup.dev/RadioAndroidPro/)

---

## 📄 License

> 📄 **License:** This documentation is licensed under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/) — free to read, share and reuse with attribution. This repository is documentation only and contains no application source code.

LibVLC is used under the [LGPL license](https://www.videolan.org/legal.html).

Users are responsible for ensuring they have proper access rights to all streams they add.

---

## 🗓 What Changed After 6.6.7

The deep dives above were written up to 6.6.7. These came after it.

| Date (2026) | Version | Change |
|---|---|---|
| 06.10 | | Reconnecting gave up too early when there was no network at all; fixed (GitHub issue #2) |
| 08.10 | | Giving up now says so, in the app and in Android Auto, instead of going silent |
| 12–13.10 | | **Vintage** player style: a hi-fi tower with a VFD display, needle VU meters and metal keys, in silver or black |
| 15.10 | | A crash on the way back into the app, fixed |
| 16.10 | | The station search field could close the app, and was replaced |
| 21.10 | 6.7.6 | Play's DEX requirement met (field note 14) |
| 21.10 | | DUCK and EDIT keys in Vintage; a setting decides whether navigation prompts lower the radio |
| 22.10 | | Favourite star in Android Auto, both ways with the phone |
| 22.10 | 6.7.10 | A copied stream address comes back to the form by itself; `.pls` / `.m3u` links are unwrapped on save |
| 23.10 | 6.7.11 | Switching station with no network plays the new one when it returns; Stop cancels the wait; **Play on start** setting |
| 23.10 | 6.7.14 | Equalizer on/off and favourite star on the Android Auto screen, from Android 13, only while connected to the car |
| 23.10 | | **Rejected:** sound effects from LibVLC; they do not work together with the equalizer |
| 25.10 | 6.7.20 | External audit of the engine: battery use, safer station file, limits on cover downloads |
| 25.10 | | In-app Help checked against the app and corrected |
| 27.10 | 6.7.20–22 | Mobile data fallback repaired; short network blips no longer restart the station |
| 28.10 | 6.7.22 | "Playing via mobile data" no longer stays on after Wi-Fi is gone |
| 29.10 | 6.7.23 | Legal Notice in Help; second audit; privacy policy updated |
| 29.10 | 6.7.23 | Notification tone on every title change, Android 14 and older (GitHub issue #3) |
| 30.10 | 6.8.0 | Station editor: saving under its own name, renaming onto another station, leaving during the URL check; a one-time notice about RadioA for Windows |
| 10.12 | 6.10.0 | Covers taken from the record the song comes from, not a compilation; album title in the app, over Bluetooth and in Android Auto; a second meter in Vintage |
| 11.12 | 6.10.0 | One key design in every screen; Chromecast no longer loses covers after Next; a phone call during a reconnect keeps the audio focus; skins Brown and Black replace Forest and Night |
| 11.12 | 6.10.0 | Station logos come back sooner after a network outage |
| 12.12 | 6.10.3 | **Help closed the app on Android 8:** a card taller than the GPU texture limit (8192 px) kills the process on API 26–27; the card is split and the layer dropped there |
| 12.12 | 6.10.3 | Library update: MAUI 10.0.130, CommunityToolkit 16.0.0, LibVLCSharp 3.10.2, Media3 1.11.1 |
| 16.12 | 6.10.4 | Picking the Custom skin scrolls the settings drawer to its colour sliders, which used to open below the screen |
| 18.12 | 6.10.5 | Tablets rotate freely on Android 8–15, as they already did on Android 16 |
| 21.12 | 6.10.6 | Help: adding a station step by step, with marked screenshots |
| 23.12 | 6.11.0 | Own station logos: a picture from the phone for any station, on the list, in the player, in the car and on the TV; it travels inside the JSON playlist |
| 23.12 | 6.11.0 | Saving a playlist writes one file, PLS or JSON. Fixed: on Android 11 the PLS file was never saved |
| 23.12 | 6.11.0 | Chromecast kept the previous station's logo after Next; fixed |
| 24.12 | 6.11.1 | Playlist screen in two groups: "Your list" (Save, Load, Clear) and "Saved playlists" (Share, Reconstructor) |
| 24.12 | 6.11.1 | The cover goes when its song is over: during talk, an advert or an empty title the station logo comes back instead of the previous song's cover |
| 24.12 | 6.11.1 | Pausing right after Next no longer loses the station logo |
| 24.12 | 6.11.1 | A playlist, equalizer or skin file that cannot be read now gives a message; before, nothing happened |

Versions reach Google Play through internal testing first, so the listing can be behind this table. 6.11.1 is on Google Play since 24.12.2026.

### 6.8 – 6.9: a station search, and a second pass over reconnecting

**What was added.** Until 6.8 the only way to find a station was to leave the app for fmstream.org and copy a
stream address back. The station editor now has **Find Stations**: a search inside the app, on the free
Radio Browser API, by name, country and genre, with a test listen before a station is added. The fmstream.org
button stays, renamed **Find in Web**. The hard part was not the list but the network: public mirrors of the
directory go down without notice, and the search has to work anyway. Some stations also send a whole data record where the title
should be; that text is now tidied into "Artist - Title" before it reaches the screen and the car.

**What the problem was.** Reconnecting worked for a stream that simply dropped, but not for everything that
can happen around it. An external audit of the engine found cases where two things disagreed about whether
the radio should be playing: a pause or a phone call in the middle of a reconnect, a lost network while a
station was still connecting, a play command from the car while a reconnect loop was already running. In
the car one of them showed up for real: the head unit lost the app ("no media source") while the radio
went on playing, with no key working until the app was closed.

**How it was fixed.** Each case was first reproduced in tests or on the Desktop Head Unit, then fixed
one at a time. The radio in the car no longer depends on the car's connection to stay under control.

---

## 📌 Project Status — Maintained

**6.11.1** is in production on Google Play since 24.12.2026. The 6.11 line brings own station logos, a playlist
saved as one PLS or JSON file, a playlist screen in two groups, and TV pictures that follow the station and the
song. The 6.10 line before it brought covers taken from the record the song comes from rather than a compilation,
the album title in the app, over Bluetooth and in Android Auto, one key design across the app, updated libraries,
and a fix for Help closing the app on Android 8. From here on the Android app receives bug fixes and library
updates only. Each change still goes through internal testing first.

**The Windows port is done.** The same C# codebase and the same LibVLC engine run on Windows 11 —
equalizer, metadata, cover art, skins and the sleep timer included, plus a real VU meter that measures
the sound the app plays rather than a simulation. It targets Windows 11 only; Windows 10 is not
supported. It is in the Microsoft Store as **RadioA for Windows**: <https://apps.microsoft.com/detail/9NJPCB908XPS>; the Windows page is
<https://tmfgroup.dev/RadioAndroid-Windows/>.

**There is a Linux version too.** The same playback engine runs on Linux with its own desktop interface
(Avalonia instead of .NET MAUI), as a `.deb` package tested on Linux Mint 22.3. It is **RadioA for Linux**:
<https://github.com/toevi/RadioA-Linux/releases/latest>; the Linux page is
<https://tmfgroup.dev/RadioA-Linux/>.

---

## 🚧 One More Trap: Publishing as a Private Individual

Shipping this app was not only an engineering problem. A personal Google Play account — not a
company — has to clear a set of hurdles that have nothing to do with the code, and they are worth
knowing about before you start:

- **Twelve testers, found by yourself.** A personal account cannot go to production until a closed
  test has run with at least twelve testers who stayed opted in for the required period. For a niche
  app with no audience yet, finding and keeping twelve real people is harder than anything in this
  document.
- **Identity verification.** Address and identity checks on the account, done before anything can be
  published, with their own waiting time.
- **Android Auto review, several times over.** Declaring the app as car-compatible puts it in front
  of a separate review against the car guidelines, and it can take more than one round
  before it passes. Every round costs days and the feedback is terse, so you fix, resubmit and wait again.

None of it changes a line of code, and all of it decides whether anyone ever sees the app. Budget
time for it the way you would for a hard bug.

---

Thank you all — testers, reviewers and everyone who sent a report from the road.
