# MVP Brief — Accessible Piano Learning App (iOS)

## Project context

An iOS app that lets blind and low-vision musicians learn piano pieces by ear, hands-free, without needing to read sheet music or braille music notation. The user navigates and controls a score entirely through voice and audio.

The need is documented: a 2023 ACM study of 40 blind/low-vision musicians found that acquiring new music through braille or audio requires many cumbersome steps, that amateur musicians overwhelmingly prefer learning by ear, that piano is especially hard because the two hands are notated on separate staves (a single-line braille display can only show one at a time), and that any assistive technology must be **hands-free** so the musician can keep playing while receiving information.

Existing piano apps (Simply Piano, Yousician, Flowkey, Skoove) are effectively unusable with VoiceOver — documented problems include unlabeled buttons, forced landscape orientation, sluggish screen reader response, and in at least one case a sign-in wall that a blind tester could not get past at all.

**This document scopes MVP v1 only.** Business model, content licensing, and the AI teaching layer are explicitly out of scope and noted at the end.

---

## MVP goal

A local-only iOS app that loads a piece of music and lets a blind user navigate, hear, and step through it entirely by voice and audio — no screen required at any point.

**Success = a blind tester, unassisted, can navigate to an arbitrary bar, isolate one hand, slow the tempo, loop a passage, and step through it note by note, without ever asking what is on screen.**

---

## In scope

### 1. Score input
- Input format is **MusicXML** (`.musicxml` / `.mxl`).
- MVP ships with a bundled catalog of ~20 public-domain pieces, pre-converted offline.
- **Recommended approach:** do NOT write a MusicXML parser in Swift. MusicXML is a large, messy spec. Instead, use a small offline Python script (music21) to convert MusicXML into a simplified JSON **lesson package**, and have the app read only that JSON. This keeps the Swift side simple and establishes the lesson package format early, which is reused by the later content pipeline.
- In-app MusicXML import is a v1.1 nice-to-have, not MVP. (Open question below.)

### 2. Lesson package format (design this deliberately — it is the core data model)
Per piece, the JSON should carry:
- Notes: pitch, MIDI number, onset, duration, **hand** (left/right), voice, optional fingering
- Bar boundaries and bar numbers
- Phrase and section boundaries
- Key signature, time signature, tempo marking
- Title, composer, difficulty metadata

Version the schema from day one.

### 3. Playback engine
- Play both hands, **left hand only**, or **right hand only**
- Tempo control as a percentage of written tempo (e.g. 40%–120%), **user-commanded only**
- Pitch must not change when tempo changes (guaranteed by synthesizing from symbolic data rather than time-stretching audio)
- Loop an arbitrary range (bar, phrase, or section)
- Play from an arbitrary point
- Independent volume per hand (useful for "hear the left hand quietly under the right")

### 4. Step mode (the differentiating feature — do not cut this)
Advance through the piece note by note under user control. For each note:
- Announce it in speech: pitch name, octave, duration, and hand
- Sound the note
- Support: next note, previous note, repeat current note, jump to next/previous bar or phrase

This is the atomic unit of learning a passage by ear without a teacher, and it is what makes the app a learning tool rather than a MIDI player.

### 5. Navigation / addressing model
The user must be able to say where they want to go without seeing anything. Support at minimum:
- "Go to bar 17"
- "Back one phrase" / "next phrase"
- "Loop this section"
- "Start from the beginning"

Build this as a proper navigable tree (piece → sections → phrases → bars → notes), **not** a flat note array with a playhead. Retrofitting this later is expensive.

Bar boundaries come free from MusicXML. Phrase boundaries can be roughly segmented by music21 and hand-corrected for 20 MVP pieces in an afternoon.

### 6. Voice control (in-app — this is core, not a bonus)
On-device speech recognition with a small, constrained command grammar. Target commands:
- `slower` / `faster` / `normal speed`
- `left hand` / `right hand` / `both hands`
- `again` / `repeat`
- `next` / `back` (context-sensitive: note in step mode, phrase in playback)
- `go to bar N`
- `loop this` / `stop looping`
- `step mode` / `play mode`
- `stop` / `play`
- `where am I`

