# Statistical Analysis with Python

University laboratory projects from a Statistics course in Telecommunications Engineering at Universitat Pompeu Fabra (UPF).

The notebooks explore statistical inference and regression modelling using Python, combining mathematical implementations, numerical experiments and data visualizations.

## Projects

| Project | Topics |
| --- | --- |
| [Lab 1 — Statistical inference](lab-01-statistical-inference/statistical-inference.ipynb) | Normal sampling, histograms, sample mean and standard deviation, Gaussian density, confidence intervals, empirical coverage and one-sided hypothesis tests |
| [Lab 2 — Multiple linear regression](lab-02-linear-regression/multiple-linear-regression.ipynb) | Data preparation, ordinary least squares, regression planes, comparison with scikit-learn, coefficient of determination, F-tests and individual coefficient t-tests |

### Lab 1 — Statistical inference

The notebook generates repeated samples from a normal distribution and implements descriptive statistics and confidence intervals. It uses simulations to investigate confidence-interval coverage and applies one-sided Z-tests for the population mean.

### Lab 2 — Multiple linear regression

This project examines the relationship between class attendance, travel time and GPA using a sample of 300 observations. It implements ordinary least squares with NumPy matrix operations, compares the fitted coefficients with scikit-learn, and visualizes the regression model in two and three dimensions.

The saved results show a low coefficient of determination (R² ≈ 0.046). The overall F-test is statistically significant, and attendance has a statistically significant association with GPA at the 5% level, while travel time does not. These results do not establish causality or strong predictive performance.

#### Dataset

The file `dataset_definitivo.csv` in the Lab 2 folder contains 1,794 records and four columns: `Student_ID`, `Attendance_Rate`, `Travel_Time_Minutes` and `GPA`. The notebook uses the last three columns and draws a random sample of 300 records. The dataset was supplied separately from the original notebooks. Its original source, redistribution permissions and synthetic/real-data status have not been independently verified.

## Technologies

- Python
- Jupyter Notebook / Google Colab
- NumPy
- SciPy
- pandas
- Matplotlib
- scikit-learn

## Viewing and running

The original notebooks include saved outputs and visualizations, which can be viewed without rerunning the analyses. Python packages used in the notebooks can be installed with:

```bash
pip install numpy scipy pandas matplotlib scikit-learn jupyter
```

Lab 1 uses generated data. Lab 2 was created in Google Colab and still refers to its original Google Drive CSV path and `/content/dataset.npy`. To rerun it in its original environment, the supplied CSV needs to be placed at the expected Drive path, or the paths need to be adapted in a working copy. A course-provided example cell intentionally raises a NameError when its placeholder path is undefined; skip it when running the analysis. Because the notebook shuffles the dataset without fixing the random seed, reruns may produce different results.

## Academic context

These are university coursework notebooks, including collaborative work and course-provided instructions or starter cells. The original notebook content and saved outputs have been preserved unchanged. The notebooks have not been rerun or comprehensively validated for this portfolio.
