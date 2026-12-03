# Stato Progetto: F1 Race Predictor

## Completato

- Struttura cartelle (`src/`, `data/`, `models/`) e file di controllo (`AGENTS.md`, `.gitignore`, `.cursorignore`).
- `src/config.py`: percorsi `pathlib`, `DB_PATH = data/f1.db`, `SEASONS = [2021, 2022, 2023, 2024, 2025, 2026]`.
- `src/fetch_data.py`:
  - Cache FastF1 e flag CLI `--force-refresh`.
  - Normalizzazione temporale (UTC) e filtraggio eventi già conclusi.
  - Parsing sessioni `Q` e `R` con chiave univoca `(year, round_number, driver_code)`.
  - Salvataggio tabelle con conteggi e NA (aggiornato `--force-refresh`):
    - `sessions`: 232 righe (2021: 42, 2022: 38, 2023: 34, 2024: 48, 2025: 42, 2026: 28), NA in `air_temp_avg` / `track_temp_avg` (232).
    - `qualifying_results`: 2345 righe (2021: 419, 2022: 380, 2023: 340, 2024: 479, 2025: 419, 2026: 308), NA in `q1_sec` / `q2_sec` / `q3_sec` (70/649/1229).
    - `race_results`: 2346 righe (2021: 420, 2022: 380, 2023: 340, 2024: 479, 2025: 419, 2026: 308), NA in `avg_clean_lap_sec` (2346).
  - Transazioni atomiche per weekend e cancellazione sicura con `--force-refresh`.
- Popolamento `2021–2026` di `data/f1.db` completato e verificato.

## Prossimo Task

- **Task 3:** `src/eda_report.py` — esplorazione e diagnostica dei dati (distribuzioni, valori mancanti, pattern temporali).
