# Sorav Kumar Jha

Noida, Uttar Pradesh, India

- 
- 
- 

## Summary

Student targeting computer science and cybersecurity. Wrote a research paper on machine learning for phishing URL detection and built an open-source threat intelligence backend.

## Research paper

### Phishing Website Detection Using Machine Learning

Independent research paper. Written June 2026; published on GitHub December 2026.

- Compared 7 supervised classifiers on a public 88,647-URL dataset (Vrbančič et al., 2020). Random Forest performed best: 96.85% accuracy, 95.8% recall, AUC 0.995, and 96.91% ± 0.18% in 5-fold cross-validation.
- Built a Flask web app that checks a URL instantly from 18 lexical features with no external lookups, and documented its false-positive failure on short, clean URLs.
- Authored a 21-page paper with full source code in the appendix. [Read the paper and code](https://github.com/soravjha/phishing-website-detection-ml).

## Projects

### SENTINEL: open-source threat intelligence engine

Version 0.1.0, in development

- Built a backend that collects malicious URLs from the public URLhaus feed, normalizes them (including defanged input such as hxxp://evil\[.\]com), and stores one record per indicator plus every sighting with its source and time.
- Exposed the data through a FastAPI REST API for search, lookup and statistics, backed by PostgreSQL and packaged with Docker Compose. Added unit tests and CI.
- Scoring, a dashboard and AI-assisted analysis are planned for later versions. [Read the source code](https://github.com/soravjha/SENTINEL).

## Technical skills

Languages and libraries

Python, scikit-learn, pandas, Flask, FastAPI, PostgreSQL, pytest

Tools

Git, GitHub, Docker Compose

Areas

Machine learning, cybersecurity (phishing URL detection, threat intelligence)