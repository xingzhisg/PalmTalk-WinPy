# PalmTalk for Windows 11

**Status** — Proposed. The Mac implementation has been reviewed. The Xiaomi Bluetooth Remote Control 2 Pro and the managed Windows laptop have yet to be tested together.

**Recommendation** — Use Python 3.12 in a dedicated, approved Miniforge environment. Start with `python diagnostics.py` to verify the remote. Proceed to `python main.py` if a standard user can receive microphone audio and trigger recording without sending unwanted keys to the active app. Decide on full remote controls separately.

## Preferred implementation

Run the Python source directly. The baseline needs no custom PalmTalk executable, C# compiler, .NET runtime installation or developer tools on the laptop. Use prebuilt packages approved for the target Python version and CPU architecture. Python packages can include native `.pyd` and `.dll` files that require separate approval.

- Keep `diagnostics.py` and `main.py` thin. Both import the same Bluetooth, ATVV and decoding modules from `palmtalk/`. Keep the diagnostics usable without installing speech or UI dependencies.
- Use Bleak for Windows Bluetooth LE and Python's `struct` and `array` modules for ATVV packets and PCM samples. Add Win32 calls through `ctypes` for device-specific Raw Input observation.
- Use Tkinter for settings and preview, and evaluate `pystray` for the notification area. Run Tkinter on the main thread, Bleak on a dedicated asyncio loop and CPU inference on a single worker. Pass events through queues and tag results with a session ID so cancelled work cannot restore an old draft.
- Consider a narrow C# class library through Python.NET only if testing exposes a specific Windows integration gap. Build it off the laptop and verify the compatible runtime, DLL loading and IT approval before adopting it. Keep Python as the entry point.

## First release

The user focuses a text field, holds Voice, speaks and releases. PalmTalk transcribes locally and shows a preview. The user can discard the draft or explicitly insert it into the original field. Submission stays manual.

The first release must work under a standard Windows 11 account with no elevation during setup, operation, updates or removal. Use the built-in Bluetooth stack. Avoid custom drivers, system services, machine-wide configuration and mandatory runtime installers. Keep audio and drafts in memory and off the clipboard. Support English, Mandarin and Cantonese with a bundled multilingual Whisper model.

IT approval may still be necessary to run the app, load native libraries, use Bluetooth services or deploy model weights. If a policy blocks a required capability, document it for IT review. A portable package is subject to the same controls as other software.

## Phase 1 — Test the remote on the target laptop

Deliver the diagnostic script and a short results report before building the settings UI. Use the intended standard account and company-approved package source. Record the Python and Bleak versions, Windows build, CPU architecture, Bluetooth adapter and driver, remote model and firmware if available, and the result of each test.

Run the Bluetooth tests first with only Python, Bleak and its dependencies. Once audio works, add button observation and a small delivery probe. A successful Bluetooth test does not establish that the full application can load Whisper or use UI Automation.

| Test | Procedure | Passing result |
| --- | --- | --- |
| Launch | Run `python diagnostics.py` in the dedicated environment and initialize the Bleak Windows backend. | No elevation prompt, missing dependency or policy block. |
| Pair | Pair in Windows Settings by holding Home and Menu. Reconnect after sleep. | Windows recognizes the remote and the app can find it again. |
| Discover voice service | Enumerate the custom ATVV service and its three characteristics. Subscribe to audio and control notifications before requesting capabilities. | Both subscriptions succeed and the remote offers 16 kHz ADPCM. |
| Capture | Request five seconds of audio directly, then repeat while holding Voice. Decode in memory and show duration, frame count and peak level. | Record which modes work. At least one produces a changing signal and can stop and restart cleanly. |
| Sustained capture | Repeat for 30 and 60 seconds. Exercise the Mac implementation's 10-second keep-alive and compare decoded sample count against elapsed time. | No premature stop or persistent decoding errors. Recording ends at the limit and the next capture succeeds. |
| Observe buttons | With a disposable document focused, compare Voice, OK, Back and arrows against the laptop keyboard. Record remote events, ATVV requests and visible effects in the document. | Identify which gestures generate native actions, whether Voice can operate through ATVV alone, and whether press and release are reliable. |
| Check delivery | Insert sample English and Chinese text in a standard-user editor. Repeat after switching focus before confirmation. | Text appears once in the intended field. A focus change cancels insertion. No Enter is sent. |

