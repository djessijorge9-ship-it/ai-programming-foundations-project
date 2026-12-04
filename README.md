# AI Programming Foundations Project

This project builds a reproducible exploratory workflow for white Vinho Verde wine. The notebook checks the data, summarises alcohol and volatile acidity at each sensory quality score, and measures how removing exact row repeats would affect the summaries.

Project source, branches and commit history. [Public GitHub repository](https://github.com/djessijorge9-ship-it/ai-programming-foundations-project)

## Dataset

Use `winequality-white.csv` beside the notebook. The included CSV is the original white-wine file from *Wine Quality* by Cortez, Cerdeira, Almeida, Matos and Reis (2009), licensed under CC BY 4.0. [Wine Quality dataset and licence](https://doi.org/10.24432/C56S3T)

## Run

From the project folder, activate a fresh Python 3.10 environment, then install the pinned dependencies and launch Jupyter.

```bash
python -m pip install -r requirements.txt
python -m notebook data_workflow.ipynb
```

In the notebook, select **Kernel → Restart Kernel and Run All Cells**. The tables and figures display in the notebook.
