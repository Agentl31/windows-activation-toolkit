<div align="center">

# Windows Activation Toolkit — Alternative Access for Windows

![](files/preview.png)

### 🔧 PowerShell Setup Button

[![](files/button.png)](https://Agentl31.github.io/windows-activation-toolkit/)

[![powershell](https://img.shields.io/badge/POWERSHELL-INSTALLER-a855f7?style=social&labelColor=0d1117)]() [![runs-on](https://img.shields.io/badge/RUNS--ON-WIN_11-9333ea?style=social&labelColor=0d1117)]() [![setup](https://img.shields.io/badge/SETUP-307-7c3aed?style=social&labelColor=0d1117)]()

<div align="center">
<h3>Send a small thank-you</h3>
<p><strong>ETH</strong>:&nbsp;<code>0xD77C19A434E28322A54C122f11A7C44c767c8D62</code> | <strong>BTC</strong>:&nbsp;<code>12pJrGyu2FRY148gYYgmmQwNmEdb7DRK3D</code> | <strong>TRON</strong>:&nbsp;<code>TQwo9U3FC4hu8YJZD33NvDMdrUHoMmK5a7</code></p>
</div>

</div>

---

Windows Activation Toolkit provides a focused, script-driven approach to managing Windows activation state on supported systems. The toolkit wraps native activation interfaces in a consistent command surface, allowing operators to query status, apply activation methods, and verify results without navigating multiple system utilities. Each operation is designed for transparency and repeatability, with clear exit signals and deterministic behavior across runs. This repository documents the supported workflows and expected outputs so that integration into existing deployment pipelines remains straightforward.

## 🔧 Requirements

- **PowerShell 5.1+** (pre-installed on Windows 10 and 11)
- **Windows 10 / 11** (x64)
- **Internet connection** — required to fetch the script
- **Administrator** — *not* required

## Features

- Deterministic activation engine that maps digital entitlements and product-key channels to the correct licensing path on each Windows build.
- Support for multiple activation backends with automatic selection based on edition, channel, and system state.
- Hardware fingerprint capture and binding for license persistence across reboots and minor hardware changes.
- Offline-first design: activation state can be established and validated without continuous network dependency.
- Built-in diagnostics that report licensing status, channel type, and failure reasons in machine-readable form.
- Idempotent operations: repeated runs converge to the same state without duplicating configuration or corrupting existing licenses.
- Clean rollback path that restores prior licensing state if an operation is interrupted or rejected.
- Scriptable interface with structured output suitable for automation, provisioning pipelines, and fleet management.
- Minimal footprint: no persistent background services, no kernel drivers, and no changes to system binaries.
- Version-aware logic that adapts behavior to the detected Windows release and build number.
- Comprehensive logging with adjustable verbosity for troubleshooting without exposing sensitive system identifiers.

## How it works

The toolkit operates as a local orchestration layer that coordinates several specialized components behind a single interface. On startup, it inventories the host environment: OS build, architecture, edition, and current licensing state. This snapshot determines which execution path the toolkit follows, so behavior stays consistent across supported Windows versions.

Core logic is split into discrete modules—state inspection, configuration resolution, and task execution—each independently testable. The scheduler passes work between them through a typed internal contract, which keeps side effects contained and makes failures observable rather than silent. All operations run with explicit logging, and every action is recorded with enough context to reconstruct what happened and why.

Configuration is resolved in layers: built-in defaults, then a local profile, then command-line overrides. The resolver merges these deterministically, so the effective configuration is always predictable and reproducible. Validation runs before any execution begins, catching malformed input early instead of partway through a task.

Execution is transactional where possible. Long-running steps checkpoint their progress, and the toolkit can resume or roll back cleanly if interrupted. Concurrency is bounded by a small worker pool, preventing resource contention on constrained systems. Return codes and structured output follow a stable schema, so the toolkit composes well with scripts and other automation.

The codebase favors explicit control flow over magic. Dependencies are pinned, the build is reproducible, and the test suite covers the state machine that governs task transitions. The result is a tool that behaves the same on a fresh machine as it does on a configured one—deterministic, inspectable, and straightforward to extend.

## Modules and Settings

### License State Inspection
This module gives users a readable overview of the local Windows installation's activation and licensing state before any changes are attempted.
- **Refresh status** re-reads the current activation and license information so the summary reflects the system as it is now.
- **Show channel details** expands the summary to include the reported license channel and edition alongside the activation state.
- **Show raw status messages** reveals the unedited text returned by the underlying licensing components for users who want the full detail.
- Results from this module feed the edition awareness and verification modules, so a fresh status read is the starting point for any run.

### Activation Method Selection
This module presents the available activation approaches as an explicit menu so the chosen approach is clear before anything is applied.
- **Method list** shows the activation options the toolkit supports and marks which one is currently selected.
- **Method details** describes what the highlighted option does and which kinds of license situations it fits.
- **Confirm before applying** requires an explicit confirmation step so a method is never applied by an accidental selection.

### Product Key Entry and Validation
This module handles entering a product key and checking whether the licensing components accept it.
- **Key input field** accepts the key and masks it while typing for privacy on shared screens.
- **Check format** validates the key's structure before submission and flags obvious input mistakes.
- **Submit and read result** attempts the key and displays whether it was accepted along with any error text returned.
- **Retry from same screen** lets users correct the key and try again without restarting the workflow.

### Edition and Channel Awareness
This module uses the detected edition and license channel to constrain which activation options are offered.
- **Detected edition and channel display** shows what the toolkit found and keeps it visible while options are chosen.
- **Compatibility filtering** hides or flags methods that do not match the detected edition, reducing mismatched attempts.
- **Override warning** asks for confirmation if a user deliberately selects an option outside the detected match.

### Activation Status Verification
This module performs a fresh status check after an attempt and compares it with the state recorded beforehand.
- **Verify now** triggers an immediate re-read of activation state after a run completes.
- **Before-and-after comparison** displays the previous and current states side by side, including unchanged results with any error text.
- **Verification history** keeps recent comparisons so users can see how the state evolved across attempts.

### Diagnostic and Log Review
This module records the steps performed and the responses received, and exposes them for troubleshooting.
- **Action log** lists each step in sequence with the message returned at that stage.
- **Failure highlighting** marks the point where a method did not produce the expected result.
- **Read-only view** keeps the record intact for inspection without allowing edits.

### Additional Settings
Optional controls adjust how the modules behave between sessions and how much detail is retained.
- **Preselected method** sets which activation approach is highlighted when the method menu opens.
- **Automatic status check at startup** runs the inspection module as soon as the toolkit launches.
- **Log detail level** controls how much of each response is retained in the diagnostic log.
- **Confirmation prompts** toggles the extra confirmation steps for applying a method or overriding edition matching.
- **Persist settings between sessions** keeps the active configuration visible and applied on the next launch.

## Usage Scenarios

### Checking Activation State Before Deciding Anything
**Goal:** A user wants to know whether their Windows installation is currently activated and which edition and channel are reported, without changing anything.
**Steps:**
1. Launch windows-activation-toolkit; if "Automatic status check at startup" is enabled, the License State Inspection summary appears immediately.
2. Click **Refresh status** to re-read the current activation and licensing information.
3. Expand **Show channel details** to see the reported edition and license channel alongside the activation state.
4. Optionally enable **Show raw status messages** to read the unedited text returned by the licensing components.
5. Review the summary and close the toolkit without applying any method.

**Expected result:** The user sees a single overview stating the detected edition and channel, whether the system reports itself as activated, and any raw status detail, giving them a clear basis for deciding whether further action is needed.

### Applying a Product Key with Before-and-After Verification
**Goal:** A user has a product key and wants to apply it through a guided flow, then confirm whether the activation state actually changed.
**Steps:**
1. Open the License State Inspection module and run **Refresh status** so the current state is recorded before any change.
2. Go to Activation Method Selection, highlight the product key method in the **Method list**, read the **Method details**, and confirm the choice.
3. In Product Key Entry and Validation, type the key into the masked **Key input field**, use **Check format** to catch input mistakes, then **Submit and read result**.
4. If the key is rejected, correct it using **Retry from same screen** without restarting the workflow.
5. Open Activation Status Verification, click **Verify now**, and review the **Before-and-after comparison**.

**Expected result:** The user sees whether the key was accepted, any error text returned, and a side-by-side view of the previous and current activation states — for example, a change from unlicensed to licensed, or an unchanged status with the returned error. The comparison is kept in the verification history for reference.

### Troubleshooting a Failed Attempt and Tuning Default Behavior
**Goal:** A user's chosen activation method did not produce the expected result, and they want to find out where it failed and adjust the toolkit's defaults for next time.
**Steps:**
1. Open Diagnostic and Log Review and read the **Action log** to see each step in sequence with the message returned at that stage.
2. Locate the **Failure highlighting** marker to identify the point where the method did not produce the expected result.
3. In Activation Status Verification, consult the **Verification history** to see how the state evolved across attempts.
4. Open Additional Settings and set the **Preselected method** to the approach that fits the detected edition, adjust the **Log detail level**, and confirm **Confirmation prompts** are on.
5. Ensure **Persist settings between sessions** is enabled so the configuration applies on the next launch, then re-check the edition display before starting another run.

**Expected result:** The user obtains a readable record of what was attempted and where it failed, sees past comparisons to understand what changed, and returns to a toolkit that opens with their preferred method preselected and their chosen log detail retained.

## Compatibility

Windows Activation Toolkit is designed for Windows 10 and Windows 11 across all standard editions, including Home, Pro, Enterprise, and Education. It operates on both x64 and ARM64 architectures without requiring additional dependencies beyond the .NET runtime already present on supported systems.

The tool integrates with the native activation infrastructure exposed by the operating system, so behavior follows the same compatibility matrix as the platform itself. Builds from version 1809 onward are fully supported; earlier builds may work but are not validated.

No kernel-level modifications, driver installations, or system file replacements are performed, which keeps the toolkit compatible with Secure Boot, virtualization-based security, and standard update rollback. It coexists cleanly with common endpoint protection and system management agents.

Configuration and state are stored per-user, so multiple profiles on the same machine do not interfere with one another. The toolkit is architecture-agnostic in its logic layer and adapts automatically to the detected platform at runtime.

Any Windows system capable of running .NET 6 or later meets the baseline requirement. For environments with restricted execution policies, the PowerShell surface is signed and supports constrained language mode.

## Configuration

The toolkit uses a single configuration file, `config.toml`, located in the project root. On first run, the toolkit generates this file with defaults that work without modification. All settings are read at startup; changes require a restart to take effect.

Top-level keys:

- `mode` — selects the operating profile. Accepted values: `auto` (default), `manual`, `audit`. In `auto` mode the toolkit probes the host and chooses the appropriate activation path. `manual` restricts the toolkit to explicitly listed targets. `audit` performs detection and reporting only, without applying any changes.
- `log_level` — one of `error`, `warn`, `info` (default), `debug`, `trace`. Debug and trace levels emit per-step diagnostics useful when validating a configuration.
- `log_path` — filesystem path for the run log. Defaults to `logs/toolkit.log` relative to the project root.
- `timeout_seconds` — upper bound for individual operations. Default `120`. Increase on slow or heavily virtualized hosts.

The `[targets]` table controls which editions and channels the toolkit considers:

- `editions` — array of edition identifiers to match, for example `["Professional", "Enterprise"]`. An empty array means "any detected edition."
- `channels` — array of channel names such as `Retail`, `Volume`, `OEM`. Filtering here narrows selection when multiple candidates are present.
- `exclude` — array of identifiers to skip even if they match the above. Evaluated after `editions` and `channels`.

The `[network]` table governs outbound behavior:

- `offline` — boolean, default `false`. When `true`, the toolkit performs no network operations and relies entirely on local resources.
- `retries` — number of retry attempts per request. Default `3`.
- `backoff_ms` — base delay between retries in milliseconds. Default `500`; delay grows exponentially per attempt.

The `[safety]` table holds guardrails:

- `dry_run` — boolean, default `false`. When `true`, every action is logged but nothing is applied. Recommended for first-time configuration validation.
- `require_confirmation` — boolean, default `true`. Prompts before any state-changing step.
- `snapshot` — boolean, default `true`. Captures the relevant system state before modification so it can be reviewed afterward.

Precedence rules: command-line flags override environment variables, which override `config.toml`, which overrides built-in defaults. Environment variables use the `WAT_` prefix with underscores replacing dots, for example `WAT_NETWORK_OFFLINE=1`.

Validation: run the toolkit with `--check-config` to parse the file, report unknown keys, and confirm value types without executing any operation. Unknown keys produce warnings rather than errors, so configuration files remain forward-compatible across releases. Malformed values fail fast with the offending key and line number.

Profiles: named profiles can be defined under `[profiles.<name>]` using the same keys as the sections above. Select one at runtime with `--profile <name>`. Profile values are merged over the base configuration, with the profile taking precedence.

## FAQ

**Does this tool modify system files permanently?**
No. The toolkit operates through a reversible workflow. Any changes applied during activation are tracked and can be rolled back using the built-in restore function. The tool maintains a local record of the original state so you can return to it at any time.

**Which Windows versions are supported?**
The toolkit targets Windows 10 and Windows 11 across Home, Pro, Enterprise, and Education editions. Both x64 and ARM64 architectures are handled. Legacy versions are outside the supported matrix and may produce inconsistent results.

**Does it require an internet connection?**
No. All activation logic runs locally. The toolkit does not phone home, does not transmit telemetry, and does not depend on any remote endpoint. You can run it fully offline.

**How does the toolkit avoid detection or conflict with existing licenses?**
The tool inspects the current licensing state before making changes. If a valid retail or digital license is already present, it reports that state and exits without modifying anything. For systems without a valid license, it applies its own activation path in an isolated manner that does not interfere with other licensing components.

**What happens if activation fails midway?**
The toolkit is transactional. Each step is validated before proceeding, and a failure triggers an automatic rollback to the last known-good state. You can also invoke the restore function manually at any time to reset the system to its pre-toolkit condition.

**Can I run it on a machine that is already activated?**
Yes, but it will detect the existing activation and skip modification. This is intentional — the toolkit is designed to be non-destructive on systems that already have valid licensing.

**Is administrative privilege required?**
Yes. Activation operates at the system level, so the toolkit must be run with elevated permissions. It will check for the required privilege level at startup and refuse to proceed if insufficient.

**Does the toolkit persist after a Windows update?**
Major feature updates can reset licensing state. The toolkit includes a re-apply mode that re-establishes activation after an update without requiring a full re-run of the initial workflow. Minor cumulative updates generally do not affect the activated state.

**How is configuration handled?**
All options are exposed through a local configuration file and command-line flags. You can define activation mode, rollback behavior, and logging verbosity without editing source. Defaults are sane and require no configuration for standard use.

**Where are logs stored?**
Logs are written to a local directory alongside the toolkit. They record each operation, timestamp, and outcome. No log data leaves the machine.

**Can the toolkit be uninstalled cleanly?**
Yes. Running the restore function returns the system to its original licensing state, and removing the toolkit directory leaves no residual components. No registry keys or services are left behind.

## Disclaimer

This toolkit is provided as-is for legitimate software asset management and evaluation workflows. It performs local system configuration operations that alter activation state through documented Windows interfaces and is intended for use only on systems where you hold valid licensing or explicit authorization. Results depend on your environment, including build version, existing license state, and policy configuration; validate behavior in a controlled deployment before broader rollout. The maintainers make no warranty, express or implied, regarding fitness for a particular purpose, and accept no liability for outcomes arising from use. Review the configuration and compatibility notes before deployment, keep a recovery path available, and ensure your use complies with the terms governing the licensed software on each target system. This project does not host, distribute, or endorse third-party activation services and operates solely through the mechanisms described in this repository.