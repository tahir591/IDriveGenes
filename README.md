# IDriverGene

**IDriverGene: Cancer Driver Gene Prediction Using Machine Learning**

IDriverGene classifies human genes as **cancer driver genes** or **non-driver genes** from their mRNA nucleotide sequences. Each sequence is turned into a fixed-length numeric feature vector based on its composition, the positions of its nucleotides, and statistical moments. Three classifiers are trained and compared on these vectors: Random Forest (RF), Support Vector Machine (SVM) and Artificial Neural Network (ANN).

## Dataset

| Class | Source file | Sequences | Label in `FVs.csv` |
|---|---|---|---|
| Cancer driver genes (positive) | `sequence positives.fasta` | 768 (763 in the feature set) | `1` |
| Non-driver genes (negative) | `Negative-Fasta.txt` | 1,743 | `0` |

Sequences are human RefSeq mRNA transcripts (`NM_…` accessions) in FASTA format. `postive.txt` and `negative.txt` hold the same sequences as plain strings with one sequence per line, which is the input format of the feature-extraction notebook.

## Feature extraction

The notebook `FeaturesVector/FVs.ipynb` converts each sequence (alphabet `A, C, G, T`) into a **522-dimensional feature vector**. It combines:

- **Frequency vectors** for mono-, di- and tri-nucleotides (4 + 16 + 64 k-mers)
- **Accumulative Absolute Position Incidence Vectors (AAPIV)** for 1-, 2- and 3-mers
- **Position Relative Incidence Matrices (PRIM)** for 1-, 2- and 3-mers
- **Statistical moments** of the 2D sequence matrix and the PRIM matrices: raw, central and Hahn moments

The output is `FVs.csv`, with 2,506 rows. Each row holds 522 features followed by the class label.

## Classification

`cancer_driver_genes.py` was exported from a Google Colab notebook. For each of the three classifiers it runs the following steps:

1. Standardizes the features (`StandardScaler`) and reduces them with PCA (521 components)
2. Trains the classifier:
   - **RF**: `RandomForestClassifier`
   - **SVM**: `SVC` with an RBF kernel and class weights `{0:1, 1:2}`
   - **ANN**: `MLPClassifier` with the Adam solver
3. Evaluates it with:
   - **Self-consistency** (training and testing on the full dataset)
   - **10-fold stratified cross-validation**
   - **5-fold stratified cross-validation**
   - **Independent test** (70/30 train/test split)
   - **Jackknife-style test** (unshuffled `KFold` in the code)
4. Plots ROC curves, reports AUC, and writes per-fold confusion matrices and accuracy to the `result*.csv` files

### Results (accuracy, from the saved result files)

| Classifier | 10-fold CV | 5-fold CV | Jackknife-style |
|---|---|---|---|
| Random Forest | 92.22% | 82.40% | 91.31% |
| SVM | 69.23% | 69.23% | 69.25% |
| ANN | 88.47% | 88.47% | 88.48% |

The Random Forest self-consistency accuracy is 95.81%. Random Forest performs best overall.

## Repository structure

```
Classifier Code/
├── cancer_driver_genes.py          # RF / SVM / ANN training and evaluation
├── FVs.csv                         # Feature vectors (input to the classifier)
├── sequence positives.fasta        # Driver gene sequences
├── Negative-Fasta.txt              # Non-driver gene sequences
├── result{RF,SVM,ANN}*.csv         # Saved evaluation results
├── Data/                           # Copies of the datasets
└── FeaturesVector/
    ├── FVs.ipynb                   # Feature extraction notebook
    ├── postive.txt / negative.txt  # Sequences, one per line
    └── *.fasta / *.txt             # Copies of the FASTA datasets
```

## Requirements

- Python 3
- `numpy`, `scikit-learn`, `matplotlib`
- Jupyter, to run the feature-extraction notebook

```bash
pip install numpy scikit-learn matplotlib jupyter
```

## Usage

1. **Feature extraction** (optional, because `FVs.csv` is already provided): run `FeaturesVector/FVs.ipynb` to generate feature vectors from the sequence files.
2. **Classification**:
   ```bash
   cd "Classifier Code"
   python cancer_driver_genes.py
   ```
   The script reads `./FVs.csv` and writes the `result*.csv` files to the current directory.
