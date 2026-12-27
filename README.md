# Faster Uptake, Slower Let-Down

**Asymmetric Community Responses to Changing Risks During a Pandemic**  
Kian Babaei Shalmani, Catherine DiGennaro, Hazhir Rahmandad and Navid Ghaffarzadegan  
[*Risk Analysis*, 46(4), e70228 (2026)](https://doi.org/10.1111/risa.70228) · [Open full text](https://pmc.ncbi.nlm.nih.gov/articles/PMC13036392/) · [Citation](#citation)

Do communities respond to falling risk as quickly as they respond to rising risk? We studied weekly mobility and reported COVID-19 cases across all 50 US states and Washington, DC. **In most states, mobility responded more quickly when case rates rose than when they fell.**

We compared forecasts over 54 held-out weeks. The median mean absolute percentage error across jurisdictions was **7.33%** for the asymmetric delay model and **8.28%** for the autoregressive distributed lag (ARDL) benchmark.

## Explore the study

| Research question | Where to start |
| --- | --- |
| How did mobility change across states? | [State-level estimates and mobility plots](Models/Python/Empirical_study.ipynb) |
| How did the forecasts compare? | [ARDL benchmark](Models/Python/ARDL.ipynb) |
| How did the models perform on synthetic data? | [Simulation study](Models/Python/100_simulation.ipynb) and [single-case analysis](Models/Python/Final_edits.ipynb) |

The [observed data](Data/Real%20world) and [synthetic data](Data/Synthetic) are in separate folders. The repository also includes [Vensim models](Models/Vensim) and an [Excel workbook](Models/Excel%20simulation.xlsx).

## Working with the files

Git LFS manages the CSV and pickle files. Install [Git LFS](https://git-lfs.com/) before cloning to retrieve the data along with the notebooks.

```bash
git clone https://github.com/kianbb/asymmetric-pandemic-response.git
cd asymmetric-pandemic-response
git lfs pull
```

Open the [Python notebooks](Models/Python) in Jupyter Notebook or JupyterLab. The notebooks use Python 3 and libraries including NumPy, pandas, Matplotlib, SciPy, statsmodels, scikit-learn, SymPy and PySD. Check the imports and local file paths in the notebook you choose before running it.

## Citation

```bibtex
@article{babaei_shalmani_2026_asymmetric,
  author  = {Babaei Shalmani, Kian and DiGennaro, Catherine and Rahmandad, Hazhir and Ghaffarzadegan, Navid},
  title   = {Faster Uptake, Slower Let-Down: Asymmetric Community Responses to Changing Risks During a Pandemic},
  journal = {Risk Analysis},
  year    = {2026},
  volume  = {46},
  number  = {4},
  pages   = {e70228},
  doi     = {10.1111/risa.70228}
}
```

## Authors and affiliations at publication

- **Kian Babaei Shalmani** — Department of Industrial and Systems Engineering, Virginia Tech, USA
- **Catherine DiGennaro** — MIT Sloan School of Management, USA
- **Hazhir Rahmandad** — MIT Sloan School of Management, USA
- **Navid Ghaffarzadegan** (corresponding author) — Department of Industrial and Systems Engineering, Virginia Tech, USA

An [earlier conference paper](https://proceedings.systemdynamics.org/2024/abstracts/1462.html) was presented at the 2024 International System Dynamics Conference in Bergen, Norway. Kian Babaei Shalmani and Catherine DiGennaro received an Honorable Mention in the Dana Meadows Award competition for that work.

## Contact and licence

For questions about the files, [open an issue](https://github.com/kianbb/asymmetric-pandemic-response/issues) or contact [Kian Babaei Shalmani](https://orcid.org/0009-0000-9980-6503). For correspondence about the paper, contact [Navid Ghaffarzadegan](mailto:navidg@vt.edu).

[MIT licence](LICENSE)