Use a test editor that makes F5 and Enter observable. Avoid live prompts and terminals during button tests. Keep diagnostics limited to remote events, timings, counts and errors. Do not log unrelated keystrokes, audio, transcripts or window contents.

### Hardware reference

The Mac code identifies the remote by vendor `0x2717` and product `0x32B8`. Verify how Windows exposes these identifiers and associates the keyboard and Bluetooth interfaces. Do not assume Windows delivers the same raw report layout as macOS.

| ATVV endpoint | UUID | App operation |
| --- | --- | --- |
| Service | `AB5E0001-5A21-4F05-BC7D-AF01F617B664` | Discover |
| TX | `AB5E0002-5A21-4F05-BC7D-AF01F617B664` | Write commands |
| RX | `AB5E0003-5A21-4F05-BC7D-AF01F617B664` | Receive audio |
| Control | `AB5E0004-5A21-4F05-BC7D-AF01F617B664` | Receive events |

### Decide which controls to ship

The Mac app remaps keys on the remote alone to F21. Windows Raw Input identifies the source device, but observing an event does not stop another application from receiving it. A low-level keyboard hook lacks the originating device handle. Timing correlations between the two are insufficient for safe confirmation.

- **Voice works without side effects.** Use ATVV start and stop events when available. Test delayed and duplicate keyboard events. One hold must produce one recording.
- **Voice also sends F5.** Check whether the app can open the remote microphone directly without a physical press. If so, offer an on-screen recording control and document the loss of push-to-talk. If the press is required and F5 leaks, pause the background push-to-talk feature.
- **OK sends Enter or other controls leak.** Use on-screen confirmation and discard. Tell users which physical buttons remain ordinary keyboard keys. Ignoring a button in PalmTalk cannot prevent its native action.
- **Audio works but field verification fails.** Offer preview only for that destination. Keep insertion disabled until the original target can be verified.
- **Execution or Bluetooth access is blocked.** Record the error and affected component or service UUID for IT. Successful keyboard pairing alone does not establish microphone access.

Do not suppress F5, Enter or arrows across all keyboards. A driver-based edition would require a separate deployment decision and falls outside this plan.

## Phase 2 — Build local dictation

Use a separate Windows repository. Before building the settings UI, run `python main.py` with the full dependency set under the standard account. Verify that an approved prebuilt whisper.cpp binding can load its native libraries, accept in-memory PCM, cancel inference and transcribe a known spoken phrase offline. Start with the multilingual base model and CPU inference. Measure latency and memory on the actual laptop.

| Component | Windows approach | Mac reference |
| --- | --- | --- |
| Radio and audio | Windows Bluetooth LE GATT APIs, ATVV negotiation, packet decoding and resynchronization | [Radio](Sources/Radio.swift), [ATVVProtocol](Sources/ATVVProtocol.swift), [ADPCMDecoder](Sources/ADPCMDecoder.swift) |
| Remote controls | Raw Input for device identification where needed, with each action enabled only after testing | [RemoteKey](Sources/RemoteKey.swift), [HIDEngine](Sources/HIDEngine.swift), [KeyRemapper](Sources/KeyRemapper.swift) |
| Recognition | Native whisper.cpp with cancellation, model verification and in-memory PCM | [WhisperWorker](Sources/WhisperWorker.swift), [Recognition](Sources/Recognition.swift) |
| Session and preview | Preserve recording, transcription, preview, cancellation and expiry behaviour | [Controller](Sources/Controller.swift) |
| Text delivery | UI Automation via comtypes for target checks. Evaluate Unicode SendInput via ctypes for verified targets. | [Delivery](Sources/Delivery.swift) |
| Desktop UI | Tkinter settings, tray controls and a non-activating preview using Win32 window styles | [PalmTalk](Sources/PalmTalk.swift) |

