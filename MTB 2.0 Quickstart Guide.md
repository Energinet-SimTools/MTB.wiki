## Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

### [2.0.0] - 2026-09-01

#### Added

##### SIPS (System Protection Scheme)
- Dedicated MTB SIPS signal (`mtb_s_sips`) and Integer-to-Binary decoder block in PowerFactory and PSCAD (#302)
- Separate generation and demand SIPS signals: `mtb_SIPS_g` (`out_sips_g`) and `mtb_SIPS_d` (`out_sips_d`), replacing the single `mtb_SIPS` signal (#310)
- `SIPS_future_use` bit for future arming/enable logic, replacing `SIPS_notused` (#311)
- `guideSIPS` function in the plotter for active power ceiling decoding from SIPS binary output (#300, #317)
- Ramping logic for SIPS release and reduction in `guideSIPS` (#325)
- Delayed SIPS ramp-down logic via `guideSIPS2` with configurable delay and linear down-ramp (#328, #329)
- SIPS demand test cases (1043, 1044, 1087, 1088) added to `figureSetup.csv` and `testcases.xlsx` (#317)
- SIPS figures with y-labels and PGB templates for generation and demand in `figureSetup.csv` (#302, #317)

##### New Signals and Parameters
- Q(U) droop signal (`QuDroop`) and `Qudroop0` initial setting for reactive power control (#202)
- Available power signal (`Pavail`) and `Pavail0` initial setting (#202)
- Main Transformer Grounding parameter (`MtrfrGnd`) with `MtrfrGnd0` initialization and output signal (#202)

##### Plotter
- Multiprocessing support in the plotter for significantly faster report generation (#229, #230, #231, #232, #233, #234, #235, #238)
- New cursor metrics for evaluating simulation results (#188, #190, #191, #192, #194, #195, #197, #200)
- Ideal reference waveforms overlaid on figures (#188–#200)
- Multiple columns with legends in HTML reports (#179)
- `psoutPathMTB` configuration option for when the MTB block is not on the PSCAD main canvas (#264)
- Automatic determination of the MTB location in `.psout` files (#270)
- `findPsoutSignalPath` now returns all matching signal paths instead of only the first (#293)
- FRT state handling with voltage hysteresis and updated Iq0 calculation in `genGuideResults`

##### PSCAD
- Support for running PSCAD as an external client with configurable Fortran compiler and workspace settings via `config.ini` (#239)
- `batch_execute_pscad.py` script for batch execution of PSCAD simulations to work around out-of-memory (OOM) issues (#243)
- PSCAD OOM recovery: `recover_psout_files.py` script to rename and recover `.psout` files after a PSCAD crash (#211, #213)
- CSV export of case rank and task ID for OOM recovery tracking (#211, #213)
- MTB can now be placed in a PSCAD subfolder rather than on the main canvas (#203)
- PGB (Plotter Group Block) synchronization with `figureSetup.csv` via `pscad_synchronize_pgbs.py`, including automatic disabling of unused signals (#273, #274)
- PSCAD tracing and state animation disabled by default; only in-use channels enabled (#263)

##### PowerFactory
- Option to organise study cases and variations into a dedicated subfolder in PowerFactory (#319)

##### Utility Scripts
- `list_psout_signals.py`: list all signals contained in a `.psout` file (#279)
- `clean_project_definitions.py`: clean up project definitions in a PowerFactory project (#297)
- `convert_psout_to_csv.py` (moved from root and renamed from `psout_to_csv.py`) (#283, #284)

##### Co-location
- Initial framework for co-location case handling in `Case` and `PlantSettings` classes and `testcases.xlsx` (#300)

#### Changed

##### Naming and Terminology
- SIPS event types renamed for clarity: `SIPS` → `SIPS Generation` (RfG cases) and `SIPS Demand` (DCC cases) (#310, #317)
- Case names updated from `SystemGuard`/`SystemProtect` to `SIPS` for consistency (#202)
- Q(U) rise/fall time parameter renamed to **Q(U) response time** (#253)
- Unit measurement signal naming simplified: `$Unit$` replaced with `Unit` in PSCAD (#287)
- `psout_to_csv.py` moved to `utility_scripts/` and renamed to `convert_psout_to_csv.py` (#283, #284)
- `psoutRecovery` script renamed to `recover_psout_files.py` for consistency with naming conventions (#272)

##### PowerFactory
- Updated to **PowerFactory 2025 SP4** (`execute_pf.py`) (#244)
- PowerFactory `.pfd` file exported in **2025 format** (#303)

##### PSCAD
- Improved port handling to filter PSCAD connections based on the current user, preventing port conflicts in multi-user environments (#330)
- Optimized XML parsing in `_parseProjectXML` for improved performance and reduced latency when resolving PGB signal paths (#334)
- Enhanced `updateUMs` function for improved performance and flexibility; verbose output disabled by default (#334)
- Updated Fortran compiler version list in `config.ini` for clarity and accuracy (#335)
- Updated PSCAD setup example to reflect recent MTB changes (#337)

##### Requirements
- `requirements.txt` split into separate files for MTB and the plotter (#305, #306)
- Added `mhi.pscad` to requirements (#241)
- Relaxed version constraints for `plotly`, `kaleido`, and `tsdownsample` to allow newer releases

##### Plotter
- Kaleido compatibility updated to support both the older fast version and the newer, slower version (#266, #323, #324)
- Removed deprecated `engine` parameter from `write_image` calls (#331)
- `psoutPathMTB` configuration removed from `read_configs` (now determined automatically) (#270, #271)

##### Configuration
- `config.ini` documentation updated for clarity and accuracy (#336)
- `config.ini` updated with examples for running PSCAD as an external client, configuring Fortran, and default GitHub project settings (#239, #246)

#### Fixed

##### PSCAD / psout Processing
- `process_psout.py` fixed to correctly handle multi-dimensional PSCAD signal arrays (#214, #215)
- Fixed crash when `psoutPathMTB` is empty; missing signals in `.psout` are now ignored without exiting (#265)
- Fixed automatic PSCAD certificate acquisition to ensure the volley requirement is met (#240)
- Fixed `execute_pscad.py` to not crash when no Fortran version is specified (#258)
- Fixed `pscad_synchronize_pgbs.py` to execute correctly from the MTB folder (#281)
- Fixed `pscad_synchronize_pgbs.py` failure when the project was not saved before script execution (#288)
- Fixed PGB `mtb_s_pref_pu` that was accidentally disabled (#289)

##### PowerFactory
- Fixed garbage output in MTB `execute.ComPython` (line 218) (#207)
- Fixed Check PowerFactory Model script for state variable derivatives (#208)
- Fixed Main Transformer Grounding (`MtrfrGnd`) condition check in setup function (#262)
- Fixed logic for DCC cases where `Pavail0` and `MtrfrGnd0` are not used in the test case sheet (#236)

##### Plotter / HTML Reports
- Fixed first HTML plot cell being too wide before the browser window is resized (#186)
- Fixed image plots broken by the introduction of multiple-column HTML layout (#185)
- Fixed duplicate signal names in `process_psout.py` (#183)
- Fixed default Unit Measurement EMT signal name (#182)
- Fixed bug with non-legacy naming in `guide_functions` library (#299)
- Fixed `psout_to_csv.py` that was broken after `process_psout.py` was updated (#290)
- Fixed HTML syntax error: missing closing tag on the `mtb.css` stylesheet link (#327)
- Fixed array conversion to use `np.array` for compatibility with pandas 2.0+ (#332)
- Suppressed spurious warnings from `choreographer.utils._tmpfile` logger (#333)

##### Utility Scripts
- Fixed `compare_component_data_with_pscad.py` to ignore geometric models (#189)
- Fixed `get_dsl_checksums.py` minor bug (#180)
- Fixed `sys.exit(1)` call that incorrectly used `os.exit(1)` (#296)

##### General
- Fixed Python 3.7.x compatibility issue caused by `pypdf` (#267)
- Fixed `Pavail0` assignment logic in the setup function (#202)
- Fixed bug in the test case sheet for custom cases (#242)

---

### [1.1.2] - 2025-06-18

_See repository history for earlier release notes._

---

## Welcome to the MTB

**MTB** (**M**odel **T**est **B**ench) is a test bench for automating grid compliance simulation studies in both PowerFactory and PSCAD, with external plotting and comparison of RMS and EMT results. MTB is intended to help facility owners and model providers evaluate simulation model behaviour in the context of Danish grid-code requirements and Energinet simulation model requirements.

MTB includes predefined case sets for:

- RfG (Requirements for Generators)
- DCC (Demand Connection Code)
- Unit testing
- Co-located generation and demand cases (*Not yet fully configured in MTB 2.0*)
- Custom user-defined cases

### MTB Workflow

1. Configure the testcase workbook to test various requirements in e.g. EU 2016/631 with specific relevance to the Danish NC RfG
2. Set up the MTB in PowerFactory and execute the selected simulation cases
3. Set up the MTB in PSCAD and execute the selected simulation cases
4. Plot and compare RMS and EMT results making use of among other things, analytically calculated guide curves, cursor metrics, and visual inspection
5. Determine if the plant models adheres to the applicable grid code

<p align="center">
	<!-- <img src="https://github.com/user-attachments/assets/2264d07d-e99f-46ab-bbb1-4dceddcc614b" width="800" height="210" alt="MTB workflow from testcase workbook to simulation and plotting"> -->
	<img width="1324" alt="image" src="https://github.com/user-attachments/assets/3c3156c3-f606-440a-aff6-ad152179422a" />
</p>

> [!IMPORTANT]
> Using MTB is not a guarantee of model compliance. The plant owner remains responsible for ensuring that models comply with the requirements applicable at any time.

### MTB Quickstart [Wiki ](https://github.com/Energinet-SimTools/MTB/wiki)Guides

| Section | Page                                                                                                                        | Purpose                                                                                   |
| ------- | --------------------------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------- |
| 1       | [Quickstart Testcases Workbook Guide](https://github.com/Energinet-SimTools/MTB/wiki/1.-Quickstart-Testcases-Workbook-Guide) | Configure`testcases.xlsx`, case sheets, settings, and event types.                      |
| 2       | [Quickstart PowerFactory Guide](https://github.com/Energinet-SimTools/MTB/wiki/2.-Quickstart-PowerFactory-Guide)             | Set up and execute MTB cases in PowerFactory.                                             |
| 3       | [Quickstart PSCAD Guide](https://github.com/Energinet-SimTools/MTB/wiki/3.-Quickstart-PSCAD-Guide)                           | Set up and execute MTB cases in PSCAD.                                                    |
| 4       | [Quickstart Plotter Guide](https://github.com/Energinet-SimTools/MTB/wiki/4.-Quickstart-Plotter-Guide)                       | Configure and run the MTB plotter.                                                        |
| 5       | [Quickstart Guide Curve Generation](https://github.com/Energinet-SimTools/MTB/wiki/5.-Quickstart-Guide-Curve-Generation)     | Understand analytical guide curves generated by the plotter.                              |
| 6       | [Quickstart Cursor Metrics](https://github.com/Energinet-SimTools/MTB/wiki/6.-Quickstart-Cursor-Metrics)                     | Configure and interpret cursor metric tables.                                             |
| 7       | [Quickstart Python Utility Scripts](https://github.com/Energinet-SimTools/MTB/wiki/7.-Quickstart-Python-Utility-Scripts)     | Use helper scripts for model checks, data extraction,`.psout` inspection, and recovery. |

### MTB Appendices [Wiki ](https://github.com/Energinet-SimTools/MTB/wiki)Guides

| Appendix | Page                                                                                                    | Purpose                                                                                         |
| -------- | ------------------------------------------------------------------------------------------------------- | ----------------------------------------------------------------------------------------------- |
| A        | [Working with .psout files](https://github.com/Energinet-SimTools/MTB/wiki/A.-Working-with-.psout-files) | Use PSCAD`.psout` files with MHI tools, MTB helper functions, and conversion/listing scripts. |

### Example Setups

Example PowerFactory and PSCAD setups are available in [setup_examples](https://github.com/Energinet-SimTools/MTB/tree/main/setup_examples). These examples demonstrate the MTB setup workflow only; they are not representative of compliant plant models.

### Related Links

- [MTB README](https://github.com/Energinet-SimTools/MTB/blob/main/README.md)
- [MTB CHANGELOG](https://github.com/Energinet-SimTools/MTB/blob/main/CHANGELOG.md)
- [MTB Wiki](https://github.com/Energinet-SimTools/MTB/wiki)
- [MTB Releases](https://github.com/Energinet-SimTools/MTB/releases)
- [MTB Issues](https://github.com/Energinet-SimTools/MTB/issues)
- [Energinet electricity rules and regulations](https://en.energinet.dk/rules-regulations-conditions-and-methods/electricity-rules-conditions-and-methods/)

### Contact

For inquiries, please contact the Energinet simulation model team: [simuleringsmodeller@energinet.](mailto:simuleringsmodeller@energinet.dk)

---

## 1. Quickstart Testcases Workbook Guide

### 1.1 Overview

The `testcases.xlsx` workbook is the model-independent MTB interface used to enter plant settings and define simulation cases. The workbook contains predefined case sets used by Energinet for RfG, DCC, and unit test studies, and it also supports custom cases.

The workbook contains these sheets:

| Sheet                         | Purpose                                                                                                   |
| ----------------------------- | --------------------------------------------------------------------------------------------------------- |
| `Settings`                  | Model-specific plant data, grid data, default control settings, simulation timing, and execution options. |
| `Area values`               | Requirement values derived from plant-specific settings such as area and connection point.                |
| `RfG cases`                 | Predefined generation cases.                                                                              |
| `DCC cases`                 | Predefined demand cases.                                                                                  |
| `Unit cases`                | Unit test cases.                                                                                          |
| `Co-located cases`          | Predefined co-located generation/demand cases.                                                            |
| `Custom cases`              | User-defined custom cases.                                                                                |
| `Event types`               | Describes supported event types and how`X1` and `X2` are interpreted.                                 |
| `RfG cases overview`        | Overview of predefined RfG cases.                                                                         |
| `DCC cases overview`        | Overview of predefined DCC cases.                                                                         |
| `Unit cases overview`       | Overview of predefined unit cases.                                                                        |
| `Co-located cases overview` | Overview of predefined co-located cases (*Not yet fully configured in MTB 2.0*).                         |
| `Custom cases overview`     | Overview of custom cases.                                                                                 |
| `datavalidation`            | Workbook helper sheet used for data validation lists.                                                     |

The `Settings` sheet and case sheets are read directly by [case_setup.py](https://github.com/Energinet-SimTools/MTB/blob/main/case_setup.py).

### 1.2 Settings Sheet

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2cfbcb3a-04cf-437b-83e6-e0ff8ea2bc5a" />

The `Settings` sheet contains model-specific data used by both PowerFactory and PSCAD execution.

> [!CAUTION]
> `Projectname` should not contain spaces. The MTB replaces spaces with underscores internally, but avoiding spaces in the workbook keeps result folder and file names predictable.

#### 1.2.1 General plant settings

[case_setup.py](https://github.com/Energinet-SimTools/MTB/blob/main/case_setup.py) reads the following general settings:

| Setting                       | Used for                                                                                    |
| ----------------------------- | ------------------------------------------------------------------------------------------- |
| `Casegroup`                 | Selects which case sheet is used, for example`RfG`, `DCC`, `Unit`, or `Co-located`. |
| `Run custom cases`          | Includes rows from the`Custom cases` sheet when enabled.                                  |
| `Projectname`               | Project/result file name prefix. Spaces are converted to underscores in code.               |
| `Pn`                        | Nominal active power in MW.                                                                 |
| `Number of Units`           | Number of plant units represented in the model.                                             |
| `Default P available`       | Default available active power used by`Pavail0 = Default`.                                |
| `Uc`                        | Connection-point voltage used in impedance calculations.                                    |
| `Un`                        | Nominal voltage. Also used to determine whether DSO-specific guide logic applies.           |
| `Area`                      | Danish area, normally`DK1` or `DK2`.                                                    |
| `FSM deadband`              | Default FSM deadband in Hz, used by guide curves and cursor metrics.                        |
| `FSM droop`                 | Default FSM droop in percent, used by guide curves and cursor metrics.                      |
| `Default Q(U) droop`        | Default Q(U) droop used by`QUdroop0 = Default`.                                           |
| `Main Transformer Grounded` | Default main transformer grounding state used by`MtrfrGnd0 = Default`.                    |
| `R0`, `X0`                | Zero-sequence grid impedance values.                                                        |
| `Default Q mode`            | Default reactive power control mode used when a case has`Qmode = Default`.                |
| `Unit A type`               | Type label for co-located Unit A.                                                           |
| `Unit B type`               | Type label for co-located Unit B.                                                           |
| `Unit C type`               | Type label for co-located Unit C.                                                           |
| `Unit D type`               | Type label for co-located Unit D.                                                           |

#### 1.2.2 Grid strength settings

There are three SCR and X/R levels:

| Setting                            | Meaning                                                 |
| ---------------------------------- | ------------------------------------------------------- |
| `SCR min`, `X/R SCR min`       | Minimum short-circuit level.                            |
| `SCR tuning`, `X/R SCR tuning` | Intermediate short-circuit level used for tuning cases. |
| `SCR max`, `X/R SCR max`       | Maximum short-circuit level.                            |

In case rows, `SCR0` and `XR0` select the initial short-circuit level and X/R ratio. A negative SCR value is used as a stiff-grid indicator in the predefined cases.

#### 1.2.3 Timing and PowerFactory settings

| Setting                        | Used for                                                    |
| ------------------------------ | ----------------------------------------------------------- |
| `PSCAD Timestep`             | PSCAD simulation time step.                                 |
| `PSCAD Initialization time`  | PSCAD initialization period before case time 0.             |
| `PF flat time`               | PowerFactory flat-run period before case time 0.            |
| `PF variable step`           | PowerFactory variable-step configuration.                   |
| `PF enforced sync.`          | PowerFactory synchronization setting.                       |
| `PF force asymmetrical sim.` | Forces asymmetrical PowerFactory simulation where required. |
| `PF enforce P limits in LDF` | Enforces active power limits in PowerFactory load flow.     |
| `PF enforce Q limits in LDF` | Enforces reactive power limits in PowerFactory load flow.   |

`PSCAD Initialization time` and `PF flat time` offset the simulation time before the first event. In the plotter, these offsets are removed so the first event appears at time 0.

#### 1.2.4 Co-located settings

When `Casegroup = Co-located`, [case_setup.py](https://github.com/Energinet-SimTools/MTB/blob/main/case_setup.py) also reads co-located unit settings:

| Setting                               | Used for                                               |
| ------------------------------------- | ------------------------------------------------------ |
| `PnG3`                              | Aggregated generation nominal power.                   |
| `PnD3`                              | Aggregated demand nominal power.                       |
| `Pn Unit A (Generation)`            | Generation nominal power for Unit A.                   |
| `Default P available or SoC Unit A` | Default available power or state of charge for Unit A. |
| `Pn Unit A (Consumption)`           | Consumption nominal power for Unit A.                  |
| `Pn Unit B (Generation)`            | Generation nominal power for Unit B.                   |
| `Default P available or SoC Unit B` | Default available power or state of charge for Unit B. |
| `Pn Unit B (Consumption)`           | Consumption nominal power for Unit B.                  |
| `Pn Unit C (Generation)`            | Generation nominal power for Unit C.                   |
| `Default P available or SoC Unit C` | Default available power or state of charge for Unit C. |
| `Pn Unit C (Consumption)`           | Consumption nominal power for Unit C.                  |
| `Pn Unit D (Generation)`            | Generation nominal power for Unit D.                   |
| `Default P available or SoC Unit D` | Default available power or state of charge for Unit D. |
| `Pn Unit D (Consumption)`           | Consumption nominal power for Unit D.                  |

> [!NOTE]
> Co-located case handling is present in the workbook parser, but some aggregation logic is still pending in the current implementation.

### 1.3 Case Sheets

The workbook contains predefined case sheets and a custom case sheet:

<img alt="navigation pane" src="https://github.com/user-attachments/assets/7feada46-a254-4993-965a-9ba9bbec56df">

Each predefined case set also has an overview sheet:

<img alt="navigation pane" src="https://github.com/user-attachments/assets/4c276a53-eeeb-42ee-92a7-4339078ba83e">

Each case sheet has the same general structure:

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/0ed1c3e9-f7c1-424e-9a12-ced702013be9" />

#### 1.3.1 Case basic information

Each row represents one case.

| Column   | Used for                                                                |
| -------- | ----------------------------------------------------------------------- |
| `Rank` | Unique case rank number.                                                |
| `RMS`  | Whether the case is run in PowerFactory.                                |
| `EMT`  | Whether the case is run in PSCAD.                                       |
| `Name` | Case name used in generated study cases, result files, and plot titles. |

#### 1.3.2 Case initial settings

For normal RfG, DCC, and Unit cases, [case_setup.py](https://github.com/Energinet-SimTools/MTB/blob/main/case_setup.py) reads these initial settings:

| Column             | Used for                                                                                                                             |
| ------------------ | ------------------------------------------------------------------------------------------------------------------------------------ |
| `U0`             | Initial voltage in pu.                                                                                                               |
| `P0`             | Initial active power reference in pu.                                                                                                |
| `Pavail0`        | Initial available active power in pu, or`Default` to use `Default P available`.                                                  |
| `Pmode`          | Initial active power control mode.                                                                                                   |
| `Qmode`          | Initial reactive power control mode, or`Default` to use `Default Q mode`.                                                        |
| `Qref0`          | Initial reactive power, voltage, or power factor reference, depending on`Qmode`.                                                   |
| `QUdroop0`       | Initial Q(U) droop in percent, or`Default` to use `Default Q(U) droop`.                                                          |
| `SCR0`           | Initial SCR.                                                                                                                         |
| `XR0`            | Initial X/R ratio.                                                                                                                   |
| `MtrfrGnd0`      | Initial main transformer grounding state:`Default`, `Grounded`, or ungrounded/not grounded.                                      |
| `Simulationtime` | Case simulation time excluding initialization/flat time. If blank or 0 for recording cases, it can be derived from recording length. |

For co-located cases, the parser reads per-unit values instead of the normal `P0` and `Pavail0` fields:

| Column group                           | Used for                                             |
| -------------------------------------- | ---------------------------------------------------- |
| `P0_unitA` to `P0_unitD`           | Initial active power per unit.                       |
| `Pavail0_unitA` to `Pavail0_unitD` | Initial available power or state of charge per unit. |

#### 1.3.3 Pmode and Qmode values

The accepted `Pmode` values are defined by `PMODES` in [case_setup.py](https://github.com/Energinet-SimTools/MTB/blob/main/case_setup.py):

| Pmode        | MTB value |
| ------------ | --------: |
| `No P(f)`  |         0 |
| `LFSM`     |         1 |
| `FSM`      |         2 |
| `LFSM+FSM` |         3 |
| `Pmode4`   |         4 |
| `Pmode5`   |         5 |
| `Pmode6`   |         6 |
| `Pmode7`   |         7 |

The accepted `Qmode` values are defined by `QMODES`:

| Qmode      | MTB value |
| ---------- | --------: |
| `Q`      |         0 |
| `Q(U)`   |         1 |
| `PF`     |         2 |
| `Qmode3` |         3 |
| `Qmode4` |         4 |
| `Qmode5` |         5 |
| `Qmode6` |         6 |

`Qref0` and `Qref` event values are interpreted according to the active Q mode:

| Qmode                    | Meaning of`Qref`                     |
| ------------------------ | -------------------------------------- |
| `Q`                    | Reactive power reference in pu at PoC. |
| `Q(U)`                 | Voltage reference in pu at PoC.        |
| `PF`                   | Power factor reference at PoC.         |
| `Qmode3` to `Qmode6` | Custom Q-mode reference.               |

#### 1.3.4 Case events

Each case can define a sequence of events. In the current workbook, most sheets include Event 1 through Event 12, while `RfG cases` and `Co-located cases` include Event 1 through Event 13. Every event has four fields:

| Field    | Used for                                                                     |
| -------- | ---------------------------------------------------------------------------- |
| `type` | Event type.                                                                  |
| `time` | Event time relative to the end of PSCAD initialization time or PF flat time. |
| `X1`   | First event argument. Meaning depends on`type`.                            |
| `X2`   | Second event argument. Meaning depends on`type`.                           |

<p align="center">
  <img width="900" alt="rfg sheet slim2" src="https://github.com/user-attachments/assets/795f36d8-8649-40f9-bf96-9f8b653be32b">
</p>

The current parser supports these event types:

| Event type                                                                       | X1                                                                             | X2                                                                      |
| -------------------------------------------------------------------------------- | ------------------------------------------------------------------------------ | ----------------------------------------------------------------------- |
| `Pref`                                                                         | New active power reference in pu based on`Pn`.                               | Gradient in 1/s.                                                        |
| `Pavail`                                                                       | New available active power limit in pu based on`Pn`.                         | Gradient in 1/s.                                                        |
| `Qref`                                                                         | New Q, Q(U), PF, or custom Q-mode reference.                                   | Gradient in 1/s.                                                        |
| `QUdroop`                                                                      | New Q(U) droop in percent.                                                     | Ignored; set to 0 in code.                                              |
| `Voltage`                                                                      | New Thevenin grid voltage in pu based on`Un`.                                | Gradient in 1/s.                                                        |
| `dVoltage`                                                                     | Delta change in Thevenin grid voltage in pu based on`Un`.                    | Gradient in 1/s.                                                        |
| `Phase`                                                                        | New Thevenin grid voltage phase in degrees.                                    | Gradient in 1/s.                                                        |
| `Frequency`                                                                    | New Thevenin grid frequency in Hz.                                             | Gradient in 1/s.                                                        |
| `SCR`                                                                          | New short-circuit ratio.                                                       | New X/R ratio.                                                          |
| `3p fault`                                                                     | Three phase fault; residual voltage (across fault reactance), base Un.         | Fault time in seconds.                                                  |
| `2p-g fault`                                                                   | Two phase to ground fault; residual voltage (across fault reactance), base Un. | Fault time in seconds.                                                  |
| `2p fault`                                                                     | Two phase fault; residual voltage (across fault reactance), base Un.           | Fault time in seconds.                                                  |
| `1p fault`                                                                     | One phase fault; residual voltage (across fault reactance), base Un.           | Fault time in seconds.                                                  |
| `3p fault (ohm)`, `2p-g fault (ohm)`, `2p fault (ohm)`, `1p fault (ohm)` | fault resistance.                                                              | fault reactance / fault time as configured by the fault implementation. |
| `Clear fault`                                                                  | Clear any fault.                                                               | Ignored.                                                                |
| `Pref recording`                                                               | Relative path to measurement file used for`Pref`.                            | Scaling factor.                                                         |
| `Qref recording`                                                               | Relative path to measurement file used for`Qref`.                            | Scaling factor.                                                         |
| `Voltage recording`                                                            | Relative path to measurement file used for Thevenin grid voltage.              | Scaling factor.                                                         |
| `Inst. Voltage recording`                                                      | Relative path to instantaneous three-phase voltage recording.                  | Scaling factor.                                                         |
| `Phase recording`                                                              | Relative path to measurement file used for Thevenin grid voltage phase.        | Scaling factor.                                                         |
| `Frequency recording`                                                          | Relative path to measurement file used for Thevenin grid frequency.            | Scaling factor.                                                         |
| `SIPS Generation`                                                              | SIPS generation integer command.                                               | Ignored; set to 0 in code.                                              |
| `SIPS Demand`                                                                  | SIPS demand integer command.                                                   | Ignored; set to 0 in code.                                              |
| `Signal 1` to `Signal 10`                                                    | New custom signal value.                                                       | Gradient in 1/s.                                                        |
| `Signal 1 recording` to `Signal 10 recording`                                | Relative path to measurement file used for the custom signal.                  | Scaling factor.                                                         |
| `PF disconnect all ref.`                                                       | Ignored.                                                                       | Ignored.                                                                |
| `PF force asymmetrical`                                                        | Ignored.                                                                       | Ignored.                                                                |

The custom event names in the workbook are written explicitly as `Signal 1`, `Signal 2`, `Signal 3`, `Signal 4`, `Signal 5`, `Signal 6`, `Signal 7`, `Signal 8`, `Signal 9`, and `Signal 10`, with equivalent recording event names `Signal 1 recording`, `Signal 2 recording`, `Signal 3 recording`, `Signal 4 recording`, `Signal 5 recording`, `Signal 6 recording`, `Signal 7 recording`, `Signal 8 recording`, `Signal 9 recording`, and `Signal 10 recording`.

The `Event types` sheet in the workbook contains the user-facing event descriptions:

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/aec6070e-1b58-4bb7-ba54-ee4c66449c21" />
</p>

<p align="center">
  <img width="3000" height="1284" alt="eventtypes" src="https://github.com/user-attachments/assets/9164ac55-8bcd-4a05-b8ff-1631a6ce4f12" />
</p>

### 1.4 Example Case Setup

Case rank 86 is used here as an example. This case simulates a three-phase fault and a change in SCR when the fault is cleared, representing for example a faulty line being disconnected.

<p align="center">
  <img src="https://github.com/user-attachments/assets/0619997b-3d2e-4cf1-ad07-956ab438b025">
</p>

In this example:

- The case is conditionally active depending on whether the plant is a DSO connection.
- The case is run for both RMS and EMT.
- The case name is `ION_RfG_Fault_3_SCR`.
- `U0` is based on `Uc` from the `Settings` sheet.
- `P0` initializes the active power reference at 1.0 pu.
- `Pmode` initializes LFSM as the active power control mode.
- `Qmode` is set to the default control mode from the `Settings` sheet.
- `Qref0` is set to 0.
- `SCR0` and `XR0` use the tuning values from the `Settings` sheet.
- `Simulationtime` is 15 seconds, excluding the PF flat time or PSCAD initialization time.

<p align="center">
  <img src="https://github.com/user-attachments/assets/a62af4d3-40b0-4f76-8c6a-0753d1f3047b">
</p>

The case consists of two events:

1. Event 1 is a `3p fault` at time 0. `X1 = 0.05` gives a 5% residual voltage at PoC, and `X2 = 0.150` gives a 150 ms fault duration.
2. Event 2 is an `SCR` change at time 0.149. `X1` is the new SCR value and `X2` is the new X/R ratio.

The simulation then continues until the configured simulation time has elapsed.

---

## 2. Quickstart PowerFactory Guide

### 2.1 System Requirements

The MTB [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) script executes RMS test cases in DIgSILENT PowerFactory. The current version is developed for PowerFactory 2025 SP4 with Python 3.11.

Install the MTB Python dependencies from the main MTB folder:

```powershell
python -m pip install -r requirements.txt
```

> [!NOTE]
> An example PowerFactory setup is available in [setup_examples/MTB_Setup_Example.pfd](https://github.com/Energinet-SimTools/MTB/blob/main/setup_examples/MTB_Setup_Example.pfd). The example demonstrates the MTB setup only; it is not representative of a compliant plant model.

> [!IMPORTANT]
> The PowerFactory example was tested by an external third party with these changes to the default values in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx): `Pn = 17.00 MW`, `Uc = 50.00 kV`, and `Un = 50.00 kV`.

### 2.2 Preparation

#### 2.2.1 Create an MTB installation folder

Extract or copy the MTB files into a common folder on the PC.

![folder](https://github.com/user-attachments/assets/6ef52177-7117-419c-8d59-5b65b16c2ad4)

#### 2.2.2 Edit the Settings sheet

Fill in the model-specific information in the `Settings` sheet in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx). The workbook guide is described in [1. Quickstart Testcases Workbook Guide](#1-quickstart-testcases-workbook-guide).

<p align="center">
   <img width="1000" alt="image" src="https://github.com/user-attachments/assets/2cfbcb3a-04cf-437b-83e6-e0ff8ea2bc5a" />
</p>

Important MTB 2.x settings include:

- **Default P available**: associated with `mtb_s_pavail_pu`, the `Pavail` event type, and `Pavail0`.
- **Default Q(U) droop**: associated with `mtb_s_qudroop`, the `QUdroop` event type, and `QUdroop0`.
- **Main Transformer Grounded**: associated with `mtb_s_mtrfrgnd` and `MtrfrGnd0`.

#### 2.2.3 Edit config.ini

Edit [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) if required.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/9b756f3b-bf5c-449a-b834-eb301255dc51" />
</p>

The PowerFactory execution script reads the following settings:

| Section            | Setting                | Default / fallback | Used for                                                                                                                        |
| ------------------ | ---------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `[General]`      | `Casesheet path`     | `testcases.xlsx` | Path to the`testcases.xlsx` file used for PowerFactory execution.                                                             |
| `[General]`      | `Export folder`      | `export`         | Folder where PowerFactory CSV result files are exported.                                                                        |
| `[Python]`       | `Python path`        | no fallback        | Additional path appended to`sys.path`, typically used to make the PowerFactory Python module available.                       |
| `[PowerFactory]` | `Parallel`           | `True`           | Enables PowerFactory task automation parallel execution.                                                                        |
| `[PowerFactory]` | `QDSL copy grid`     | blank              | Optional workaround grid where`initializer_qdsl` is copied if QDSL execution fails from the MTB grid. Leave blank to disable. |
| `[PowerFactory]` | `create_case_folder` | `False`          | Creates`MTB_<Casegroup>` subfolders for generated study cases and variations when `True`.                                   |

### 2.3 Model Setup in PowerFactory

#### 2.3.1 Import the MTB into the project

Right-click the **Network Data** folder in the PowerFactory model and import [MTB.pfd](https://github.com/Energinet-SimTools/MTB/blob/main/MTB.pfd) from the MTB folder. The project must be inactive to import using this method.

> [!IMPORTANT]
> The MTB grid naming must remain `MTB`.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213182405-ca6c8813-d237-441d-9eac-67473fb828e7.png" width="300" height="300">
  <img width="765" alt="PF_import" src="https://github.com/Energinet-AIG/MTB/assets/150188403/380c51ce-a0a2-4305-a09e-7f597a2dd37b">
</p>

Activate the MTB grid and replace the external grid with MTB. Remember to deactivate the existing external grid and any linked dynamic controls used for the external grid by marking them as **Out of Service**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/65250103-f331-4e30-841c-45f82a60d70b" width="400">
  <img width="700" alt="pq_connect" src="https://github.com/Energinet-AIG/MTB/assets/150188403/29184c94-76ae-430e-9a26-b984be9284e5">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/326879ae-1f29-4428-b0b5-cebf9dd18b12" width="700" height="250">
</p>

Connect the cubicle formerly used for the external grid at PoC to `meas.ElmSind`, Terminal j. Copy the cubicle from the busbar used by the external grid and paste it to `meas.ElmSind`.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213185714-d5c09d3a-75c6-4261-bd79-1174a13d1b4c.png" width="550" height="300">
  <img src="https://github.com/user-attachments/assets/b802343e-b9e6-4877-afc3-6b9c71ba9104" width="550" height="300">
</p>

#### 2.3.2 Connect the MTB to the plant controller

There are two main ways to connect the MTB to the model's Power Plant Controller (PPC):

1. Connect references through the `execute.ComPython` script, where reference signals and model parameters are linked through script input parameters and external objects.
2. Assign the PPC P-control and Q-control block types to the MTB frame slots and connect MTB signals graphically through the MTB composite frame.

> [!NOTE]
> The `execute.ComPython` script also contains relevant execution parameters. `Only_setup` can be used to set up one selected case without running all cases, and `Post_run_backup` creates a project version after the MTB run.

##### 2.3.2.1 MTB connection through execute.ComPython

1. Open `execute.ComPython` and add the active and reactive PPC controller signal names to the relevant rows in the input parameter table.
2. Add the PPM and PPC controller block instances responsible for active and reactive power reference control. Depending on the plant model, this can be one or several blocks.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/cd8ae72e-dc5c-4ef7-830d-69ee8a5ba61d" />
</p>

For the example shown above:

- **Pmax** is the attribute of the PPM control block that controls maximum available active power.
- **Psp_ppu** is the attribute of the active power control block that controls the active power reference in pu.
- **Qsp_qpu** is the attribute of the reactive power control block for Q control mode.
- **QUsp_upu** is the attribute of the reactive power control block for Q(U) voltage reference control.
- **QPFsp_pf** is the attribute of the reactive power control block for PF control mode.
- **QUslope** is the attribute of the reactive power control block for Q(U) droop in percent.

> [!IMPORTANT]
> When using predefined case sets from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx), the SIPS event interface can only be set up through the MTB frame. This requires the plant SIPS interface to be available as signals. Alternatively, custom signals can be used.

> [!IMPORTANT]
> Some PPCs use a reactive power base equal to 0.33 times the active power base, in accordance with Danish grid-code requirements. In those cases, the MTB reactive power reference must be scaled by approximately 3.03.

##### 2.3.2.2 MTB connection through the MTB frame

1. Open the MTB composite frame type, for example by right-clicking it and selecting **Mark in Graphic**. Scroll to the **User blocks** area and insert the PPC active and reactive power control block types.

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/fd8d4c3d-2d19-49d3-bd78-30a97aefeb0d" />

> [!IMPORTANT]
> This setup method requires the plant references to be modeled as signals, not only as internal parameters in the PPC P-control and Q-control blocks.

2. Select the DSL model type for the MTB slot by editing the slot and selecting the relevant type from the project library.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/ddd13590-fde9-4d5c-b4c6-8f15db5a75f6" />
</p>

> [!NOTE]
> DSL instances are coloured green, whereas DSL library types are coloured red.

3. Repeat this setup for the PPM active power controller and the PPC active and reactive power controllers.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/ca40695e-38c6-4dbc-96ea-e344393903bf" />
</p>

4. Wire the MTB reference signals `Pref`, `Qref`, `Uref`, and `PF` to the corresponding PPC controller inputs. If possible, also wire `Pavail` and `Q(U)droop` as signals.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/a906864b-127d-47b9-85b5-170baa623b47" />
</p>

> [!IMPORTANT]
> If `Pavail` or `Q(U)droop` are parameters rather than signals, initialize them through `initializer_script.ComDpl` or through `execute.ComPython` parameter subscriptions.

5. The `mtb_sips_decoder_g` and `mtb_sips_decoder_d` blocks provide the binary interface between the `mtb_s_sips_g` and `mtb_s_sips_d` signals and the plant's System Integrity Protection Scheme (SIPS) interface.

<p align="center">
  <img width="588" height="716" alt="image" src="https://github.com/user-attachments/assets/458b9ffb-5adb-4401-9c91-4371250f7652" />
</p>

#### 2.3.3 Configure the MTB composite model

Add the ElmDsl model instances for the PPM P-control, PPC P-control, and PPC Q-control at the bottom of **Net Elements** in the MTB composite model `MTB.ElmComp`.

<p align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/826fd78e-05e9-4b06-b87d-105f789840f4" />
</p>

##### 2.3.3.1 Edit initializer_script.ComDpl

The `initializer_script.ComDpl` script is used to configure initial model parameters and objects for each test case. It is executed for each generated study case when [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) runs.

Typical initialization tasks include:

- Initial available power, `Pavail0`.
- Active power control mode.
- Reactive power control mode.
- Initial Q(U) droop value, `QUdroop0`.
- Initial main transformer grounding state, `MtrfrGnd0`.

Add the PPM P-control block, PPC P-control block, PPC Q-control block, and main transformer object to the **External Objects** table as required.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/56e14758-868f-43b7-a11c-86fb9674f317" />
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/8dd99607-b32e-4ba7-8b50-53c80b0f8673" />
</p>

If the test cases include limited available power, assign the relevant plant parameter, for example `Irradiance` or `Pmax`, to `Pavail0`.

The default MTB P control modes are:

| Value | Mode                                        |
| ----: | ------------------------------------------- |
|     0 | No power-frequency relation, constant power |
|     1 | Limited Frequency Sensitivity Mode (LFSM)   |
|     2 | Frequency Sensitivity Mode (FSM)            |
|     3 | LFSM + FSM                                  |

The default MTB Q control modes are:

| Value | Mode             |
| ----: | ---------------- |
|     0 | Q reference mode |
|     1 | Q(U) mode        |
|     2 | PF / cosphi mode |

If the plant uses other integer values for Pmode or Qmode, use `initializer_script.ComDpl` to map the MTB values to the plant-specific control parameters.

If the test cases include changes to Q(U) droop or main transformer grounding, connect the relevant objects and uncomment or adapt the corresponding code in `initializer_script.ComDpl`.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/b858664f-fdef-483d-84a4-f909826012af" />
</p>

#### 2.3.4 Connect the inverter to the MTB

This can be done with the MTB built-in Station and Power Frequency controllers, or with the `initializer_qdsl.ElmQdsl` initializer.

##### 2.3.4.1 Station and Power Frequency controller setup

1. Open the Station controller under the MTB folder and add the inverter `ElmGenstat` to the **Machines** column.

<p align="center">
  <img width="600" alt="station controller" src="https://github.com/user-attachments/assets/45c186cc-b70a-4e1f-af27-f6f0a8bd353d">
</p>

2. Open the Power Frequency controller and add the inverter on the **Load Flow** tab.

<p align="center">
  <img width="600" alt="power-frequency controller" src="https://github.com/user-attachments/assets/6f30cf51-f3e5-425a-9d26-dc641f8ab130">
</p>

##### 2.3.4.2 QDSL initializer setup

1. Put `initializer_qdsl.ElmQdsl` in service. The QDSL script is located in the MTB composite frame folder and is out of service by default.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/6f14c91a-0aab-42fd-9249-1cf14278d2ec" />
</p>

2. Choose a QDSL type from the MTB library that fits the plant model and fill in the data that is not set by script. By default, `mtb_init_example_4` is selected and recommended.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/30e77c5d-e5fb-4a09-960a-6f59866e0323" />
</p>

3. Select the load-flow tab of the QDSL block and connect the relevant network elements, for example the plant inverter.

<p align="center">
  <img src="https://github.com/Energinet-AIG/MTB/assets/150188403/845d6c69-cc40-4622-a7f6-5d219a0f9fce" width="800">
</p>

#### 2.3.5 Configure execute.ComPython

Edit `execute.ComPython` and select [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) in the script tab. The full file path must be defined in **Script file**.

<p align="center">
  <img src="https://github.com/Energinet-AIG/MTB/assets/150188403/f32c298d-9368-4f8c-94ae-685aa8c25684" width="800">
</p>

> [!NOTE]
> If there are issues during plot setup or result export with parallel execution, go to **Tools -> User Settings -> Parallel Computing -> Advanced** and enable **Transfer complete project to all processes**.

<p align="center">
  <img src="https://github.com/Energinet-AIG/MTB/assets/150188403/03844db2-4c6a-4aaa-840d-95ec6da96c3c" width="700">
</p>

When `execute.ComPython` is executed, [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py):

1. Creates a pre-run project version named `PRE_MTB_<timestamp>`.
2. Resets project units and consolidates the active study case.
3. Reads plant settings and cases from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx).
4. Creates PowerFactory study cases and variations for all RMS-enabled cases.
5. Applies case-specific MTB signals and events.
6. Executes initial conditions, RMS simulation, and CSV export through `ComTasks`.
7. Sets up standard PowerFactory plots for PowerFactory 2024 and newer.
8. Optionally creates a post-run project version when `Post_run_backup > 0`.

> [!NOTE]
> When executing the script, active variations are consolidated, meaning changes recorded in the active variations are applied to the Network Data folder.

### 2.4 Script Execution Finished

When execution is finished, the PowerFactory output window should show that the Python script executed successfully.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213193114-ce3c2985-3208-47c3-bd31-c084bbad1e2b.png" width="800" height="250">
</p>

The study cases enabled for RMS execution in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx) should be visible in the project overview. If `create_case_folder = True`, generated study cases and variations are placed under `MTB_<Casegroup>` folders.

Simulation results are exported as CSV files to a timestamped subfolder inside the configured `Export folder`.

<p align="center">
  <img width="950" alt="done plotting" src="https://github.com/user-attachments/assets/ce3e0a62-9a0b-4e2d-9244-762492f5343f" />
  <img width="950" alt="res-files" src="https://github.com/user-attachments/assets/892fc7a9-07cb-4b7c-bae9-f157e2b50a42">
</p>

The exported `.csv` files can be plotted with the MTB plotter and compared with PSCAD results.

### 2.5 Add Additional Measurements to Result Files

Additional PowerFactory signals or parameters can be recorded through the `execute.ComPython` input parameters and external objects.

For each measurement object:

1. Add the object to the `Meas_obj_<n>` external object row.
2. Set `Meas_obj_<n>_signals` to a semicolon-separated list of PowerFactory result variables to record.
3. Set `Meas_obj_<n>_alias` to the alias used in the exported result file.

[execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) scans `Meas_obj_1` through `Meas_obj_99` and adds the requested variables to the result file.

<p align="center">
  <img width="550" alt="meas obj" src="https://github.com/user-attachments/assets/b6c37c48-f7c9-41f7-8b24-8bedddcd9f4c" />
</p>

### 2.6 Custom Signal Setup

The MTB can control additional plant-specific signals or parameters in the PPC or other DSL models. Custom signals can be configured through `execute.ComPython` parameter subscriptions or through the MTB frame.

#### 2.6.1 Custom signal setup through execute.ComPython

Use the custom signal input rows in `execute.ComPython` to subscribe plant parameters to MTB custom signals.

1. Enter the plant attribute to control and the required scaling. MTB custom signals are normally in pu.
2. Connect the object that owns the attribute in the external objects pane.

<p align="center">
  <img width="500" alt="custom cases setup execute" src="https://github.com/user-attachments/assets/8c281187-371f-4331-9bcb-2c2a4d22b3c1">
</p>

Internally, [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) supports custom subscribers for `Custom1` through `Custom10`, connected to `mtb_s_1` through `mtb_s_10`.

#### 2.6.2 Custom signal setup through the MTB frame

From the MTB frame graphic:

1. Copy existing slots from the **User Blocks** section and place them by the custom signal slots, or insert new blocks/signals from the drawing tools. The MTB frame type's graphical freeze mode must be unlocked.
2. Connect the MTB custom signals to the desired signal inputs in the plant control blocks.

<p align="center">
  <img width="350" alt="custom cases setup graphical" src="https://github.com/user-attachments/assets/3d936af9-bb6f-4b29-bd5f-049a56557ed2">
</p>

### 2.7 Troubleshooting

- Make sure the P-control and Q-control blocks used for MTB setup are from the PPC, not from the inverter, unless the model intentionally uses inverter-level control.
- If PowerFactory parallel execution fails during plot setup or result export, enable **Transfer complete project to all processes** under **Tools -> User Settings -> Parallel Computing -> Advanced**.
- If QDSL initialization fails because the QDSL controller is not in the same grid as the calculation-relevant static generators, configure `QDSL copy grid` in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) or leave it blank to disable the workaroun

## 2. Quickstart PowerFactory Guide

### 2.1 System Requirements

The MTB [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) script executes RMS test cases in DIgSILENT PowerFactory. The current version is developed for PowerFactory 2025 SP4 with Python 3.11.

Install the MTB Python dependencies from the main MTB folder:

```powershell
python -m pip install -r requirements.txt
```

> [!NOTE]
> An example PowerFactory setup is available in [setup_examples/MTB_Setup_Example.pfd](https://github.com/Energinet-SimTools/MTB/blob/main/setup_examples/MTB_Setup_Example.pfd). The example demonstrates the MTB setup only; it is not representative of a compliant plant model.

> [!IMPORTANT]
> The PowerFactory example was tested by an external third party with these changes to the default values in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx): `Pn = 17.00 MW`, `Uc = 50.00 kV`, and `Un = 50.00 kV`.

### 2.2 Preparation

#### 2.2.1 Create an MTB installation folder

Extract or copy the MTB files into a common folder on the PC.

![folder](https://github.com/user-attachments/assets/6ef52177-7117-419c-8d59-5b65b16c2ad4)

#### 2.2.2 Edit the Settings sheet

Fill in the model-specific information in the `Settings` sheet in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx). The workbook guide is described in [1. Quickstart Testcases Workbook Guide](#1-quickstart-testcases-workbook-guide).

<p align="center">
   <img width="1000" alt="image" src="https://github.com/user-attachments/assets/2cfbcb3a-04cf-437b-83e6-e0ff8ea2bc5a" />
</p>

Important MTB 2.x settings include:

- **Default P available**: associated with `mtb_s_pavail_pu`, the `Pavail` event type, and `Pavail0`.
- **Default Q(U) droop**: associated with `mtb_s_qudroop`, the `QUdroop` event type, and `QUdroop0`.
- **Main Transformer Grounded**: associated with `mtb_s_mtrfrgnd` and `MtrfrGnd0`.

#### 2.2.3 Edit config.ini

Edit [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) if required.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/9b756f3b-bf5c-449a-b834-eb301255dc51" />
</p>

The PowerFactory execution script reads the following settings:

| Section            | Setting                | Default / fallback | Used for                                                                                                                        |
| ------------------ | ---------------------- | ------------------ | ------------------------------------------------------------------------------------------------------------------------------- |
| `[General]`      | `Casesheet path`     | `testcases.xlsx` | Path to the`testcases.xlsx` file used for PowerFactory execution.                                                             |
| `[General]`      | `Export folder`      | `export`         | Folder where PowerFactory CSV result files are exported.                                                                        |
| `[Python]`       | `Python path`        | no fallback        | Additional path appended to`sys.path`, typically used to make the PowerFactory Python module available.                       |
| `[PowerFactory]` | `Parallel`           | `True`           | Enables PowerFactory task automation parallel execution.                                                                        |
| `[PowerFactory]` | `QDSL copy grid`     | blank              | Optional workaround grid where`initializer_qdsl` is copied if QDSL execution fails from the MTB grid. Leave blank to disable. |
| `[PowerFactory]` | `create_case_folder` | `False`          | Creates`MTB_<Casegroup>` subfolders for generated study cases and variations when `True`.                                   |

### 2.3 Model Setup in PowerFactory

#### 2.3.1 Import the MTB into the project

Right-click the **Network Data** folder in the PowerFactory model and import [MTB.pfd](https://github.com/Energinet-SimTools/MTB/blob/main/MTB.pfd) from the MTB folder. The project must be inactive to import using this method.

> [!IMPORTANT]
> The MTB grid naming must remain `MTB`.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213182405-ca6c8813-d237-441d-9eac-67473fb828e7.png" width="300" height="300">
  <img width="765" alt="PF_import" src="https://github.com/Energinet-AIG/MTB/assets/150188403/380c51ce-a0a2-4305-a09e-7f597a2dd37b">
</p>

Activate the MTB grid and replace the external grid with MTB. Remember to deactivate the existing external grid and any linked dynamic controls used for the external grid by marking them as **Out of Service**.

<p align="center">
  <img src="https://github.com/user-attachments/assets/65250103-f331-4e30-841c-45f82a60d70b" width="400">
  <img width="700" alt="pq_connect" src="https://github.com/Energinet-AIG/MTB/assets/150188403/29184c94-76ae-430e-9a26-b984be9284e5">
</p>

<p align="center">
  <img src="https://github.com/user-attachments/assets/326879ae-1f29-4428-b0b5-cebf9dd18b12" width="700" height="250">
</p>

Connect the cubicle formerly used for the external grid at PoC to `meas.ElmSind`, Terminal j. Copy the cubicle from the busbar used by the external grid and paste it to `meas.ElmSind`.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213185714-d5c09d3a-75c6-4261-bd79-1174a13d1b4c.png" width="550" height="300">
  <img src="https://github.com/user-attachments/assets/b802343e-b9e6-4877-afc3-6b9c71ba9104" width="550" height="300">
</p>

#### 2.3.2 Connect the MTB to the plant controller

There are two main ways to connect the MTB to the model's Power Plant Controller (PPC):

1. Connect references through the `execute.ComPython` script, where reference signals and model parameters are linked through script input parameters and external objects.
2. Assign the PPC P-control and Q-control block types to the MTB frame slots and connect MTB signals graphically through the MTB composite frame.

> [!NOTE]
> The `execute.ComPython` script also contains relevant execution parameters. `Only_setup` can be used to set up one selected case without running all cases, and `Post_run_backup` creates a project version after the MTB run.

##### 2.3.2.1 MTB connection through execute.ComPython

1. Open `execute.ComPython` and add the active and reactive PPC controller signal names to the relevant rows in the input parameter table.
2. Add the PPM and PPC controller block instances responsible for active and reactive power reference control. Depending on the plant model, this can be one or several blocks.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/cd8ae72e-dc5c-4ef7-830d-69ee8a5ba61d" />
</p>

For the example shown above:

- **Pmax** is the attribute of the PPM control block that controls maximum available active power.
- **Psp_ppu** is the attribute of the active power control block that controls the active power reference in pu.
- **Qsp_qpu** is the attribute of the reactive power control block for Q control mode.
- **QUsp_upu** is the attribute of the reactive power control block for Q(U) voltage reference control.
- **QPFsp_pf** is the attribute of the reactive power control block for PF control mode.
- **QUslope** is the attribute of the reactive power control block for Q(U) droop in percent.

> [!IMPORTANT]
> When using predefined case sets from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx), the SIPS event interface can only be set up through the MTB frame. This requires the plant SIPS interface to be available as signals. Alternatively, custom signals can be used.

> [!IMPORTANT]
> Some PPCs use a reactive power base equal to 0.33 times the active power base, in accordance with Danish grid-code requirements. In those cases, the MTB reactive power reference must be scaled by approximately 3.03.

##### 2.3.2.2 MTB connection through the MTB frame

1. Open the MTB composite frame type, for example by right-clicking it and selecting **Mark in Graphic**. Scroll to the **User blocks** area and insert the PPC active and reactive power control block types.

<img width="1200" alt="image" src="https://github.com/user-attachments/assets/fd8d4c3d-2d19-49d3-bd78-30a97aefeb0d" />

> [!IMPORTANT]
> This setup method requires the plant references to be modeled as signals, not only as internal parameters in the PPC P-control and Q-control blocks.

2. Select the DSL model type for the MTB slot by editing the slot and selecting the relevant type from the project library.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/ddd13590-fde9-4d5c-b4c6-8f15db5a75f6" />
</p>

> [!NOTE]
> DSL instances are coloured green, whereas DSL library types are coloured red.

3. Repeat this setup for the PPM active power controller and the PPC active and reactive power controllers.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/ca40695e-38c6-4dbc-96ea-e344393903bf" />
</p>

4. Wire the MTB reference signals `Pref`, `Qref`, `Uref`, and `PF` to the corresponding PPC controller inputs. If possible, also wire `Pavail` and `Q(U)droop` as signals.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/a906864b-127d-47b9-85b5-170baa623b47" />
</p>

> [!IMPORTANT]
> If `Pavail` or `Q(U)droop` are parameters rather than signals, initialize them through `initializer_script.ComDpl` or through `execute.ComPython` parameter subscriptions.

5. The `mtb_sips_decoder_g` and `mtb_sips_decoder_d` blocks provide the binary interface between the `mtb_s_sips_g` and `mtb_s_sips_d` signals and the plant's System Integrity Protection Scheme (SIPS) interface.

<p align="center">
  <img width="588" height="716" alt="image" src="https://github.com/user-attachments/assets/458b9ffb-5adb-4401-9c91-4371250f7652" />
</p>

#### 2.3.3 Configure the MTB composite model

Add the ElmDsl model instances for the PPM P-control, PPC P-control, and PPC Q-control at the bottom of **Net Elements** in the MTB composite model `MTB.ElmComp`.

<p align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/826fd78e-05e9-4b06-b87d-105f789840f4" />
</p>

##### 2.3.3.1 Edit initializer_script.ComDpl

The `initializer_script.ComDpl` script is used to configure initial model parameters and objects for each test case. It is executed for each generated study case when [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) runs.

Typical initialization tasks include:

- Initial available power, `Pavail0`.
- Active power control mode.
- Reactive power control mode.
- Initial Q(U) droop value, `QUdroop0`.
- Initial main transformer grounding state, `MtrfrGnd0`.

Add the PPM P-control block, PPC P-control block, PPC Q-control block, and main transformer object to the **External Objects** table as required.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/56e14758-868f-43b7-a11c-86fb9674f317" />
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/8dd99607-b32e-4ba7-8b50-53c80b0f8673" />
</p>

If the test cases include limited available power, assign the relevant plant parameter, for example `Irradiance` or `Pmax`, to `Pavail0`.

The default MTB P control modes are:

| Value | Mode                                        |
| ----: | ------------------------------------------- |
|     0 | No power-frequency relation, constant power |
|     1 | Limited Frequency Sensitivity Mode (LFSM)   |
|     2 | Frequency Sensitivity Mode (FSM)            |
|     3 | LFSM + FSM                                  |

The default MTB Q control modes are:

| Value | Mode             |
| ----: | ---------------- |
|     0 | Q reference mode |
|     1 | Q(U) mode        |
|     2 | PF / cosphi mode |

If the plant uses other integer values for Pmode or Qmode, use `initializer_script.ComDpl` to map the MTB values to the plant-specific control parameters.

If the test cases include changes to Q(U) droop or main transformer grounding, connect the relevant objects and uncomment or adapt the corresponding code in `initializer_script.ComDpl`.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/b858664f-fdef-483d-84a4-f909826012af" />
</p>

#### 2.3.4 Connect the inverter to the MTB

This can be done with the MTB built-in Station and Power Frequency controllers, or with the `initializer_qdsl.ElmQdsl` initializer.

##### 2.3.4.1 Station and Power Frequency controller setup

1. Open the Station controller under the MTB folder and add the inverter `ElmGenstat` to the **Machines** column.

<p align="center">
  <img width="600" alt="station controller" src="https://github.com/user-attachments/assets/45c186cc-b70a-4e1f-af27-f6f0a8bd353d">
</p>

2. Open the Power Frequency controller and add the inverter on the **Load Flow** tab.

<p align="center">
  <img width="600" alt="power-frequency controller" src="https://github.com/user-attachments/assets/6f30cf51-f3e5-425a-9d26-dc641f8ab130">
</p>

##### 2.3.4.2 QDSL initializer setup

1. Put `initializer_qdsl.ElmQdsl` in service. The QDSL script is located in the MTB composite frame folder and is out of service by default.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/6f14c91a-0aab-42fd-9249-1cf14278d2ec" />
</p>

2. Choose a QDSL type from the MTB library that fits the plant model and fill in the data that is not set by script. By default, `mtb_init_example_4` is selected and recommended.

<p align="center">
  <img width="750" alt="image" src="https://github.com/user-attachments/assets/30e77c5d-e5fb-4a09-960a-6f59866e0323" />
</p>

3. Select the load-flow tab of the QDSL block and connect the relevant network elements, for example the plant inverter.

<p align="center">
  <img src="https://github.com/Energinet-AIG/MTB/assets/150188403/845d6c69-cc40-4622-a7f6-5d219a0f9fce" width="800">
</p>

#### 2.3.5 Configure execute.ComPython

Edit `execute.ComPython` and select [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) in the script tab. The full file path must be defined in **Script file**.

<p align="center">
  <img src="https://github.com/Energinet-AIG/MTB/assets/150188403/f32c298d-9368-4f8c-94ae-685aa8c25684" width="800">
</p>

> [!NOTE]
> If there are issues during plot setup or result export with parallel execution, go to **Tools -> User Settings -> Parallel Computing -> Advanced** and enable **Transfer complete project to all processes**.

<p align="center">
  <img src="https://github.com/Energinet-AIG/MTB/assets/150188403/03844db2-4c6a-4aaa-840d-95ec6da96c3c" width="700">
</p>

When `execute.ComPython` is executed, [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py):

1. Creates a pre-run project version named `PRE_MTB_<timestamp>`.
2. Resets project units and consolidates the active study case.
3. Reads plant settings and cases from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx).
4. Creates PowerFactory study cases and variations for all RMS-enabled cases.
5. Applies case-specific MTB signals and events.
6. Executes initial conditions, RMS simulation, and CSV export through `ComTasks`.
7. Sets up standard PowerFactory plots for PowerFactory 2024 and newer.
8. Optionally creates a post-run project version when `Post_run_backup > 0`.

> [!NOTE]
> When executing the script, active variations are consolidated, meaning changes recorded in the active variations are applied to the Network Data folder.

### 2.4 Script Execution Finished

When execution is finished, the PowerFactory output window should show that the Python script executed successfully.

<p align="center">
  <img src="https://user-images.githubusercontent.com/122346803/213193114-ce3c2985-3208-47c3-bd31-c084bbad1e2b.png" width="800" height="250">
</p>

The study cases enabled for RMS execution in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx) should be visible in the project overview. If `create_case_folder = True`, generated study cases and variations are placed under `MTB_<Casegroup>` folders.

Simulation results are exported as CSV files to a timestamped subfolder inside the configured `Export folder`.

<p align="center">
  <img width="950" alt="done plotting" src="https://github.com/user-attachments/assets/ce3e0a62-9a0b-4e2d-9244-762492f5343f" />
  <img width="950" alt="res-files" src="https://github.com/user-attachments/assets/892fc7a9-07cb-4b7c-bae9-f157e2b50a42">
</p>

The exported `.csv` files can be plotted with the MTB plotter and compared with PSCAD results.

### 2.5 Add Additional Measurements to Result Files

Additional PowerFactory signals or parameters can be recorded through the `execute.ComPython` input parameters and external objects.

For each measurement object:

1. Add the object to the `Meas_obj_<n>` external object row.
2. Set `Meas_obj_<n>_signals` to a semicolon-separated list of PowerFactory result variables to record.
3. Set `Meas_obj_<n>_alias` to the alias used in the exported result file.

[execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) scans `Meas_obj_1` through `Meas_obj_99` and adds the requested variables to the result file.

<p align="center">
  <img width="550" alt="meas obj" src="https://github.com/user-attachments/assets/b6c37c48-f7c9-41f7-8b24-8bedddcd9f4c" />
</p>

### 2.6 Custom Signal Setup

The MTB can control additional plant-specific signals or parameters in the PPC or other DSL models. Custom signals can be configured through `execute.ComPython` parameter subscriptions or through the MTB frame.

#### 2.6.1 Custom signal setup through execute.ComPython

Use the custom signal input rows in `execute.ComPython` to subscribe plant parameters to MTB custom signals.

1. Enter the plant attribute to control and the required scaling. MTB custom signals are normally in pu.
2. Connect the object that owns the attribute in the external objects pane.

<p align="center">
  <img width="500" alt="custom cases setup execute" src="https://github.com/user-attachments/assets/8c281187-371f-4331-9bcb-2c2a4d22b3c1">
</p>

Internally, [execute_pf.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pf.py) supports custom subscribers for `Custom1` through `Custom10`, connected to `mtb_s_1` through `mtb_s_10`.

#### 2.6.2 Custom signal setup through the MTB frame

From the MTB frame graphic:

1. Copy existing slots from the **User Blocks** section and place them by the custom signal slots, or insert new blocks/signals from the drawing tools. The MTB frame type's graphical freeze mode must be unlocked.
2. Connect the MTB custom signals to the desired signal inputs in the plant control blocks.

<p align="center">
  <img width="350" alt="custom cases setup graphical" src="https://github.com/user-attachments/assets/3d936af9-bb6f-4b29-bd5f-049a56557ed2">
</p>

### 2.7 Troubleshooting

- Make sure the P-control and Q-control blocks used for MTB setup are from the PPC, not from the inverter, unless the model intentionally uses inverter-level control.
- If PowerFactory parallel execution fails during plot setup or result export, enable **Transfer complete project to all processes** under **Tools -> User Settings -> Parallel Computing -> Advanced**.
- If QDSL initialization fails because the QDSL controller is not in the same grid as the calculation-relevant static generators, configure `QDSL copy grid` in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) or leave it blank to disable the workaround.

---

## 3. Quickstart PSCAD Guide

### 3.1 System Requirements

The MTB [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) script is used to execute MTB test cases for a PSCAD plant model. It supports two execution modes:

| Mode                      | Python environment                       | Typical use                                                |
| ------------------------- | ---------------------------------------- | ---------------------------------------------------------- |
| Run from within PSCAD     | PSCAD embedded Python 3.7.2              | Automation tasks that may run slightly faster inside PSCAD |
| Run from the command line | External Python, for example Python 3.13 | Automated execution and batch runs                         |

The required Python packages are listed in [requirements.txt](https://github.com/Energinet-SimTools/MTB/blob/main/requirements.txt) in the main MTB folder.

#### 3.1.1 Running from within PSCAD

When running [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) from within PSCAD, PSCAD 5.0.2 uses its embedded Python 3.7.2 environment. This is not an interactive execution workflow; it is mainly useful because some PSCAD automation calls may run slightly faster when executed inside PSCAD.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/abb967aa-bbb2-49ae-8dc0-54fd21b0c7dc" />
</p>

External packages cannot always be installed directly into PSCAD's embedded Python environment. A practical workaround is:

1. Install Python 3.7.x.
2. Install the MTB requirements into that Python 3.7.x installation or virtual environment:

```powershell
<PATH-TO-PYTHON37> -m pip install -r requirements.txt
```

A typical Python path is:

```text
C:\Program Files\Python37\python.exe
```

If normal installation is blocked by permissions, install to the user's roaming Python folder:

```powershell
python -m pip install --target C:\Users\<USERNAME>\AppData\Roaming\Python\Python37\site-packages -r requirements.txt
```

The MTB usually finds the Python path automatically, but an additional path can be added with the `Python path` setting in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini), for example:

```text
C:\Program Files\Python37\Lib\site-packages
C:\Users\<USERNAME>\AppData\Roaming\Python\Python37\site-packages
```

#### 3.1.2 Running from the command line

When running [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) from the command line, or through [batch_execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/batch_execute_pscad.py), the script uses the active external Python installation.

Install the MTB requirements for that Python installation:

```powershell
python -m pip install -r requirements.txt
```

There are two command-line scenarios:

| Scenario                     | Behaviour                                                                                                                                                                                 |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PSCAD is already running     | `execute_pscad.py` searches for a `Pscad.exe` process owned by the current Windows user and connects to one of its listening ports.                                                   |
| PSCAD is not already running | `execute_pscad.py` launches PSCAD 5.0.2, acquires a certificate license that meets the configured `Volley`, loads the configured workspace, and sets the configured Fortran compiler. |

<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/230a8101-f7ae-4f90-ba76-9ffb7a48c57d" /></p>

<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/ad5d1729-2a51-4091-9f17-c720061bd095" /></p>

> [!IMPORTANT]
> Command-line execution that launches PSCAD requires certificate licensing. If no existing PSCAD instance is found, the script uses the first available certificate that meets the `Volley` requirement in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini).

#### 3.1.3 Example workspace

An example setup is available in [setup_examples](https://github.com/Energinet-SimTools/MTB/tree/main/setup_examples), including [SimpleSolarFarm.pscx](https://github.com/Energinet-SimTools/MTB/blob/main/setup_examples/SimpleSolarFarm.pscx) and [MTB_Setup_Example.pswx](https://github.com/Energinet-SimTools/MTB/blob/main/setup_examples/MTB_Setup_Example.pswx). The example demonstrates the MTB setup only; it is not representative of a compliant plant model.

### 3.2 Preparation

#### 3.2.1 Create an MTB installation folder

Create an MTB subfolder in the PSCAD workspace folder, where the `.pswx` file is usually located, and copy or extract the MTB files into that folder.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/41a56341-6260-4bc0-8fe0-b5a24d695614" />
</p>

#### 3.2.2 Edit the Settings sheet

Fill in the model-specific information in the `Settings` sheet in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx). The workbook guide is described in [1. Quickstart Testcases Workbook Guide](#1-quickstart-testcases-workbook-guide).

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/2cfbcb3a-04cf-437b-83e6-e0ff8ea2bc5a" />
</p>

Important MTB 2.x settings include:

- **Default P available**: associated with `mtb_s_pavail_pu`, the `Pavail` event type, and `Pavail0`.
- **Default Q(U) droop**: associated with `mtb_s_qudroop`, the `QUdroop` event type, and `QUdroop0`.
- **Main Transformer Grounded**: associated with `mtb_s_mtrfrgnd` and `MtrfrGnd0`.

#### 3.2.3 Edit config.ini

Edit [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) if required.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/58f8bcba-b59b-491a-8f82-4080a2da9f57" />
</p>

The PSCAD execution script reads the following settings:

| Section       | Setting                                       | Default / fallback                          | Used for                                                                                                                      |
| ------------- | --------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `[General]` | `Casesheet path`                            | `testcases.xlsx`                          | Path to the`testcases.xlsx` file used for PSCAD execution.                                                                  |
| `[General]` | `Export folder`                             | `export`                                  | Folder where`.psout` result files are moved after execution.                                                                |
| `[Python]`  | `Python path`                               | blank                                       | Optional path appended to`sys.path`, often used for PSCAD embedded Python package access.                                   |
| `[PSCAD]`   | `Volley`                                    | `16` in code, `8` in the default config | Number of parallel PSCAD simulation tasks.                                                                                    |
| `[PSCAD]`   | `Tracing`                                   | `False`                                   | Sets PSCAD simulation-set affinity type.`False` disables tracing; `True` enables tracing for all workers.                 |
| `[PSCAD]`   | `State animation`                           | `False`                                   | Enables or disables schematic animation during simulation.                                                                    |
| `[PSCAD]`   | `Only in use channels`                      | `True`                                    | Only processes channels explicitly connected to output channels or plots.                                                     |
| `[PSCAD]`   | `Disable all unused PGBs`                   | `True`                                    | Synchronizes Plotter Group Blocks with`plotter/figureSetup.csv` and disables unused PGBs.                                   |
| `[PSCAD]`   | `Use legacy Unit measurement signal naming` | `True`                                    | Uses the legacy`<Unit_name>\<alias>_<signal_name>` naming style for Unit Measurement signals.                               |
| `[PSCAD]`   | `Fortran version`                           | no fallback                                 | Required when the script launches PSCAD from the command line. Ignored when connecting to an existing PSCAD instance.         |
| `[PSCAD]`   | `Workspace`                                 | no fallback                                 | Workspace loaded when the script launches PSCAD from the command line. Ignored when connecting to an existing PSCAD instance. |

> [!NOTE]
> `Tracing = False` corresponds to Disable Tracing. `Tracing = True` corresponds to Enable Tracing (All). Tracing is useful for debugging but can significantly slow down large parallel simulations.

<p align="left"><img width="300" alt="image" src="https://github.com/user-attachments/assets/a9fe5ea2-b904-438c-a97a-9dccf753cc80" /></p>

> [!NOTE]
> The Fortran compiler name shown in the PSCAD GUI may not exactly match the value that must be written in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini). When running without an existing PSCAD instance, an empty or invalid `Fortran version` makes the script print the valid Intel compiler names available on the machine.

<p align="left"><img width="600" alt="image" src="https://github.com/user-attachments/assets/fd00b678-699d-4df5-b68a-fbd5b619b8f3" /></p>

<p align="left"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/e06334e5-72ca-4836-9903-035a4db13173" /></p>

It may also be necessary to run the PSCAD **Environment Medic** and update the Fortran compiler list by selecting **Generate installed product list**, especially after a PSCAD server update.

<p align="left"><img width="400" alt="image" src="https://github.com/user-attachments/assets/4add2902-8ae6-41fe-9ce5-d88081cc48e5" /></p>

> [!IMPORTANT]
> Energinet's simulation model requirements currently specify that PSCAD models should use Intel Fortran 12 or 15.

### 3.3 MTB Setup in PSCAD

#### 3.3.1 Import the MTB into the PSCAD workspace

Open a workspace with all required models, libraries, ETRAN libraries, and resources. In the example workspace, the model under test is `SimpleSolarFarm` in [MTB_Setup_Example.pswx](https://github.com/Energinet-SimTools/MTB/blob/main/setup_examples/MTB_Setup_Example.pswx).

Add the following resources:

1. [MTB.pslx](https://github.com/Energinet-SimTools/MTB/blob/main/MTB.pslx), added as an existing project.
2. [interface.f](https://github.com/Energinet-SimTools/MTB/blob/main/interface.f), added as source code.
3. [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py), added as a script/app resource.
4. Optional [pscad_update_ums.py](https://github.com/Energinet-SimTools/MTB/blob/main/pscad_update_ums.py), used for Unit Measurement signal naming.
5. Optional [pscad_synchronize_pgbs.py](https://github.com/Energinet-SimTools/MTB/blob/main/pscad_synchronize_pgbs.py), used to inspect or synchronize Plotter Group Blocks.

All resources can also be added in one go by right-clicking the Resources folder and selecting **Add -> Other (*.*)**.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/cc044ace-b7f4-44d3-a782-10238ed21f5b" />
</p>

#### 3.3.2 Connect the MTB block to the PoC

1. Disconnect and disable the power grid from the PoC in the model. Keep any PoC measurements that are already present.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/f5562351-7f09-43f7-b96e-b59427bf3156" />
</p>

2. Copy the MTB block from the MTB project.

<p align="center">
  <img width="840" alt="image" src="https://github.com/user-attachments/assets/f347dab6-1a58-4ff5-a26e-07f5f97a68b6" />
</p>

3. Paste the MTB block into the plant model and connect it to the PoC.

<p align="center">
  <img width="630" alt="image" src="https://github.com/user-attachments/assets/9e9226a0-430b-4bef-9aa7-fe86231f0251" />
</p>

4. Adjust the orientation of the MTB block if required.

<p align="center">
  <img width="569" alt="image" src="https://github.com/user-attachments/assets/b9f25338-0de3-450c-8c43-3e87a5db32d3" />
</p>

#### 3.3.3 Connect MTB controls to the PPC

##### 3.3.3.1 MTB output signals

Right-click the MTB block, select **Edit Parameters...**, and open **Signal outputs** to view the output signals.

<p align="center">
  <img width="656" height="267" alt="image" src="https://github.com/user-attachments/assets/14899cf2-61a5-4007-ac9e-a7938d8d51ae" />
</p>
<p align="center">
  <img width="842" height="528" alt="image" src="https://github.com/user-attachments/assets/41a3e085-21b2-41ae-a138-600788bcfbfe" />
</p>

The main output signals are:

| Signal                      | Purpose                                                                                                                                                        |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Pref`                    | Active power reference in pu using`Pn` from the `Settings` sheet.                                                                                          |
| `Pavail`                  | Available active power limit in pu.                                                                                                                            |
| `Qref`                    | Shared reactive power, voltage, or power factor reference depending on Q mode.                                                                                 |
| `Qref_Q`                  | Reactive power reference when Q mode is active.                                                                                                                |
| `Qref_Qu`                 | Voltage reference when Q(U) mode is active.                                                                                                                    |
| `Qref_Qpf`                | Power factor reference when PF mode is active.                                                                                                                 |
| `Qref mode 3-6`           | Custom Q-mode outputs.                                                                                                                                         |
| `Q(U) droop`              | Q(U) droop value in percent.                                                                                                                                   |
| `Pmode`                   | Active power mode: 0 = FSM/LFSM disabled, 1 = LFSM, 2 = FSM, 3 = FSM + LFSM.                                                                                   |
| `Qmode`                   | Reactive power mode: 0 = Q, 1 = Q(U), 2 = PF.                                                                                                                  |
| `Main Transformer Ground` | Main transformer grounding signal.                                                                                                                             |
| `mtb_SIPS_g`              | Integer SIPS signal for generation facilities.                                                                                                                 |
| `mtb_SIPS_d`              | Integer SIPS signal for demand facilities.                                                                                                                     |
| `Custom signal 1-10`      | Custom signal outputs driven by`Signal 1`, `Signal 2`, etc. events in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx). |

##### 3.3.3.2 Convert input signals to the PPC

**Pref and Qref_Q**

If the PPC expects active and reactive power inputs in MW and Mvar, scale the pu references by the plant rating. In the example plant, rated at 10 MW, `mtb_Pref` and `mtb_Qref_Q` are multiplied by 10.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6340f51c-ea6c-4b4e-b59a-976eb0aaad73" width="400">
</p>

**Qref_Qu**

If the PPC uses a different voltage base than the MTB, scale the `Qref_Qu` signal accordingly. For example, converting from 152 kV to 161.9 kV gives a factor of `152 / 161.9 = 0.9388`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d595bf80-1824-4be3-904c-eb2b9200ec1f" width="400">
</p>

**Pmode and Qmode**

If the PPC expects different integer values for P modes or Q modes, use an X-Y table to map MTB output values to PPC input values.

<p align="center">
  <img width="875" height="427" alt="image" src="https://github.com/user-attachments/assets/fd61e0ac-56c6-41d9-8880-c8a1ed01add6" />
</p>

Example Qmode mapping:

| **Qmode** | **MTB output** | **Output tap 1** | **Output tap 2** | **Output tap 3** |
| :-------------- | :------------------- | :--------------------- | :--------------------- | :--------------------- |
| **Q**     | 0                    | 4                      | 0                      | 0                      |
| **U**     | 1                    | 5                      | 1                      | 0                      |
| **PF**    | 2                    | 3                      | 0                      | 1                      |

##### 3.3.3.3 Connect signals to the PPC

The exact signal routing is model-specific. In the example, P, Q, Q(U), and PF references are connected on the main canvas, while Qmode and Pmode are connected inside the PPC block.

<p align="center">
  <img width="941" height="1046" alt="image" src="https://github.com/user-attachments/assets/5bf5b203-81ba-4284-a4de-8e47ccf10487" />
</p>

**System protection (SIPS) signals**

For some plants, a System Integrity Protection Scheme (SIPS) interface is required. MTB supports this through `mtb_SIPS_g` for generation facilities and `mtb_SIPS_d` for demand facilities.

<p align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/bea23c6e-0fab-4b2e-a07d-eae213ea2df4" />
</p>

The MTB includes an **MTB SIPS Integer to Binary Decoder** block that decodes `mtb_SIPS_x` into `SIPS_x_step_y` binary signals. The default setup provides five SIPS steps.

<p align="center">
  <img width="379" alt="image" src="https://github.com/user-attachments/assets/be7df9c9-3e33-471a-8241-29ff358e5287" />
</p>
<p align="center">
  <img width="379" alt="image" src="https://github.com/user-attachments/assets/150afc9e-b9aa-4a0d-b77d-521a70af6415" />
</p>

The MTB provides a generic decoder instance and two preconfigured instances with the same signal names used in the plotter [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) for generation (RfG) and demand (DCC) cases.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/c0d391a2-43dd-4dd0-9e5e-d6debb3f45aa" />
</p>

**Available power signals**

Some MTB cases test changes in available power for solar and wind power plants. From MTB 2.0, a dedicated `mtb_Pavail` signal is provided in pu and can be used to set the upper active power limit.

<p align="center">
  <img width="550" alt="image" src="https://github.com/user-attachments/assets/431ce327-bcad-462a-b072-8d753444f656" />
</p>
<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/491d4d53-be87-4956-9759-9d329dde2546" />
</p>

A Wireless Radio Link can also be used to send the `Pavail` signal inside the solar plant and directly control irradiation in W/m<sup>2</sup>.

<p align="center">
  <img width="275" height="68" alt="image" src="https://github.com/user-attachments/assets/019fd21d-cb3a-4f88-87bf-2f44e9effc0a" />
</p>

<p align="center">
  <img width="1000" height="393" alt="image" src="https://github.com/user-attachments/assets/f0df8a4e-e6ae-49fd-8742-ddc39dd130f6" />
</p>

#### 3.3.4 Connect additional MTB measurements (optional)

The MTB block measures at PoC. Additional measurement points can be added with the **Unit measurement** block from the MTB project.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/3d6a8c7f-3cd4-4138-b1ac-2504f2772c3e" />
</p>

Copy and paste the block into the model and connect it to the point of interest. Use **Paste Special -> Paste Transfer** when pasting the block.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/b19aa7d6-ad6c-4229-aaa5-52b5d90127ce" />
</p>

Set the voltage base and apparent power base by editing the block parameters. The `Unit alias` parameter controls the legacy signal-name prefix.

<p align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/5c477d86-466a-49f9-b260-7ccdfb129f56" />
</p>

<p align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/2039fe90-f5f5-4a65-8fb9-e50325ba66b2" />
</p>

If `Use legacy Unit measurement signal naming = True`, Unit Measurement signals are named with both the Unit Measurement block name and alias. If it is `False`, the alias is ignored because `.psout` signal paths already include the Unit Measurement block instance name.

<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/043c61fb-623f-488c-bbfc-7ea9b5ea8bca" /></p>
<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/ffda44fa-2be6-43e5-bac6-a7f96357895a" /></p>
<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/69b09920-a7d8-42f2-946f-7c8d5762a4be" /></p>

> [!IMPORTANT]
> If `Disable all unused PGBs = True`, update the plotter [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) so any required Unit Measurement signals are listed. Otherwise those PGBs can be disabled before simulation.

<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/44981bcc-cba8-4c49-a4ef-4f0a69e59fd6" /></p>
<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/cbc7d591-6d23-416a-942f-e7b01bb7fea5" /></p>
<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/72362ee9-53d0-45dc-8cb4-f891510752ef" /></p>

### 3.4 Script Execution

#### 3.4.1 Running all selected cases (Volley mode)

The MTB can run selected cases in parallel. The usable volley count depends on the CPU and the available PSCAD license. The default [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) sets `Volley = 8`.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/e6f79223-ce73-47cf-958f-fc9c163d99b9" />
</p>

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/c6c0f4da-2566-4983-95bb-c594446520aa" />
</p>

To run the simulation from PSCAD, right-click `execute_pscad.py` and select **Run**.

<p align="center">
  <img width="424" height="223" alt="image" src="https://github.com/user-attachments/assets/775c4920-83d8-4fd1-8d2d-0151fc7a8c6c" />
</p>

Progress can be followed under **Simulation Sets -> MTB -> <model name></model>**. The PSCAD task number does not necessarily match the case rank from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx), because MTB orders tasks to reduce total simulation time. The script prints the Rank, Task ID, and Case name in the PSCAD Script Output window, and also writes `caseRankTaskID.csv` for OOM recovery.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1d567709-656b-4c60-b36f-9f51290d7c78" width="1000">
</p>

#### 3.4.2 Running individual cases (Manual mode)

To run a single rank:

1. Right-click the MTB block and select **Edit Parameters...**.
2. Change `Mode` to `Manual`.
3. Select the desired `Manual rank` from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx).
4. Run `execute_pscad.py`.

<p align="center"><img width="368" height="126" alt="image" src="https://github.com/user-attachments/assets/4501b6b8-40cf-420b-88b3-97089792d0b7" /></p>
<p align="center"><img width="572" height="461" alt="image" src="https://github.com/user-attachments/assets/21e380a8-be52-4142-8f8a-c8ae0fdf326f" /></p>
<p align="center"><img width="572" height="461" alt="image" src="https://github.com/user-attachments/assets/70621e7d-1d68-491c-a862-366243931965" /></p>
<p align="center"><img width="424" height="223" alt="image" src="https://github.com/user-attachments/assets/775c4920-83d8-4fd1-8d2d-0151fc7a8c6c" /></p>

The `.psout` file for the selected case is saved in a timestamped MTB subfolder inside the configured export folder.

### 3.5 Script Execution Finished

When the script finishes, result files are available in the configured export folder, by default `export`. The MTB creates `.psout` files that can be plotted with [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py) and compared with PowerFactory results. See [4. Quickstart Plotter Guide](#4-quickstart-plotter-guide).

### 3.6 Troubleshooting

#### 3.6.1 Wrong compiler

Running PSCAD with the wrong compiler can produce errors like these:

<p align="center"><img src="https://github.com/user-attachments/assets/34606231-8706-4cb3-83b8-1dcb342f7bf0" width="1000"></p>
<p align="center"><img src="https://github.com/user-attachments/assets/c17a1789-fd29-4d39-87f2-eec15bcc3c8f" width="800"></p>

To change compiler in PSCAD, go to **File -> Application Options -> Dependencies** and select the required Intel Fortran compiler.

<p align="center"><img src="https://github.com/user-attachments/assets/be8f5894-c6ca-44c0-818e-7c597a97fc58" width="800"></p>

#### 3.6.2 UnicodeDecodeError

If the PSCAD project name or folder path contains Danish letters such as `æ`, `ø`, or `å`, [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) may fail with a `UnicodeDecodeError`. Rename the project or folder path to use ASCII characters.

<p align="center"><img src="https://github.com/user-attachments/assets/af2b5773-8944-43e2-b028-321865563d03" width="800"></p>

#### 3.6.3 PSCAD Out of Memory (OOM) error

Large PSCAD projects with many signals and many test cases can run into PSCAD out-of-memory errors when generating `.psout` files.

<p align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/babfc155-7ae4-43bf-bb7f-f8361250505b" />
</p>

Before running the volley, [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) writes `caseRankTaskID.csv` with the mapping between case rank, PSCAD task ID, and case name. If PSCAD crashes, this mapping can be used with [recover_psout_files.py](https://github.com/Energinet-SimTools/MTB/blob/main/utility_scripts/recover_psout_files.py) to rename recovered `.psout` files from task IDs back to case ranks.

Two workarounds are commonly used when OOM errors occur regularly.

##### 3.6.3.1 Batch execution with smaller test case sets

Use [batch_execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/batch_execute_pscad.py) to run several smaller `testcases.xlsx` files in sequence:

```python
test_case_paths = ['testcases1.xlsx', # e.g. RfG Ranks: 1..44
                   'testcases2.xlsx', # e.g. RfG Ranks: 45..88
                   'testcases3.xlsx', # e.g. RfG Ranks: 89..132
                   'testcases4.xlsx', # e.g. RfG Ranks: 133..176
                   'testcases5.xlsx', # e.g. Custom Ranks: 3001..3044
                   'testcases6.xlsx'] # e.g. Custom Ranks: 3045..3087
```

The output is stored in separate timestamped MTB folders.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/2f96229a-fdb4-4a48-8697-e6a6837623e0" />

##### 3.6.3.2 Disable unused PGBs

Set `Disable all unused PGBs = True` in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) to disable Plotter Group Blocks that are not needed for plotting. [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) then calls functions from [pscad_synchronize_pgbs.py](https://github.com/Energinet-SimTools/MTB/blob/main/pscad_synchronize_pgbs.py):

| Function                                | Purpose                                                                                                              |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `getSignalsFromFigureSetup`           | Reads EMT signals from[figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv). |
| `validateFigureSetupAgainstWorkspace` | Verifies that requested signals exist in the PSCAD workspace.                                                        |
| `synchronizePGBsInProject`            | Enables required PGBs and disables PGBs that are not required.                                                       |

The script can also be run from within PSCAD to inspect which signals will be kept or disabled before applying synchronization.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2fcbc396-2ce2-4c6d-aae8-4e3e8c71a3dd" />

Example output:

```text
Success: All signals in figureSetup.csv were located in the workspace.

============================================================
Project: Solbakken
============================================================

Main\PPC\Pcontrol
======================
  Pref [KEEP]
  Pmeas [already disabled]
  Perror [WILL DISABLE]
  Pi [already disabled]
  Pp [already disabled]
  Ppi [WILL DISABLE]
  Pout [KEEP]

============================================================
Total enabled : 132
Total disabled: 88
Will keep     : 10
Will disable  : 123

Project Solbakken DRY RUN: Would disable 123, and enable 1.
============================================================
```

##### 3.6.3.3 Comparing the two OOM workarounds

A test on a TSO plant showed the following trade-off:

| Workaround                         | Advantage                                                            | Trade-off                                                                         |
| ---------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `batch_execute_pscad.py`         | All plant signals remain available                                   | Requires splitting`testcases.xlsx`; total result size was 10.3 GB in the test   |
| `Disable all unused PGBs = True` | Can use`testcases.xlsx` as-is; result size was 4.97 GB in the test | Only plant signals listed in`figureSetup.csv` are available for post-processing |

<p align="center">
  <img width="704" alt="image" src="https://github.com/user-attachments/assets/ca6b6b30-9a4b-471e-b902-07939b7fe6cc" />
</p>

## 3. Quickstart PSCAD Guide

### 3.1 System Requirements

The MTB [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) script is used to execute MTB test cases for a PSCAD plant model. It supports two execution modes:

| Mode                      | Python environment                       | Typical use                                                |
| ------------------------- | ---------------------------------------- | ---------------------------------------------------------- |
| Run from within PSCAD     | PSCAD embedded Python 3.7.2              | Automation tasks that may run slightly faster inside PSCAD |
| Run from the command line | External Python, for example Python 3.13 | Automated execution and batch runs                         |

The required Python packages are listed in [requirements.txt](https://github.com/Energinet-SimTools/MTB/blob/main/requirements.txt) in the main MTB folder.

#### 3.1.1 Running from within PSCAD

When running [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) from within PSCAD, PSCAD 5.0.2 uses its embedded Python 3.7.2 environment. This is not an interactive execution workflow; it is mainly useful because some PSCAD automation calls may run slightly faster when executed inside PSCAD.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/abb967aa-bbb2-49ae-8dc0-54fd21b0c7dc" />
</p>

External packages cannot always be installed directly into PSCAD's embedded Python environment. A practical workaround is:

1. Install Python 3.7.x.
2. Install the MTB requirements into that Python 3.7.x installation or virtual environment:

```powershell
<PATH-TO-PYTHON37> -m pip install -r requirements.txt
```

A typical Python path is:

```text
C:\Program Files\Python37\python.exe
```

If normal installation is blocked by permissions, install to the user's roaming Python folder:

```powershell
python -m pip install --target C:\Users\<USERNAME>\AppData\Roaming\Python\Python37\site-packages -r requirements.txt
```

The MTB usually finds the Python path automatically, but an additional path can be added with the `Python path` setting in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini), for example:

```text
C:\Program Files\Python37\Lib\site-packages
C:\Users\<USERNAME>\AppData\Roaming\Python\Python37\site-packages
```

#### 3.1.2 Running from the command line

When running [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) from the command line, or through [batch_execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/batch_execute_pscad.py), the script uses the active external Python installation.

Install the MTB requirements for that Python installation:

```powershell
python -m pip install -r requirements.txt
```

There are two command-line scenarios:

| Scenario                     | Behaviour                                                                                                                                                                                 |
| ---------------------------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| PSCAD is already running     | `execute_pscad.py` searches for a `Pscad.exe` process owned by the current Windows user and connects to one of its listening ports.                                                   |
| PSCAD is not already running | `execute_pscad.py` launches PSCAD 5.0.2, acquires a certificate license that meets the configured `Volley`, loads the configured workspace, and sets the configured Fortran compiler. |

<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/230a8101-f7ae-4f90-ba76-9ffb7a48c57d" /></p>

<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/ad5d1729-2a51-4091-9f17-c720061bd095" /></p>

> [!IMPORTANT]
> Command-line execution that launches PSCAD requires certificate licensing. If no existing PSCAD instance is found, the script uses the first available certificate that meets the `Volley` requirement in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini).

#### 3.1.3 Example workspace

An example setup is available in [setup_examples](https://github.com/Energinet-SimTools/MTB/tree/main/setup_examples), including [SimpleSolarFarm.pscx](https://github.com/Energinet-SimTools/MTB/blob/main/setup_examples/SimpleSolarFarm.pscx) and [MTB_Setup_Example.pswx](https://github.com/Energinet-SimTools/MTB/blob/main/setup_examples/MTB_Setup_Example.pswx). The example demonstrates the MTB setup only; it is not representative of a compliant plant model.

### 3.2 Preparation

#### 3.2.1 Create an MTB installation folder

Create an MTB subfolder in the PSCAD workspace folder, where the `.pswx` file is usually located, and copy or extract the MTB files into that folder.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/41a56341-6260-4bc0-8fe0-b5a24d695614" />
</p>

#### 3.2.2 Edit the Settings sheet

Fill in the model-specific information in the `Settings` sheet in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx). The workbook guide is described in [1. Quickstart Testcases Workbook Guide](#1-quickstart-testcases-workbook-guide).

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/2cfbcb3a-04cf-437b-83e6-e0ff8ea2bc5a" />
</p>

Important MTB 2.x settings include:

- **Default P available**: associated with `mtb_s_pavail_pu`, the `Pavail` event type, and `Pavail0`.
- **Default Q(U) droop**: associated with `mtb_s_qudroop`, the `QUdroop` event type, and `QUdroop0`.
- **Main Transformer Grounded**: associated with `mtb_s_mtrfrgnd` and `MtrfrGnd0`.

#### 3.2.3 Edit config.ini

Edit [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) if required.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/58f8bcba-b59b-491a-8f82-4080a2da9f57" />
</p>

The PSCAD execution script reads the following settings:

| Section       | Setting                                       | Default / fallback                          | Used for                                                                                                                      |
| ------------- | --------------------------------------------- | ------------------------------------------- | ----------------------------------------------------------------------------------------------------------------------------- |
| `[General]` | `Casesheet path`                            | `testcases.xlsx`                          | Path to the`testcases.xlsx` file used for PSCAD execution.                                                                  |
| `[General]` | `Export folder`                             | `export`                                  | Folder where`.psout` result files are moved after execution.                                                                |
| `[Python]`  | `Python path`                               | blank                                       | Optional path appended to`sys.path`, often used for PSCAD embedded Python package access.                                   |
| `[PSCAD]`   | `Volley`                                    | `16` in code, `8` in the default config | Number of parallel PSCAD simulation tasks.                                                                                    |
| `[PSCAD]`   | `Tracing`                                   | `False`                                   | Sets PSCAD simulation-set affinity type.`False` disables tracing; `True` enables tracing for all workers.                 |
| `[PSCAD]`   | `State animation`                           | `False`                                   | Enables or disables schematic animation during simulation.                                                                    |
| `[PSCAD]`   | `Only in use channels`                      | `True`                                    | Only processes channels explicitly connected to output channels or plots.                                                     |
| `[PSCAD]`   | `Disable all unused PGBs`                   | `True`                                    | Synchronizes Plotter Group Blocks with`plotter/figureSetup.csv` and disables unused PGBs.                                   |
| `[PSCAD]`   | `Use legacy Unit measurement signal naming` | `True`                                    | Uses the legacy`<Unit_name>\<alias>_<signal_name>` naming style for Unit Measurement signals.                               |
| `[PSCAD]`   | `Fortran version`                           | no fallback                                 | Required when the script launches PSCAD from the command line. Ignored when connecting to an existing PSCAD instance.         |
| `[PSCAD]`   | `Workspace`                                 | no fallback                                 | Workspace loaded when the script launches PSCAD from the command line. Ignored when connecting to an existing PSCAD instance. |

> [!NOTE]
> `Tracing = False` corresponds to Disable Tracing. `Tracing = True` corresponds to Enable Tracing (All). Tracing is useful for debugging but can significantly slow down large parallel simulations.

<p align="left"><img width="300" alt="image" src="https://github.com/user-attachments/assets/a9fe5ea2-b904-438c-a97a-9dccf753cc80" /></p>

> [!NOTE]
> The Fortran compiler name shown in the PSCAD GUI may not exactly match the value that must be written in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini). When running without an existing PSCAD instance, an empty or invalid `Fortran version` makes the script print the valid Intel compiler names available on the machine.

<p align="left"><img width="600" alt="image" src="https://github.com/user-attachments/assets/fd00b678-699d-4df5-b68a-fbd5b619b8f3" /></p>

<p align="left"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/e06334e5-72ca-4836-9903-035a4db13173" /></p>

It may also be necessary to run the PSCAD **Environment Medic** and update the Fortran compiler list by selecting **Generate installed product list**, especially after a PSCAD server update.

<p align="left"><img width="400" alt="image" src="https://github.com/user-attachments/assets/4add2902-8ae6-41fe-9ce5-d88081cc48e5" /></p>

> [!IMPORTANT]
> Energinet's simulation model requirements currently specify that PSCAD models should use Intel Fortran 12 or 15.

### 3.3 MTB Setup in PSCAD

#### 3.3.1 Import the MTB into the PSCAD workspace

Open a workspace with all required models, libraries, ETRAN libraries, and resources. In the example workspace, the model under test is `SimpleSolarFarm` in [MTB_Setup_Example.pswx](https://github.com/Energinet-SimTools/MTB/blob/main/setup_examples/MTB_Setup_Example.pswx).

Add the following resources:

1. [MTB.pslx](https://github.com/Energinet-SimTools/MTB/blob/main/MTB.pslx), added as an existing project.
2. [interface.f](https://github.com/Energinet-SimTools/MTB/blob/main/interface.f), added as source code.
3. [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py), added as a script/app resource.
4. Optional [pscad_update_ums.py](https://github.com/Energinet-SimTools/MTB/blob/main/pscad_update_ums.py), used for Unit Measurement signal naming.
5. Optional [pscad_synchronize_pgbs.py](https://github.com/Energinet-SimTools/MTB/blob/main/pscad_synchronize_pgbs.py), used to inspect or synchronize Plotter Group Blocks.

All resources can also be added in one go by right-clicking the Resources folder and selecting **Add -> Other (*.*)**.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/cc044ace-b7f4-44d3-a782-10238ed21f5b" />
</p>

#### 3.3.2 Connect the MTB block to the PoC

1. Disconnect and disable the power grid from the PoC in the model. Keep any PoC measurements that are already present.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/f5562351-7f09-43f7-b96e-b59427bf3156" />
</p>

2. Copy the MTB block from the MTB project.

<p align="center">
  <img width="840" alt="image" src="https://github.com/user-attachments/assets/f347dab6-1a58-4ff5-a26e-07f5f97a68b6" />
</p>

3. Paste the MTB block into the plant model and connect it to the PoC.

<p align="center">
  <img width="630" alt="image" src="https://github.com/user-attachments/assets/9e9226a0-430b-4bef-9aa7-fe86231f0251" />
</p>

4. Adjust the orientation of the MTB block if required.

<p align="center">
  <img width="569" alt="image" src="https://github.com/user-attachments/assets/b9f25338-0de3-450c-8c43-3e87a5db32d3" />
</p>

#### 3.3.3 Connect MTB controls to the PPC

##### 3.3.3.1 MTB output signals

Right-click the MTB block, select **Edit Parameters...**, and open **Signal outputs** to view the output signals.

<p align="center">
  <img width="656" height="267" alt="image" src="https://github.com/user-attachments/assets/14899cf2-61a5-4007-ac9e-a7938d8d51ae" />
</p>
<p align="center">
  <img width="842" height="528" alt="image" src="https://github.com/user-attachments/assets/41a3e085-21b2-41ae-a138-600788bcfbfe" />
</p>

The main output signals are:

| Signal                      | Purpose                                                                                                                                                        |
| --------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Pref`                    | Active power reference in pu using`Pn` from the `Settings` sheet.                                                                                          |
| `Pavail`                  | Available active power limit in pu.                                                                                                                            |
| `Qref`                    | Shared reactive power, voltage, or power factor reference depending on Q mode.                                                                                 |
| `Qref_Q`                  | Reactive power reference when Q mode is active.                                                                                                                |
| `Qref_Qu`                 | Voltage reference when Q(U) mode is active.                                                                                                                    |
| `Qref_Qpf`                | Power factor reference when PF mode is active.                                                                                                                 |
| `Qref mode 3-6`           | Custom Q-mode outputs.                                                                                                                                         |
| `Q(U) droop`              | Q(U) droop value in percent.                                                                                                                                   |
| `Pmode`                   | Active power mode: 0 = FSM/LFSM disabled, 1 = LFSM, 2 = FSM, 3 = FSM + LFSM.                                                                                   |
| `Qmode`                   | Reactive power mode: 0 = Q, 1 = Q(U), 2 = PF.                                                                                                                  |
| `Main Transformer Ground` | Main transformer grounding signal.                                                                                                                             |
| `mtb_SIPS_g`              | Integer SIPS signal for generation facilities.                                                                                                                 |
| `mtb_SIPS_d`              | Integer SIPS signal for demand facilities.                                                                                                                     |
| `Custom signal 1-10`      | Custom signal outputs driven by`Signal 1`, `Signal 2`, etc. events in [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx). |

##### 3.3.3.2 Convert input signals to the PPC

**Pref and Qref_Q**

If the PPC expects active and reactive power inputs in MW and Mvar, scale the pu references by the plant rating. In the example plant, rated at 10 MW, `mtb_Pref` and `mtb_Qref_Q` are multiplied by 10.

<p align="center">
  <img src="https://github.com/user-attachments/assets/6340f51c-ea6c-4b4e-b59a-976eb0aaad73" width="400">
</p>

**Qref_Qu**

If the PPC uses a different voltage base than the MTB, scale the `Qref_Qu` signal accordingly. For example, converting from 152 kV to 161.9 kV gives a factor of `152 / 161.9 = 0.9388`.

<p align="center">
  <img src="https://github.com/user-attachments/assets/d595bf80-1824-4be3-904c-eb2b9200ec1f" width="400">
</p>

**Pmode and Qmode**

If the PPC expects different integer values for P modes or Q modes, use an X-Y table to map MTB output values to PPC input values.

<p align="center">
  <img width="875" height="427" alt="image" src="https://github.com/user-attachments/assets/fd61e0ac-56c6-41d9-8880-c8a1ed01add6" />
</p>

Example Qmode mapping:

| **Qmode** | **MTB output** | **Output tap 1** | **Output tap 2** | **Output tap 3** |
| :-------------- | :------------------- | :--------------------- | :--------------------- | :--------------------- |
| **Q**     | 0                    | 4                      | 0                      | 0                      |
| **U**     | 1                    | 5                      | 1                      | 0                      |
| **PF**    | 2                    | 3                      | 0                      | 1                      |

##### 3.3.3.3 Connect signals to the PPC

The exact signal routing is model-specific. In the example, P, Q, Q(U), and PF references are connected on the main canvas, while Qmode and Pmode are connected inside the PPC block.

<p align="center">
  <img width="941" height="1046" alt="image" src="https://github.com/user-attachments/assets/5bf5b203-81ba-4284-a4de-8e47ccf10487" />
</p>

**System protection (SIPS) signals**

For some plants, a System Integrity Protection Scheme (SIPS) interface is required. MTB supports this through `mtb_SIPS_g` for generation facilities and `mtb_SIPS_d` for demand facilities.

<p align="center">
  <img width="800" alt="image" src="https://github.com/user-attachments/assets/bea23c6e-0fab-4b2e-a07d-eae213ea2df4" />
</p>

The MTB includes an **MTB SIPS Integer to Binary Decoder** block that decodes `mtb_SIPS_x` into `SIPS_x_step_y` binary signals. The default setup provides five SIPS steps.

<p align="center">
  <img width="379" alt="image" src="https://github.com/user-attachments/assets/be7df9c9-3e33-471a-8241-29ff358e5287" />
</p>
<p align="center">
  <img width="379" alt="image" src="https://github.com/user-attachments/assets/150afc9e-b9aa-4a0d-b77d-521a70af6415" />
</p>

The MTB provides a generic decoder instance and two preconfigured instances with the same signal names used in the plotter [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) for generation (RfG) and demand (DCC) cases.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/c0d391a2-43dd-4dd0-9e5e-d6debb3f45aa" />
</p>

**Available power signals**

Some MTB cases test changes in available power for solar and wind power plants. From MTB 2.0, a dedicated `mtb_Pavail` signal is provided in pu and can be used to set the upper active power limit.

<p align="center">
  <img width="550" alt="image" src="https://github.com/user-attachments/assets/431ce327-bcad-462a-b072-8d753444f656" />
</p>
<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/491d4d53-be87-4956-9759-9d329dde2546" />
</p>

A Wireless Radio Link can also be used to send the `Pavail` signal inside the solar plant and directly control irradiation in W/m<sup>2</sup>.

<p align="center">
  <img width="275" height="68" alt="image" src="https://github.com/user-attachments/assets/019fd21d-cb3a-4f88-87bf-2f44e9effc0a" />
</p>

<p align="center">
  <img width="1000" height="393" alt="image" src="https://github.com/user-attachments/assets/f0df8a4e-e6ae-49fd-8742-ddc39dd130f6" />
</p>

#### 3.3.4 Connect additional MTB measurements (optional)

The MTB block measures at PoC. Additional measurement points can be added with the **Unit measurement** block from the MTB project.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/3d6a8c7f-3cd4-4138-b1ac-2504f2772c3e" />
</p>

Copy and paste the block into the model and connect it to the point of interest. Use **Paste Special -> Paste Transfer** when pasting the block.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/b19aa7d6-ad6c-4229-aaa5-52b5d90127ce" />
</p>

Set the voltage base and apparent power base by editing the block parameters. The `Unit alias` parameter controls the legacy signal-name prefix.

<p align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/5c477d86-466a-49f9-b260-7ccdfb129f56" />
</p>

<p align="center">
  <img width="700" alt="image" src="https://github.com/user-attachments/assets/2039fe90-f5f5-4a65-8fb9-e50325ba66b2" />
</p>

If `Use legacy Unit measurement signal naming = True`, Unit Measurement signals are named with both the Unit Measurement block name and alias. If it is `False`, the alias is ignored because `.psout` signal paths already include the Unit Measurement block instance name.

<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/043c61fb-623f-488c-bbfc-7ea9b5ea8bca" /></p>
<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/ffda44fa-2be6-43e5-bac6-a7f96357895a" /></p>
<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/69b09920-a7d8-42f2-946f-7c8d5762a4be" /></p>

> [!IMPORTANT]
> If `Disable all unused PGBs = True`, update the plotter [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) so any required Unit Measurement signals are listed. Otherwise those PGBs can be disabled before simulation.

<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/44981bcc-cba8-4c49-a4ef-4f0a69e59fd6" /></p>
<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/cbc7d591-6d23-416a-942f-e7b01bb7fea5" /></p>
<p align="center"><img width="1000" alt="image" src="https://github.com/user-attachments/assets/72362ee9-53d0-45dc-8cb4-f891510752ef" /></p>

### 3.4 Script Execution

#### 3.4.1 Running all selected cases (Volley mode)

The MTB can run selected cases in parallel. The usable volley count depends on the CPU and the available PSCAD license. The default [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) sets `Volley = 8`.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/e6f79223-ce73-47cf-958f-fc9c163d99b9" />
</p>

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/c6c0f4da-2566-4983-95bb-c594446520aa" />
</p>

To run the simulation from PSCAD, right-click `execute_pscad.py` and select **Run**.

<p align="center">
  <img width="424" height="223" alt="image" src="https://github.com/user-attachments/assets/775c4920-83d8-4fd1-8d2d-0151fc7a8c6c" />
</p>

Progress can be followed under **Simulation Sets -> MTB -> <model name></model>**. The PSCAD task number does not necessarily match the case rank from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx), because MTB orders tasks to reduce total simulation time. The script prints the Rank, Task ID, and Case name in the PSCAD Script Output window, and also writes `caseRankTaskID.csv` for OOM recovery.

<p align="center">
  <img src="https://github.com/user-attachments/assets/1d567709-656b-4c60-b36f-9f51290d7c78" width="1000">
</p>

#### 3.4.2 Running individual cases (Manual mode)

To run a single rank:

1. Right-click the MTB block and select **Edit Parameters...**.
2. Change `Mode` to `Manual`.
3. Select the desired `Manual rank` from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx).
4. Run `execute_pscad.py`.

<p align="center"><img width="368" height="126" alt="image" src="https://github.com/user-attachments/assets/4501b6b8-40cf-420b-88b3-97089792d0b7" /></p>
<p align="center"><img width="572" height="461" alt="image" src="https://github.com/user-attachments/assets/21e380a8-be52-4142-8f8a-c8ae0fdf326f" /></p>
<p align="center"><img width="572" height="461" alt="image" src="https://github.com/user-attachments/assets/70621e7d-1d68-491c-a862-366243931965" /></p>
<p align="center"><img width="424" height="223" alt="image" src="https://github.com/user-attachments/assets/775c4920-83d8-4fd1-8d2d-0151fc7a8c6c" /></p>

The `.psout` file for the selected case is saved in a timestamped MTB subfolder inside the configured export folder.

### 3.5 Script Execution Finished

When the script finishes, result files are available in the configured export folder, by default `export`. The MTB creates `.psout` files that can be plotted with [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py) and compared with PowerFactory results. See [4. Quickstart Plotter Guide](#4-quickstart-plotter-guide).

### 3.6 Troubleshooting

#### 3.6.1 Wrong compiler

Running PSCAD with the wrong compiler can produce errors like these:

<p align="center"><img src="https://github.com/user-attachments/assets/34606231-8706-4cb3-83b8-1dcb342f7bf0" width="1000"></p>
<p align="center"><img src="https://github.com/user-attachments/assets/c17a1789-fd29-4d39-87f2-eec15bcc3c8f" width="800"></p>

To change compiler in PSCAD, go to **File -> Application Options -> Dependencies** and select the required Intel Fortran compiler.

<p align="center"><img src="https://github.com/user-attachments/assets/be8f5894-c6ca-44c0-818e-7c597a97fc58" width="800"></p>

#### 3.6.2 UnicodeDecodeError

If the PSCAD project name or folder path contains Danish letters such as `æ`, `ø`, or `å`, [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) may fail with a `UnicodeDecodeError`. Rename the project or folder path to use ASCII characters.

<p align="center"><img src="https://github.com/user-attachments/assets/af2b5773-8944-43e2-b028-321865563d03" width="800"></p>

#### 3.6.3 PSCAD Out of Memory (OOM) error

Large PSCAD projects with many signals and many test cases can run into PSCAD out-of-memory errors when generating `.psout` files.

<p align="center">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/babfc155-7ae4-43bf-bb7f-f8361250505b" />
</p>

Before running the volley, [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) writes `caseRankTaskID.csv` with the mapping between case rank, PSCAD task ID, and case name. If PSCAD crashes, this mapping can be used with [recover_psout_files.py](https://github.com/Energinet-SimTools/MTB/blob/main/utility_scripts/recover_psout_files.py) to rename recovered `.psout` files from task IDs back to case ranks.

Two workarounds are commonly used when OOM errors occur regularly.

##### 3.6.3.1 Batch execution with smaller test case sets

Use [batch_execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/batch_execute_pscad.py) to run several smaller `testcases.xlsx` files in sequence:

```python
test_case_paths = ['testcases1.xlsx', # e.g. RfG Ranks: 1..44
                   'testcases2.xlsx', # e.g. RfG Ranks: 45..88
                   'testcases3.xlsx', # e.g. RfG Ranks: 89..132
                   'testcases4.xlsx', # e.g. RfG Ranks: 133..176
                   'testcases5.xlsx', # e.g. Custom Ranks: 3001..3044
                   'testcases6.xlsx'] # e.g. Custom Ranks: 3045..3087
```

The output is stored in separate timestamped MTB folders.

<img width="800" alt="image" src="https://github.com/user-attachments/assets/2f96229a-fdb4-4a48-8697-e6a6837623e0" />

##### 3.6.3.2 Disable unused PGBs

Set `Disable all unused PGBs = True` in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/config.ini) to disable Plotter Group Blocks that are not needed for plotting. [execute_pscad.py](https://github.com/Energinet-SimTools/MTB/blob/main/execute_pscad.py) then calls functions from [pscad_synchronize_pgbs.py](https://github.com/Energinet-SimTools/MTB/blob/main/pscad_synchronize_pgbs.py):

| Function                                | Purpose                                                                                                              |
| --------------------------------------- | -------------------------------------------------------------------------------------------------------------------- |
| `getSignalsFromFigureSetup`           | Reads EMT signals from[figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv). |
| `validateFigureSetupAgainstWorkspace` | Verifies that requested signals exist in the PSCAD workspace.                                                        |
| `synchronizePGBsInProject`            | Enables required PGBs and disables PGBs that are not required.                                                       |

The script can also be run from within PSCAD to inspect which signals will be kept or disabled before applying synchronization.

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2fcbc396-2ce2-4c6d-aae8-4e3e8c71a3dd" />

Example output:

```text
Success: All signals in figureSetup.csv were located in the workspace.

============================================================
Project: Solbakken
============================================================

Main\PPC\Pcontrol
======================
  Pref [KEEP]
  Pmeas [already disabled]
  Perror [WILL DISABLE]
  Pi [already disabled]
  Pp [already disabled]
  Ppi [WILL DISABLE]
  Pout [KEEP]

============================================================
Total enabled : 132
Total disabled: 88
Will keep     : 10
Will disable  : 123

Project Solbakken DRY RUN: Would disable 123, and enable 1.
============================================================
```

##### 3.6.3.3 Comparing the two OOM workarounds

A test on a TSO plant showed the following trade-off:

| Workaround                         | Advantage                                                            | Trade-off                                                                         |
| ---------------------------------- | -------------------------------------------------------------------- | --------------------------------------------------------------------------------- |
| `batch_execute_pscad.py`         | All plant signals remain available                                   | Requires splitting`testcases.xlsx`; total result size was 10.3 GB in the test   |
| `Disable all unused PGBs = True` | Can use`testcases.xlsx` as-is; result size was 4.97 GB in the test | Only plant signals listed in`figureSetup.csv` are available for post-processing |

<p align="center">
  <img width="704" alt="image" src="https://github.com/user-attachments/assets/ca6b6b30-9a4b-471e-b902-07939b7fe6cc" />
</p>

---

## 4. Quickstart Plotter Guide

### 4.1 System Requirements

The MTB plotter is located in the [plotter](https://github.com/Energinet-SimTools/MTB/tree/main/plotter) folder and is run with Python. The plotter has its own dependency file, [plotter/requirements.txt](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/requirements.txt).

Install the plotter dependencies from the `plotter` folder:

```powershell
cd plotter
python -m pip install -r requirements.txt
```

The plotter has been developed and tested with recent Python versions. PSCAD `.psout` support requires the `mhi.psout` package, and static image export requires Plotly/Kaleido.

### 4.2 Preparation

The MTB plotter creates comparative plots from RMS and EMT simulation results. It can generate HTML reports, image files, analytical guide curves for selected cases, and cursor metric tables.

The most important plotter files are:

| File                                                                                          | Purpose                                             |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py)           | Main plotter script                                 |
| [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/config.ini)           | Plotter configuration and simulation result paths   |
| [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) | Defines which figures and signals should be plotted |
| [cursorSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursorSetup.csv) | Defines cursor metrics and cursor time intervals    |

Before running the plotter, configure at least [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/config.ini). Optionally edit [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) and [cursorSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursorSetup.csv).

### 4.3 Configuration of config.ini<a name="config"></a>

The plotter configuration file controls output folders, output formats, guide curves, cursor tables, multiprocessing, the testcase spreadsheet, and the result folders to scan.

Example configuration:

<img width="350" alt="image" src="https://github.com/user-attachments/assets/a91ed21b-988d-428f-be16-841e505bc950" /><br>

The current `[config]` parameters are:

| Parameter             | Type    | Default               | Description                                                                                                                                          |
| --------------------- | ------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `resultsDir`        | string  | `results`           | Folder where generated`.html`, image, and cursor output files are stored. The folder is created if it does not exist.                              |
| `genHTML`           | boolean | `True`              | Generate HTML report files.                                                                                                                          |
| `genImage`          | boolean | `True`              | Generate static image files.                                                                                                                         |
| `genGuide`          | boolean | `False`             | Generate analytical guide curves for selected cases. See[5. Generation of Guide Curves](5.-Generation-of-Guide-Curves).                               |
| `genCursorHTML`     | boolean | `True`              | Include cursor metric tables in the HTML output. See[6. Cursor Metrics](6.-Cursor-Metrics).                                                           |
| `genCursorPDF`      | boolean | `False`             | Generate separate PDF files containing cursor metric tables.                                                                                         |
| `imageFormat`       | string  | `png`               | Static image format, for example`png`, `jpg`, or `svg`, depending on Plotly/Kaleido support.                                                   |
| `htmlColumns`       | integer | `2`                 | Number of columns used for HTML figure layout. Must be greater than 0 when`genHTML = True`.                                                        |
| `imageColumns`      | integer | `3`                 | Number of columns used for static image layout. Must be greater than 0 when`genImage = True`.                                                      |
| `htmlCursorColumns` | integer | `2`                 | Number of columns used for cursor tables in HTML output.                                                                                             |
| `processes`         | integer | `8`                 | Number of concurrent Python processes used to generate result files. Must be greater than 0. Use`1` for sequential execution and easier debugging. |
| `testcaseSheet`     | string  | `..\testcases.xlsx` | Path to the`testcases.xlsx` file used to generate the simulation results. This is mandatory for MTB 2.x.                                           |

> [!NOTE]
> If `htmlColumns > 3`, the HTML output is created as a subplot with a common legend instead of separate figures with individual legends.

> [!IMPORTANT]
> From MTB 2.0, `testcaseSheet` must point to the same `testcases.xlsx` file that was used to generate the PowerFactory and PSCAD simulation results. The plotter uses it for case names, guide curves, and cursor-related context.

The `[Simulation data paths]` section defines the RMS and EMT result folders that should be plotted:

```ini
[Simulation data paths]
EMT = ..\export\MTB_10122025135456
RMS = ..\export\MTB_23122025140547
```

Each entry is read as:

| Left side                                  | Right side                               |
| ------------------------------------------ | ---------------------------------------- |
| Legend/group name shown in the plot output | Path to a folder containing result files |

> [!TIP]
> Add more lines under `[Simulation data paths]` to compare multiple model versions, for example `RMS_V04`, `RMS_V05`, `EMT_V04`, and `EMT_V05`.

The plotter automatically categorizes result files found in the configured paths:

| Type          | Enum | File pattern / detection                                                                                                  |
| ------------- | ---: | ------------------------------------------------------------------------------------------------------------------------- |
| `RMS`       |    0 | `.csv` file where the second line starts with `"b:tnow in s"`                                                         |
| `EMT_INF`   |    1 | `.inf` file where the first line starts with `PGB(1)`; associated `.csv` data files are expected in the same folder |
| `EMT_PSOUT` |    2 | `.psout` file                                                                                                           |
| `EMT_CSV`   |    3 | `.csv` file where the first line starts with `time;`                                                                  |
| `EMT_ZIP`   |    4 | `.zip`, `.gz`, `.bz2`, or `.xz` compressed EMT CSV output                                                         |

> [!NOTE]
> The plotter now determines the MTB path in `.psout` files automatically by searching for configured MTB signals. A separate `psoutPathMTB` setting is no longer required.

### 4.4 Configuration of figureSetup.csv<a name="figureSetup"></a>

The figure setup file, [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv), defines the plot figures and the RMS/EMT signals shown in each figure. A maximum of three EMT signals and three RMS signals can be specified per result file for each figure.

| Column                   | Description                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------------------- |
| `figure`               | Figure number. Currently used as an identifier in the setup file.                                   |
| `title`                | Figure title used in the plot output.                                                               |
| `units`                | Units displayed on the y-axis.                                                                      |
| `emt_signal_1`         | First EMT signal to plot.                                                                           |
| `emt_signal_2`         | Second EMT signal to plot.                                                                          |
| `emt_signal_3`         | Third EMT signal to plot.                                                                           |
| `rms_signal_1`         | First RMS signal to plot.                                                                           |
| `rms_signal_2`         | Second RMS signal to plot.                                                                          |
| `rms_signal_3`         | Third RMS signal to plot.                                                                           |
| `down_sampling_method` | Down-sampling method:`gradient`, `amount`, or `no_down_sampling`.                             |
| `gradient_threshold`   | Threshold used when`down_sampling_method = gradient`.                                             |
| `include_in_case`      | Comma-separated list of ranks where this figure should be included. If blank, the figure is global. |
| `exclude_in_case`      | Comma-separated list of ranks where this figure should be excluded.                                 |

The plotter first builds a list of global figures where `include_in_case` is blank. For each rank mentioned in `include_in_case` or `exclude_in_case`, it starts with those global figures, adds specifically included figures, and removes specifically excluded figures.

> [!TIP]
> If several RMS and EMT result folders are configured, a figure can quickly contain many traces. In that case, consider plotting fewer signals per figure to keep the legend readable.

> [!WARNING]
> If `down_sampling_method = no_down_sampling`, generated HTML files can become large and slow to load.

> [!NOTE]
> The CSV file uses Danish regional settings, so `;` must be used as the field separator. If the file is saved with comma delimiters, `plotter.py` will not read it correctly.

The default [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) can be edited in Microsoft Excel:

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/c2a1cd3d-e669-48c2-8f88-5495792d1ba9" />
</p>

The default figure setup includes signal selections for:

- Phase-phase voltages at PoC
- Phase-ground voltages at PoC
- Positive- and negative-sequence voltages at PoC
- Total currents at PoC
- Id and Iq currents at PoC
- Active and reactive power at PoC
- Frequency at PoC
- Id and Iq currents measured by the PLL
- Id and Iq currents and positive-sequence voltage at terminals
- Direct measurements at generating-unit terminals using the Unit block in PSCAD and PowerFactory
- Instantaneous voltage and current from the EMT model

### 4.5 Configuration of cursorSetup.csv<a name="cursorSetup"></a>

The cursor setup file, [cursorSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursorSetup.csv), defines cursor metric tables for selected ranks. It is only used when `genCursorHTML = True` or `genCursorPDF = True`.

The detailed cursor metric setup is described in [6. Cursor Metrics](6.-Cursor-Metrics).

### 4.6 Script Execution

Run the plotter from the `plotter` folder after [config.ini](#config), and optionally [figureSetup.csv](#figureSetup) and [cursorSetup.csv](#cursorSetup), have been configured:

```powershell
cd plotter
python plotter.py
```

The generated HTML, image, and cursor result files are written to the folder defined by `resultsDir` in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/config.ini).

If the `.py` extension is associated with a Python interpreter, double-clicking `plotter.py` opens a new console window and starts the script:

<p align="center">
  <img width="363" height="509" alt="image" src="https://github.com/user-attachments/assets/92a4832a-72ec-4100-aba5-7793182f650b" />
</p>

> [!NOTE]
> The console window may close automatically when the script finishes. Running `python plotter.py` from an already-open console is usually better, especially when debugging.

The script first loads and prints the configuration, then scans the configured simulation data paths and maps recognized result files by rank. Depending on `processes`, the plotter either processes ranks sequentially or distributes them across multiple Python processes.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/b33a1105-e518-41b0-b388-82b180b93425" />
</p>

When `processes > 1`, a progress bar is displayed:

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/20297c73-3f92-4cfb-8e86-ffaa64999451" />
</p>

Next to the progress bar, output similar to the following may be displayed:

```text
136/181 [07:43<03:03,  4.09s/it]
```

This means:

- `136/181`: 136 out of 181 ranks have completed.
- `07:43`: elapsed time.
- `03:03`: estimated remaining time.
- `4.09s/it`: time used for the latest completed iteration.

When `processes = 1`, plots are generated sequentially. This is the preferred mode for debugging because errors can be associated with the rank currently being processed.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/f3163d21-add6-4acf-baf2-01253d23bc3a" />
</p>

> [!CAUTION]
> With `genGuide = True`, this might take a while, so only run with `processes = 1` on a small subset of *.csv and *.psout files

### 4.7 Plot Result Examples

Below, the plot results for Case/Rank 40 are shown with `htmlColumns = 2`,

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/5250ac84-76e0-474e-8f80-f46eca08f0bc" />
</p>

<br>

A zoomed-in view is shown below with red numbers highlighting key parts of the HTML output.

<p align="left">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/522c623e-e778-41ec-a800-d4f807ae7a46" />
</p>

1. **Previous Rank** - navigates to the previous rank in the study, with wraparound.
2. **Next Rank** - navigates to the next rank in the study, with wraparound.
3. **More Ranks** - drop-down list for faster navigation between ranks.
4. **Rank Number and Title** - shows the rank number and case title from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx).
5. **Subsection Hyperlinks** - links to Figures, Cursors, and Source Data.
6. **Figures subsection** - contains the result plot figures.
7. **Plot Figure Hyperlinks** - links to each plot figure on the page.
8. **Plot Figure Title** - taken from [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv).
9. **Plot Figure Units** - taken from [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv).
10. **Plot Figure Legend** - lists the plotted signals. Click a legend item to hide or show the corresponding trace.
11. **Plotly Buttons** - standard Plotly controls for downloading, zooming, panning, autoscaling, and resetting axes.

The HTML reports also support keyboard shortcuts:

- `Alt + Page Up`: navigate to previous rank.
- `Alt + Page Down`: navigate to next rank.
- `Alt + H`: display help message.

<p align="left">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/a159fc2b-1cab-43bf-8eb8-a0aaec8ce259" />
</p>

## 4. Quickstart Plotter Guide

### 4.1 System Requirements

The MTB plotter is located in the [plotter](https://github.com/Energinet-SimTools/MTB/tree/main/plotter) folder and is run with Python. The plotter has its own dependency file, [plotter/requirements.txt](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/requirements.txt).

Install the plotter dependencies from the `plotter` folder:

```powershell
cd plotter
python -m pip install -r requirements.txt
```

The plotter has been developed and tested with recent Python versions. PSCAD `.psout` support requires the `mhi.psout` package, and static image export requires Plotly/Kaleido.

### 4.2 Preparation

The MTB plotter creates comparative plots from RMS and EMT simulation results. It can generate HTML reports, image files, analytical guide curves for selected cases, and cursor metric tables.

The most important plotter files are:

| File                                                                                          | Purpose                                             |
| --------------------------------------------------------------------------------------------- | --------------------------------------------------- |
| [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py)           | Main plotter script                                 |
| [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/config.ini)           | Plotter configuration and simulation result paths   |
| [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) | Defines which figures and signals should be plotted |
| [cursorSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursorSetup.csv) | Defines cursor metrics and cursor time intervals    |

Before running the plotter, configure at least [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/config.ini). Optionally edit [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) and [cursorSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursorSetup.csv).

### 4.3 Configuration of config.ini<a name="config"></a>

The plotter configuration file controls output folders, output formats, guide curves, cursor tables, multiprocessing, the testcase spreadsheet, and the result folders to scan.

Example configuration:

<img width="350" alt="image" src="https://github.com/user-attachments/assets/a91ed21b-988d-428f-be16-841e505bc950" /><br>

The current `[config]` parameters are:

| Parameter             | Type    | Default               | Description                                                                                                                                          |
| --------------------- | ------- | --------------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------- |
| `resultsDir`        | string  | `results`           | Folder where generated`.html`, image, and cursor output files are stored. The folder is created if it does not exist.                              |
| `genHTML`           | boolean | `True`              | Generate HTML report files.                                                                                                                          |
| `genImage`          | boolean | `True`              | Generate static image files.                                                                                                                         |
| `genGuide`          | boolean | `False`             | Generate analytical guide curves for selected cases. See[5. Generation of Guide Curves](5.-Generation-of-Guide-Curves).                               |
| `genCursorHTML`     | boolean | `True`              | Include cursor metric tables in the HTML output. See[6. Cursor Metrics](6.-Cursor-Metrics).                                                           |
| `genCursorPDF`      | boolean | `False`             | Generate separate PDF files containing cursor metric tables.                                                                                         |
| `imageFormat`       | string  | `png`               | Static image format, for example`png`, `jpg`, or `svg`, depending on Plotly/Kaleido support.                                                   |
| `htmlColumns`       | integer | `2`                 | Number of columns used for HTML figure layout. Must be greater than 0 when`genHTML = True`.                                                        |
| `imageColumns`      | integer | `3`                 | Number of columns used for static image layout. Must be greater than 0 when`genImage = True`.                                                      |
| `htmlCursorColumns` | integer | `2`                 | Number of columns used for cursor tables in HTML output.                                                                                             |
| `processes`         | integer | `8`                 | Number of concurrent Python processes used to generate result files. Must be greater than 0. Use`1` for sequential execution and easier debugging. |
| `testcaseSheet`     | string  | `..\testcases.xlsx` | Path to the`testcases.xlsx` file used to generate the simulation results. This is mandatory for MTB 2.x.                                           |

> [!NOTE]
> If `htmlColumns > 3`, the HTML output is created as a subplot with a common legend instead of separate figures with individual legends.

> [!IMPORTANT]
> From MTB 2.0, `testcaseSheet` must point to the same `testcases.xlsx` file that was used to generate the PowerFactory and PSCAD simulation results. The plotter uses it for case names, guide curves, and cursor-related context.

The `[Simulation data paths]` section defines the RMS and EMT result folders that should be plotted:

```ini
[Simulation data paths]
EMT = ..\export\MTB_10122025135456
RMS = ..\export\MTB_23122025140547
```

Each entry is read as:

| Left side                                  | Right side                               |
| ------------------------------------------ | ---------------------------------------- |
| Legend/group name shown in the plot output | Path to a folder containing result files |

> [!TIP]
> Add more lines under `[Simulation data paths]` to compare multiple model versions, for example `RMS_V04`, `RMS_V05`, `EMT_V04`, and `EMT_V05`.

The plotter automatically categorizes result files found in the configured paths:

| Type          | Enum | File pattern / detection                                                                                                  |
| ------------- | ---: | ------------------------------------------------------------------------------------------------------------------------- |
| `RMS`       |    0 | `.csv` file where the second line starts with `"b:tnow in s"`                                                         |
| `EMT_INF`   |    1 | `.inf` file where the first line starts with `PGB(1)`; associated `.csv` data files are expected in the same folder |
| `EMT_PSOUT` |    2 | `.psout` file                                                                                                           |
| `EMT_CSV`   |    3 | `.csv` file where the first line starts with `time;`                                                                  |
| `EMT_ZIP`   |    4 | `.zip`, `.gz`, `.bz2`, or `.xz` compressed EMT CSV output                                                         |

> [!NOTE]
> The plotter now determines the MTB path in `.psout` files automatically by searching for configured MTB signals. A separate `psoutPathMTB` setting is no longer required.

### 4.4 Configuration of figureSetup.csv<a name="figureSetup"></a>

The figure setup file, [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv), defines the plot figures and the RMS/EMT signals shown in each figure. A maximum of three EMT signals and three RMS signals can be specified per result file for each figure.

| Column                   | Description                                                                                         |
| ------------------------ | --------------------------------------------------------------------------------------------------- |
| `figure`               | Figure number. Currently used as an identifier in the setup file.                                   |
| `title`                | Figure title used in the plot output.                                                               |
| `units`                | Units displayed on the y-axis.                                                                      |
| `emt_signal_1`         | First EMT signal to plot.                                                                           |
| `emt_signal_2`         | Second EMT signal to plot.                                                                          |
| `emt_signal_3`         | Third EMT signal to plot.                                                                           |
| `rms_signal_1`         | First RMS signal to plot.                                                                           |
| `rms_signal_2`         | Second RMS signal to plot.                                                                          |
| `rms_signal_3`         | Third RMS signal to plot.                                                                           |
| `down_sampling_method` | Down-sampling method:`gradient`, `amount`, or `no_down_sampling`.                             |
| `gradient_threshold`   | Threshold used when`down_sampling_method = gradient`.                                             |
| `include_in_case`      | Comma-separated list of ranks where this figure should be included. If blank, the figure is global. |
| `exclude_in_case`      | Comma-separated list of ranks where this figure should be excluded.                                 |

The plotter first builds a list of global figures where `include_in_case` is blank. For each rank mentioned in `include_in_case` or `exclude_in_case`, it starts with those global figures, adds specifically included figures, and removes specifically excluded figures.

> [!TIP]
> If several RMS and EMT result folders are configured, a figure can quickly contain many traces. In that case, consider plotting fewer signals per figure to keep the legend readable.

> [!WARNING]
> If `down_sampling_method = no_down_sampling`, generated HTML files can become large and slow to load.

> [!NOTE]
> The CSV file uses Danish regional settings, so `;` must be used as the field separator. If the file is saved with comma delimiters, `plotter.py` will not read it correctly.

The default [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) can be edited in Microsoft Excel:

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/c2a1cd3d-e669-48c2-8f88-5495792d1ba9" />
</p>

The default figure setup includes signal selections for:

- Phase-phase voltages at PoC
- Phase-ground voltages at PoC
- Positive- and negative-sequence voltages at PoC
- Total currents at PoC
- Id and Iq currents at PoC
- Active and reactive power at PoC
- Frequency at PoC
- Id and Iq currents measured by the PLL
- Id and Iq currents and positive-sequence voltage at terminals
- Direct measurements at generating-unit terminals using the Unit block in PSCAD and PowerFactory
- Instantaneous voltage and current from the EMT model

### 4.5 Configuration of cursorSetup.csv<a name="cursorSetup"></a>

The cursor setup file, [cursorSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursorSetup.csv), defines cursor metric tables for selected ranks. It is only used when `genCursorHTML = True` or `genCursorPDF = True`.

The detailed cursor metric setup is described in [6. Cursor Metrics](6.-Cursor-Metrics).

### 4.6 Script Execution

Run the plotter from the `plotter` folder after [config.ini](#config), and optionally [figureSetup.csv](#figureSetup) and [cursorSetup.csv](#cursorSetup), have been configured:

```powershell
cd plotter
python plotter.py
```

The generated HTML, image, and cursor result files are written to the folder defined by `resultsDir` in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/config.ini).

If the `.py` extension is associated with a Python interpreter, double-clicking `plotter.py` opens a new console window and starts the script:

<p align="center">
  <img width="363" height="509" alt="image" src="https://github.com/user-attachments/assets/92a4832a-72ec-4100-aba5-7793182f650b" />
</p>

> [!NOTE]
> The console window may close automatically when the script finishes. Running `python plotter.py` from an already-open console is usually better, especially when debugging.

The script first loads and prints the configuration, then scans the configured simulation data paths and maps recognized result files by rank. Depending on `processes`, the plotter either processes ranks sequentially or distributes them across multiple Python processes.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/b33a1105-e518-41b0-b388-82b180b93425" />
</p>

When `processes > 1`, a progress bar is displayed:

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/20297c73-3f92-4cfb-8e86-ffaa64999451" />
</p>

Next to the progress bar, output similar to the following may be displayed:

```text
136/181 [07:43<03:03,  4.09s/it]
```

This means:

- `136/181`: 136 out of 181 ranks have completed.
- `07:43`: elapsed time.
- `03:03`: estimated remaining time.
- `4.09s/it`: time used for the latest completed iteration.

When `processes = 1`, plots are generated sequentially. This is the preferred mode for debugging because errors can be associated with the rank currently being processed.

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/f3163d21-add6-4acf-baf2-01253d23bc3a" />
</p>

> [!CAUTION]
> With `genGuide = True`, this might take a while, so only run with `processes = 1` on a small subset of *.csv and *.psout files

### 4.7 Plot Result Examples

Below, the plot results for Case/Rank 40 are shown with `htmlColumns = 2`,

<p align="center">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/5250ac84-76e0-474e-8f80-f46eca08f0bc" />
</p>

<br>

A zoomed-in view is shown below with red numbers highlighting key parts of the HTML output.

<p align="left">
  <img width="1000" alt="image" src="https://github.com/user-attachments/assets/522c623e-e778-41ec-a800-d4f807ae7a46" />
</p>

1. **Previous Rank** - navigates to the previous rank in the study, with wraparound.
2. **Next Rank** - navigates to the next rank in the study, with wraparound.
3. **More Ranks** - drop-down list for faster navigation between ranks.
4. **Rank Number and Title** - shows the rank number and case title from [testcases.xlsx](https://github.com/Energinet-SimTools/MTB/blob/main/testcases.xlsx).
5. **Subsection Hyperlinks** - links to Figures, Cursors, and Source Data.
6. **Figures subsection** - contains the result plot figures.
7. **Plot Figure Hyperlinks** - links to each plot figure on the page.
8. **Plot Figure Title** - taken from [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv).
9. **Plot Figure Units** - taken from [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv).
10. **Plot Figure Legend** - lists the plotted signals. Click a legend item to hide or show the corresponding trace.
11. **Plotly Buttons** - standard Plotly controls for downloading, zooming, panning, autoscaling, and resetting axes.

The HTML reports also support keyboard shortcuts:

- `Alt + Page Up`: navigate to previous rank.
- `Alt + Page Down`: navigate to next rank.
- `Alt + H`: display help message.

<p align="left">
  <img width="400" alt="image" src="https://github.com/user-attachments/assets/a159fc2b-1cab-43bf-8eb8-a0aaec8ce259" />
</p>

---

## 5. Quickstart Guide Curve Generation

### 5.1 Introduction

From MTB 2.0, [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py) can generate analytical guide curves for selected test cases. Guide curves are enabled in the plotter's [config.ini](#4-quickstart-plotter-guide) file:

```ini
genGuide = True
```

> [!CAUTION]
> Guide curve generation analytically calculates expected output waveforms from MTB-generated references and PSCAD simulation results stored in the `.psout` file. This requires additional post-processing and can add considerable plotting time, depending on CPU speed, result file size, and the number of parallel processes used.

The guide curves are intended as practical reference overlays. Low-pass filtering and delays are used to make the calculated responses look more like realistic controller responses, but the guide curves are still approximations and should not be treated as an exact model of a plant controller.

### 5.2 How Guide Curves Are Selected

Guide curves are generated by [guide_functions.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/guide_functions.py). The main entry point is `genGuideResults`, which decides which guide signals to calculate based on the case name, Q control mode, test settings, and available PSCAD result signals.

| Case or setting condition                                                   | Guide signal(s)                                                            | Main helper function(s)                                                      |
| --------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Case name contains`P_step` or `PQ/Pn`, but not `Pavail`               | `P_pu_PoC_Ramp`                                                          | `guidePramp`                                                               |
| Case name contains`Pref-change`, `Pavail_step`, or `Pavail_variation` | `P_pu_PoC_Ramp`                                                          | `guidePramp2`                                                              |
| Case name contains`FSM`, `RoCoF`, `Freq`, or `freqStep`             | `P_pu_LFSM_FFR`, `P_pu_LFSM_Ramp`, and sometimes `P_pu_LFSM_Ramp_2s` | `guideLFSM`, `guideFSM`, `guideLFSMRamp`, `guideDelay`, `guideLPF` |
| Case name contains`SIPS`                                                  | `P_pu_PoC` and `P_pu_PoC_1s`                                           | `guideSIPS`, `guideSIPS2`, `guideLPF`                                  |
| Case is not SIPS, Fault, or LVFRT                                           | `P_pu_PoC`                                                               | Direct copy of`MTB\mtb_s_pref_pu`                                          |
| Qmode is`Q`, or Qmode is `Default` and default Q mode is `Q`          | `Q_pu_Q_Ctrl`                                                            | `guideLPF`                                                                 |
| Qmode is`Q(U)`, or Qmode is `Default` and default Q mode is `Q(U)`    | `Q_pu_QU_Ctrl`                                                           | `guideQU`, `guideLPF`                                                    |
| Qmode is`PF`, or Qmode is `Default` and default Q mode is `PF`        | `Q_pu_Qpf_Ctrl`                                                          | `guideQpf`, `guideLPF`                                                   |
| Case name contains`FRT`, `Fault`, or `support`                        | `Iq_pu_FFC`                                                              | `guideFFC`, `guideLPF`                                                   |

### 5.3 General Guide Helpers

#### 5.3.1 guideLPF<a name="guideLPF"></a>

Applies a simple first-order low-pass filter to a guide signal. The helper is used to give analytically calculated guide curves a more realistic response shape.

The filter is configured from a cut-off frequency `fc` and sampling frequency `fs`.

#### 5.3.2 guideDelay<a name="guideDelay"></a>

Applies a fixed signal delay of `Td` seconds using the simulation sampling time `Ts`. Samples before the delayed signal becomes available are held at the initial value.

This helper is used for delayed frequency response and delayed SIPS guide curves.

### 5.4 Dedicated Guide Functions

#### 5.4.1 guidePramp<a name="guidePramp"></a>

Calculates the guide curve for the maximum rate of change of active power output, `P_pu_PoC_Ramp`, after a step in active power reference. It is used for cases where the case name contains `P_step` or `PQ/Pn`, but not `Pavail`.

The ramp rate is limited to:

$$
m = \min(0.2, 60/P_n)
$$

where $m$ is in pu/min before conversion to pu/s, and $P_n$ is the nominal plant power in MW.

This guide is based on a linear approximation of active power ramping for power-generating modules according to [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), Article 15.6 (e), and the [Energinet NC RfG](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf) requirements.

Example: **Rank 11: RfG_P_step_up_0.0_0.5, Figure Ppoc** for upward active power regulation.

<img alt="image" src="https://github.com/user-attachments/assets/ccc3eac9-4fa0-4df0-aa7d-8d538c3975aa" />

Example: **Rank 14: RfG_P_step_down_1.0_0.7, Figure Ppoc** for downward active power regulation.

<img alt="image" src="https://github.com/user-attachments/assets/fc5a7dd4-3140-4383-93ce-b58494f6e967" />

#### 5.4.2 guidePramp2<a name="guidePramp2"></a>

Calculates `P_pu_PoC_Ramp` using a sample-by-sample difference equation instead of the simple linear approximation used by `guidePramp`. It is used for cases where the case name contains `Pref-change`, `Pavail_step`, or `Pavail_variation`.

The active power reference is clipped to the available active power signal, `MTB\mtb_s_pavail_pu`, before ramping. This makes the function suitable for cases where available power changes dynamically, for example due to reduced irradiation or wind speed.

Example: **Rank 109: RfG_Pavail_step_P_step_up_05_10, Figure Ppoc**.

<img alt="image" src="https://github.com/user-attachments/assets/4ea433fe-506c-43da-8e2e-79651348191b" />

> [!NOTE]
> For the example above, the EMT result limits at the wrong `Pavail` value, while both the EMT and RMS active power ramping responses fail at 40 s, when `Pavail` is set to 1.0 pu.

#### 5.4.3 guideLFSMRamp<a name="guideLFSMRamp"></a>

Calculates the ramp-limited LFSM active power guide signal, `P_pu_LFSM_Ramp`. It combines the LFSM/FSM active power response with the normal active power ramp-rate limit when frequency returns close to the nominal frequency.

The function uses a hysteresis band around 50 Hz:

| Threshold             | Meaning                                            |
| --------------------- | -------------------------------------------------- |
| `fLower = 0.020 Hz` | Below this deviation from 50 Hz, ramping is active |
| `fUpper = 0.040 Hz` | Above this deviation from 50 Hz, LFSM is active    |

When ramping is active, the output follows the active power reference at the same ramp-rate limit used by `guidePramp2`. When LFSM is active, the output is calculated by `guideLFSM`.

#### 5.4.4 guideLFSM<a name="guideLFSM"></a>

Calculates the LFSM-O or LFSM-U guide value for active power based on the measured frequency `pll_f_hz`.

<img alt="image" src="https://github.com/user-attachments/assets/5962bcaf-4e4c-4d85-adbc-e76575717ca8" />

The DK1 and DK2 LFSM thresholds, see [Energinet NC RfG](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf) are selected from the test settings:

| Area | LFSM-O threshold | LFSM-U threshold | Droop |
| ---- | ---------------: | ---------------: | ----: |
| DK1  |          50.2 Hz |          49.8 Hz |    5% |
| DK2  |          50.5 Hz |          49.5 Hz |    4% |

If FSM is enabled through `Pmode == LFSM+FSM`, `guideLFSM` first calls `guideFSM` and then applies the LFSM limit.

Example: **Rank 19: RfG_LFSM-OU_step1, Figure Ppoc**.

<img alt="image" src="https://github.com/user-attachments/assets/acf30c4d-dab3-4dd7-a9bf-4b874ba3d415" />

> [!NOTE]
> LFSM cases can produce both `P_pu_LFSM_FFR` for fast-acting LFSM controllers and `P_pu_LFSM_Ramp` for slower ramp-limited response when the system frequency returns to 50 Hz.

#### 5.4.5 guideFSM<a name="guideFSM"></a>

Calculates the FSM droop response used by `guideLFSM` when `Pmode == LFSM+FSM`. The FSM droop and deadband are read from the test settings.

The function applies the configured FSM droop around 50 Hz and clamps the result to +/-10% of the reference active power.

Example: **Rank 17: ION_RfG_FSM_step1-Plot-Ppoc**.

<img alt="image" src="https://github.com/user-attachments/assets/a92672be-60c0-4e19-b19c-5320d3bf5da6" />

> [!NOTE]
> For this example, the FSM droop value supplied by the plant owner in the documentation did not match the FSM droop value implemented in the RMS and EMT models.

#### 5.4.6 guideQU<a name="guideQU"></a>

Calculates the guide reactive power required for voltage control mode, `Q_pu_QU_Inst`, before low-pass filtering to `Q_pu_QU_Ctrl`. It is used when `Qmode == Q(U)`, or when `Qmode == Default` and the default Q mode is `Q(U)`.

The voltage error is calculated as:

$$
\Delta U = U_{\text{ref}} - U_{\text{pos}}
$$

The required reactive power change is calculated from the Q(U) droop value $s$:

$$
\Delta Q = \frac{100 \cdot \Delta U}{U_{\text{ref}}} \cdot \frac{Q_{\text{nom}}}{s}
$$

The output is limited to the nominal reactive power range:

$$
Q_{\text{new}} = \begin{cases}
+Q_{\text{nom}} & \text{if } Q_{\text{ref}} + \Delta Q > Q_{\text{nom}} \\
-Q_{\text{nom}} & \text{if } Q_{\text{ref}} + \Delta Q < -Q_{\text{nom}} \\
Q_{\text{ref}} + \Delta Q & \text{otherwise}
\end{cases}
$$

> [!NOTE]
> In the current guide implementation, the positive-sequence voltage is measured at the PoC, the initial reactive power reference is $Q_{\text{ref}} = 0.00$ pu, and $Q_{\text{nom}} = 0.33$ pu.

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/3a5555a1-1a47-4c82-ac4b-bc58011a00ec" />
</p>

<br>

Example: **Rank 38: RfG_Ucontrol_Scmin**.

<img alt="image" src="https://github.com/user-attachments/assets/0c1dc124-c837-4470-b9dc-575ca53341a2" />

> [!NOTE]
> The guide output above has large overshoots and should not be treated as an ideal guide response. It uses a hard-coded low-pass filter and is not tuned for a specific minimum SCR value. Response overshoot should be limited to less than 20%.

#### 5.4.7 guideQpf<a name="guideQpf"></a>

Calculates the guide reactive power output for power factor control mode, `Q_pu_Qpf_Inst`, before low-pass filtering to `Q_pu_Qpf_Ctrl`. It is used when `Qmode == PF`, or when `Qmode == Default` and the default Q mode is `PF`.

The function calculates reactive power from active power and the power factor reference:

$$
Q = P \cdot \tan(\arccos(PF_{\text{ref}}))
$$

The result is clipped to +/-0.33 pu.

Example: **Rank 55: RfG_Qpf_PFref-change**.

<img alt="image" src="https://github.com/user-attachments/assets/4ecbe901-e612-493b-820b-426010b38ed5" />

<br>

Example: **Rank 56: RfG_Qpf_Pref-change**.

<img alt="image" src="https://github.com/user-attachments/assets/8d384254-276f-4a0f-ace5-f9ab79835328" />

<br>

<img alt="image" src="https://github.com/user-attachments/assets/1bdc6440-c1ee-426b-bcc0-50b064578c14" />

#### 5.4.8 guideFFC<a name="guideFFC"></a>

Calculates the fast fault current (FFC) guide contribution, `Iq_pu_FFC`, based on the positive-sequence voltage magnitude `MTB\fft_pos_Vmag_pu` and the pre-fault reactive current `Iq0`.

The FFC voltage threshold depends on the area (DK1 or DK2) and whether the plant is connected to a DSO network, see [Energinet NC RfG](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf):

| Condition  | FRT threshold | Slope`m` | Offset`c` |
| ---------- | ------------: | ---------: | ----------: |
| DK2 or DSO |       0.90 pu |    1 / 0.4 |        2.25 |
| DK1 TSO    |       0.85 pu |   1 / 0.35 |     2.42857 |

If the positive-sequence voltage is below the FRT threshold and above 0.5 pu, the additional reactive current is calculated as:

$$
I_{q,FFC} = -m \cdot U_{pos} + c + I_{q0}
$$

If `Upos <= 0.5`, the FFC contribution is limited to `1.0 + Iq0`.

<br>

<table>
  <tr>
    <th><b>DK1</b></th>
    <th><b>DK2</b></th>
  </tr>
  <tr>
    <td><img alt="image" src="https://github.com/user-attachments/assets/a297ae0d-fb3f-45f5-9886-1be2c7b4aadd" /></td>
    <td><img alt="image" src="https://github.com/user-attachments/assets/6656ce1a-d9f7-4a5a-9dec-7c4163653679" /></td>
  </tr>
</table>

Example: **Rank 67: ION_RfG_Fault_3_0-Plot-Ireactive** and experimental **ION_RfG_Fault_3_0-Plot-Iactive**.

<img alt="Rank_67-ION_RfG_Fault_3_0-Plot-Ireactive" src="https://github.com/user-attachments/assets/292188e1-d882-418e-9dc0-97f698e18ec1" />
<img alt="Rank_67-ION_RfG_Fault_3_0-Plot-Iactive" src="https://github.com/user-attachments/assets/18e1b954-2a2b-4e4b-ba74-ac4150403e64" />

> [!NOTE]
> The active current shown during the fault is experimental. It estimates the current available to provide frequency support during the fault and is not part of the grid codes.

#### 5.4.9 guideSIPS<a name="guideSIPS"></a>

Decodes the MTB SIPS generation bitfield signal, `MTB\mtb_s_sips_g`, and returns the commanded active power ceiling. The result is used as `P_pu_PoC_SIPS_ref` before a low-pass filter creates the plotted `P_pu_PoC` guide curve.

The default SIPS step mapping as per [Energinet NC RfG](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf) are:

| SIPS bit | Active power ceiling |
| -------: | -------------------: |
|        0 |             Reserved |
|        1 |              0.70 pu |
|        2 |              0.50 pu |
|        3 |              0.40 pu |
|        4 |              0.25 pu |
|        5 |              0.00 pu |

If multiple SIPS steps are active at the same time, the function applies the strongest reduction, i.e. the lowest active power ceiling. The active power ceiling is also limited by the current active power reference, `MTB\mtb_s_pref_pu`.

For the fast SIPS guide curve:

1. `guideSIPS` decodes the SIPS bitfield and applies the active power ceiling.
2. SIPS reductions are applied immediately.
3. SIPS release is ramped up using the same active power ramp-rate limit as the active power ramping guide: `min(0.2 pu/min, 60 MW/min)`.
4. `genGuideResults` filters the resulting reference with an approximately 1 Hz low-pass filter and plots it as `P_pu_PoC`.

This guide curve represents a fast response with no intentional delay.

#### 5.4.10 guideSIPS2<a name="guideSIPS2"></a>

Calculates the delayed SIPS guide curve, plotted as `P_pu_PoC_1s`. It uses the same SIPS bitfield decoding and step mapping as `guideSIPS`, but changes the dynamic response for reductions.

By default, `guideSIPS2` applies:

| Parameter  | Default | Meaning                                                               |
| ---------- | ------: | --------------------------------------------------------------------- |
| `Td`     |   1.0 s | Delay before responding to SIPS reductions                            |
| `t_ramp` |  10.0 s | Total target response time used for the delayed down-ramp calculation |

The delayed SIPS response is calculated as follows:

1. Decode the SIPS bitfield and determine the active power ceiling.
2. Limit the ceiling by `MTB\mtb_s_pref_pu`.
3. Delay the resulting target by `Td` seconds using `guideDelay`.
4. When a new SIPS reduction appears, calculate a linear down-ramp rate so the response reaches the new target over `t_ramp - Td` seconds.
5. Continue the down-ramp until the delayed target is reached.
6. When SIPS is released, ramp active power back up using `min(0.2 pu/min, 60 MW/min)`.

`guideSIPS2` is useful for comparing model behaviour against a delayed response requirement where the response should not be instantaneous, but should ramp linearly after the delay has elapse

## 5. Quickstart Guide Curve Generation

### 5.1 Introduction

From MTB 2.0, [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py) can generate analytical guide curves for selected test cases. Guide curves are enabled in the plotter's [config.ini](#4-quickstart-plotter-guide) file:

```ini
genGuide = True
```

> [!CAUTION]
> Guide curve generation analytically calculates expected output waveforms from MTB-generated references and PSCAD simulation results stored in the `.psout` file. This requires additional post-processing and can add considerable plotting time, depending on CPU speed, result file size, and the number of parallel processes used.

The guide curves are intended as practical reference overlays. Low-pass filtering and delays are used to make the calculated responses look more like realistic controller responses, but the guide curves are still approximations and should not be treated as an exact model of a plant controller.

### 5.2 How Guide Curves Are Selected

Guide curves are generated by [guide_functions.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/guide_functions.py). The main entry point is `genGuideResults`, which decides which guide signals to calculate based on the case name, Q control mode, test settings, and available PSCAD result signals.

| Case or setting condition                                                   | Guide signal(s)                                                            | Main helper function(s)                                                      |
| --------------------------------------------------------------------------- | -------------------------------------------------------------------------- | ---------------------------------------------------------------------------- |
| Case name contains`P_step` or `PQ/Pn`, but not `Pavail`               | `P_pu_PoC_Ramp`                                                          | `guidePramp`                                                               |
| Case name contains`Pref-change`, `Pavail_step`, or `Pavail_variation` | `P_pu_PoC_Ramp`                                                          | `guidePramp2`                                                              |
| Case name contains`FSM`, `RoCoF`, `Freq`, or `freqStep`             | `P_pu_LFSM_FFR`, `P_pu_LFSM_Ramp`, and sometimes `P_pu_LFSM_Ramp_2s` | `guideLFSM`, `guideFSM`, `guideLFSMRamp`, `guideDelay`, `guideLPF` |
| Case name contains`SIPS`                                                  | `P_pu_PoC` and `P_pu_PoC_1s`                                           | `guideSIPS`, `guideSIPS2`, `guideLPF`                                  |
| Case is not SIPS, Fault, or LVFRT                                           | `P_pu_PoC`                                                               | Direct copy of`MTB\mtb_s_pref_pu`                                          |
| Qmode is`Q`, or Qmode is `Default` and default Q mode is `Q`          | `Q_pu_Q_Ctrl`                                                            | `guideLPF`                                                                 |
| Qmode is`Q(U)`, or Qmode is `Default` and default Q mode is `Q(U)`    | `Q_pu_QU_Ctrl`                                                           | `guideQU`, `guideLPF`                                                    |
| Qmode is`PF`, or Qmode is `Default` and default Q mode is `PF`        | `Q_pu_Qpf_Ctrl`                                                          | `guideQpf`, `guideLPF`                                                   |
| Case name contains`FRT`, `Fault`, or `support`                        | `Iq_pu_FFC`                                                              | `guideFFC`, `guideLPF`                                                   |

### 5.3 General Guide Helpers

#### 5.3.1 guideLPF<a name="guideLPF"></a>

Applies a simple first-order low-pass filter to a guide signal. The helper is used to give analytically calculated guide curves a more realistic response shape.

The filter is configured from a cut-off frequency `fc` and sampling frequency `fs`.

#### 5.3.2 guideDelay<a name="guideDelay"></a>

Applies a fixed signal delay of `Td` seconds using the simulation sampling time `Ts`. Samples before the delayed signal becomes available are held at the initial value.

This helper is used for delayed frequency response and delayed SIPS guide curves.

### 5.4 Dedicated Guide Functions

#### 5.4.1 guidePramp<a name="guidePramp"></a>

Calculates the guide curve for the maximum rate of change of active power output, `P_pu_PoC_Ramp`, after a step in active power reference. It is used for cases where the case name contains `P_step` or `PQ/Pn`, but not `Pavail`.

The ramp rate is limited to:

$$
m = \min(0.2, 60/P_n)
$$

where $m$ is in pu/min before conversion to pu/s, and $P_n$ is the nominal plant power in MW.

This guide is based on a linear approximation of active power ramping for power-generating modules according to [RfG (EU) 2016/631](https://eur-lex.europa.eu/eli/reg/2016/631/oj/eng), Article 15.6 (e), and the [Energinet NC RfG](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf) requirements.

Example: **Rank 11: RfG_P_step_up_0.0_0.5, Figure Ppoc** for upward active power regulation.

<img alt="image" src="https://github.com/user-attachments/assets/ccc3eac9-4fa0-4df0-aa7d-8d538c3975aa" />

Example: **Rank 14: RfG_P_step_down_1.0_0.7, Figure Ppoc** for downward active power regulation.

<img alt="image" src="https://github.com/user-attachments/assets/fc5a7dd4-3140-4383-93ce-b58494f6e967" />

#### 5.4.2 guidePramp2<a name="guidePramp2"></a>

Calculates `P_pu_PoC_Ramp` using a sample-by-sample difference equation instead of the simple linear approximation used by `guidePramp`. It is used for cases where the case name contains `Pref-change`, `Pavail_step`, or `Pavail_variation`.

The active power reference is clipped to the available active power signal, `MTB\mtb_s_pavail_pu`, before ramping. This makes the function suitable for cases where available power changes dynamically, for example due to reduced irradiation or wind speed.

Example: **Rank 109: RfG_Pavail_step_P_step_up_05_10, Figure Ppoc**.

<img alt="image" src="https://github.com/user-attachments/assets/4ea433fe-506c-43da-8e2e-79651348191b" />

> [!NOTE]
> For the example above, the EMT result limits at the wrong `Pavail` value, while both the EMT and RMS active power ramping responses fail at 40 s, when `Pavail` is set to 1.0 pu.

#### 5.4.3 guideLFSMRamp<a name="guideLFSMRamp"></a>

Calculates the ramp-limited LFSM active power guide signal, `P_pu_LFSM_Ramp`. It combines the LFSM/FSM active power response with the normal active power ramp-rate limit when frequency returns close to the nominal frequency.

The function uses a hysteresis band around 50 Hz:

| Threshold             | Meaning                                            |
| --------------------- | -------------------------------------------------- |
| `fLower = 0.020 Hz` | Below this deviation from 50 Hz, ramping is active |
| `fUpper = 0.040 Hz` | Above this deviation from 50 Hz, LFSM is active    |

When ramping is active, the output follows the active power reference at the same ramp-rate limit used by `guidePramp2`. When LFSM is active, the output is calculated by `guideLFSM`.

#### 5.4.4 guideLFSM<a name="guideLFSM"></a>

Calculates the LFSM-O or LFSM-U guide value for active power based on the measured frequency `pll_f_hz`.

<img alt="image" src="https://github.com/user-attachments/assets/5962bcaf-4e4c-4d85-adbc-e76575717ca8" />

The DK1 and DK2 LFSM thresholds, see [Energinet NC RfG](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf) are selected from the test settings:

| Area | LFSM-O threshold | LFSM-U threshold | Droop |
| ---- | ---------------: | ---------------: | ----: |
| DK1  |          50.2 Hz |          49.8 Hz |    5% |
| DK2  |          50.5 Hz |          49.5 Hz |    4% |

If FSM is enabled through `Pmode == LFSM+FSM`, `guideLFSM` first calls `guideFSM` and then applies the LFSM limit.

Example: **Rank 19: RfG_LFSM-OU_step1, Figure Ppoc**.

<img alt="image" src="https://github.com/user-attachments/assets/acf30c4d-dab3-4dd7-a9bf-4b874ba3d415" />

> [!NOTE]
> LFSM cases can produce both `P_pu_LFSM_FFR` for fast-acting LFSM controllers and `P_pu_LFSM_Ramp` for slower ramp-limited response when the system frequency returns to 50 Hz.

#### 5.4.5 guideFSM<a name="guideFSM"></a>

Calculates the FSM droop response used by `guideLFSM` when `Pmode == LFSM+FSM`. The FSM droop and deadband are read from the test settings.

The function applies the configured FSM droop around 50 Hz and clamps the result to +/-10% of the reference active power.

Example: **Rank 17: ION_RfG_FSM_step1-Plot-Ppoc**.

<img alt="image" src="https://github.com/user-attachments/assets/a92672be-60c0-4e19-b19c-5320d3bf5da6" />

> [!NOTE]
> For this example, the FSM droop value supplied by the plant owner in the documentation did not match the FSM droop value implemented in the RMS and EMT models.

#### 5.4.6 guideQU<a name="guideQU"></a>

Calculates the guide reactive power required for voltage control mode, `Q_pu_QU_Inst`, before low-pass filtering to `Q_pu_QU_Ctrl`. It is used when `Qmode == Q(U)`, or when `Qmode == Default` and the default Q mode is `Q(U)`.

The voltage error is calculated as:

$$
\Delta U = U_{\text{ref}} - U_{\text{pos}}
$$

The required reactive power change is calculated from the Q(U) droop value $s$:

$$
\Delta Q = \frac{100 \cdot \Delta U}{U_{\text{ref}}} \cdot \frac{Q_{\text{nom}}}{s}
$$

The output is limited to the nominal reactive power range:

$$
Q_{\text{new}} = \begin{cases}
+Q_{\text{nom}} & \text{if } Q_{\text{ref}} + \Delta Q > Q_{\text{nom}} \\
-Q_{\text{nom}} & \text{if } Q_{\text{ref}} + \Delta Q < -Q_{\text{nom}} \\
Q_{\text{ref}} + \Delta Q & \text{otherwise}
\end{cases}
$$

> [!NOTE]
> In the current guide implementation, the positive-sequence voltage is measured at the PoC, the initial reactive power reference is $Q_{\text{ref}} = 0.00$ pu, and $Q_{\text{nom}} = 0.33$ pu.

<p align="center">
  <img width="600" alt="image" src="https://github.com/user-attachments/assets/3a5555a1-1a47-4c82-ac4b-bc58011a00ec" />
</p>

<br>

Example: **Rank 38: RfG_Ucontrol_Scmin**.

<img alt="image" src="https://github.com/user-attachments/assets/0c1dc124-c837-4470-b9dc-575ca53341a2" />

> [!NOTE]
> The guide output above has large overshoots and should not be treated as an ideal guide response. It uses a hard-coded low-pass filter and is not tuned for a specific minimum SCR value. Response overshoot should be limited to less than 20%.

#### 5.4.7 guideQpf<a name="guideQpf"></a>

Calculates the guide reactive power output for power factor control mode, `Q_pu_Qpf_Inst`, before low-pass filtering to `Q_pu_Qpf_Ctrl`. It is used when `Qmode == PF`, or when `Qmode == Default` and the default Q mode is `PF`.

The function calculates reactive power from active power and the power factor reference:

$$
Q = P \cdot \tan(\arccos(PF_{\text{ref}}))
$$

The result is clipped to +/-0.33 pu.

Example: **Rank 55: RfG_Qpf_PFref-change**.

<img alt="image" src="https://github.com/user-attachments/assets/4ecbe901-e612-493b-820b-426010b38ed5" />

<br>

Example: **Rank 56: RfG_Qpf_Pref-change**.

<img alt="image" src="https://github.com/user-attachments/assets/8d384254-276f-4a0f-ace5-f9ab79835328" />

<br>

<img alt="image" src="https://github.com/user-attachments/assets/1bdc6440-c1ee-426b-bcc0-50b064578c14" />

#### 5.4.8 guideFFC<a name="guideFFC"></a>

Calculates the fast fault current (FFC) guide contribution, `Iq_pu_FFC`, based on the positive-sequence voltage magnitude `MTB\fft_pos_Vmag_pu` and the pre-fault reactive current `Iq0`.

The FFC voltage threshold depends on the area (DK1 or DK2) and whether the plant is connected to a DSO network, see [Energinet NC RfG](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf):

| Condition  | FRT threshold | Slope`m` | Offset`c` |
| ---------- | ------------: | ---------: | ----------: |
| DK2 or DSO |       0.90 pu |    1 / 0.4 |        2.25 |
| DK1 TSO    |       0.85 pu |   1 / 0.35 |     2.42857 |

If the positive-sequence voltage is below the FRT threshold and above 0.5 pu, the additional reactive current is calculated as:

$$
I_{q,FFC} = -m \cdot U_{pos} + c + I_{q0}
$$

If `Upos <= 0.5`, the FFC contribution is limited to `1.0 + Iq0`.

<br>

<table>
  <tr>
    <th><b>DK1</b></th>
    <th><b>DK2</b></th>
  </tr>
  <tr>
    <td><img alt="image" src="https://github.com/user-attachments/assets/a297ae0d-fb3f-45f5-9886-1be2c7b4aadd" /></td>
    <td><img alt="image" src="https://github.com/user-attachments/assets/6656ce1a-d9f7-4a5a-9dec-7c4163653679" /></td>
  </tr>
</table>

Example: **Rank 67: ION_RfG_Fault_3_0-Plot-Ireactive** and experimental **ION_RfG_Fault_3_0-Plot-Iactive**.

<img alt="Rank_67-ION_RfG_Fault_3_0-Plot-Ireactive" src="https://github.com/user-attachments/assets/292188e1-d882-418e-9dc0-97f698e18ec1" />
<img alt="Rank_67-ION_RfG_Fault_3_0-Plot-Iactive" src="https://github.com/user-attachments/assets/18e1b954-2a2b-4e4b-ba74-ac4150403e64" />

> [!NOTE]
> The active current shown during the fault is experimental. It estimates the current available to provide frequency support during the fault and is not part of the grid codes.

#### 5.4.9 guideSIPS<a name="guideSIPS"></a>

Decodes the MTB SIPS generation bitfield signal, `MTB\mtb_s_sips_g`, and returns the commanded active power ceiling. The result is used as `P_pu_PoC_SIPS_ref` before a low-pass filter creates the plotted `P_pu_PoC` guide curve.

The default SIPS step mapping as per [Energinet NC RfG](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf) are:

| SIPS bit | Active power ceiling |
| -------: | -------------------: |
|        0 |             Reserved |
|        1 |              0.70 pu |
|        2 |              0.50 pu |
|        3 |              0.40 pu |
|        4 |              0.25 pu |
|        5 |              0.00 pu |

If multiple SIPS steps are active at the same time, the function applies the strongest reduction, i.e. the lowest active power ceiling. The active power ceiling is also limited by the current active power reference, `MTB\mtb_s_pref_pu`.

For the fast SIPS guide curve:

1. `guideSIPS` decodes the SIPS bitfield and applies the active power ceiling.
2. SIPS reductions are applied immediately.
3. SIPS release is ramped up using the same active power ramp-rate limit as the active power ramping guide: `min(0.2 pu/min, 60 MW/min)`.
4. `genGuideResults` filters the resulting reference with an approximately 1 Hz low-pass filter and plots it as `P_pu_PoC`.

This guide curve represents a fast response with no intentional delay.

#### 5.4.10 guideSIPS2<a name="guideSIPS2"></a>

Calculates the delayed SIPS guide curve, plotted as `P_pu_PoC_1s`. It uses the same SIPS bitfield decoding and step mapping as `guideSIPS`, but changes the dynamic response for reductions.

By default, `guideSIPS2` applies:

| Parameter  | Default | Meaning                                                               |
| ---------- | ------: | --------------------------------------------------------------------- |
| `Td`     |   1.0 s | Delay before responding to SIPS reductions                            |
| `t_ramp` |  10.0 s | Total target response time used for the delayed down-ramp calculation |

The delayed SIPS response is calculated as follows:

1. Decode the SIPS bitfield and determine the active power ceiling.
2. Limit the ceiling by `MTB\mtb_s_pref_pu`.
3. Delay the resulting target by `Td` seconds using `guideDelay`.
4. When a new SIPS reduction appears, calculate a linear down-ramp rate so the response reaches the new target over `t_ramp - Td` seconds.
5. Continue the down-ramp until the delayed target is reached.
6. When SIPS is released, ramp active power back up using `min(0.2 pu/min, 60 MW/min)`.

`guideSIPS2` is useful for comparing model behaviour against a delayed response requirement where the response should not be instantaneous, but should ramp linearly after the delay has elapsed.

---

## 6. Quickstart Cursor Metrics

### 6.1 Introduction

From MTB 2.0, cursor metrics can be used to calculate selected values from RMS and EMT result signals over defined cursor time intervals. The available cursor metrics are:

* [START](#START) returns the signal value at the start cursor time.
* [END](#END) returns the signal value at the end cursor time.
* [DELTA](#DELTA) returns the difference between the signal value at the end cursor time and the signal value at the start cursor time.
* [MIN](#MIN) returns the minimum value of the signal between the start and end cursor times.
* [MAX](#MAX) returns the maximum value of the signal between the start and end cursor times.
* [MEAN](#MEAN) returns the mean value of the signal between the start and end cursor times.
* [GRAD_MIN](#GRAD_MIN) returns the minimum value of the signal's [numpy.gradient](https://numpy.org/doc/2.1/reference/generated/numpy.gradient.html) between the start and end cursor times.
* [GRAD_MAX](#GRAD_MAX) returns the maximum value of the signal's [numpy.gradient](https://numpy.org/doc/2.1/reference/generated/numpy.gradient.html) between the start and end cursor times.
* [GRAD_MEAN](#GRAD_MEAN) returns the mean value of the signal's [numpy.gradient](https://numpy.org/doc/2.1/reference/generated/numpy.gradient.html) between the start and end cursor times.
* [RESPONSE](#RESPONSE) returns the response delay time from the start cursor time until the signal has reached 10% of the DELTA value.
* [RISE_FALL](#RISE_FALL) returns the rise or fall time by measuring the time from 10% to 90% of the DELTA value.
* [SETTLING](#SETTLING) returns the settling time from the start cursor time until the signal remains within the tolerance band, default 2%, around the END value.
* [OVERSHOOT](#OVERSHOOT) returns the peak overshoot percentage and an estimated damping ratio.
* [FSM_DROOP](#FSM_DROOP) returns the FSM droop calculated from active power and frequency.
* [LFSM_DROOP](#LFSM_DROOP) returns the LFSM droop calculated from active power and frequency.
* [QU_T1](#QU_T1) returns the Q(U) t1 response time as RESPONSE plus RISE_FALL.
* [QU_T2](#QU_T2) returns the Q(U) t2 settling time using a 2% tolerance band.
* [QU_DROOP](#QU_DROOP) returns the Q(U) droop calculated from reactive power and voltage.
* [QU_SS_TOL](#QU_SS_TOL) returns the Q(U) steady-state tolerance compared with the required reactive power change.
* [DELTA_FFC](#DELTA_FFC) returns the required fast fault current contribution and the difference to the measured current response.

### 6.2 Cursor Setup

The cursors to be used for each Case/Rank are configured using the [cursorSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursorSetup.csv) file.

| **Column Name** | **Description**                                                        |
| :-------------------- | :--------------------------------------------------------------------------- |
| _title_             | A descriptive name that is used for the cursor metric table                  |
| _rank_              | The case rank number for which the cursor metric table will be generated     |
| _cursor_options_    | A comma-separated list of cursor functions to be applied                     |
| _emt_signals_       | A comma-separated list of the EMT signals to be used by the cursor functions |
| _rms_signals_       | A comma-separated list of the RMS signals to be used by the cursor functions |
| _time_ranges_       | A comma-separated list of the cursor start and end times, entered in pairs   |

Most cursor functions only require one signal. The exceptions are [FSM_DROOP](#FSM_DROOP) and [LFSM_DROOP](#LFSM_DROOP), which require active power and frequency signals, for example **MTB\P_pu_PoC** and **MTB\pll_f_hz** for EMT, and **meas\s:ppoc_pu** and **meas\s:f_hz** for RMS. [QU_DROOP](#QU_DROOP) and [QU_SS_TOL](#QU_SS_TOL) require reactive power and voltage signals, for example **MTB\Q_pu_PoC** and **MTB\meas_Vag_pu** for EMT, and **meas\s:qpoc_pu** and **meas\s:Vag_pu** for RMS. [DELTA_FFC](#DELTA_FFC) requires reactive current and positive-sequence voltage signals.

### 6.3 Cursor Time Ranges

The cursor time ranges define the start and end time of each cursor pair, for example:

* **0.0** - the cursor functions are applied to the time range from 0.0 s to the end of the simulated signal.
* **0.0, 10.0** - the cursor functions are applied to the time range from 0.0 s to 10.0 s.
* **0.0, 10.0, 10.0** - the cursor functions are applied to the time ranges from 0.0 s to 10.0 s and from 10.0 s to the end of the simulated signal.
* **0.0, 10.0, 10.0, 20.0** - the cursor functions are applied to the time ranges from 0.0 s to 10.0 s and from 10.0 s to 20.0 s.
* **0.0, 10.0, 10.0, 20.0, 20.0** - the cursor functions are applied to the time ranges from 0.0 s to 10.0 s, from 10.0 s to 20.0 s, and from 20.0 s to the end of the simulated signal.

The cursor time ranges can overlap, but each explicit pair must obey that end time > start time, for example:

* **0.0, 10.0, 5.0, 15.0** - the cursor functions are applied to the time ranges from 0.0 s to 10.0 s and from 5.0 s to 15.0 s.

### 6.4 Cursor Functions

The cursor functions are defined in [cursor_functions.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursor_functions.py). The numbering below follows the `CursorType` enum order in [cursor_type.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/cursor_type.py).

#### 6.4.1 START<a name="START"></a>

Returns the signal value at the start of the cursor interval.

#### 6.4.2 END<a name="END"></a>

Returns the signal value at the end of the cursor interval.

#### 6.4.3 DELTA<a name="DELTA"></a>

Returns the difference between END and START.

e.g. **Rank_11: ION_RfG_P_step_up_0 0_0 5**
<img alt="Rank_11-ION_RfG_P_step_up_0 0_0 5-Cursor-Active_power" src="https://github.com/user-attachments/assets/3b244fa7-98d4-424e-ab64-2e891f43758c" />

#### 6.4.4 MIN<a name="MIN"></a>

Returns the minimum signal value in the cursor interval and the time at which it occurs.

#### 6.4.5 MAX<a name="MAX"></a>

Returns the maximum signal value in the cursor interval and the time at which it occurs.

#### 6.4.6 MEAN<a name="MEAN"></a>

Returns the mean signal value in the cursor interval.

e.g. **Rank 7: PRE_SS_flatrun_Uctrl1**

e.g. **Rank 7: PRE_SS_flatrun_Uctrl1**

#### 6.4.7 GRAD_MIN<a name="GRAD_MIN"></a>

Returns the minimum signal gradient in the cursor interval. The result is reported in pu/min.

#### 6.4.8 GRAD_MAX<a name="GRAD_MAX"></a>

Returns the maximum signal gradient in the cursor interval. The result is reported in pu/min.

#### 6.4.9 GRAD_MEAN<a name="GRAD_MEAN"></a>

Returns the mean signal gradient in the cursor interval. The result is reported in pu/min.

e.g. **Rank_11: ION_RfG_P_step_up_0 0_0 5**
<img alt="Rank_11-ION_RfG_P_step_up_0 0_0 5-Cursor-Active_power" src="https://github.com/user-attachments/assets/3b244fa7-98d4-424e-ab64-2e891f43758c" />

#### 6.4.10 RESPONSE<a name="RESPONSE"></a>

Returns the response delay time from the start of the cursor interval until the signal has reached 10% of the DELTA value.

#### 6.4.11 RISE_FALL<a name="RISE_FALL"></a>

Returns the rise or fall time from 10% to 90% of the DELTA value.

e.g. **Rank 17: ION_RfG_FSM_step1**

#### 6.4.12 SETTLING<a name="SETTLING"></a>

Returns the settling time from the start of the cursor interval until the signal remains within the tolerance band around the END value. The default tolerance is 2% of DELTA.

#### 6.4.13 OVERSHOOT<a name="OVERSHOOT"></a>

Returns the peak overshoot percentage and an estimated second-order damping ratio.

e.g. **Rank 38: ION_RfG_Ucontrol_Scmin-Cursor-Reactive_power**
<img alt="Rank_38-ION_RfG_Ucontrol_Scmin-Cursor-Reactive_power (1)" src="https://github.com/user-attachments/assets/be9e23a6-841a-4cb4-8e03-b3ee71220a35" />

#### 6.4.14 FSM_DROOP<a name="FSM_DROOP"></a>

Returns the FSM droop value calculated from active power and frequency. The FSM deadband from the test case settings is included in the calculation.

#### 6.4.15 LFSM_DROOP<a name="LFSM_DROOP"></a>

Returns the LFSM droop value calculated from active power and frequency. The DK1/DK2 LFSM threshold is selected from the test case settings.

#### 6.4.16 QU_T1<a name="QU_T1"></a>

Returns the Q(U) t1 response time, calculated as [RESPONSE](#RESPONSE) + [RISE_FALL](#RISE_FALL). This allows the metric to be used directly with RfG Article 21.3 (d)(iv) from [NC RfG - Nationale krav](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf).

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2dd85a59-cb3a-43e9-bae7-657e062d6c21" />

#### 6.4.17 QU_T2<a name="QU_T2"></a>

Returns the Q(U) t2 settling time, calculated using [SETTLING](#SETTLING) with a 2% tolerance band. This allows the metric to be used directly with RfG Article 21.3 (d)(iv) from [NC RfG - Nationale krav](https://en.energinet.dk/media/qbpndaxk/26_06860-2-nc-rfg-national-requirements-for-grid-connection-of-generation-facilities-version-6-17-04-2026.pdf).

<img width="1000" alt="image" src="https://github.com/user-attachments/assets/2dd85a59-cb3a-43e9-bae7-657e062d6c21" />

#### 6.4.18 QU_DROOP<a name="QU_DROOP"></a>

Returns the Q(U) droop calculated from the change in reactive power and the change in voltage over the cursor interval.

e.g. **Rank 38: ION_RfG_Ucontrol_Scmin-Cursor-Reactive_power**

#### 6.4.19 QU_SS_TOL<a name="QU_SS_TOL"></a>

Returns the Q(U) steady-state tolerance as the deviation between the measured reactive power change and the required reactive power change, expressed as a percentage of Qnom.

#### 6.4.20 DELTA_FFC<a name="DELTA_FFC"></a>

Returns the required fast fault current contribution based on the positive-sequence voltage and compares it with the measured change in reactive current over the cursor interval.

---

## 7. Quickstart Python Utility Scripts

The `utility_scripts` folder contains helper scripts for model checking, project cleanup, data extraction, PSCAD/PowerFactory comparison, and recovery of PSCAD result files. These scripts are not part of the normal MTB execution workflow, but they are useful when preparing models, checking consistency between PowerFactory and PSCAD, or troubleshooting simulation output.

Most scripts are intended for one of three execution contexts:

| Script type                     | Run from                                                                               | Typical purpose                                 |
| ------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------- |
| PowerFactory scripts            | Inside DIgSILENT PowerFactory as a Python/ComPython script                             | Extract data or run model checks                |
| PSCAD scripts                   | From a Python environment with`mhi.pscad`, or inside the PSCAD scripting environment | Inspect or clean PSCAD projects                 |
| Standalone command-line scripts | From PowerShell or a terminal                                                          | Inspect`.psout` files or recover output files |

### 7.1 Script overview

| Script                                      | Wrapper / related file                           | Main use                                                                                                                      | Execution context                |
| ------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| `check_powerfactory_model.py`             | `Check PowerFactory Model.pfd`                 | Checks that a PowerFactory model can run balanced/unbalanced load flow, calculate initial conditions, and run RMS simulations | PowerFactory                     |
| `get_component_data_from_powerfactory.py` | `Get Component Data.pfd`                       | Exports cable and transformer data from PowerFactory to Excel                                                                 | PowerFactory                     |
| `get_dsl_checksums_from_powerfactory.py`  | `Get DSL Checksums.pfd`                        | Exports checksums for encrypted DSL model types                                                                               | PowerFactory                     |
| `get_relay_data_from_powerfactory.py`     | `Get Relay Data.pfd`                           | Exports relay and protection settings from PowerFactory to Excel                                                              | PowerFactory                     |
| `compare_component_data_with_pscad.py`    | Uses the workbook from`Get Component Data.pfd` | Compares PowerFactory cable/transformer data with the corresponding PSCAD component parameters                                | PSCAD / Python with`mhi.pscad` |
| `clean_project_definitions.py`            |                                                  | Removes unused component definitions from a PSCAD project                                                                     | PSCAD / Python with`mhi.pscad` |
| `list_psout_signals.py`                   |                                                  | Lists available signals in a PSCAD`.psout` file                                                                             | Command line                     |
| `recover_psout_files.py`                  |                                                  | Recovers and renames`.psout` files after a PSCAD out-of-memory crash                                                        | Command line                     |

### 7.2 PowerFactory model check

`check_powerfactory_model.py` is used to verify that the active PowerFactory project can run the basic study steps required by the MTB workflow. The script is delivered with the PowerFactory wrapper `Check PowerFactory Model.pfd`.

The script performs the following checks:

1. Compiles all relevant dynamic model types. This is not yet an Energinet requirement.
2. Checks that state variable derivatives are less than the tolerance for the initial conditions.
3. Calculates a balanced load flow and flat run.
4. Calculates an unbalanced load flow and flat run.
5. Checks fixed time step runs.
6. Checks variable time step runs.

The script expects to be run inside PowerFactory and uses attributes from the current PowerFactory script object:

| Attribute                   | Purpose                                                 |
| --------------------------- | ------------------------------------------------------- |
| `MaximumError`            | Tolerance used when checking state variable derivatives |
| `ModelTypes`              | Dynamic model types to compile                          |
| `ForceRebuild`            | Whether model types should be force rebuilt             |
| `DisplayCompilerMessages` | Compiler message output level                           |

### 7.3 Export component data from PowerFactory

`get_component_data_from_powerfactory.py` exports selected network component data from PowerFactory to an Excel workbook. The script is delivered with the PowerFactory wrapper `Get Component Data.pfd`.

This is the first step in the PowerFactory/PSCAD component comparison workflow. It reads cable and transformer data from the RMS model, calculates equivalent parameters in PSCAD format, and writes the results to an Excel workbook.

The exported workbook contains:

| Sheet                        | Content                                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `PowerFactory Cable Data`  | Cable names, number of parallel lines, length, positive- and zero-sequence impedance/admittance data, and PSCAD-equivalent values        |
| `PowerFactory ElmTr2 Data` | Two-winding transformer names, type, vector group, ratings, voltages, short-circuit data, losses, and calculated PSCAD-equivalent values |
| `PowerFactory ElmTr3 Data` | Three-winding transformer data, if any three-winding transformers exist in the project                                                   |

The script is run from PowerFactory and expects the current script object to define:

| Attribute             | Purpose                               |
| --------------------- | ------------------------------------- |
| `excel_output_path` | Full path to the Excel file to create |

This exported workbook is used as input to `compare_component_data_with_pscad.py`.

### 7.4 Export DSL checksums from PowerFactory

`get_dsl_checksums_from_powerfactory.py` exports checksums for encrypted DSL model types in the PowerFactory project. The script is delivered with the PowerFactory wrapper `Get DSL Checksums.pfd`.

It scans all `BlkDef` objects and records model types containing the encrypted model marker:

```text
001! Encrypted model; Editing not possible.
```

The output Excel workbook contains one sheet:

| Sheet                   | Content                          |
| ----------------------- | -------------------------------- |
| `DSL Encryption Data` | DSL model type name and checksum |

The script is run from PowerFactory and expects the current script object to define:

| Attribute             | Purpose                               |
| --------------------- | ------------------------------------- |
| `excel_output_path` | Full path to the Excel file to create |

### 7.5 Export relay data from PowerFactory

`get_relay_data_from_powerfactory.py` exports relay and protection setting information from PowerFactory to Excel. The script is delivered with the PowerFactory wrapper `Get Relay Data.pfd`.

The output workbook makes it easier to compare the PowerFactory protection settings with the corresponding protection settings in PSCAD.

It scans `ElmRelay` objects and creates:

| Sheet               | Content                                                                                                                                                        |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Relay Data`      | Overview of relays, application type, out-of-service status, and relevant relay slots                                                                          |
| One sheet per relay | Detailed protection functions, IEC symbol, ANSI number, out-of-service status, relay type, tripping direction, characteristic, threshold value, and time value |

The script filters out common auxiliary slots such as voltage transformers, current transformers, measurement blocks, PLLs, logic blocks, clocks, and filters.

The script is run from PowerFactory and expects the current script object to define:

| Attribute             | Purpose                               |
| --------------------- | ------------------------------------- |
| `excel_output_path` | Full path to the Excel file to create |

### 7.6 Compare PowerFactory and PSCAD component data

`compare_component_data_with_pscad.py` compares cable and transformer data exported from PowerFactory with the corresponding components in a PSCAD project.

The script reads the Excel workbook created by `get_component_data_from_powerfactory.py`, then opens the configured PSCAD project and extracts cable and transformer data from matching EMT model components. It writes the PSCAD values to the same workbook and adds comparative sheets showing whether the PSCAD values match the equivalent values calculated from PowerFactory.

At the top of the script, configure:

```python
pscad_project_name = 'Solbakken'
excel_path = r'E:\Users\<username>\Solbakken_PowerFactory_Component_Data.xlsx'
SET_PARAMS = False
```

| Setting                | Purpose                                                                                                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pscad_project_name` | Name of the PSCAD project to inspect                                                                                                                                        |
| `excel_path`         | Path to the PowerFactory component data workbook                                                                                                                            |
| `SET_PARAMS`         | If`True`, PSCAD cable and transformer parameters are overwritten with values derived from PowerFactory. Keep this `False` unless parameter synchronization is intended. |

The script supports comparison of:

| Component type             | Notes                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------- |
| Cables                     | Compares length and positive-/zero-sequence series and shunt values                   |
| Two-winding transformers   | Supports`db_xfmr_3p2w` and `xfmr-3p2w` PSCAD component definitions                |
| Three-winding transformers | Supports`xfmr-3p3w2` if three-winding transformer data exists in the Excel workbook |

The script appends comparative sheets to the same Excel workbook:

| Sheet                       | Content                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Comparative Cable Data`  | PowerFactory values, PSCAD values, and percentage differences                                          |
| `Comparative ElmTr2 Data` | PowerFactory two-winding transformer values, PSCAD values, and percentage differences                  |
| `Comparative ElmTr3 Data` | PowerFactory three-winding transformer values, PSCAD values, and percentage differences, if applicable |

### 7.7 Clean unused PSCAD project definitions

`clean_project_definitions.py` deletes unused component definitions from a PSCAD project.

At the top of the script, configure the PSCAD project name:

```python
project = pscad.project("Solbakken")
```

The script repeatedly:

1. Finds definitions with zero instances.
2. Deletes them.
3. Saves the project.
4. Repeats until no unused definitions remain.

Use this script with care. It modifies and saves the PSCAD project.

### 7.8 List signals in a `.psout` file

`list_psout_signals.py` lists and organizes signals from a PSCAD `.psout` file. It is useful when configuring `figureSetup.csv` or troubleshooting missing signal names.

Example:

```powershell
python utility_scripts/list_psout_signals.py "export\MTB_Example\Solbakken_1.psout"
```

Include generic multimeter signals:

```powershell
python utility_scripts/list_psout_signals.py "export\MTB_Example\Solbakken_1.psout" --multimeters
```

Arguments:

| Argument                  | Required | Purpose                                                                                |
| ------------------------- | -------- | -------------------------------------------------------------------------------------- |
| `path`                  | Yes      | Path to the`.psout` file                                                             |
| `-m`, `--multimeters` | No       | Include generic multimeter signals. By default, non-MTB multimeter signals are hidden. |

The output is grouped into:

| Group                   | Meaning                                         |
| ----------------------- | ----------------------------------------------- |
| `MAIN CANVAS SIGNALS` | Signals found directly on the PSCAD main canvas |
| `SUB-MODULE SIGNALS`  | Signals found inside submodules                 |

### 7.9 Recover `.psout` files after a PSCAD OOM crash

`recover_psout_files.py` recovers `.psout` files from the PSCAD build folder after a crash, such as an out-of-memory crash during batch execution.

The script uses the `caseRankTaskID.csv` mapping generated by the MTB PSCAD execution workflow to rename task-ID-based `.psout` files back to case-rank-based filenames.

Example:

```powershell
python utility_scripts/recover_psout_files.py `
  --buildPath "C:\Path\To\PSCAD\Build\Folder" `
  --exportPath "..\export" `
  --csvPath "..\caseRankTaskID.csv" `
  --projectName "Solbakken"
```

Arguments:

| Argument                  | Required | Default                   | Purpose                                                                                |
| ------------------------- | -------- | ------------------------- | -------------------------------------------------------------------------------------- |
| `-b`, `--buildPath`   | Yes      |                           | Path to the`.psout` files that should be recovered                                   |
| `-e`, `--exportPath`  | No       | `..\export`             | Root export folder where recovered files are moved                                     |
| `-n`, `--projectName` | No       |                           | Optional project-name filter. If supplied, only matching`.psout` files are recovered |
| `-c`, `--csvPath`     | No       | `..\caseRankTaskID.csv` | CSV file mapping PSCAD task IDs to MTB case ranks                                      |

Recovered files are moved to a timestamped folder named like:

```text
OOM_YYYYMMDDHHMMSS
```

Inside that folder, files are renamed to the normal MTB result naming pattern:

```text
<ProjectName>_<CaseRank>.psout
```

### 7.10 Notes and cautions

- The PowerFactory scripts must be run in a PowerFactory environment where the `powerfactory` Python module is available.
- The PSCAD scripts require `mhi.pscad` and, for `.psout` inspection, `mhi.psout`.
- Some scripts contain project-specific defaults such as `Solbakken` or local Excel paths. Review these values before running the scripts on another project.
- `compare_component_data_with_pscad.py` can modify PSCAD component parameters when `SET_PARAMS = True`.
- `clean_project_definitions.py` modifies and saves the PSCAD project.
- Always keep a backup or use version control before running scripts that modify PowerFactory or PSCAD project

## 7. Quickstart Python Utility Scripts

The `utility_scripts` folder contains helper scripts for model checking, project cleanup, data extraction, PSCAD/PowerFactory comparison, and recovery of PSCAD result files. These scripts are not part of the normal MTB execution workflow, but they are useful when preparing models, checking consistency between PowerFactory and PSCAD, or troubleshooting simulation output.

Most scripts are intended for one of three execution contexts:

| Script type                     | Run from                                                                               | Typical purpose                                 |
| ------------------------------- | -------------------------------------------------------------------------------------- | ----------------------------------------------- |
| PowerFactory scripts            | Inside DIgSILENT PowerFactory as a Python/ComPython script                             | Extract data or run model checks                |
| PSCAD scripts                   | From a Python environment with`mhi.pscad`, or inside the PSCAD scripting environment | Inspect or clean PSCAD projects                 |
| Standalone command-line scripts | From PowerShell or a terminal                                                          | Inspect`.psout` files or recover output files |

### 7.1 Script overview

| Script                                      | Wrapper / related file                           | Main use                                                                                                                      | Execution context                |
| ------------------------------------------- | ------------------------------------------------ | ----------------------------------------------------------------------------------------------------------------------------- | -------------------------------- |
| `check_powerfactory_model.py`             | `Check PowerFactory Model.pfd`                 | Checks that a PowerFactory model can run balanced/unbalanced load flow, calculate initial conditions, and run RMS simulations | PowerFactory                     |
| `get_component_data_from_powerfactory.py` | `Get Component Data.pfd`                       | Exports cable and transformer data from PowerFactory to Excel                                                                 | PowerFactory                     |
| `get_dsl_checksums_from_powerfactory.py`  | `Get DSL Checksums.pfd`                        | Exports checksums for encrypted DSL model types                                                                               | PowerFactory                     |
| `get_relay_data_from_powerfactory.py`     | `Get Relay Data.pfd`                           | Exports relay and protection settings from PowerFactory to Excel                                                              | PowerFactory                     |
| `compare_component_data_with_pscad.py`    | Uses the workbook from`Get Component Data.pfd` | Compares PowerFactory cable/transformer data with the corresponding PSCAD component parameters                                | PSCAD / Python with`mhi.pscad` |
| `clean_project_definitions.py`            |                                                  | Removes unused component definitions from a PSCAD project                                                                     | PSCAD / Python with`mhi.pscad` |
| `list_psout_signals.py`                   |                                                  | Lists available signals in a PSCAD`.psout` file                                                                             | Command line                     |
| `recover_psout_files.py`                  |                                                  | Recovers and renames`.psout` files after a PSCAD out-of-memory crash                                                        | Command line                     |

### 7.2 PowerFactory model check

`check_powerfactory_model.py` is used to verify that the active PowerFactory project can run the basic study steps required by the MTB workflow. The script is delivered with the PowerFactory wrapper `Check PowerFactory Model.pfd`.

The script performs the following checks:

1. Compiles all relevant dynamic model types. This is not yet an Energinet requirement.
2. Checks that state variable derivatives are less than the tolerance for the initial conditions.
3. Calculates a balanced load flow and flat run.
4. Calculates an unbalanced load flow and flat run.
5. Checks fixed time step runs.
6. Checks variable time step runs.

The script expects to be run inside PowerFactory and uses attributes from the current PowerFactory script object:

| Attribute                   | Purpose                                                 |
| --------------------------- | ------------------------------------------------------- |
| `MaximumError`            | Tolerance used when checking state variable derivatives |
| `ModelTypes`              | Dynamic model types to compile                          |
| `ForceRebuild`            | Whether model types should be force rebuilt             |
| `DisplayCompilerMessages` | Compiler message output level                           |

### 7.3 Export component data from PowerFactory

`get_component_data_from_powerfactory.py` exports selected network component data from PowerFactory to an Excel workbook. The script is delivered with the PowerFactory wrapper `Get Component Data.pfd`.

This is the first step in the PowerFactory/PSCAD component comparison workflow. It reads cable and transformer data from the RMS model, calculates equivalent parameters in PSCAD format, and writes the results to an Excel workbook.

The exported workbook contains:

| Sheet                        | Content                                                                                                                                  |
| ---------------------------- | ---------------------------------------------------------------------------------------------------------------------------------------- |
| `PowerFactory Cable Data`  | Cable names, number of parallel lines, length, positive- and zero-sequence impedance/admittance data, and PSCAD-equivalent values        |
| `PowerFactory ElmTr2 Data` | Two-winding transformer names, type, vector group, ratings, voltages, short-circuit data, losses, and calculated PSCAD-equivalent values |
| `PowerFactory ElmTr3 Data` | Three-winding transformer data, if any three-winding transformers exist in the project                                                   |

The script is run from PowerFactory and expects the current script object to define:

| Attribute             | Purpose                               |
| --------------------- | ------------------------------------- |
| `excel_output_path` | Full path to the Excel file to create |

This exported workbook is used as input to `compare_component_data_with_pscad.py`.

### 7.4 Export DSL checksums from PowerFactory

`get_dsl_checksums_from_powerfactory.py` exports checksums for encrypted DSL model types in the PowerFactory project. The script is delivered with the PowerFactory wrapper `Get DSL Checksums.pfd`.

It scans all `BlkDef` objects and records model types containing the encrypted model marker:

```text
001! Encrypted model; Editing not possible.
```

The output Excel workbook contains one sheet:

| Sheet                   | Content                          |
| ----------------------- | -------------------------------- |
| `DSL Encryption Data` | DSL model type name and checksum |

The script is run from PowerFactory and expects the current script object to define:

| Attribute             | Purpose                               |
| --------------------- | ------------------------------------- |
| `excel_output_path` | Full path to the Excel file to create |

### 7.5 Export relay data from PowerFactory

`get_relay_data_from_powerfactory.py` exports relay and protection setting information from PowerFactory to Excel. The script is delivered with the PowerFactory wrapper `Get Relay Data.pfd`.

The output workbook makes it easier to compare the PowerFactory protection settings with the corresponding protection settings in PSCAD.

It scans `ElmRelay` objects and creates:

| Sheet               | Content                                                                                                                                                        |
| ------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Relay Data`      | Overview of relays, application type, out-of-service status, and relevant relay slots                                                                          |
| One sheet per relay | Detailed protection functions, IEC symbol, ANSI number, out-of-service status, relay type, tripping direction, characteristic, threshold value, and time value |

The script filters out common auxiliary slots such as voltage transformers, current transformers, measurement blocks, PLLs, logic blocks, clocks, and filters.

The script is run from PowerFactory and expects the current script object to define:

| Attribute             | Purpose                               |
| --------------------- | ------------------------------------- |
| `excel_output_path` | Full path to the Excel file to create |

### 7.6 Compare PowerFactory and PSCAD component data

`compare_component_data_with_pscad.py` compares cable and transformer data exported from PowerFactory with the corresponding components in a PSCAD project.

The script reads the Excel workbook created by `get_component_data_from_powerfactory.py`, then opens the configured PSCAD project and extracts cable and transformer data from matching EMT model components. It writes the PSCAD values to the same workbook and adds comparative sheets showing whether the PSCAD values match the equivalent values calculated from PowerFactory.

At the top of the script, configure:

```python
pscad_project_name = 'Solbakken'
excel_path = r'E:\Users\<username>\Solbakken_PowerFactory_Component_Data.xlsx'
SET_PARAMS = False
```

| Setting                | Purpose                                                                                                                                                                     |
| ---------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `pscad_project_name` | Name of the PSCAD project to inspect                                                                                                                                        |
| `excel_path`         | Path to the PowerFactory component data workbook                                                                                                                            |
| `SET_PARAMS`         | If`True`, PSCAD cable and transformer parameters are overwritten with values derived from PowerFactory. Keep this `False` unless parameter synchronization is intended. |

The script supports comparison of:

| Component type             | Notes                                                                                 |
| -------------------------- | ------------------------------------------------------------------------------------- |
| Cables                     | Compares length and positive-/zero-sequence series and shunt values                   |
| Two-winding transformers   | Supports`db_xfmr_3p2w` and `xfmr-3p2w` PSCAD component definitions                |
| Three-winding transformers | Supports`xfmr-3p3w2` if three-winding transformer data exists in the Excel workbook |

The script appends comparative sheets to the same Excel workbook:

| Sheet                       | Content                                                                                                |
| --------------------------- | ------------------------------------------------------------------------------------------------------ |
| `Comparative Cable Data`  | PowerFactory values, PSCAD values, and percentage differences                                          |
| `Comparative ElmTr2 Data` | PowerFactory two-winding transformer values, PSCAD values, and percentage differences                  |
| `Comparative ElmTr3 Data` | PowerFactory three-winding transformer values, PSCAD values, and percentage differences, if applicable |

### 7.7 Clean unused PSCAD project definitions

`clean_project_definitions.py` deletes unused component definitions from a PSCAD project.

At the top of the script, configure the PSCAD project name:

```python
project = pscad.project("Solbakken")
```

The script repeatedly:

1. Finds definitions with zero instances.
2. Deletes them.
3. Saves the project.
4. Repeats until no unused definitions remain.

Use this script with care. It modifies and saves the PSCAD project.

### 7.8 List signals in a `.psout` file

`list_psout_signals.py` lists and organizes signals from a PSCAD `.psout` file. It is useful when configuring `figureSetup.csv` or troubleshooting missing signal names.

Example:

```powershell
python utility_scripts/list_psout_signals.py "export\MTB_Example\Solbakken_1.psout"
```

Include generic multimeter signals:

```powershell
python utility_scripts/list_psout_signals.py "export\MTB_Example\Solbakken_1.psout" --multimeters
```

Arguments:

| Argument                  | Required | Purpose                                                                                |
| ------------------------- | -------- | -------------------------------------------------------------------------------------- |
| `path`                  | Yes      | Path to the`.psout` file                                                             |
| `-m`, `--multimeters` | No       | Include generic multimeter signals. By default, non-MTB multimeter signals are hidden. |

The output is grouped into:

| Group                   | Meaning                                         |
| ----------------------- | ----------------------------------------------- |
| `MAIN CANVAS SIGNALS` | Signals found directly on the PSCAD main canvas |
| `SUB-MODULE SIGNALS`  | Signals found inside submodules                 |

### 7.9 Recover `.psout` files after a PSCAD OOM crash

`recover_psout_files.py` recovers `.psout` files from the PSCAD build folder after a crash, such as an out-of-memory crash during batch execution.

The script uses the `caseRankTaskID.csv` mapping generated by the MTB PSCAD execution workflow to rename task-ID-based `.psout` files back to case-rank-based filenames.

Example:

```powershell
python utility_scripts/recover_psout_files.py `
  --buildPath "C:\Path\To\PSCAD\Build\Folder" `
  --exportPath "..\export" `
  --csvPath "..\caseRankTaskID.csv" `
  --projectName "Solbakken"
```

Arguments:

| Argument                  | Required | Default                   | Purpose                                                                                |
| ------------------------- | -------- | ------------------------- | -------------------------------------------------------------------------------------- |
| `-b`, `--buildPath`   | Yes      |                           | Path to the`.psout` files that should be recovered                                   |
| `-e`, `--exportPath`  | No       | `..\export`             | Root export folder where recovered files are moved                                     |
| `-n`, `--projectName` | No       |                           | Optional project-name filter. If supplied, only matching`.psout` files are recovered |
| `-c`, `--csvPath`     | No       | `..\caseRankTaskID.csv` | CSV file mapping PSCAD task IDs to MTB case ranks                                      |

Recovered files are moved to a timestamped folder named like:

```text
OOM_YYYYMMDDHHMMSS
```

Inside that folder, files are renamed to the normal MTB result naming pattern:

```text
<ProjectName>_<CaseRank>.psout
```

### 7.10 Notes and cautions

- The PowerFactory scripts must be run in a PowerFactory environment where the `powerfactory` Python module is available.
- The PSCAD scripts require `mhi.pscad` and, for `.psout` inspection, `mhi.psout`.
- Some scripts contain project-specific defaults such as `Solbakken` or local Excel paths. Review these values before running the scripts on another project.
- `compare_component_data_with_pscad.py` can modify PSCAD component parameters when `SET_PARAMS = True`.
- `clean_project_definitions.py` modifies and saves the PSCAD project.
- Always keep a backup or use version control before running scripts that modify PowerFactory or PSCAD projects.

---

## A. Working with .psout files

### A.1 Introduction

The [.psout format](https://www.pscad.com/knowledge-base/article/733) is a modern, proprietary binary format introduced in PSCAD V5 for storing EMTDC simulation data. It replaces legacy text-based `.out` files, offering significantly smaller file sizes, faster read/write speeds, and the ability to store multiple hierarchical simulation runs, including sequential and parallel results, in a single file.

### A.2 PSOUT Reader

`.psout` files can be viewed from within PSCAD using the [PSOUT Reader](https://www.pscad.com/knowledge-base/article/734).

<p align="left">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/64f6ce92-57d5-4444-be9c-8ee067c47350" />
</p>

### A.3 Enerplot

MHI also provides [Enerplot](https://www.mhi.ca/products/enerplot), which can be used for plotting `.psout` files and for post-processing data using the Python [mhi.enerplot](https://pypi.org/project/mhi-enerplot/) library.

<p align="left">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/b558316b-fc3c-498d-9fa5-d40a9a8cc32d" />
</p>

### A.4 MTB library functions and scripts

The MTB plotter uses the lower-level [mhi-psout](https://pypi.org/project/mhi-psout/) Python library through a small set of higher-level helper functions in [process_psout.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/process_psout.py). These helpers make it easier to extract and plot `.psout` signals.

These library functions are:

* __getPsoutSignal__: used by __getPsoutSignals__ to obtain the time-domain values and the values of a signal or signal array.
* __getPsoutSignals__: extracts a list of signals as a [Pandas](https://pandas.pydata.org/) [DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html).
* __findPsoutSignalPath__: finds the relative signal path name or names for a specified signal name.

Two scripts are also provided:

* [psout_to_csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/psout_to_csv.py): extracts all signals listed in [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) from `.psout` files and converts them to human-readable `.csv` format.
* [list_psout_signals](https://github.com/Energinet-SimTools/MTB/blob/main/utility_scripts/list_psout_signals.py): lists all signals and their relative signal paths in a `.psout` file.

#### A.4.1 Script examples

* For more information on using [psout_to_csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/psout_to_csv.py), call the script from the command line with `-h` or `--help`, e.g.

```
E:\Users\PRW\SAAI\Solbakke_TSO\MTB\plotter>py psout_to_csv.py -h
usage: psout_to_csv [-h] [-p [PSOUTFOLDER]] [-o [OUTPUTROOTFOLDER]] [-f [FIGURESETUPPATH]] [-c [COMPRESSIONTYPE]] [-q]
                    [-v]

Convert .psout to .csv with optional compression if required

options:
  -h, --help            show this help message and exit
  -p, --psoutFolder [PSOUTFOLDER]
                        the folder where the .psout files are located
  -o, --outputRootFolder [OUTPUTROOTFOLDER]
                        the output root folder where the date-time stamped folder will be created and the [compressed]
                        .csv files will be saved
  -f, --figureSetupPath [FIGURESETUPPATH]
                        the path to the figureSetup.csv file
  -c, --compressionType [COMPRESSIONTYPE]
                        the output compression type e.g. .zip, .bz2, .gz or .xz
  -q, --quiet           run quietly
  -v, --version         show program's version number and exit
```

* To list all signals and their relative signal paths in a `.psout` file using [list_psout_signals](https://github.com/Energinet-SimTools/MTB/blob/main/utility_scripts/list_psout_signals.py),

```
E:\Users\PRW\SAAI\Solbakke_TSO\MTB>py utility_scripts\list_psout_signals.py export\MTB_27042026160858\Solbakke_88.psout

Signal Hierarchy for: Solbakke_88.psout
======================================================================

[ MAIN CANVAS SIGNALS ]
  ...
  mtb_GroundTRF1

[ SUB-MODULE SIGNALS ]
  ...
  MTB\fft_neg_Id_pu
  MTB\fft_neg_Imag_pu
  MTB\fft_neg_Iq_pu
  MTB\fft_neg_Vmag_pu
  MTB\fft_pos_Id_pu
  MTB\fft_pos_Imag_pu
  MTB\fft_pos_Iq_pu
  MTB\fft_pos_Vmag_pu
  MTB\init_brk
  MTB\meas_Ia_kA
  MTB\meas_Ia_pu
  MTB\meas_Ib_kA
  MTB\meas_Ib_pu
  MTB\meas_Ic_kA
  MTB\meas_Ic_pu
  MTB\meas_Vab_pu
  MTB\meas_Vag_kV
  MTB\meas_Vag_pu
  MTB\meas_Vbc_pu
  ...
```

#### A.4.2 Function examples

* If the relative signal path of the signals in a `.psout` file is known, the __getPsoutSignals__ function can be used to extract a list of signals from the `.psout` file into a [Pandas](https://pandas.pydata.org/) [DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html), e.g.

```
In [1]: getPsoutSignals('..\\export\\MTB_27042026160858\\Solbakke_88.psout',['MTB\meas_Ia_pu', 'MTB\meas_Ib_pu', 'MTB\meas_Ic_pu'])
Out[1]: 
       time  MTB\meas_Ia_pu  MTB\meas_Ib_pu  MTB\meas_Ic_pu
0     0.000        0.000000        0.000000        0.000000
1     0.001        0.000267        0.000734        0.000512
2     0.002        0.000632        0.000996        0.000524
3     0.003        0.001027        0.001116        0.000651
4     0.004        0.001383        0.001169        0.000919
    ...             ...             ...             ...
8496  8.496        1.000203        0.999704        0.999979
8497  8.497        1.000204        0.999704        0.999979
8498  8.498        1.000204        0.999704        0.999979
8499  8.499        1.000204        0.999704        0.999978
8500  8.500        1.000204        0.999704        0.999978

[8501 rows x 4 columns]
```

* The [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py) script uses the __findPsoutSignalPath__ function to check the location of the MTB instance in case it is not placed directly on the `Main` canvas, e.g.

```
In [2]: findPsoutSignalPath('..\\export\\MTB_27042026160858\\HVK_Agg_1.psout','mtb_s_pavail_pu')
Out[2]: ['External_Grid\\MTB']
```

  As there can only be one MTB per project, MTB signals in [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) need only be specified as __MTB\mtb_s_pavail_pu__. If the MTB is not located directly on the `Main` canvas, all MTB signals are automatically mapped to the correct relative path, e.g. __External_Grid\MTB\mtb_s_pavail_pu__ as per the above example.

* All signal names are not necessarily unique, i.e. for Unit measurement blocks with __Use legacy Unit measurement signal naming = False__ in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/config.ini), these signals have to be specified with their correct relative path signal names in [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) in order to correctly specify which signal is meant to be plotted, e.g.

```
In [3]: findPsoutSignalPath('..\\export\\MTB_27042026160858\\Solbakke_88.psout','fft_pos_Id_pu')
Out[3]: ['Unit', 'MTB', 'Unit_2', 'Unit_1']
```

## A. Working with .psout files

### A.1 Introduction

The [.psout format](https://www.pscad.com/knowledge-base/article/733) is a modern, proprietary binary format introduced in PSCAD V5 for storing EMTDC simulation data. It replaces legacy text-based `.out` files, offering significantly smaller file sizes, faster read/write speeds, and the ability to store multiple hierarchical simulation runs, including sequential and parallel results, in a single file.

### A.2 PSOUT Reader

`.psout` files can be viewed from within PSCAD using the [PSOUT Reader](https://www.pscad.com/knowledge-base/article/734).

<p align="left">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/64f6ce92-57d5-4444-be9c-8ee067c47350" />
</p>

### A.3 Enerplot

MHI also provides [Enerplot](https://www.mhi.ca/products/enerplot), which can be used for plotting `.psout` files and for post-processing data using the Python [mhi.enerplot](https://pypi.org/project/mhi-enerplot/) library.

<p align="left">
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/b558316b-fc3c-498d-9fa5-d40a9a8cc32d" />
</p>

### A.4 MTB library functions and scripts

The MTB plotter uses the lower-level [mhi-psout](https://pypi.org/project/mhi-psout/) Python library through a small set of higher-level helper functions in [process_psout.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/process_psout.py). These helpers make it easier to extract and plot `.psout` signals.

These library functions are:

* __getPsoutSignal__: used by __getPsoutSignals__ to obtain the time-domain values and the values of a signal or signal array.
* __getPsoutSignals__: extracts a list of signals as a [Pandas](https://pandas.pydata.org/) [DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html).
* __findPsoutSignalPath__: finds the relative signal path name or names for a specified signal name.

Two scripts are also provided:

* [psout_to_csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/psout_to_csv.py): extracts all signals listed in [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) from `.psout` files and converts them to human-readable `.csv` format.
* [list_psout_signals](https://github.com/Energinet-SimTools/MTB/blob/main/utility_scripts/list_psout_signals.py): lists all signals and their relative signal paths in a `.psout` file.

#### A.4.1 Script examples

* For more information on using [psout_to_csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/psout_to_csv.py), call the script from the command line with `-h` or `--help`, e.g.

```
E:\Users\PRW\SAAI\Solbakke_TSO\MTB\plotter>py psout_to_csv.py -h
usage: psout_to_csv [-h] [-p [PSOUTFOLDER]] [-o [OUTPUTROOTFOLDER]] [-f [FIGURESETUPPATH]] [-c [COMPRESSIONTYPE]] [-q]
                    [-v]

Convert .psout to .csv with optional compression if required

options:
  -h, --help            show this help message and exit
  -p, --psoutFolder [PSOUTFOLDER]
                        the folder where the .psout files are located
  -o, --outputRootFolder [OUTPUTROOTFOLDER]
                        the output root folder where the date-time stamped folder will be created and the [compressed]
                        .csv files will be saved
  -f, --figureSetupPath [FIGURESETUPPATH]
                        the path to the figureSetup.csv file
  -c, --compressionType [COMPRESSIONTYPE]
                        the output compression type e.g. .zip, .bz2, .gz or .xz
  -q, --quiet           run quietly
  -v, --version         show program's version number and exit
```

* To list all signals and their relative signal paths in a `.psout` file using [list_psout_signals](https://github.com/Energinet-SimTools/MTB/blob/main/utility_scripts/list_psout_signals.py),

```
E:\Users\PRW\SAAI\Solbakke_TSO\MTB>py utility_scripts\list_psout_signals.py export\MTB_27042026160858\Solbakke_88.psout

Signal Hierarchy for: Solbakke_88.psout
======================================================================

[ MAIN CANVAS SIGNALS ]
  ...
  mtb_GroundTRF1

[ SUB-MODULE SIGNALS ]
  ...
  MTB\fft_neg_Id_pu
  MTB\fft_neg_Imag_pu
  MTB\fft_neg_Iq_pu
  MTB\fft_neg_Vmag_pu
  MTB\fft_pos_Id_pu
  MTB\fft_pos_Imag_pu
  MTB\fft_pos_Iq_pu
  MTB\fft_pos_Vmag_pu
  MTB\init_brk
  MTB\meas_Ia_kA
  MTB\meas_Ia_pu
  MTB\meas_Ib_kA
  MTB\meas_Ib_pu
  MTB\meas_Ic_kA
  MTB\meas_Ic_pu
  MTB\meas_Vab_pu
  MTB\meas_Vag_kV
  MTB\meas_Vag_pu
  MTB\meas_Vbc_pu
  ...
```

#### A.4.2 Function examples

* If the relative signal path of the signals in a `.psout` file is known, the __getPsoutSignals__ function can be used to extract a list of signals from the `.psout` file into a [Pandas](https://pandas.pydata.org/) [DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html), e.g.

```
In [1]: getPsoutSignals('..\\export\\MTB_27042026160858\\Solbakke_88.psout',['MTB\meas_Ia_pu', 'MTB\meas_Ib_pu', 'MTB\meas_Ic_pu'])
Out[1]: 
       time  MTB\meas_Ia_pu  MTB\meas_Ib_pu  MTB\meas_Ic_pu
0     0.000        0.000000        0.000000        0.000000
1     0.001        0.000267        0.000734        0.000512
2     0.002        0.000632        0.000996        0.000524
3     0.003        0.001027        0.001116        0.000651
4     0.004        0.001383        0.001169        0.000919
    ...             ...             ...             ...
8496  8.496        1.000203        0.999704        0.999979
8497  8.497        1.000204        0.999704        0.999979
8498  8.498        1.000204        0.999704        0.999979
8499  8.499        1.000204        0.999704        0.999978
8500  8.500        1.000204        0.999704        0.999978

[8501 rows x 4 columns]
```

* The [plotter.py](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/plotter.py) script uses the __findPsoutSignalPath__ function to check the location of the MTB instance in case it is not placed directly on the `Main` canvas, e.g.

```
In [2]: findPsoutSignalPath('..\\export\\MTB_27042026160858\\HVK_Agg_1.psout','mtb_s_pavail_pu')
Out[2]: ['External_Grid\\MTB']
```

  As there can only be one MTB per project, MTB signals in [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) need only be specified as __MTB\mtb_s_pavail_pu__. If the MTB is not located directly on the `Main` canvas, all MTB signals are automatically mapped to the correct relative path, e.g. __External_Grid\MTB\mtb_s_pavail_pu__ as per the above example.

* All signal names are not necessarily unique, i.e. for Unit measurement blocks with __Use legacy Unit measurement signal naming = False__ in [config.ini](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/config.ini), these signals have to be specified with their correct relative path signal names in [figureSetup.csv](https://github.com/Energinet-SimTools/MTB/blob/main/plotter/figureSetup.csv) in order to correctly specify which signal is meant to be plotted, e.g.

```
In [3]: findPsoutSignalPath('..\\export\\MTB_27042026160858\\Solbakke_88.psout','fft_pos_Id_pu')
Out[3]: ['Unit', 'MTB', 'Unit_2', 'Unit_1']
```

---

For further questions or help, please check if the [README](https://github.com/Energinet-AIG/MTB/blob/main/README.md) or the [Quickstart Guides](https://github.com/Energinet-AIG/MTB/wiki) contains the answer.

Otherwise, please contact the Energinet simulation model team: [simuleringsmodeller@energinet.dk](mailto:simuleringsmodeller@energinet.dk)