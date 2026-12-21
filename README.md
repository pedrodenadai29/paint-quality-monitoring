# Paint Quality Monitoring

![Python](https://img.shields.io/badge/Python-16324F?style=flat-square) ![Pandas](https://img.shields.io/badge/Pandas-096B66?style=flat-square) ![Matplotlib](https://img.shields.io/badge/Matplotlib-365B89?style=flat-square)

[Português (Brasil)](README.pt-BR.md) · [Automated checks](https://github.com/pedrodenadai29/paint-quality-monitoring/actions) · [Visual portfolio](https://github.com/pedrodenadai29/pedrodenadai29/blob/main/docs/portfolio-previews.md)

## Overview

Local Python tool for recording industrial paint measurements by vehicle and shift, reviewing historical trends and generating quality charts. The public example data are synthetic.

## Visual demonstration

![Day shift paint chart with three vehicle series and reference bands](docs/demo-preview.jpg)

The script generated this chart from the sample day-shift TXT. All nine readings fall within the 75–85 target band. The dashed lines show the configured limits.

## Worked example

The chart distinguishes a target band from wider reference limits. Interpretation depends on the process scale.

| Scenario | How to read it |
| --- | --- |
| Reading of 73 | Within the 70–90 reference limits but below the 75–85 target band. |
| Reading of 92 | Above the upper reference. Check the measurement and adjacent readings on that shift. |

## Is a reading isolated or part of a trend?

1. Choose the shift and record the vehicle measurement. Day and night shifts have separate TXT histories.
2. Generate the shift chart and locate peaks and lows. Inspect adjacent vehicles to distinguish a single outlier from a sustained deviation.
3. The file stores numbers without units. Confirm the measurement scale and configured limits before interpreting the chart.

## Workflow

```mermaid
flowchart TD
    A["Reading"] --> B["Day TXT"]
    A --> C["Night TXT"]
    B --> D["Day chart"]
    C --> E["Night chart"]
```

**Explore the code** · [PINTURA-DIA-E-NOITE.py](PINTURA-DIA-E-NOITE.py)

## Features

- Interactive measurement entry and removal; separate day/night TXT histories.
- Vehicle-level time series, peak/low markers, reference limits and ideal ranges.
- 600-DPI PNG charts for each shift.

## Technology stack

Python, Pandas, Matplotlib and NumPy. Local text-file persistence.

## Installation and usage

Requires Python 3.8+ as documented; installed package compatibility depends on resolved versions.

```bash
python -m pip install -r requirements.txt
python PINTURA-DIA-E-NOITE.py
```

Enter `DD/MM/YYYY, Vehicle, Metric` using the actual input format `DD/MM/AAAA, Veículo, Métrica`. Use `remover` followed by the record to remove it; press Enter on an empty line to finish each shift. `PINTURA_DIRETORIO` selects the input directory; `PINTURA_SAIDA` selects the output directory (default `dados/`). The legacy underscore TXT filenames are also accepted.

## Data, security and limitations

The configured reference limits are 70 and 90, with an ideal range of 75–85 and a chart range of 30–130. The stored metric is numeric; confirm the actual measurement unit and interpretation before applying these limits. The charts do not establish automatic metrological compliance. Keep real measurement data outside Git and back up local input files. The current tree uses synthetic examples; older operational materials were removed from the current tree but remain subject to history review.

## Project documentation

[Main script](PINTURA-DIA-E-NOITE.py) · [Day sample](DADOS-PINTURA-DIA.txt) · [Night sample](DADOS-PINTURA-NOITE.txt) · [Changelog](CHANGELOG.md) · [Security](SECURITY.md)
