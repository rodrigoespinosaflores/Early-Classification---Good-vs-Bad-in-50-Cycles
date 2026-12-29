# Early Classification - Good vs Bad in 50 Cycles

In a factory you can't wait 4 months to know if a cell is bad.
I wanted to know in 50 cycles if a cell was going to live long or die early.

Download the 3 .mat files from https://data.matr.io/1/projects/5c48dd2bc625d700019f3204 and put them in data/:<br>
2017-05-12_batchdata_updated_struct_errorcorrect.mat<br>
2017-06-30_batchdata_updated_struct_errorcorrect.mat<br>
2018-04-12_batchdata_updated_struct_errorcorrect.mat

## What I did
I turned prediction into classification. I don't need the exact cycle life, I need to know if I should keep the cell or throw it away.

• Good = 1: Life > 1000 cycles
• Bad = 0: Life < 500 cycles
• Cells in the middle I removed. They don't help to separate.

Left 69 cells: 34 Good, 35 Bad. Balanced.
Features, only first 50 cycles:

• var_dQdV 50-10: How much the dQ/dV curve moves
• loss_50: QDischarge loss in 50 cycles
• CE: Mean Coulombic Efficiency first 50 cycles

Model: RandomForestClassifier, 100 trees. Train 51 / Test 18.

## Result
Test set, 18 cells:

• Accuracy: 0.83
• Bad: precision 0.80, recall 0.89
• Good: precision 0.88, recall 0.78

Confusion matrix:

[[8 1]<br>
 [2 7]]

 Of 9 bad cells, I caught 8. Of 9 good cells, I caught 7. With only 50 cycles.

 ## Files

| File | What it does | 
| --- | --- | 
| battery-cell-classifier.ipynb | Features 50 cycles, Random Forest, confusion matrix | 
| confusion_matrix.png | Good vs Bad, test set | 
| requirements.txt | pandas, numpy, scikit-learn, matplotlib, h5py | 

## How to run

1. Download the 3 .mat files (see Data above) and put them in `data/`
2. Install dependencies:
```bash
pip install -r requirements.txt
```
3. Run:
```bash
jupyter notebook battery-cell-classifier.ipynb
```
