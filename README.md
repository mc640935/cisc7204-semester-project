# Economic Growth and Per-Capita CO₂ Decoupling in East Asia

CISC7204 · Class B · Team 01 · Final project

We compare real GDP and territorial CO₂ emissions per person in China, Japan, and South Korea from 2000 to 2022. The analysis classifies decoupling and checks whether the results depend on the selected endpoints.

## Installation and test run

1. Extract the ZIP. Open a terminal in the extracted folder containing this README.
2. Install Python 3.14 (tested with 3.14.3). Run `python -m venv .venv` to create a local environment. Use `python3` if that is the name of the Python command on your system.
3. On Windows, run `.venv\Scripts\python.exe -m pip install -r requirements.txt` and then `.venv\Scripts\python.exe -m jupyterlab`. On macOS or Linux, replace `.venv\Scripts\python.exe` with `.venv/bin/python`.
4. Open `East_Asia_Decoupling.ipynb`, select the Python 3 kernel, and choose **Kernel → Restart Kernel and Run All Cells**.
5. Check for **Data checks passed: 69 country-year records.** The notebook displays two three-country tables with nine rows each and 15 figures. The derived CSVs and figure exports are regenerated in `data/processed/` and `output/`.

Dependency installation requires internet access. The analysis uses the included source snapshots locally.

## Files included

| Item | Contents |
|---|---|
| `East_Asia_Decoupling.ipynb` | Executed analysis, figure explanations, and findings |
| `requirements.txt` | Python packages needed to run and open the notebook |
| `data/raw/snapshot_2026-11-05/` | Full OWID CSV and complete World Bank response for the requested three countries and 23 years, plus source documentation and a retrieval manifest |
| `data/processed/` | The 69-row panel, annual indicators for each country, and master table field dictionary |
| `CODEBOOK.md` | Source coverage, field definitions, units, formulas, and classification rules |
| `output/` | Country and combined result CSVs with five figures per country in PNG and SVG |

The source snapshots are dated 5 November 2026. The retrieval manifest records the exact URLs and file hashes. See [OWID CO₂ data](https://github.com/owid/co2-data) and [World Bank indicator NY.GDP.PCAP.KD](https://data.worldbank.org/indicator/NY.GDP.PCAP.KD).
## Key Findings

From 2000 to 2022, real GDP per capita increased in all three countries. China’s GDP per capita increased by about 428.8%, while CO2 emissions per capita increased by about 186.3%, indicating relative per-capita decoupling. Japan’s GDP per capita increased by about 17.8%, while CO2 emissions per capita decreased by about 17.0%, indicating absolute per-capita decoupling. South Korea’s GDP per capita increased by about 101.6%, while CO2 emissions per capita increased by about 24.6%, also indicating relative per-capita decoupling.

## Limitations

This analysis covers only China, Japan, and South Korea from 2000 to 2022. GDP and CO2 data come from different providers and may use different population estimates. The classification also depends on the selected start and end years. Therefore, the results should not be generalized to all East Asian countries.

## Dataset Source and Permissions

CO2 data were obtained from Our World in Data, and GDP per-capita data were obtained from the World Bank. Source documentation and retrieval information are included in the data directory.
