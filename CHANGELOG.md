# Changelog

All notable changes are recorded here. Format: [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

## [Unreleased]

## [0.1.0a6] - 2026-12-29
### Fixed
- An app muted by headroid gets its sound and vibration back when the session ends. An app with no `PLAY_AUDIO` /
  `VIBRATE` mode of its own was restored to `default`, and Android plays and vibrates only on `allow`, so the app
  stayed silent afterwards, also on the phone's own screen. It is restored to `allow` now. Verified on a Galaxy S25
  Ultra (Android 17, One UI 9).

## [0.1.0a5] - 2026-11-04
### Added
- Playwright-style sync API: `Device.new_page(app)` returns a `Page` (one hidden display, one app) with
  `get_by_text`, `get_by_id` (resource id or React Native `testID`), `get_by_desc`, `locator`, `press`,
  `screenshot`, `wait_for_idle` and `close`. `Locator` actions (`click`, `fill`, `text`) auto-wait for the element
  to be visible, on screen and settled; timeouts raise `headroid.TimeoutError` naming the locator and the closest
  texts on screen. `expect(locator)` adds `to_be_visible`, `to_be_hidden`, `to_have_text`, `to_contain_text` and
  `to_have_count`, retrying until the timeout. Verified on a POCO F6 (sample login, fill replacing text).
- pytest plugin (entry point `headroid`, pytest 7+, extra `headroid[test]`): `headroid_device` and
  `headroid_page` fixtures, `@pytest.mark.headroid("pkg")` / `headroid(app="pkg")`, `--headroid-serial` and
  `--headroid-app`. When a test body fails, the screenshot and UI tree go to `headroid-artifacts/<test id>-<hash>/`
  in the rootdir and into the report and JUnit XML properties. Without a phone the tests are skipped; several
  phones without `--headroid-serial`, or an unknown serial, is a usage error.
- `open_link` works on the hidden display. The device server has a new `app.openUrl` RPC (`Display.open_url(url)`
  in Python, returning the package): it resolves the one app that handles the link and launches it like
  `app.launch` (own task, excluded from Recents, sound and vibration muted, stopped at the end of the session,
  named by the HyperOS freeze message; notifications are not blocked). Refused: a link no app handles, one Android
  would ask about ("Open with"), a URL without a scheme, `intent`, `android-app`, `file`, `content`, `data`, `javascript`, `about`, `tel`, `sms`, `smsto`, `mms`, `mmsto`, `mailto`, `voicemail`, `geo`, `market`
  links, and any link while its app is open on a display the session does not own (the phone's own screen), since
  the app could deliver it into that task. `HeadroidDriver.open_url` uses it instead of a raw `am start` and keeps
  the package in `last_opened_package`; the `headroid-artemis` fork's `open_link` calls it again and names the app
  (`headroid-artemis` 0.1.0a2). Verified on a POCO F6.
### Changed
- `get_by_text` / `get_by_desc` match a case-insensitive substring by default, like Playwright (Android often
  reports button labels in capitals); `exact=True` matches the whole text, case-sensitively.
- The settle rule (visible, fully on screen, same bounds on two reads) is now `headroid.device.Settle`, shared by
  `Display.wait_for` and locators. The allowed/refused key tables moved from the ARTEMIS driver to `headroid.keys`.
- `Display.wait_for` raises `headroid.TimeoutError`, a subclass of the built-in `TimeoutError` (still caught by
  `except TimeoutError`).
### Fixed
- `app.launch` could bring a singleTask or singleInstance activity's existing task, possibly the owner's on display
  0, instead of opening on the hidden display (`FLAG_ACTIVITY_MULTIPLE_TASK` does not apply to them). It now refuses
  while the app has activities on a display the session does not own. Verified on a POCO F6.

## [0.1.0a4] - 2026-11-04
### Added
- `headroid mcp [--serial S]` and the `headroid[artemis]` extra (Python 3.12+): an MCP server for Claude Code,
  Claude Desktop and other MCP clients, built on the `headroid-artemis` fork of ARTEMIS. It exposes only
  `mobile_observe`, `mobile_act` and `mobile_session_end` on the hidden display and needs no LLM API key. Built and
  unit-tested; the agent end-to-end login flow passed on a POCO F6.

## [0.1.0a3] - 2026-11-04
### Fixed
- With the phone's screen off, Xiaomi HyperOS freezes the app under test after about 20 s (`GreezeManager`), so
  reads returned an empty screen. The server now returns error `-32014` naming the app and the fix (Battery saver
  "No restrictions"), and `headroid doctor` gives the same tip on Xiaomi, Redmi and POCO phones. Verified on a
  POCO F6: with "No restrictions" set, locked runs pass.

## [0.1.0a2] - 2026-11-04
### Fixed
- Every session left a task of the app under test in the owner's Recents; opening it started that app on the
  owner's screen. Apps are now launched with `FLAG_ACTIVITY_EXCLUDE_FROM_RECENTS`.
- Reading the UI every second made the owner's app drop frames (UiAutomation now stays connected for 5 s idle).

## [0.1.0a1] - 2026-11-03
First alpha on PyPI: `pip install --pre headroid`.
### Added
- Project charter, architecture, roadmap, capability matrix, clean-room policy and research reports.
- M0 proof of concept on a POCO F6 (Android 16): GO. scrcpy-server patch adding `STEAL_TOP_FOCUS_DISABLED`
  (`device-server/patches/`), results and evidence in `docs/m0/`, first verified device in the capability matrix.
- Implementation plan for the full product (`docs/superpowers/plans/`).
- headroid sample app `dev.headroid.sample` (`sample-app/`) built by GitHub Actions with the debug APK as an artifact.
- M1 device server (`device-server/`): fork of scrcpy-server v4.1 (the M0 patch is now in tree) with JSON-RPC,
  hidden displays, per-display input, screenshots, UI tree and teardown. Unit-tested; not yet run on a device.
- Python host skeleton (`packages/headroid`) and an emulator/phone smoke script.
- Verified on a POCO F6 (Android 16): smoke 8/8, owner typing isolation, crash teardown, effects leakage.
- Sound and vibration of the app under test muted by default (app-ops), restored at stop, teardown and after a crash;
  notifications muted on request (`mute_notifications=True`).
- `Display.wait_for` / `click` / `fill` with settle detection; `headroid doctor`, `devices` and `launch` commands.
- The wheel bundles the server jar; a `release` workflow builds it and attaches it to `v*` releases.
- Several sessions can share a phone: unique server socket, content-named jar on the device, per-server mute records.
### Fixed
- Reading the UI every second reconnected UiAutomation each time, which turns accessibility on for every app and
  made the owner's app drop frames (p99 9 to 38 ms); the connection is now kept for 5 s idle (p99 back to 9 ms).
- A wireless adb drop killed the server (it ran as a child of the adb shell) and left the host waiting; the server
  now runs detached, keeps the session for 60 s, and the host reconnects, also when the phone returns under another
  adb serial.
- Teardown force-stopped the app under test everywhere, killing the owner's copy and other sessions' copies; it
  now stops only apps headroid started that nobody else has open.
- UiAutomation was held for the whole session, blocking other sessions and tools (Appium, uiautomator); it is now
  held only while reading the screen.
- Taps on nodes read mid-transition landed off-display; off-display points are now rejected with a clear error.
- The server stayed alive after the grace-period teardown; it now exits.