**Known technical hazard:** the app's own piano output will bleed into the microphone. This requires echo cancellation via the voice-processing I/O audio unit and careful `AVAudioSession` configuration. Budget real time for this; it is the most likely thing to blow the schedule.

### 7. Control fallbacks (important — developer has no MIDI keyboard)
Because the tight practice loop must be low-latency and voice recognition can fail:
- **External Bluetooth keyboard shortcuts** as the primary zero-latency control path. Many blind users already pair one. Map single keys to the core commands (space = repeat, arrows = next/back, etc.).
- On-screen controls, fully VoiceOver-labeled, as the visual path.
- MIDI keyboard control (using the piano's own low keys and sustain pedal as commands) is **deferred to v2** — it is the best long-term interaction but requires hardware the developer does not currently have. Design the command layer so an input source can be added without restructuring.

### 8. Accessibility requirements (non-negotiable)
- Full VoiceOver support; every element labeled
- **Custom Accessibility Rotor** for swiping between navigation levels (by bar / by phrase / by section / by hand)
- **Never lock orientation** — portrait and landscape both fully functional. Landscape lock was a specific documented complaint about competitors.
- Dynamic Type support up to accessibility sizes
- Sufficient contrast; a dedicated high-contrast/low-vision view
- Target **WCAG 2.1 Level AA** (relevant to future institutional/government procurement under ADA Title II)
- `XCUIAccessibilityAudit` wired into CI from the first commit

### 9. No account system
Ship with **no sign-in at all**. Progress stored locally. This is both an Apple requirement (Guideline 5.1.1(v) prohibits gating non-account features behind registration) and the single highest-friction surface for VoiceOver users.

### 10. Siri App Intents (stretch, not MVP-blocking)
Expose entry-point intents only — "start my Bach lesson", "resume practice". The tight in-session loop stays in-app. Siri is a launcher, not a practice companion.

---

## Explicitly OUT of scope for MVP

| Excluded | Reason |
|---|---|
| PDF / camera input (optical music recognition) | Research-grade problem, poor accuracy, and a blind user can't frame a page photo anyway. Interesting for v3+. |
| Microphone-based note detection ("did the user play it right?") | **Patent risk** — see constraints below. Also less accurate than MIDI. |
| Notation rendering engine | If a low-vision visual score view is needed later, embed OpenSheetMusicDisplay in a webview rather than building one. |
| Backend / API / server | MVP is fully local. No network calls at all. |
| User accounts, sync, CloudKit | Deferred. |
| Licensed / copyrighted repertoire | Public domain only for MVP. Licensing is a separate strategic track. |
| AI-generated teaching scripts | The pedagogy layer is the eventual moat but needs a working navigation substrate first. |
| Android | iOS first; blind users concentrate on iOS. |

---

## Hard constraints

1. **No microphone-based note detection.** Simply Ltd. (formerly JoyTunes) holds US11670188B2 plus an active continuation chain (US11893898, US11900825, US11972693, US12243437, and a 2025 continuation). Their note-recognition engine ("MusicSense") is separately patented. Avoid this space architecturally, not just as a feature decision. A freedom-to-operate opinion on this family should be obtained before significant investment.

2. **Tempo must be user-commanded, never skill-adaptive.** The JoyTunes claim covers adapting playback pace "according to a stored skill level value of the person." A user saying "slower" is not that; auto-adjusting difficulty from tracked performance moves toward it. Keep it manual — cheaper to build and farther from the claim.

3. **No sign-in wall.** See above.

4. **No orientation lock.**

5. **Offline-first.** Pianos live in basements, church halls, and practice rooms with bad wifi. The app must be fully functional with airplane mode on.

---

## Proposed tech stack

### iOS client
| Layer | Choice | Notes |
|---|---|---|
| Language | **Swift 6** | Native required — cross-platform frameworks (Flutter/React Native) degrade VoiceOver fidelity, which is the entire product. |
| UI framework | **SwiftUI**, dropping to UIKit for the practice surface if finer control is needed | |
| Minimum target | **iOS 26** (revisit when iOS 27 ships Sept 2026 — App Intents 2.0 adds multi-turn conversational follow-ups worth adopting) | Blind users generally update quickly |
| Audio | **AVAudioEngine** + two **AVAudioUnitSampler** nodes (one per hand) | Per-hand isolation and independent volume come free from the two-node design |
| Sequencing | **Custom scheduler** driven off a host-time clock, sending noteOn/noteOff to the samplers | `AVAudioSequencer` is the faster path but gives less control over stepping and looping. Custom is recommended given step mode is central. |
| Sound | A licensed-clear piano **SoundFont (SF2)** | Verify the license of any free SoundFont before shipping |
| Speech recognition | **SFSpeechRecognizer** with `requiresOnDeviceRecognition = true` and `contextualStrings` for the command grammar | Private, offline, low latency |
| Echo cancellation | Voice-processing I/O audio unit; `AVAudioSession` mode configured for simultaneous playback + capture | The hard part |
| Speech output | **Pre-rendered announcement atoms** (~100 short clips: "C sharp", "octave four", "quarter", "left hand") concatenated at runtime | Generate once on first launch via `AVSpeechSynthesizer.write()` and cache to disk. Live TTS per-utterance is too slow for note-by-note stepping. Use live TTS only for full sentences. |
| Haptics | **CoreHaptics** for beat and phrase-boundary cues | Optional for MVP; explicitly requested in the research |
| Persistence | Plain JSON files on disk (or SwiftData) | No CloudKit in MVP |
| Testing | XCTest + **XCUIAccessibilityAudit** in CI | |

### Offline conversion tool (developer-only, not shipped)
| Layer | Choice | Notes |
|---|---|---|
| Language | **Python 3.12** | |
| Music analysis | **music21** | MusicXML parsing, key detection, chord/roman-numeral analysis, phrase segmentation. No real Swift equivalent exists — this is why the pipeline is Python. |
| Output | Simplified JSON lesson packages, checked into the app bundle for MVP | |

### Not used in MVP
No backend, no database, no hosting, no auth, no network layer. These arrive with the content pipeline in v2.

---

## Definition of done

A blind tester, using only VoiceOver plus voice and/or Bluetooth keyboard commands, and without sighted assistance:

1. Opens the app and browses the bundled catalog
2. Selects a piece
3. Navigates to bar 17
4. Isolates the left hand
5. Drops tempo to 60%
6. Loops bars 17–20
7. Switches to step mode and walks the passage note by note, hearing each note named and sounded
8. Asks "where am I" and gets a correct answer
9. Never needs to know what is displayed on screen

---

## Open questions to resolve

1. **In-app MusicXML import for MVP, or bundled catalog only?** Bundled is faster and simpler; import lets testers bring their own repertoire, which may generate much better feedback. Recommendation: bundled for first TestFlight, import immediately after.
2. **Phrase segmentation** — how much hand-correction is acceptable vs. accepting music21's automatic output? Affects how "back one phrase" feels.
3. **Command grammar** — should commands be fixed phrases or allow natural variation? Fixed is far more reliable; natural is friendlier. Recommendation: fixed phrases with a handful of aliases each.
4. **Step mode announcement verbosity** — full ("F sharp, quarter note, right hand") vs. terse ("F sharp") with a verbosity setting. Likely needs a user preference.
5. **Which 20 public-domain pieces?** Should span difficulty levels; Bach inventions, simple folk tunes, hymns, and early classical repertoire are likely candidates.
6. **How to source blind testers** — AppleVis and r/Blind are the obvious channels. Testers should be compensated and credited.

---

## Deferred roadmap (context only, not MVP)

- **v2:** MIDI keyboard input as control surface; content pipeline (Python + music21 + LLM script generation + human review); backend API (~4 endpoints, download-then-play); CloudKit sync
- **v3:** AI teaching layer — chunking, pattern recognition ("bars 9–12 are bars 1–4 up a third"), fingering suggestions, chord naming. This is the real moat.
- **v3+:** Refreshable braille music display output (opens eligibility for the Touch of Genius Prize and serves precision needs)
- **Strategic tracks running in parallel:** corporate structure decision (nonprofit vs. hybrid — affects §121 Chafee Amendment content licensing eligibility and philanthropic funding access); freedom-to-operate opinion on the JoyTunes patent family; NLS Music Section partnership exploration
