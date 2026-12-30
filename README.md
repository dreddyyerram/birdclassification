# Bird Audio Classification

Identifies a bird species from its song. Each recording is turned into MFCC features (a compact description of how the sound's energy is spread across frequencies), and machine learning models are trained on those features.

![Spectrograms and MFCC features of a Common Cuckoo, a Tawny Owl and a Redwing](docs/images/spectrogram_mfcc.png)

*Three recordings from `wavfiles/`. Top: the sound itself. Bottom: coefficients 1–12 of the 13 MFCC features the models learn from. The cuckoo's two-note call and the owl's long hoot leave clearly different patterns.*

## Dataset

| | |
|---|---|
| Recordings | 264 FLAC files in `songs/` |
| Bird species | 88 |
| Countries | 18 (most from the United Kingdom, Sweden and Germany) |
| Trimmed clips | 132 WAV files in `wavfiles/` |
| Feature rows | 8,680 rows × 13 MFCC features in `extractedfeatures.csv` |

`birdsong_metadata.csv` holds the details of every recording: file id, genus, species, English name, recordist, country, latitude, longitude, type and license. Audio files are named `xc<file_id>`, which links each one to its row in the metadata.

## How it works

1. **Prepare the audio.** Convert the FLAC files to WAV, then trim each one to the part where the bird is heard without much noise.
2. **Extract features.** `featureextraction.py` resamples each clip to 8 kHz, computes 13 MFCC features for every short frame, and labels each frame with the species from the metadata. One clip therefore gives many rows of training data.
3. **Explore the features.** Box plots, correlations and feature importance show which coefficients separate the species.
4. **Train the classifiers.** Random Forest, SVM and K-Nearest Neighbors in Python, and Random Forest, SVM and XGBoost in R.

## What the features show

**Feature importance.** The first four coefficients (X0 to X3) carry the most information in the XGBoost model.

![XGBoost feature importance](boxplots%20on%20variables/feature%20importance.png)

**Correlation.** No two features are strongly correlated, so each adds information of its own.

![Correlation between MFCC features](boxplots%20on%20variables/significanceplot.png)

**Spread by species.** Each box is one species. The first coefficient (X0) varies widely between birds.

![Box plot of the first MFCC coefficient by species](boxplots%20on%20variables/x0.png)

Plots for all 13 features are in [`boxplots on variables/`](boxplots%20on%20variables).

## Repository

| Path | Contents |
|---|---|
| `birdaudioclassification.ipynb` | Exploration, scaling and the Python models |
| `featureextraction.py` | WAV files to MFCC feature table |
| `randomforest.R`, `svm.R`, `xgboost.R` | The R models and plots |
| `extractedfeatures.csv` | The extracted feature table |
| `ex.csv` | The same table with numeric labels, used for XGBoost |

The scripts contain absolute paths from the original machine, so update those before running them.

## Built with

Python, librosa, scikit-learn, pandas, seaborn, R, XGBoost

## Audio credits

Each recording's recordist and Creative Commons license are listed in `birdsong_metadata.csv`. The figure at the top uses recordings by David Farrow (xc37447), Patrik berg (xc64728) and Niels Krabbe (xc25119), all [CC BY-NC-SA 3.0](http://creativecommons.org/licenses/by-nc-sa/3.0/).
