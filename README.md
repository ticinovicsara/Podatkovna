# Automatska klasifikacija faza spavanja iz EEG signala

Projekt iz kolegija **Uvod u podatkovnu znanost** (FESB, Sveučilište u Splitu).

Cilj je klasificirati svaku 30-sekundnu epohu polisomnografske snimke u jednu od pet faza spavanja
(W, N1, N2, N3, REM) na temelju dva EEG kanala (Fpz-Cz, Pz-Oz) i jednog EOG kanala, te procijeniti
uspješnost modela na ispitanicima koje model nije vidio tijekom treniranja.

## Skup podataka

**Sleep-EDF Database Expanded v1.0.0**, PhysioNet: https://physionet.org/content/sleep-edfx/1.0.0/
(DOI: 10.13026/C2X676, licenca Open Data Commons Attribution v1.0).
Koristi se studija _Sleep Cassette_ (zdravi ispitanici, 25–101 godina, dvije noći po ispitaniku).

Podaci se **ne nalaze u repozitoriju**. Najbrže ih je preuzeti s AWS S3 (javno, bez prijave), iz glavne mape repozitorija:

```bash
pip install awscli
# prvih 20 ispitanika SC studije (00-19); za sve ispitanike izbaciti --exclude/--include
aws s3 sync --no-sign-request s3://physionet-open/sleep-edfx/1.0.0/sleep-cassette/ data/raw/sleep-cassette/ --exclude "*" --include "SC400*" --include "SC401*"
aws s3 cp --no-sign-request s3://physionet-open/sleep-edfx/1.0.0/SC-subjects.xls data/raw/
```

Ako lokalnih datoteka nema, notebook ih sam preuzima pomoću MNE-a (sporije).

> B. Kemp, A. H. Zwinderman, B. Tuk, H. A. C. Kamphuisen, J. J. L. Oberyé, _Analysis of a sleep-dependent
> neuronal feedback loop: the slow-wave microcontinuity of the EEG_, IEEE-BME 47(9):1185–1194, 2000.

## Struktura repozitorija

```
notebooks/
  01_definicija_problema_i_EDA.ipynb   # Faza 1
  02_predobrada_podataka.ipynb         # Faza 2
data/            # (ignorirano) sirovi i obrađeni podaci
figures/         # grafovi spremljeni iz notebooka
requirements.txt
```

## Faze projekta

- [x] 1. Definicija problema i eksploratorna analiza podataka (EDA)
- [ ] 2. Predobrada podataka
- [ ] 3. Inženjerstvo značajki
- [ ] 4. Modeliranje
- [ ] 5. Evaluacija
- [ ] 6. Interpretacija rezultata i zaključak

## Pokretanje

Virtualno okruženje (`.venv`) već postoji u korijenu repozitorija. Aktivacija (Windows):

```powershell
# PowerShell
.venv\Scripts\Activate.ps1

# ili cmd.exe
.venv\Scripts\activate.bat
```

Ako `.venv` ne postoji (npr. na novom računalu), prvo ga stvorite s `python -m venv .venv` pa aktivirajte kao gore.
Deaktivacija: `deactivate`.

```bash
pip install -r requirements.txt
cd notebooks
jupyter notebook 01_definicija_problema_i_EDA.ipynb
```

Broj ispitanika postavlja se parametrom `N_SUBJECTS` u notebooku (zadano 20; za konačne rezultate svih 78).

## Članovi grupe

- Antonija Kežić
- Petra Medvidović
