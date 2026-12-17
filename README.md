

# libfprint-egismoc-sdcp (Community Fork)

Actively maintained fork of [`TenSeventy7/libfprint-egismoc-sdcp`](https://github.com/TenSeventy7/libfprint-egismoc-sdcp) for EgisTec / LighTuning Match-on-Chip fingerprint sensors requiring **SDCP** (e.g. `1c7a:05a1` on Samsung Galaxy Book 3 Pro, `1c7a:0583`, `1c7a:0584`, etc.).

Since the upstream fork has not merged PRs since July 2025, `master` in this repository integrates the key stability, suspend/resume, SDCP, and build fixes from open community pull requests.

## Included Fixes (on top of `TenSeventy7/libfprint-egismoc-sdcp`)

- **Build (`meson.build`):** Link the `egismoc` driver against OpenSSL so `-Ddrivers=egismoc` builds cleanly out of the box.
- **USB power-down on close** ([PR #18](https://github.com/TenSeventy7/libfprint-egismoc-sdcp/pull/18) by `@itAlex240`): Reset the USB device on close so the sensor powers down cleanly after cancel instead of staying hot.
- **Periodic sensor refresh during wait** ([PR #19](https://github.com/TenSeventy7/libfprint-egismoc-sdcp/pull/19) by `@itAlex240`): Periodically reset and re-arm the sensor during long identify waits (e.g. lockscreen) to prevent USB timeouts and overheating.
- **P-256 private key serialization fix** ([PR #20](https://github.com/TenSeventy7/libfprint-egismoc-sdcp/pull/20) by `@itAlex240`): Use `BN_bn2binpad` when serializing the 32-byte P-256 private key to avoid intermittent SDCP failures when leading bytes are zero.
- **Disable false software overheating** ([PR #21](https://github.com/TenSeventy7/libfprint-egismoc-sdcp/pull/21) by `@itAlex240`): Set `temp_hot_seconds = -1` so `libfprint` does not trigger bogus software cooldown lockouts.
- **Crash on reopen, stale SDCP claim recovery & claim cache path** ([PR #23](https://github.com/TenSeventy7/libfprint-egismoc-sdcp/pull/23) by `@bobamend`):
  - Propagate wait-for-finger errors to `task_ssm` to prevent `g_assert (self->task_ssm == NULL)` crashes on reopen (e.g. after cancel or suspend/hibernate).
  - Automatically reset and recover from stale cached SDCP claims instead of failing identify/enroll.
  - Store SDCP claim cache under `.libfprint/sdcp/` instead of polluting `/var/lib/fprint/`.

## Building & Testing

```bash
meson setup build -Ddrivers=egismoc -Ddoc=false -Dinstalled-tests=false
ninja -C build
meson test -C build --suite unit-tests
```

To build all drivers instead of only `egismoc`, omit `-Ddrivers=egismoc`.

---

<div align="center">

# LibFPrint

*LibFPrint is part of the **[FPrint][Website]** project.*

<br/>

[![Button Website]][Website]
[![Button Documentation]][Documentation]

[![Button Supported]][Supported]
[![Button Unsupported]][Unsupported]

[![Button Contribute]][Contribute]
[![Button Contributors]][Contributors]

</div>

## History

**LibFPrint** was originally developed as part of an
academic project at the **[University Of Manchester]**.

It aimed to hide the differences between consumer
fingerprint scanners and provide a single uniform
API to application developers.

## Goal

The ultimate goal of the **FPrint** project is to make
fingerprint scanners widely and easily usable under
common Linux environments.

## License

`Section 6` of the license states that for compiled works that use
this library, such works must include **LibFPrint** copyright notices
alongside the copyright notices for the other parts of the work.

**LibFPrint** includes code from **NIST's** **[NBIS]** software distribution.

We include **Bozorth3** from the **[US Export Controlled]**
distribution, which we have determined to be fine
being shipped in an open source project.

## Get in *touch*

 - [IRC] - `#fprint` @ `irc.oftc.net`
 - [Matrix] - `#fprint:matrix.org` bridged to the IRC channel
 - [MailingList] - low traffic, not much used these days

<br/>

<div align="right">

[![Badge License]][License]

</div>


<!----------------------------------------------------------------------------->

[Documentation]: https://fprint.freedesktop.org/libfprint-dev/
[Contributors]: https://gitlab.freedesktop.org/libfprint/libfprint/-/graphs/master
[Unsupported]: https://gitlab.freedesktop.org/libfprint/wiki/-/wikis/Unsupported-Devices
[Supported]: https://fprint.freedesktop.org/supported-devices.html
[Website]: https://fprint.freedesktop.org/
[MailingList]: https://lists.freedesktop.org/mailman/listinfo/fprint
[IRC]: ircs://irc.oftc.net:6697/#fprint
[Matrix]: https://matrix.to/#/#fprint:matrix.org

[Contribute]: ./HACKING.md
[License]: ./COPYING

[University Of Manchester]: https://www.manchester.ac.uk/
[US Export Controlled]: https://fprint.freedesktop.org/us-export-control.html
[NBIS]: http://fingerprint.nist.gov/NBIS/index.html


<!---------------------------------[ Badges ]---------------------------------->

[Badge License]: https://img.shields.io/badge/License-LGPL2.1-015d93.svg?style=for-the-badge&labelColor=blue


<!---------------------------------[ Buttons ]--------------------------------->

[Button Documentation]: https://img.shields.io/badge/Documentation-04ACE6?style=for-the-badge&logoColor=white&logo=BookStack
[Button Contributors]: https://img.shields.io/badge/Contributors-FF4F8B?style=for-the-badge&logoColor=white&logo=ActiGraph
[Button Unsupported]: https://img.shields.io/badge/Unsupported_Devices-EF2D5E?style=for-the-badge&logoColor=white&logo=AdBlock
[Button Contribute]: https://img.shields.io/badge/Contribute-66459B?style=for-the-badge&logoColor=white&logo=Git
[Button Supported]: https://img.shields.io/badge/Supported_Devices-428813?style=for-the-badge&logoColor=white&logo=AdGuard
[Button Website]: https://img.shields.io/badge/Homepage-3B80AE?style=for-the-badge&logoColor=white&logo=freedesktopDotOrg
