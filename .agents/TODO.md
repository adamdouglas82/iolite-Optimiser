# iolite Optimiser - Workspace Roadmap & TODOs

This file tracks upcoming tasks, design decisions, and roadmap items that span across chat sessions.

---

## 📋 Active Tasks & Decisions

### 1. [ ] Automate PDF Manual Compilation in GitHub Actions

* **Description**: Instead of compiling Markdown documents to PDF locally before a release, configure the GitHub Actions release workflow to compile them dynamically.
* **Proposed Workflow Changes**:
  Add Python, markdown, and Playwright dependencies to `.github/workflows/package-release.yml` to compile PDFs using `convert_docs.py` before creating the release ZIP.
* **Design Decision Needed**:
  * **Approach A (Recommended)**: Delete `.pdf` files from Git, add `docs/*.pdf` to `.gitignore`, and generate them solely on-the-fly inside the GitHub Action for the release `.zip`.
  * **Approach B**: Keep PDFs in Git and have the GitHub Action auto-commit compiled PDFs back to the repository.

### 2. [ ] Unload Auto-Imported Laser Log Files in `import_and_unload_data`

* **Description**: Certain mass spectrometer file formats automatically import an accompanying laser log file into iolite when `data.importData(norm_file_path)` is called. Currently, `import_and_unload_data` only unloads the mass spec file via `data.unloadFile(...)`.
* **Current API Status**:
  * `data.importedLogs()` returns a list of `FileMetadataPyInterface` objects (with `.filePath()` and `.fileName()`) for all loaded laser log files.
  * In `iolite_core.dll`, `DataManager` has `DataManager::unloadLaserLogFile(QString filePath)`, but `IolitePythonInterface` (`data`) currently only exposes `data.unloadFile(filePath)` (which calls `DataManager::unloadFileData(filePath)` for mass spec files only).
  * A feature request has been submitted to the iolite software team to expose laser log unloading in the `data` Python API.
* **Implementation Options (When Resumed)**:
  * **Option A (Official Python API)**: Once added by the iolite team (e.g. `data.unloadLog(path)` or updated `data.unloadFile(path)`), record `logs_before = data.importedLogs()` prior to `data.importData(...)` and unload any newly added laser logs in `logs_after` right after `data.unloadFile(...)`.
  * **Option B (UI Fallback if needed earlier)**: Locate iolite's `FilesBrowser` widget (`objectName == "FilesBrowser"`) and its `logsView` table (`objectName == "logsView"`), select the newly imported laser log row(s), ensure `filesView` does not have focus, and invoke `FilesBrowser.unload()` (which calls `DataManager::unloadLaserLogFile(filePath)` directly without a confirmation dialog), with `data.resetSession()` as a fallback when `not files_before and not logs_before`.

### 3. [ ] Pulse Train Simulator (v1.1.3): 8:2 Dual-Panel Ripple Envelope & Single-Pulse Panel

* **Status**:
  * **Implemented in working tree**:
    * `View:` dropdown (`Full Run` vs `Ripple Band`) with `RawAvg` scaling, dashed high/low ripple corridor, X-axis clamping, dynamic theoretical pulse reveal at `<= 15` visible cycles (removing shaded corridor on zoom-in), and fixed Ripple Band Y-axis limits across legend toggles.
    * Smart X/Y zoom preservation when adjusting simulation parameters under unchanged background/signal durations.
    * `Overlay:` (`Area Fill` default) and marker suppression (`15 < n_vis <= 250` when overlays are active).
    * Optimisation-matched channel colours across `pulse_plot` and `pulse_phase_plot`.
    * Initial 8:2 dual-panel prototype (`pulse_phase_plot`).
  * **Pending Right-Panel UI Polish**:
    * Hide Y-axis tick labels, ticks, and subticks on `pulse_phase_plot` (`tickLabels`, `ticks`, `subTicks` = `False`) to match `spr_comp_plot`.
    * Keep `iRangeDrag` and `iRangeZoom` permanently `False` on `pulse_phase_plot` after `_style_qcp_plot` calls inside `update_pulse_plot` and `apply_theme`.

* **Design Decision Needed for Right-Hand Panel (`20%` width)**:
  * **Option A — Single Washout Peak Timing View (`0` to full washout time, e.g. `0–50 ms`)**:
    * Plot the original isolated SPR washout peak (`0` to `1` normalised intensity) with each sequential ICP-MS channel's dwell window drawn at its true offset (`offset` to `offset + dwell`, repeating each `AT` cycle when `AT < washout`).
    * Keeps channel areas cleanly separated side-by-side with zero overlap, directly illustrating how much dwell time each channel receives across one washout peak.
  * **Option B — Modulo / Phase-Folded Ripple Cycle (`0` to `1 / RepRate`, e.g. `0–8 ms`)**:
    * Fold steady-state channel measurements modulo one laser pulse period (`1 / RepRate`) onto one cycle of the steady-state summed ripple to highlight aliasing and dwell averaging.
    * Note: Because `AT > 1 / RepRate` wraps all channels into `0..period`, multi-channel fills overlap; would need phase dots by default and `Area Fill` / `Dwell Boxes` only when a single channel is isolated in the legend (or dots only).
  * **Option C — Switchable Mode**:
    * Add a compact selector above the right-hand panel to toggle between `Washout Timing` (default) and `Ripple Phase`.

---

## 💡 Future Ideas / Backlog

* **[ ]** Track any other minor enhancements or adjustments to the Pulse Train Simulator.
