# MemoryGift Desktop 1.4.1 (Windows x64)

A photo-led album maker running fully locally: choose photographs, arrange moments, add optional captions, detail reveals, questions and voice recordings. Preview the experience; save an editable .memorygift.json draft to reopen, or save an independent .html gift. Neither file requires AI, an account, a server or a paid service after creation. Choose from ten photo-led designs: Heirloom Archive, Postmarked, After Hours, Jubilee, The Sunday Edit, Made of Memories, Little Wonders, A Love Letter, Things We Keep and Between the Leaves. Preview the cover and a photo page; choose any photograph as the cover and revisit any photograph in the recipient album. Existing editable v2 drafts work: all ten existing theme identifiers and photo IDs remain compatible; refreshed designs retain their underlying IDs. Drafts without a theme default to Heirloom Archive. The export is a standalone HTML file: send the file only to its intended recipient, who can save it and use a compatible browser (direct iPhone attachment opening was unsuccessful in a real test; iOS/Android local delivery is not supported reliably. Choose PDF for mobile sharing. The interactive HTML opens in compatible desktop browsers or in a properly hosted private browser viewer). For a recipient who cannot open interactive HTML, Save PDF photo booklet generates a picture-based PDF locally (no selectable text or screen-reader tagging; no audio, voice-note transcript or interaction). The existing script-free HTML booklet provides selectable text and accessibility. Save recipient file creates a data-only .memorygift.gift.json file; the recipient can select Open a recipient gift in MemoryGift to read it locally, without editor or account. This requires access to MemoryGift software; no reader site has been published. Test the gift on the recipient’s device if possible. Do not publish photos to a public site.

Windows 64-bit requires installed Microsoft Edge WebView2 Runtime. Double click MemoryGift.exe or use the per-user shortcut. If Windows presents a trust warning, do not bypass it; the host is locally compiled and unsigned, Microsoft runtime/SDK provenance verified separately. No elevated installation needed. The app denies remote navigation, external resource requests, new windows, camera/microphone permissions, host objects and web messages. The WebView2 profile is InPrivate, recreated on launch and removed on normal close on a best-effort basis. Unexpected system termination may leave temporary traces; exported drafts/gifts and operating-system/browser recent-file records are not encrypted or erased by MemoryGift. Do not share your draft or the gift HTML with unintended recipients.

## Editing and files

- Pick JPEG, PNG, WebP, or GIF (first frame); 8 MiB per source, up to 24 photos and 21 MiB of draft data (30 MiB final HTML cap). Photos are canvas re-encoded on import to JPEG (up to 2000 pixels on the longest side, quality 0.91), including reopened draft photos, with image metadata stripped (a repeat re-encode may slightly reduce quality); originals untouched. High-resolution photos make the best print output; low-resolution originals cannot gain detail.
- HEIC/HEIF is not supported. On iPhone use Most Compatible camera format, export/transfer a JPEG version, or open with a compatible local photo app and save a JPEG copy before choosing it.
- Import your own permitted audio recordings, 8 MiB per file. Embedded audio can retain its original metadata. The app never records microphone audio.
- Save a local editable draft before leaving the app. A draft contains the photos and audio; opening a bad draft or cancelling replacement leaves the current album untouched. The desktop save dialog must complete; the app does not claim a file was saved before the user chooses the destination.
- The recipient gift contains embedded photos/optional audio, caption and interactive reveal/guess controls. It has no visible editor; it is not a private cloud link. Sending a gift discloses its embedded material to the recipient.

## Reproduce

Build-Windows.ps1 compiles a Windows x64 WinForms host against the exact verified WebView2 SDK package and signed compiler/NuGet, using the supplied SDK package path and NuGet executable. The script requires a fresh output directory. Rebuild static HTML with `python3 build.py` in the source directory (Python standard library); run `node --test tests/*.cjs`. See THIRD-PARTY-NOTICES.md. The local desktop package does not modify the separate owner-only web app.

Compact creator steps on desktop and mobile: Photos → Design → Finish, preserving work as you switch. The design step displays ten selectable miniature covers or photo pages and the editor adapts to available width. The recipient story shows the full photograph by default; the optional Fill photo control crops only display, not the shared source. Recipient file and draft formats are distinct and both contain copies of the photo and audio content; they are not encrypted. PDF creates up to 160 square 210 mm pages, 30 MiB, via local Canvas raster rendering (1,800 × 1,800 image pixels per page, about 218 dpi). The same measured art scene creates SVG HTML pages and canvas PDF pages; every theme has original cover, one/two/three-photo compositions, opening notes and closing artwork. Short adjacent photo memories compose into collages; extreme-aspect photographs and quiz/reveals receive dedicated space. Full photographs are contained on their authored pages, with decorative repeat photos optionally cropped. Longer messages flow into continuation pages without silently dropping text. The HTML includes a selectable complete reading view and stores photo data only once. The PDF is raster-only, not professional-print vector artwork. Some rarer scripts or emoji may use fallback glyphs depending on device font support. For searchable/assistive text, choose the HTML booklet. Test real device compatibility before sharing.

