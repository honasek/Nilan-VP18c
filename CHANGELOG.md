# Changelog

## 2026.12.24.0

- Follow the blinking T11 auxiliary heater value across one- and two-degree changes. Require two matching display updates per step, correct a skipped target and stop on an unexpected direction, larger jump or cycle.
- Move down toward the separate OFF choice. Keep the exact pre-commit check and independent readback, and never retry an uncertain press.
- Allow more display updates during T11 and T12 edits and report the failing display before cancellation.

## 2026.11.15.0

- Separate initialization from optional polling, and perform at most one due menu scan per cycle: SHOW DATA, one rotating settings group, or alarms. Retain basic state and T15 updates in every cycle.
- Rotate due scans fairly without consuming deferred temperature deadlines during manual panel use. Only a completed SHOW DATA read advances measured-temperature freshness.
- Preserve transport deadlines, connection recovery, command serialization and verified writes. No new entities, Recorder exclusions or dashboard changes.
- Validate scheduling and recovery with synthetic slow I/O on Home Assistant Core 2026.11.1.

## 2026.11.8.0

- Use the native temperature properties for climate, DHW, compressor and auxiliary heater entities on Home Assistant 2026.11 and newer, removing the startup deprecation warnings before the old API is removed in 2027.11.
- Retain legacy aliases only on older Home Assistant versions. Keep entity identities, state attributes, probes and temperature commands unchanged.

## 2026.11.7.0

- Read refreshed LCD frames during menu navigation, value changes and readback. Verify each numeric step; never repeat an uncertain edit or commit.
- Retry only bounded read/navigation and retain the failed phase, setting and display.
- Persist the last completed night result independently of next-night planning, preserving the first command error and legacy journal ownership/window semantics.
- Expose the durable result through the existing status sensor so dashboards and external history templates can retain the last-night outcome.

## 2026.11.5.0

- Use the recurring night-enable helper as night DHW permission independently of the live-delay automatic-control helper. Keep the shared control unlock, T15, telemetry, mutual exclusion and durable recovery guards.
- Document restoring external helper settings across restarts and validate the independent night permission with the native HA adapter.

## 2026.11.4.0

- Add an opt-in cheapest contiguous night DHW target boost with configurable helper inputs, T12 completion, durable restore and mutual exclusion with live delay.
- Resolve HA timezone asynchronously, move setup imports to module scope and expose every external input through selectors. Migrate existing helper mappings without changing sensor choices, entity identities or learned stores.
- Remove household sensor defaults, document assumed power and use registry identities for integration-owned controls. Lead HACS installation with catalog search and retain the pending-catalog fallback.

## 2026.10.28.1

- Require current-target HOTWATER completion evidence and observed temperature comfort before live DHW postponement; counts of learning days alone no longer qualify.
- Freeze one early forecast per real completion, apply a minimum 120-minute margin with an error-based increase, and require observed coverage of the last 72 hours without a T11 comfort breach.
- Use the same effective margin in candidate simulations; reject old plans without fresh readiness evidence and retain both typical/stress and post-use comfort guards.
- Persist bounded hourly comfort evidence and migrate existing shadow stores without discarding thermal learning, forecasts or hysteresis. Collection continues with live control off; no automatic activation or new entities.

## 2026.10.27.1

- Expose a primary unit power switch with actual ON/OFF state, corresponding to the physical panel keys.
- Resume with the native ON key instead of selecting AUTO; route climate turn-on/off and the existing ON/OFF buttons through the same serialized, guarded path.
- Verify a fresh main screen before the key and a final refreshed mode afterwards. Skip redundant keys, retain unknown state for unknown modes and never replay an uncertain write.
- Add synthetic-panel power tests and native HA entity/command checks without switching a real controller.

## 2026.10.26.1

- Let existing installations choose primary and optional backup T15 sensors through the integration options UI. Prefill saved choices, persist explicit backup removal and reload on changed options.
- Prefer explicit options over legacy entry data while preserving existing defaults, gateway settings and entity identities. Keep fresh Celsius/range validation and automatic fallback/recovery; reject duplicate and self-referential T15 selections.
- Use the selected T15 input for the DHW model ambient temperature instead of a site-specific helper.
- Add Czech/English options strings, portable source-selection regressions and a device-free native HA options-flow validation script.

## 2026.10.25.1

- Normalize public thermal reserve against the current compressor DHW setpoint above 30 °C; refresh immediately on setpoint changes while preserving physical profiles and learned parameters.
- Passively observe clean compressor starts/stops, exclude rapid draw crossings, gaps, target changes and controlled leases, and persist thermostat evidence separately from physical learning. Bootstrap from actual retained samples.
- Report measured or explicitly transferred hysteresis with integer-probe uncertainty and per-target evidence counts. A confirmed completed cycle remains reached while cooling within the supported band; compressor-off alone does not imply completion.
- Apply the same reference and observed hysteresis to shadow readiness, reserve and expected/stress scenarios; retain common horizons and whole-window candidate search.
- Show the active reference and passive hysteresis evidence on the existing DHW model dashboard. Add device-free regression coverage; no new entities or Recorder changes.