Separate microphone readiness, button safety and delivery eligibility. The Mac controller ties destination capture to verified key remapping. Windows needs to support safe on-screen confirmation even when remote remapping is unavailable.

### Acceptance criteria

- Port relevant cases from [Tests/Checks.swift](Tests/Checks.swift), including capability variants, ADPCM edge cases, delayed voice requests, cancellation and disconnect handling.
- Stop recording after 60 seconds. Expire drafts after 90 seconds. Cancel pending delivery on disconnect. Pause and quit clear drafts.
- Verify that the three target languages work offline. Measure cold start and transcription time for short and 60-second clips.
- Recheck the original process, window and editable field immediately before insertion. Refuse password fields, elevated targets and ambiguous destinations. Never retry an uncertain insertion automatically.
- Verify that preview interaction preserves the destination and that changing apps, windows or fields prevents delivery. Test normal keyboard use alongside the remote.
- Confirm that app-managed files contain only approved settings, device selection, program assets and model data. Check diagnostics for sensitive content.

## Phase 3 — Expand application support

Test each integration independently. Document supported versions and behaviours.

1. **Editors and browsers** — Verify multiline insertion, Unicode, selection replacement and focus changes.
2. **Codex desktop** — Validate prompt identity and draft readback. Keep automatic submission disabled unless exact text, window and field verification are reliable and physical Enter leakage is ruled out.
3. **Windows Terminal** — Test tabs, panes and shell prompts with harmless input. Require explicit review, restrict insertion to a single line and leave execution to the user. Omit the Mac idle OK-to-Enter shortcut.
4. **Additional buttons** — Add scrolling, navigation, volume and profile switching individually after checking for duplicate native actions and interference with the laptop keyboard.

## Deployment and release decision

Distribute a versioned source archive or an IT-managed package. Include `environment.yml` for the Python 3.12 environment, pinned `requirements-diagnostics.txt` for the hardware probe and `requirements.txt` for the full application, including the probe dependencies. Use the approved package index or an IT-provided offline wheel directory. Verify installation in a fresh environment without compiling dependencies locally.

From the project directory, with approved package sources configured, use the following planned setup sequence.

```powershell
conda env create -f environment.yml
conda activate palmtalk
python -m pip install --only-binary=:all: -r requirements-diagnostics.txt
python diagnostics.py
```

After the hardware tests pass, provision the approved model and run the full application.

```powershell
python -m pip install --only-binary=:all: -r requirements.txt
python main.py
```

For routine use, test a shortcut to the environment's `pythonw.exe` with the absolute path to `main.py`. Resolve assets relative to the source directory and surface startup errors without requiring a console.

Include the model checksum, licenses and upstream notices. Review the existing [Notices](Notices/) and the redistribution terms for the selected model and Windows binaries. Store settings under `%LOCALAPPDATA%\PalmTalk`. Leave startup at login optional.

Test installation, upgrade, rollback and removal under the same standard account. Verify operation after sleep, Bluetooth reconnect and app restart. Record any required IT deployment steps separately from daily user permissions.

**Release decision** — Ship only the workflows demonstrated on the managed laptop. If only on-screen recording works, label the result as a reduced-control edition. If the remote microphone cannot be accessed under approved policy, stop the remote edition before investing in application integrations.

## Windows platform references

- [Bluetooth GATT client](https://learn.microsoft.com/en-us/windows/uwp/devices-sensors/gatt-client) and [Bluetooth enterprise policy](https://learn.microsoft.com/en-us/windows/client-management/mdm/policy-csp-bluetooth)
- [Raw Input overview](https://learn.microsoft.com/en-us/windows/win32/inputdev/about-raw-input) and [low-level keyboard event fields](https://learn.microsoft.com/en-us/windows/win32/api/winuser/ns-winuser-kbdllhookstruct)
- [SendInput and integrity-level restrictions](https://learn.microsoft.com/en-us/windows/win32/api/winuser/nf-winuser-sendinput)
- [App Control for Business and AppLocker](https://learn.microsoft.com/en-us/windows/security/threat-protection/windows-defender-application-control/feature-availability)
