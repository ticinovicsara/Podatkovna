# Automatska klasifikacija faza spavanja iz EEG signala

Projekt iz kolegija **Uvod u podatkovnu znanost** (FESB, Sveučilište u Splitu).

Cilj je klasificirati svaku 30-sekundnu epohu polisomnografske snimke u jednu od pet faza spavanja
(W, N1, N2, N3, REM) na temelju dva EEG kanala (Fpz-Cz, Pz-Oz) i jednog EOG kanala, te procijeniti
uspješnost modela na ispitanicima koje model nije vidio tijekom treniranja.

## Skup podataka

**Sleep-EDF Database Expanded v1.0.0**, PhysioNet: https://physionet.org/content/sleep-edfx/1.0.0/
(DOI: 10.13026/C2X676, licenca Open Data Commons Attribution v1.0).
Koristi se studija _Sleep Cassette_ (zdravi ispitanici, 25–101 godina, dvije noći po ispitaniku).

Podaci se **ne nalaze u repozitoriju**. Najbrže ih je preuzeti s AWS S3 (javno, bez prijave), iz glavne mape repozitorija — **ovo preuzima cijeli skup (svih 78 ispitanika, 306 datoteka, ~7 GB)**, što i treba za konačne rezultate (`N_SUBJECTS = 78`):

```bash
pip install awscli
aws s3 sync --no-sign-request s3://physionet-open/sleep-edfx/1.0.0/sleep-cassette/ data/raw/sleep-cassette/
aws s3 cp --no-sign-request s3://physionet-open/sleep-edfx/1.0.0/SC-subjects.xls data/raw/
```

`aws s3 sync` je idempotentan — ako prekine (mrežna greška), samo ponovno pokrenite istu naredbu, nastavit će gdje je stala.

Za brzi test s malo ispitanika (ne za konačne rezultate), dodajte filter na prvu naredbu, npr. samo ispitanik 00 i 01:

```bash
aws s3 sync --no-sign-request s3://physionet-open/sleep-edfx/1.0.0/sleep-cassette/ data/raw/sleep-cassette/ --exclude "*" --include "SC400*" --include "SC401*"
```

Ako lokalnih datoteka nema, notebook ih sam preuzima pomoću MNE-a (sporije, datoteku po datoteku).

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
- [x] 2. Predobrada podataka
- [x] 3. Inženjerstvo značajki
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

Broj ispitanika postavlja se parametrom `N_SUBJECTS` u notebooku (zadano 78 = svi; za brzi test smanjite).

## Rješavanje čestih problema

**`python`/`py` nije pronađena, ili otvara Microsoft Store (Windows):**
Windows ima svoju lažnu prečicu koja presreće `python` naredbu. `Win` → _Manage App Execution Aliases_ →
isključite `python.exe`/`python3.exe` pod "App Installer". Ako i dalje ne radi, Python vjerojatno
nije dodan u PATH pri instalaciji — ručno dodajte mapu instalacije (i njenu `Scripts\` podmapu) u
System Properties → Environment Variables → `Path`, pa **potpuno zatvorite i ponovno otvorite**
VS Code/terminal (ne samo novi tab — program nasljeđuje PATH samo pri pokretanju).

**VS Code: `pip install` prošao, ali notebook javlja `ModuleNotFoundError`:**
Terminal i Jupyter kernel koriste različite Python instalacije. U notebooku provjerite koji kernel
stvarno koristite i instalirajte direktno u njega:

```python
import sys
print(sys.executable)          # koja instalacija
!{sys.executable} -m pip install -r ../requirements.txt
```

Zatim restartajte kernel. Čišće rješenje: u VS Code-u "Select Kernel" → odaberite baš
`.venv\Scripts\python.exe` ovog projekta, ne globalni Python.

**`git pull`/`git status` javlja `fatal: not a git repository`:**
Terminal nije pozicioniran u mapu projekta (`cd "...\Podatkovna"` prvo), ili je repozitorij preuzet
kao ZIP ("Download ZIP" na GitHubu) umjesto `git clone` — ZIP nema `.git` mapu. U tom slučaju
izbrišite ZIP mapu i napravite `git clone <link-repozitorija>` umjesto nje.

**`GroupShuffleSplit`/`ValueError: ... resulting train set will be empty` u Fazi 2:**
`faza1_epohe.parquet` ima premalo ispitanika (npr. generiran dok dataset još nije bio potpuno
preuzet, ili s malim `N_SUBJECTS` za test). Postavite `N_SUBJECTS = 78` u Fazi 1, pokrenite je cijelu
(Run All) da ponovno generira tu datoteku, pa tek onda ponovno pokrenite Fazu 2.

## Članovi grupe

- Antonija Kežić
- Petra Medvidović
