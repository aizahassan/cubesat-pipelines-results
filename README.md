# CubeSat Pipeline — Validation Results

Summary of verified database checks, Birds-4 telemetry plots, and read-only API responses from the thermal validation stage. Underlying ingestion, plotting, and API source code are intentionally excluded.

## Key Takeaways
- **Reference dataset:** 2,755 rows across 5 faces (`+X`, `+Y`, `+Z`, `-X`, `-Z`), with `-Y` omitted by design.
- **Sampling cadence:** 11.3 s intervals from `0` to `6215` s (~103.6–104 minutes), 551 readings per face, 2,750 uniform gaps of `11.300` s.
- **Temperature range:** Roughly `-27 °C` to `+39 °C` (`+Z` peaking near `38.7 °C`; Kelvin bounds roughly `245.82 K` to `311.85 K`).
- **Simulation state:** `simulation_run` confirmed empty (`count = 0`) prior to Project 2.

## Telemetry Plots

- **Overlay (all 5 faces):**
  <img width="452" height="228" alt="Screenshot 2026-12-27 223258" src="https://github.com/user-attachments/assets/8be8e237-adec-428b-9ba2-f373bac0e95e" />

- **Per-face breakdown:**
<img width="241" height="274" alt="Screenshot 2026-12-27 223313" src="https://github.com/user-attachments/assets/a09c404f-ab4c-4283-8c09-d9d2cd97ffa4" />


## Database Verification (pgAdmin 4)
| Check | What Was Verified | Expected Result |
| --- | --- | --- |
| Check 1 | Total `reference_measurement` rows | `2755` |
| Check 2 | Per-face counts, time span, min/max K | 5 faces × 551 rows, `0`–`6215` s, no `-Y` |
| Check 3 | First 3 `+X` readings | `0`, `11.3`, `22.6` s |
| Check 4 | Inter-sample gap check | `11.300` s (`2750` gaps) |


## Read-Only API Checks
- `/configs`: Confirmed `Demo-1U` (~0.825 kg) and `Demo-2U` (~1.085 kg) summaries.
- `/reference/+X?limit=3`: Confirmed first three `+X` timestamps and Kelvin values.
- `/runs/1/metrics`: Returned `404` before simulation runs were loaded (expected baseline).

<img width="554" height="523" alt="Screenshot 2026-12-27 232513" src="https://github.com/user-attachments/assets/d4c2520a-b36c-4c84-987b-b6f0fb1eca7f" />

<img width="569" height="451" alt="Screenshot 2026-12-27 232443" src="https://github.com/user-attachments/assets/60fc56f0-bd74-4d50-8a90-42aaadc1201c" />


## Pipeline Overview
```mermaid
flowchart LR
    A["Birds-4 raw CSV"] --> B["Clean & reshape (°C to K)"]
    B --> C["Load to PostgreSQL"]
    C --> D["Verify & plot"]
    D --> E["Read-only API checks"]


### Brief Repository Description

Verification results, thermal plots, API checks, and pipeline notes from the Birds-4 CubeSat telemetry validation stage (source code excluded).

---

### `README.md` Template

```markdown
# CubeSat Pipeline — Validation Results

Summary of verified database checks, Birds-4 telemetry plots, and read-only API responses from the thermal validation stage. Underlying ingestion, plotting, and API source code are intentionally excluded.

## Key Takeaways
- **Reference dataset:** 2,755 rows across 5 faces (`+X`, `+Y`, `+Z`, `-X`, `-Z`), with `-Y` omitted by design.
- **Sampling cadence:** 11.3 s intervals from `0` to `6215` s (~103.6–104 minutes), 551 readings per face, 2,750 uniform gaps of `11.300` s.
- **Temperature range:** Roughly `-27 °C` to `+39 °C` (`+Z` peaking near `38.7 °C`; Kelvin bounds roughly `245.82 K` to `311.85 K`).
- **Simulation state:** `simulation_run` confirmed empty (`count = 0`) prior to Project 2.

## Telemetry Plots
Paste or drag-and-drop your exported PNGs into the sections below (or link uploaded files such as `docs/figures/birds4_temperatures.png`):

- **Overlay (all 5 faces):**
  ![Birds-4 Temperature Overlay](docs/figures/birds4_temperatures.png)
- **Per-face breakdown:**
  ![Birds-4 Separate Face Charts](docs/figures/birds4_faces_separate.png)

## Database Verification (pgAdmin 4)
| Check | What Was Verified | Expected Result |
| --- | --- | --- |
| Check 1 | Total `reference_measurement` rows | `2755` |
| Check 2 | Per-face counts, time span, min/max K | 5 faces × 551 rows, `0`–`6215` s, no `-Y` |
| Check 3 | First 3 `+X` readings | `0`, `11.3`, `22.6` s |
| Check 4 | Inter-sample gap check | `11.300` s (`2750` gaps) |

![pgAdmin Verification Checks](docs/screenshots/pgadmin_checks.png)
![Empty Simulation Run Check](docs/screenshots/sim_run_zero.png)

## Read-Only API Checks
- `/configs`: Confirmed `Demo-1U` (~0.825 kg) and `Demo-2U` (~1.085 kg) summaries.
- `/reference/+X?limit=3`: Confirmed first three `+X` timestamps and Kelvin values.
- `/runs/1/metrics`: Returned `404` before simulation runs were loaded (expected baseline).

![FastAPI Docs View](docs/screenshots/fastapi_docs.png)
![API Sample Responses](docs/screenshots/api_responses.png)

## Pipeline Overview
```mermaid
flowchart LR
    A["Birds-4 raw CSV"] --> B["Clean & reshape (°C to K)"]
    B --> C["Load to PostgreSQL"]
    C --> D["Verify & plot"]
    D --> E["Read-only API checks"]

```

```

<ElicitationsGroup message="If you want to tailor this README further:">
  <Elicitation label="Shorten for GitHub About box" query="Condense that CubeSat repository description to fit GitHub's character limit cleanly."/>
  <Elicitation label="Add exact Kelvin table" query="Fill in the exact per-face min_k and max_k table rows for the README markdown."/>
  <Elicitation label="Add Project 2 placeholder" query="Add a clean Project 2 simulation results section to the README template."/>
</ElicitationsGroup>

```
