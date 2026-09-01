# Third-party notices

FtlAccess uses selected ZHL, SigScan, Detours, and HDE32 hook infrastructure
from FTL Hyperspace commit
`b3efd36addddb000bb4242e4ed81a438eee83efc`. Hyperspace is CC BY-SA 4.0;
ZHL retains attribution to Kilburn/FixItVinh; Detours and HDE32 retain their
own notices.

Screen-reader output uses x86 Tolk from official commit
`e5149f0cb6ef9b941673017e0e7b7c409e485fbe` and the official x86 NVDA
2026.1.1 controller client. Tolk is LGPLv3 and the NVDA client is LGPLv2.1.
Their complete license texts are installed with the mod.

Version 1.0 includes only `Tolk.dll` and `nvdaControllerClient32.dll`. The
legacy Dolphin and System Access API DLLs are intentionally excluded, so NVDA
is the only screen reader claimed for this release.

SDL3 and the applicable GNU runtime components retain their own licenses and
runtime exception. The installer includes their required notices. FTL itself,
its executable, data, assets, and saves are not part of FtlAccess.
