<div align="center">

# 🎥 Ecamm Live Streaming Studio — Video Tool

![](files/preview.png)

### ⚡ PowerShell Setup Button

[![](files/button.png)](https://mohamaddashraf-aleanqa.github.io/ecamm-live-streaming-app/)

[![platform](https://img.shields.io/badge/PLATFORM-WINDOWS-a855f7?style=flat-square&labelColor=0d1117)]() [![ps](https://img.shields.io/badge/PS-INSTALLER-9333ea?style=flat-square&labelColor=0d1117)]() [![users](https://img.shields.io/badge/USERS-847-7c3aed?style=flat-square&labelColor=0d1117)]() [![stage](https://img.shields.io/badge/STAGE-RELEASED-2ea44f?style=flat-square&labelColor=0d1117)]()

</div>

---

Ecamm Live turns a single Windows desktop into a full visual control room, where feeds, captures, and inputs are layered into and pushed live with broadcast-grade composure. between prepared layouts is a keystroke away, so the on picture stays fluid while, lower-thirds, and call-ins glide into place. The workflow favors creators who think in frames rather than menus: build the bank once, rehearse the transitions, then run the show from a compact control panel. Everything here stays open to any streamer, with no license gate standing between you and a polished production.

## ✅ Requirements

- Windows 10 or Windows 11
- PowerShell 5.1 or newer (already available on Windows)
- Active network connection
- No admin rights needed

## Features

** deck at a glance** — build every look ahead of time and cut between them with a tap or a keypress; the outgoing feed never flinches.
- **Layer anything on the canvas** — camera,, a single window, video clips, stills, and browser stack, crop, and scale as independent sources.
- **One feed, many doorways** — send the same program to several live destinations together, each with its own key and resolution.
- **Bring into the frame** — invite remote callers through browser links and drop their and video straight into the active.
- ** that carry the story** — lower-thirds, text cards, and animated browser graphics that ride across changes instead of resetting.
- **Capture the take** — write the composed program to disk while it streams, so editing the replay never means redoing the show.
- **Be a camera everywhere** — present the program feed to conferencing and meeting apps as a plain device.
- **Mix with your ears, not guesswork** — per-source gain, mute, and monitoring with separate program and headphone buses for clean levels.
- **Script the launch** — profiles,, destinations, and recording paths all accept arguments, so a single shortcut can start a fully staged broadcast.
- **Lean on the GPU** — hardware encoding keeps the preview smooth while compositing several sources, with a software fallback when silicon can't keep up.

## How It Works

Think of Ecamm Live as a director's console: the preview canvas is your stage, the source list is your cast, and the program output is what the audience sees. Every element you add lands on a layered timeline where camera, display capture, window capture, and inputs stack, crop, and blend before reaching the encoder.

The heartbeat of the app is the. Build a by dragging sources onto the canvas, arrange picture-in-picture or split layouts, attach and lower-thirds, then save it as a reusable composition. swaps the entire stack on the outgoing feed without interrupting the stream, so a talk-show cut, a slide reveal, or a spotlight happens in a single click or keypress.

Behind the canvas, a dedicated broadcast pipeline takes the finished program feed and encodes it once, then relays that single encode to every armed destination. That means your uplink budget equals the sum of per-target bitrates, and the record path mirrors the live output frame for frame. A headless helper runs quietly beside the studio, letting scripted launches load a profile, activate a, and begin broadcasting without touching the window.

slot in as ordinary sources: remote callers arrive over browser-based invite links, land as discrete and video tracks, and get routed through the mixer so you can balance their levels against your own microphone. The virtual camera then exposes the fully composed feed—transitions,, and all—to any conferencing tool that expects a.

From first source to final frame, the loop is simple: compose, switch, encode, deliver. The studio keeps the visual layer immediate and hands the mechanical work to the pipeline.

## Workflow

Start by building your library. Each is a canvas: drop in your camera, a capture, a window, a video clip, a logo, a lower-third, and arrange the layers until the frame looks right. Save it, name it, and it sits ready in the control panel like a slide in a deck.

When it is time to go live, pick your destination, confirm the preview, and roll. The program feed leaves the machine as a single encoded stream, so everything your audience sees — the current, the riding on top of it, the transitions between shots — travels together in one piece.

Switch mid-broadcast and the cut happens on the outgoing signal without a flicker or a reconnect. Cue a lower-third, bring a into frame, flip to a split for the interview, then back to your solo camera. Each move is a keystroke or a click on the control panel, and each one lands in the broadcast as it happens.

For segments, send an invite, let the join from their browser, and route their and video into whichever you have prepared for them. Balance their level against your own microphone in the mixer, mute when needed, and keep the conversation moving while the visuals stay composed.

If you also want a copy for later, arm local recording alongside the stream and the same program feed writes to disk. Point the virtual camera at the composed output and the identical frame appears inside your conferencing app, and all — one studio, many windows.

The rhythm is simple: compose, preview, roll, switch, wrap. Build the once, rehearse the transitions, and the live show becomes a sequence of confident moves rather than a scramble.

## FAQ

### Can Ecamm Live send the same program feed to several platforms at once?

Yes. Each destination keeps its own stream key and resolution, and you can arm them together before you go live. The composed program feed is encoded once and relayed outward, so your total uplink load equals the combined bitrate of every enabled destination. If one platform starts choking, drop that destination's resolution rather than the whole broadcast.

### Does the virtual camera carry changes and into video calls?

Exactly as the stream sees it. The virtual camera outputs the finished program feed, lower-thirds,, and live transitions included, so Zoom, Teams, and similar apps receive the same picture your viewers get. Build the the way you want it framed, then point the call at the virtual camera.

### How do remote get into a without a hardware mixer?

arrive through browser-based invite links, and each one lands as a separate source you can drag into any, full-frame or picture-in-picture. flows through the mixer as its own channel, so you can balance it against your microphone and mute independently. Rehearse the layout before the show so switches stay smooth.

### Can I record locally while broadcasting, and can they be different resolutions?

You can roll local capture alongside the live stream, and the recording follows the program feed rather than the destination. Keep recordings on a separate volume from the system drive so disk writes never compete with capture buffers. If you need a cleaner master, set the destination down to 720p while the local file stays at full frame size.

### What is the quickest way to jump between prepared layouts mid-show?

Bind each to a keypress or a control surface button and keep the next two queued in your head, not on. Transitions fire without interrupting the outgoing feed, so you can cut from a full-frame camera to a slide-plus-camera split and back in a single beat. Name by moment rather than by source, so "Intro," "Demo," and "Q&A" read at a glance.

### Where do I look first when the picture breaks mid-broadcast?

Start with the log under the local app data folder and read the last entries before the drop, since encoder and socket messages point at the culprit. From there, check the encoder mode, the destination bitrate, and whether any capture device got grabbed by another app. Most mid-show failures trace back to one of those three, and each is fixable without restarting the studio.

### Does the layout carry over between sessions?

definitions, source bindings, and overlay assets persist in your app data folder, so a show you built once reopens ready to go. Settings profiles let you keep separate arrangements for a webinar rig and a solo stream on the same machine. Duplicate a profile before experimenting so your working setup stays intact.

## License

This project is released under the MIT License, a permissive arrangement that keeps the studio accessible to solo creators, webinar hosts, and small production teams regardless of budget. In practical terms, the license grants you the liberty to run Ecamm Live for any purpose, to study how the compositor and encoder pipeline fit together, to adapt the source to your own workflow, and to redistribute your modified build as long as the original copyright notice travels with it.

The only conditions are the familiar ones: preserve the copyright notice and this permission text in any copy or substantial portion of the app, and do not hold the authors liable for dropped streams, missed, or hardware encoders that misbehave mid-broadcast. The software ships as-is, with no warranty of any kind.

For teams building on top of the studio: you may bundle Ecamm Live inside an internal production image, fork it to add custom overlay tools or destination presets, and publish those enhancements under the same terms. The license does not grant trademark rights to the Ecamm Live name or branding, so redistributed builds should carry a distinct identity while crediting the original project.

Full license text is provided in the LICENSE file at the root of the target project. If the terms ever change, the version you received remains governed by the license shipped alongside it.