# Airpark AI

**Tells from an overhead photo whether a parking space is free or taken.**

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square) ![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?style=flat-square) ![Scikit-learn](https://img.shields.io/badge/Scikit--learn-F7931E?style=flat-square) ![XGBoost](https://img.shields.io/badge/XGBoost-EB5E28?style=flat-square) ![Streamlit](https://img.shields.io/badge/Streamlit-FF4B4B?style=flat-square)

## How it works

<p align="center"><img src="docs/diagrams/how-it-works.png" alt="How it works: Photo of one parking space, Measure edges, texture and colour, Compare 5 models, Tune the best, Free or taken" width="784"></p>

A parked car has sharper edges and more texture than empty asphalt. The project measures that directly, so it needs no GPU.

| Models compared | Features | Dashboard |
|---|---|---|
| Logistic Regression, SVM, Random Forest, XGBoost, LightGBM | HOG, LBP, GLCM, colour | Streamlit |

## Status

> ⚠️ The saved results and charts come from **800 synthetic samples**, so their perfect scores only show that the pipeline runs. Accuracy on real photos has **not been measured yet**. To measure it, download [PKLot](https://web.inf.ufpr.br/vri/databases/parking-lot-database/) into `pklot_data/PKLot/` and run the notebook again.

## Run it

```bash
pip install -r requirements.txt
jupyter notebook SmartDroneParkingSystem.ipynb    # the full pipeline
streamlit run app.py                              # the dashboard
```
