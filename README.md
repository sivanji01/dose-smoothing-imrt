# Radiotherapy Dose Modeling: Smoothing and Beamlet Optimization

**An independent Python learning project by Alluri Sivanji**

This repository demonstrates two numerical workflows using reproducible synthetic data:

1. **Dose smoothing:** construct a sparse symmetric positive definite system, solve it with a direct sparse solver and Conjugate Gradient (CG), then compare ordinary CG with Jacobi-preconditioned CG.
2. **Beamlet optimization:** create a small synthetic dose-influence matrix and minimize a penalty-based objective with BFGS.

## What the notebook covers

- A 2D synthetic prescribed-dose pattern.
- A sparse 2D graph Laplacian and a regularized linear system `H x = b`.
- Sparse direct solution with `scipy.sparse.linalg.spsolve`.
- Iterative solution with `scipy.sparse.linalg.cg`.
- Residual-history plots and RMSE comparison.
- Jacobi preconditioning using the inverse diagonal of the system matrix.
- A synthetic 12-voxel, 8-beamlet dose-influence model.
- An objective function for target-dose error, OAR overdose, negative beamlet intensities, and regularization.
- An analytical gradient, finite-difference gradient check, and BFGS optimization.
- Optimized dose and beamlet-intensity plots.

## Project structure

```text
radiotherapy-dose-modeling/
├── dose_smoothing_imrt.ipynb
├── README.md
├── requirements.txt
└── .gitignore
```

All arrays and matrices are generated inside the notebook. No separate dataset is required.

## Run the project

1. Download or clone this repository.
2. (Recommended) Create and activate a virtual environment.
3. Install dependencies:

   ```bash
   python -m pip install -r requirements.txt
   ```

4. Start Jupyter:

   ```bash
   jupyter notebook
   ```

5. Open `dose_smoothing_imrt.ipynb` and choose **Run All**.

## Dependencies

- Python 3.10 or later
- NumPy
- SciPy
- Matplotlib
- Jupyter Notebook

## Important note

This is an educational mathematical simulation using synthetic values only. It does not use patient data and must not be used to plan, prescribe, or deliver radiation treatment.
