# Validation report

FtlAccess currently has one exact supported research profile: x86 GOG FTL
1.6.22, executable SHA-256
`C2508C4D22350D709095673AB330D0CF35BE31B65C19EC5F84290D554746653C`
and core-data SHA-256
`5A4C570D5D21C2CDB5919C8FFB0B067AAC188D2EBE330A07F1FF824E267061CC`.

## Version 1.0.2 production artifacts

Version 1.0.2 adds the complete audited tutorial guidance, fixes the
tutorial-only Main Menu and Hangar activation coordinates, corrects the
projectile cooldown and drone-state layouts, and filters unassigned hotkeys by
FTL's real zero key value rather than localized text.

The pinned production build passed 229 active-file checks, 63 native source
units, and all 159 registered definitions uniquely, with zero unmatched,
order-dependent, or relocation-sensitive definitions. Its artifacts are:

- `FtlAccess.dll`: 7,465,472 bytes, SHA-256
  `1A14C795C632110B1FD8717850A33F265082DA239DA0826BB28CD5A7AF98BAB6`;
- `xinput1_4.dll`: 715,776 bytes, SHA-256
  `C229E56DBAA1A3C22D82C31480E5EBAF352A57DBDD7E0211905E851FE67A3282`;
- `FtlAccessCompatibility.exe`: 2,260,480 bytes, SHA-256
  `DD2112FC0034AF312A3B941461C6A0D5A2EA69F82D67AF23C35EEF134BB1F906`.

Two consecutive public builds produced the byte-identical
`FtlAccess-1.0.2.exe`: 17,439,093 bytes, SHA-256
`C92BCB69FA6EDF3684564C918A421CEE76B42D209885D0181794D11782F64925`.
It is x86, contains 20 payloads, and packages only `Tolk.dll` and
`nvdaControllerClient32.dll` as speech DLLs.

The exact public installer passed clean installation on the disposable
registered GOG copy, all 20 manifest hashes, diagnostic version 1.0.2 with 159
of 159 unique definitions, duplicate refusal with exit code 7, and complete
removal with exit code 0. The registered `FTLGame.exe` and `ftl.dat` hashes
were preserved. Static inspection found all three new opening-tutorial
guidance strings in both the production DLL and the final embedded package.
Those new spoken sentences remain pending a focused audible NVDA pass; the
underlying tutorial, startup, and normal-quit paths have earlier live coverage.

## Version 1.0.1 unsupported-build reporting

Version 1.0.1 keeps the exact supported profile unchanged and adds a safe path
for legitimate GOG or other builds that do not match it. The installer now
offers to run its embedded compatibility diagnostic on the selected folder.
The diagnostic is extracted only to the Windows temporary directory, writes
`FtlAccess-Compatibility.txt` to the Desktop, exits, and is removed. No runtime,
loader, speech component, manifest, documentation, or other mod file is
installed into the rejected game folder.

The production build passed 224 active-file checks, 63 native source units,
and all 159 registered definitions uniquely, with zero unmatched,
order-dependent, or relocation-sensitive definitions. Current artifacts are:

- `FtlAccess.dll`: 7,450,112 bytes, SHA-256
  `A7E124579D7481DD580F0F2EB72DCE43FE17A8411489BE85DEB17EB745E0EA51`;
- `xinput1_4.dll`: 715,776 bytes, SHA-256
  `C229E56DBAA1A3C22D82C31480E5EBAF352A57DBDD7E0211905E851FE67A3282`;
- `FtlAccessCompatibility.exe`: 2,260,480 bytes, SHA-256
  `C52550DE80F62F9D37B97D325400D81BFAF18C99E7AC1EFB549E41DB27C7C447`.

The public installer was built twice byte-identically. `FtlAccess-1.0.1.exe`
is 17,414,517 bytes with SHA-256
`9303A2338615B120247FDB58851196C2ABCCF6DCE4D026A35643B3EECF360E52`.
It contains 20 payloads and only the approved `Tolk.dll` and
`nvdaControllerClient32.dll` speech DLLs.

The exact installer passed a normal quiet install on the isolated registered
GOG copy, all 20 installed manifest hashes, duplicate refusal with exit code
7, diagnostic version 1.0.1 with 159 of 159 unique definitions, and packaged
removal with exit code 0. Both original game-file hashes were preserved.

An end-to-end rejection test used the registered executable beside a
deliberately mismatched 48-byte data fixture. The installer offered the report
path, its default Yes action produced a Desktop report identifying the build
as unregistered, the installer returned unsupported exit code 6, no mod file
was written to the fixture, and no temporary diagnostic executable remained.
The report contained no username, absolute path, saves, profiles, logs, game
bytes, signature byte patterns, or addresses. The Desktop report and disposable fixture
were removed after validation.

## Version 1.0.0 production artifacts

The final 2026-09-01 production build passed the pinned source, toolchain,
architecture, import, export, provenance, and signature gates:

- `FtlAccess.dll`: 7,443,456 bytes, SHA-256
  `A1F6A1EC9476D91D433F5B5C299058322FF9E28568D471C1715DFD9572E4A5A4`;
- `xinput1_4.dll`: 715,776 bytes, SHA-256
  `C229E56DBAA1A3C22D82C31480E5EBAF352A57DBDD7E0211905E851FE67A3282`;