## Native regression testing

The Windows-specific QA host is intentionally separate from production and uses only fictional test media. Build it with `tests/native-qa/Build-QA.ps1` against the freshly built app. Run each of `editor`, `draft`, `interactive`, `pdf`, `booklet`, and `recipient` in a fresh process using `MEMORYGIFT_QA_MODE` with `MEMORYGIFT_QA_FIXTURE` set to the absolute `tests/native-qa/fixtures` folder. The QA process overrides only synthetic user dialogs/download destinations, writes mode-specific reports and captures evidence. The independent recipient test uses the exact generated HTML on a blocked-network synthetic local origin. This is not the production installer.

The browser harness `tests/browser-qa.html` runs fictional end-to-end checks only: copy it next to the built `index.html` in an isolated local HTTP preview folder, never include the QA runner in a production distribution. It checks editor viewports from 320 to 1280 pixels, previews, text boundaries, all ten self-contained recipient files and explicitly selected local Canvas print typography, plus generated PDF and HTML booklets. The test suite covers browser and source regressions; independent Windows WebView2 checks are a separate release gate. The QA harness also uses an original fictional coastal photo story in coast.json (not a user-provided photograph).

## Source-only checkout

If you are viewing the archive-based repository layout, download `MemoryGift-1.4.1-source.zip` from the repository and extract it into a fresh directory. It contains the complete reproducible source tree, licensed assets, build scripts and tests; the ZIP is source code, not an application installer. Run the following commands from the directory you extracted.

This public source candidate excludes compiled executables, SDK binaries, WebView2 browser profiles,
generated HTML, generated QA host code, test reports, archives, gift exports and user media.
Original project-owned code is MIT licensed; bundled assets and external vendor components retain separate terms. See LICENSE-SCOPE.md and THIRD-PARTY-NOTICES.md. This is source code, not a signed installer.

Build and run source checks from the repository root using Python 3 and a modern Node.js runtime with the built-in test runner (verified on Python 3.12.16 and Node 24.24.0):

```sh
python -X utf8 build.py
node --test tests/*.cjs
```

The generated HTML is reproducible from this exact source and bundled assets; verify against the release SHA-256 in RELEASE-CHECKLIST.md. This public snapshot replaces one sample photo and therefore differs from the previous private build.
On Windows text newline conversion can change exact HTML bytes; functionality still needs native verification.
For the optional browser harness, copy `dist/index.html` and `tests/browser-qa.html` into a temporary isolated preview directory,
plus `tests/fixtures/coast.json` copied as `coast.json` in that same preview directory (the harness fetches ./coast.json).
Serve locally (not on the public web) with `python -m http.server 8000 --bind 127.0.0.1`.
Open browser-qa.html at that local origin. Keep QA outputs outside the checkout. Do not commit personal or test gift exports.

### Windows x64 build

Use a clean 64-bit Windows environment with Microsoft .NET Framework 4.x, the Microsoft-signed framework compiler,
a Microsoft-signed NuGet executable, and Microsoft Edge WebView2 Runtime.
Download official [WebView2 SDK 1.0.4402.50](https://www.nuget.org/packages/Microsoft.Web.WebView2/1.0.4402.50)
and [NuGet CLI](https://learn.microsoft.com/nuget/install-nuget-client-tools) separately.
Use the [official WebView2 Runtime](https://developer.microsoft.com/microsoft-edge/webview2/) if not installed.
The pinned SDK package hash is checked automatically by Build-Windows.ps1, as are tool signatures.

```powershell
py -3 -X utf8 build.py
node --test tests/*.cjs
.\Build-Windows.ps1 -SdkPackage C:\path\Microsoft.Web.WebView2.1.0.4402.50.nupkg -NuGetExe C:\path\nuget.exe -OutputDirectory C:\path\fresh-output
```

The output folder must not already exist. Use the built-in Windows compiler from Framework64.
Keep the vendor notices and required runtime dependencies with any approved redistribution.
Do not bypass a Windows trust warning. A genuinely clean Windows computer still needs to verify launch and all export/import flows.
Release signing, installer trust and actual device QA are separate from repository readiness.

Generate the native QA-only host from production source before compiling it:

```powershell
py -3 -X utf8 tests/native-qa/MakeQaHost.py
.\tests\native-qa\Build-QA.ps1 -SdkDirectory C:\path\expanded-sdk -AppDirectory C:\path\fresh-output -OutputDirectory C:\path\fresh-qa-output
```

Use separate fresh processes/modes for QA with the fictional source fixtures as detailed above.
Never run QA against an installed user's gift or profile.

### Supported recipients

This is a Windows-native creator, not an iOS, Android or macOS native app.
Interactive HTML is self-contained but direct iPhone attachment opening is unreliable; mobile local HTML is not a supported delivery promise.
A PDF booklet is the reliable visual alternative on phones, with the accessibility and interactivity limitations above.
A separately produced video can be widely playable, but video export is not implemented in this source version.