## 2026.10.25.0

- Ship translations/en.json with the full contents of strings.json so users without a dedicated translation receive English titles, field labels and error messages.
- Validate that the English runtime translation exists and matches strings.json before publishing a release.
- Address the English fallback review feedback in hacs/default#12584. No device-control behavior changes.

## 2026.10.24.1

- Evaluate every scenario through one common horizon, including demand after the readiness deadline: through 09:00 for the night window and 23:00 for the daytime window, or the deadline if later.
- Compare paired terminal tank energy and stratification alongside compressor electricity. Suppress savings when terminal states or delivered service are not comparable.
- Separate a representative whole historical day from a coherent high-demand day scaled by 1.2. Stop stacking unrelated half-hour peaks; retain the explicit daily prior for insufficient history and uncovered bins.
- Scan the entire candidate window every five minutes even when the earliest start fails. Distinguish first target crossing, deadline readiness, continuous holding and subsequent comfort.
- Require both demand profiles and post-deadline comfort for new live-control plans. Preserve learned stores, permissions, default-off controls and existing entity IDs.
- Add portable regression tests, including a real thermal case where an early start fails but a later start succeeds. Validate the adapter and scheduler against HA Core 2026.10.3.

## 2026.10.24.0

- License the repository and installed integration under the standard MIT License, permitting commercial use and redistribution.
- Preserve frodef's original public-domain Unlicense and attribution in the repository and HACS-installed integration.
- Clarify the licensing terms in the README. No device-control behavior changes in this update.

## 2026.10.23.1

- Preserve the deployed polling resilience: an unavailable optional SHOW DATA menu does not invalidate the basic poll; its error remains visible.
- Retain cached telemetry for only the first consecutive transport failure and reconnect on the next poll. Persistent failures still become unavailable.

## 2026.10.21.2

- Refresh and verify each main-screen edit field before changing the room target or fan level; do not trust the preceding ENTER response or pre-edit value.
- Step from the current confirmed value, verify each individual step and confirm the saved value after leaving edit mode.
- Bound delayed-frame refreshes to three no-key requests; never replay uncertain steps or commits. Preserve the coordinator's independent readback and command guards.
- Add synthetic-panel tests for delayed and changed snapshots, wrong fields, limits and uncertain writes.

## 2026.10.21.1

- Wait for both T11/T12 readings before updating the DHW model or refreshing forecasts; skip incomplete samples without a traceback.
- Preserve learned state and mark reserve, forecasts and shadow plans unavailable while waiting; resume automatically when complete readings return.
- Recheck input availability when scheduled work starts and before publishing results. Keep strict physical validation and unexpected-error diagnostics.
- Add a device-free native HA regression check covering missing inputs, recovery and scheduling races.

## 2026.10.20.1

- Mark the live DHW scheduler as a Home Assistant callback so timer and state-change handlers run on the event loop.
- Fix repeated thread-safety exceptions and unawaited `TUVLiveRuntime._tick` coroutine warnings, including when live control is disabled.
- Add a device-free regression check using real Home Assistant timer, state-change and coordinator dispatch.
- Preserve live-control permissions, default-off behavior, target recovery, settings and existing entity IDs.

## 2026.10.19.4

- Add a separate opt-in live DHW delay switch, requiring existing control permissions and shadow collection.
- Apply only learned, fresh full-delay scenarios with reserve and deadline checks, using the existing compressor target and verified serialized commands.
- Persist original-target ownership before writes; restore on cancellation, expiry, restart and disable while preserving manual overrides.
- Keep live control off after reload/restart and expose pending recovery/errors in switch attributes.
- Recompute shadow plans every minute while live control is armed and preserve the original target for forecasts.
- Add policy, persistence, failure and recovery tests.

## 2026.10.19.3

- Prepare the repository for HACS installation and versioned GitHub releases.
- Keep exactly one integration in `custom_components/nilan_cts600`.
- Declare the standard HACS directory layout and the Home Assistant integration type.
- Express the shared pymodbus requirement as a minimum supported version, as required by Hassfest for packages managed by Home Assistant.
- Move the historical upstream guide to `docs/`; retain the original license and attribution.
- Add HACS, Hassfest, repository-layout and thermal-model validation on pushes and pull requests.
- Preserve the deployed integration's runtime code and entity domain.

## 2026.10.19.2

- Import the deployed custom CTS600 integration, including climate presets, separate DHW controls, filter maintenance and the thermal model.