- `FtlAccessCompatibility.exe`: 2,254,848 bytes, SHA-256
  `67184345CBB1DA25CFBA26EC4AE840EE909705D099A313F6B6C966D0F2D12B69`;
- 159 registered definitions, 159 unique matches, zero unmatched,
  order-dependent, or relocation-sensitive definitions;
- 223 active source files and 63 owned native source units passed validation;
- the opt-in diagnostic speech log is present and mechanically verified off by
  default in production provenance and the CMake cache.

This runtime includes the corrected manual dynamic state for Teleporter, Mind
Control, Hacking, and player Artillery, real successful Defense Drone
interception results, and the sixth F12 diagnostic-log row. The obsolete
`Gameplay accessibility is partial` Start-row announcement and its dead
localization entry are absent from both source and final runtime. The final
runtime completed the public install, diagnostic, duplicate-refusal, manifest,
and removal lifecycle on the isolated registered copy. Naturally occurring
special-system branches remain continuing player coverage rather than being
inferred from that packaging test.

The loader forwards FTL's real XInput calls, verifies both exact game-file
identities before loading hooks, requests `FtlAccess.dll` rather than the
conflicting `Hyperspace.dll` name, and leaves an unsupported game running
without accessibility hooks. Altered executable and altered `ftl.dat` host
tests both produced accessible warnings and did not load the runtime.

## Speech runtime

The complete four-DLL x86 Tolk set was rebuilt from official Tolk commit
`e5149f0cb6ef9b941673017e0e7b7c409e485fbe`. Its NVDA component now comes
from the official NVDA 2026.1.1 controller-client archive. The real packaged
FTL path detected the running NVDA 2025.3.3 instance, initialized speech,
remained responsive, and unloaded Tolk on normal shutdown.

## Installer validation candidate

`scripts/Build-FtlAccess-Installer.ps1` verifies production runtime and Tolk
provenance, x86 architecture, the supported-build registry, notices, and all
20 embedded payload hashes. Its public mode refuses to build while any tracked
release gate is open. Two consecutive validation builds were byte-identical.

Current local candidate:

- `FtlAccess-1.0.0-GOG-Validation.exe`;
- 20 embedded payloads;
- 17,522,443 bytes;
- SHA-256
  `879B7123DB5D392614F17CC585F0A3FEC4396126CB13966864F70164083A3EBB`.

The exact EXE passed clean install into a fresh untouched registered game,
second-install refusal, all payload hash checks, and the packaged diagnostic's
153 unique definitions. The installed real game detected NVDA, remained
responsive, wrote no speech-request trace, and closed normally. The accessible
installed remover rejected an incomplete manifest-owned file set without
changing the installation, then passed normal self-removal. It left no
FtlAccess directory or temporary helper, preserved every original game file
byte-for-byte, and the stock game launched and closed normally afterward.

Unknown game files and an exact game with a conflicting `Hyperspace.dll` were
both rejected without an install manifest or payload mutation. The installer
uses standard Windows dialogs, requests elevation only for an unwritable
selected folder, registers no service or system-wide speech component, and
requires no player-installed development tool.

## Redistributable installer profile

On 2026-08-31 the user selected GPL version 3 only and approved excluding the
uncleared Dolphin and System Access API DLLs from public version 1.0. A distinct
provenance-checked speech package now contains only `Tolk.dll` and the official
NVDA controller client. The installer enforces this profile for public purpose
and cannot use the four-DLL research package for public output.

The final redistributable public installer is `FtlAccess-1.0.0.exe`. It has 20
payloads, is 17,386,241 bytes, and has SHA-256
`0D51076B8657BBAD88B873D0D420446D74667A65F4CB5881351C2AB7DE77524C`.
Two consecutive builds were byte-identical. A read-only PE-resource pass
verified every embedded payload length and SHA-256 and confirmed that only
`Tolk.dll` and `nvdaControllerClient32.dll` are packaged as speech DLLs. The
exact final installer was then installed again on the isolated registered
copy. The user confirmed audible NVDA startup, normal main-menu and New Game
navigation, clean Start-row speech without the removed warning, and normal
quit. All three logs were free of fatal, error, exception, crash, failed, and
unmatched lines. Final removal succeeded and preserved both registered game-
file hashes.

The preceding candidate's embedded and installed manifests had no
`dolapi32.dll` or `SAAPI32.dll`. All 20 installed hashes passed, the exact
GPLv3 and required notices were present, its diagnostic passed 153 of 153
definitions, the game reached a responsive running loop and detected an active
screen reader, and removal restored the exact original game-file hashes.
Details and remaining focused live coverage are in
`docs/redistributable-installer-validation-2026-08-31.md`.

## Public-release boundary

The first public release is deliberately limited to the exact verified GOG
1.6.22 profile. Steam remains recognized but is not a version 1.0 blocker or a
supported build. The cleaned candidate passed its final GOG clean install,
audible NVDA launch, normal quit, duplicate refusal, all 20 installed hashes,
and complete removal while preserving the exact original game files. The
matching publishable source tree, licenses, notices, and reproducible build
inputs are prepared for the GitHub repository, and the final public installer
has been produced. No Steam, other executable, modified game, or gameplay-
overhaul support is claimed.
