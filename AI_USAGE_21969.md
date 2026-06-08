# AI Usage Documentation

**Module:** Data Wrangling and Visualization — 5COSC038C
**Student ID:** 00021969
**Academic Year:** 2025–26 (Referral)

---

## Overview

AI assistance (Claude) was used during the development of this coursework to help write, structure, and debug code. This document is a transparent record of what was AI-assisted and what was done manually, as required by coursework.

---

## What AI Was Used For

### 1. Application Structure & Page Layout
**AI helped with:** Suggesting the 4-page Streamlit layout (Upload & Overview, Cleaning Studio, Visualization, Export & Report) and the sidebar navigation pattern using `st.radio`.
**Manually verified:** Tested navigation between all pages; confirmed session state is maintained correctly when switching pages.

---

### 2. Session State Management
**AI helped with:** The `init_state()` function pattern and the `push_history()` / `undo_last()` undo system using a stack stored in `st.session_state.history_stack`.
**Manually verified:** Tested undo after each cleaning operation to confirm the previous state is correctly restored. Confirmed reset clears all state including the violations cache.

---

### 3. Missing Value Handling (Section 4.1)
**AI helped with:** Generating the `fillna`, `dropna`, `ffill`, and `bfill` code patterns and the UI selectbox logic to choose between strategies.
**Manually verified:** Uploaded a dataset with known missing values and checked each fill strategy produces the correct output. Confirmed nulls drop to zero after filling.

---

### 4. Duplicate Detection and Removal (Section 4.2)
**AI helped with:** The `drop_duplicates(subset=..., keep=...)` pattern and the checkbox to show duplicate groups.
**Manually verified:** Loaded the employee_data.csv sample (which contains 30 injected duplicates) and confirmed the count drops to zero after removal.

---

### 5. Data Type Conversion (Section 4.3)
**AI helped with:** The currency-stripping regex (`[$,€£%]`) before `pd.to_numeric` and the `pd.to_datetime` call with format auto-detection.
**Manually verified:** Tested on a column containing values like `$65,000.00` — confirmed conversion to float works correctly.
**Bug fixed manually:** Removed the deprecated `infer_datetime_format=True` parameter which was removed in pandas 2.2 and caused a TypeError in Colab.

---

### 6. Categorical Data Tools (Section 4.4)
**AI helped with:** The string normalisation methods (`.str.strip()`, `.str.lower()`, `.str.title()`), the JSON-based value mapping input, the rare-category grouping logic, and `pd.get_dummies` for one-hot encoding.
**Manually verified:** Applied lowercase to the `status` column which had mixed-case entries ("Active", "ACTIVE", "active") — confirmed all unified to "active" after transformation.

---

### 7. Outlier Detection and Removal (Section 4.5)
**AI helped with:** The IQR formula (`Q1 - 1.5*IQR`, `Q3 + 1.5*IQR`), Z-score computation, and winsorize (clip) logic.
**Bug fixed manually:** The IQR bounds were originally computed from a snapshot (`df_now`) taken before the button was pressed. This meant after earlier transforms the bounds could be stale. Fixed by recomputing bounds live inside the button callback from `st.session_state.df_work`.
**Manually verified:** Tested on a salary column with injected outlier of $500,000 — confirmed it is removed by IQR method.

---

### 8. Normalization and Scaling (Section 4.6)
**AI helped with:** Min-Max formula `(x - min) / (max - min)` and Z-score formula `(x - mean) / std`.
**Manually verified:** Applied Min-Max to `performance_score` and confirmed output range is [0, 1].

---

### 9. Column Operations (Section 4.7)
**AI helped with:** `rename`, `drop`, `pd.cut` / `pd.qcut` for binning, and the `eval()` approach for formula-based column creation.
**Manually verified:** Created a new column `salary_per_year_exp` using the formula `df['salary'] / (df['years_experience'] + 1)`. Confirmed the column appears with correct values.

---

### 10. Data Validation (Section 4.8)
**AI helped with:** The range check, allowed-categories check, and non-null constraint patterns.
**Bug fixed manually:** The `violations` DataFrame was originally reset to empty (`pd.DataFrame()`) on every Streamlit rerun, which meant the download button never appeared. Fixed by storing violations in `st.session_state["violations"]` so it persists across reruns.
**Manually verified:** Applied a range check (salary between 0 and 200000) and confirmed the violations table and download button both appear correctly.

---

### 11. Visualization Builder (Section Page C)
**AI helped with:** All 6 Plotly chart types (histogram, box, scatter, line, bar, heatmap/correlation), the dark theme (`PLOTLY_THEME` dict), and the `apply_theme()` helper.
**Bug fixed manually:** The line chart with grouping used `df.loc[temp.index, group_col]` which caused a KeyError when the dataframe had been filtered and re-indexed. Fixed by using `df.reset_index(drop=True)` before alignment.
**Manually verified:** Generated all 6 chart types on both sample datasets. Confirmed interactive zoom, pan, and hover work correctly.

---

### 12. Export & Report (Page D)
**AI helped with:** The CSV/Excel download buttons using `io.BytesIO`, the JSON transformation report structure, and the Python replay script generation.
**Manually verified:** Downloaded CSV and Excel outputs and opened both in Excel to confirm data integrity. Downloaded JSON report and validated structure matches the transformation steps applied.

---

### 13. CSS Styling
**AI helped with:** The dark theme CSS (sidebar gradient, metric boxes, button styles, header banner, section titles, log entries).
**Manually verified:** Visual inspection across all 4 pages on both desktop and mobile viewport.

---

### 14. Colab Tunnel (localhost.run)
**AI helped with:** The `subprocess.Popen` SSH tunnel command using `nokey@localhost.run` and the regex to extract the public URL from stdout.
**Manually verified:** Ran the launcher in Colab and confirmed a `*.lhr.life` URL is printed and the app loads correctly in a browser.

---

## What Was NOT AI-Generated

- Manual debugging sessions to find and fix the 5 bugs described above
- Decision to use `localhost.run` instead of ngrok (chosen after ngrok failed in Colab after 5 usages)
- Sample dataset design (choice of columns, injected nulls, duplicates, and outliers)
- This `AI_USAGE.md` document , but i used AI to make my text .md file and design it well
- The 2-page report (written entirely without AI as required)
- Deployment configuration on Streamlit Community Cloud

---

## Tools Used

| Tool | Purpose |
|------|---------|
| Claude | Primary AI assistant — code generation and debugging |
| Streamlit Docs | Referenced for `session_state`, `file_uploader`, widget keys |
| Pandas Docs | Referenced for `pd.qcut` duplicate handling and `fillna` behaviour |
| Plotly Docs | Referenced for `px.imshow` text_auto parameter |

---

## Important Note

All AI-generated code was reviewed line by line before inclusion. Where the AI produced incorrect, deprecated, or buggy code, corrections were made manually. The 5 bugs listed in this document were all identified and fixed by myself.
