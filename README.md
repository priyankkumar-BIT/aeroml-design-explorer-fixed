# AeroML Design Explorer — Netlify + GitHub

A static, browser-only aerodynamic prediction application. No local Python installation, Python server, Streamlit, or build step is required to run the deployed site.

## Files

- `index.html` — complete webpage, UI, browser-side inference and interactive 3D plot.
- `models.json` — per-output RBF-SVR model parameters exported for JavaScript inference.
- `source_data.csv` — data table parsed from the second header row of the supplied workbook; `INF` text values are preserved.
- `Book2.xlsx` — original workbook copied byte-for-byte for reference/download.
- `netlify.toml` — static Netlify configuration.

## Deploy without installing software

1. Create a GitHub account/repository in the browser. Create a new **public** repository if the deployed website should be publicly accessible. (If you choose a private repo, check the Netlify plan and repository permissions available to your account.)
2. Upload all files in this folder to the repository root: `index.html`, `models.json`, `source_data.csv`, `Book2.xlsx`, `netlify.toml`, and this README.
3. Open https://app.netlify.com/ and sign in.
4. Choose **Add new project** → **Import an existing project** → **GitHub**.
5. Authorise GitHub, select the repository and branch (normally `main`).
6. Set **Build command** to blank / no build command, and **Publish directory** to `.` (repository root). The included `netlify.toml` already sets these values.
7. Select **Deploy**. Netlify will provide a public URL. Subsequent commits to the linked branch trigger new deployments.

## Model details and limitations

- Seven inputs: Mach, alpha, delta, roll, canard span, fin span, and C-F hinge distance.
- Ten outputs: Cx, Cy, Cz, Cmx, Cmy, Cmz, CL, CD, L/D and x_cp.
- Each output has an independent RBF Support Vector Regression model.
- Holdout metrics use an 80:20 random split with random_state 42. Models are refit on all finite records for inference.
- The 128 non-finite `x_cp` records are retained in the original workbook/CSV but excluded from the x_cp model fit only. All 820 finite values in the other output columns are included, including extreme values.
- No moment axis/sign convention is assumed. Cmx/Cmy/Cmz retain the machine-readable column names from the workbook.
- The 3D geometry is a conceptual approximation based on the supplied drawing: 1000 mm nominal body length, 50 mm nominal diameter, hemispherical nose, four canards and four cruciform fins. Canard station/chord and fin chord are assumptions, not fully dimensioned source geometry.
- Model performance is weak for some outputs (notably Cz and x_cp); do not use these estimates as validated design or flight data. Interpolation is most defensible within the sampled input domain.

## Third-party browser library

The page loads Plotly.js from its public CDN. A network connection is needed when opening the webpage.
