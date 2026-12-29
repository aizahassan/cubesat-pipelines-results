# CubeSat Thermal Data Pipeline & Validation (Project 1)

*Note: This repository showcases the architecture, verification outputs, and visual results of Project 1. The underlying Python, SQL, and API source code are kept private.*

---

## What This Project Is
This project is an end-to-end **data engineering and validation pipeline** built to prepare real in-orbit satellite telemetry from the **Birds-4 CubeSat** mission for thermal simulation comparison. 

Before comparing computer-simulated satellite temperatures against real spaceflight data, the raw telemetry has to be cleaned, reshaped, stored reliably in a relational database, verified for accuracy, and exposed through a clean interface. This project completes that foundation so that a thermal physics simulator (Project 2) can plug straight into it.

---

## What Was Built & Done
1. **Data Cleaning & Restructuring**
   - Took raw Birds-4 telemetry (`551` rows, `37` columns) and isolated the usable temperature sensors for 5 of the 6 satellite faces (`+X`, `+Y`, `+Z`, `-X`, `-Z`). The `-Y` face had no usable data and was intentionally excluded.
   - Reshaped the data from wide format to long format, converted temperatures from Celsius (°C) to Kelvin (K), and shifted the starting timestamp from `1898.4 s` to `0 s`.
2. **Database Loading (PostgreSQL)**
   - Designed an idempotent (safely re-runnable), single-transaction Python loader that maps face names to database IDs and inserts the cleaned telemetry into `cubesat_db` without hardcoding passwords.
3. **Database Verification (SQL)**
   - Verified row counts, per-face temperature bounds, timestamp alignment, and sample-interval consistency directly inside PostgreSQL using pgAdmin 4.
4. **Visualization (Matplotlib)**
   - Queried the verified data *directly from PostgreSQL* (not the CSV) to generate time-series plots proving the pipeline works from raw file to final figure.
5. **Read-Only API (FastAPI)**
   - Built a local, read-only web API on top of the database views to serve CubeSat configurations, subsystem budgets, reference temperatures, and future simulation error metrics as JSON, complete with an interactive `/docs` page.

---

## What the Results Proved
- **The dataset is complete and healthy:** All 5 available faces contain exactly `551` readings each (`2,755` total rows) with zero missing values and zero duplicates.
- **The true sampling interval is 11.3 s (not 10 s):** Window-function SQL checks confirmed all `2,750` gaps across the 5 faces are exactly `11.300 s`, covering `6,215 s` (~103.6 minutes) of orbit. This proved that future comparisons against a 10 s simulation will require nearest-time matching or matching the solver step to `11.3 s`.
- **Temperatures match realistic orbital cycles:** Values range from roughly `-27 °C` to `+39 °C` (`245.82 K` to `311.85 K`). The `+Z` face peaks highest at roughly `38.7 °C`, while the remaining faces stay at or below `21.1 °C`. Curves rise and fall smoothly with no artificial jumps.
- **The pipeline is reproducible & clean:** Re-running the loader cleanly replaces previous records inside one transaction without duplication errors, and the `simulation_run` table is verified empty (`count = 0`) for a clean handoff to Project 2.

<img width="452" height="228" alt="Screenshot 2026-12-27 223258" src="https://github.com/user-attachments/assets/10187e63-7a99-433c-868f-9fa8fa1c27ce" />

<img width="241" height="274" alt="Screenshot 2026-12-27 223313" src="https://github.com/user-attachments/assets/78f16f60-6bf2-43be-a5b3-cb8f12b2f388" />

<img width="569" height="451" alt="Screenshot 2026-12-27 232443" src="https://github.com/user-attachments/assets/63ad5e2f-1c80-4beb-b579-47e946c5615a" />

<img width="554" height="523" alt="Screenshot 2026-12-27 232513" src="https://github.com/user-attachments/assets/571c3e9b-4eca-4607-afbd-0e87ec627337" />





---

## Pipeline Flow
```mermaid
flowchart LR
    A["Birds-4 Raw CSV"] --> B["Clean, Reshape & °C to K"]
    B --> C["Load to PostgreSQL<br/>(2,755 rows)"]
    C --> D["SQL Verification"]
    C --> E["Temperature Plots"]
    C --> F["Read-Only FastAPI"]
