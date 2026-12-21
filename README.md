# Abdellah Idfath — Portfolio

Personal portfolio website for **Abdellah Idfath**, a Full-Stack / AI developer based in Youssoufia, Morocco.

**Live site:** https://abd0id.github.io/

## What's on the site

The single-page site (in French, with an EN toggle and a light/dark theme toggle) contains:

- **About** — background in AI development at YouCode, with a web and backend foundation
- **Projects** — three featured projects, each with an illustrative animated pipeline walkthrough:
  - **NeuroVision AI** — deep-learning classification of brain MRI scans into four categories, with Grad-CAM explanations (Python, TensorFlow, Keras, Streamlit)
  - **DataStore360** — retail sales data pipeline orchestrated with Apache Airflow, cleaning and transforming data with Pandas and loading it into PostgreSQL staging and core schemas
  - **EduPredict** — regression model predicting student exam results from study habits and performance (Python, Pandas, NumPy, scikit-learn)
- **Skills** — AI/ML, data, development, and tooling
- **Experience & education** — TECGROUP internship (05–07/2026), YouCode training (2025–present), and languages
- **Contact** — email, phone, GitHub, and LinkedIn

## Repository structure

```
.
├── index.html            # The whole site: markup, inline CSS, and inline JavaScript
└── Abdellah_Idfath.jpeg  # Profile photo used on the page
```

There is no build step and no framework: the page is plain HTML, CSS, and JavaScript, with fonts loaded from Google Fonts.

## Run locally

Open `index.html` directly in a browser, or serve the folder with any static file server, for example:

```bash
python3 -m http.server 8000
```

Then visit http://localhost:8000/.

## Deployment

The site is deployed with **GitHub Pages** from this repository (`Abd0id/Abd0id.github.io`), so pushing changes to `index.html` updates https://abd0id.github.io/.
