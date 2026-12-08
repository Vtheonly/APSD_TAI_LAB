# APDS — confirmed homework projects

This branch contains the two projects explicitly labeled Homework in the supplied Tutorial 03 and Tutorial 05 PDFs. Other coursework remains on the existing branches.

| Handout | Assignment | Notebook |
| --- | --- | --- |
| APDS TP3, pages 3–4 | Project 2 — Student simulation | [main.ipynb](APDS/03_Student_Simulation_Analytics/main.ipynb) |
| APDS TP5 | Project 02 — Titanic preprocessing and modeling | [Titanic notebook](APDS/08_Data_Preprocessing_and_Modeling/notebooks/02_titanic_end_to_end_pipeline.ipynb) |

Install dependencies with `python -m pip install -r requirements.txt`, then open either notebook and Run All. Both use local files and can run without downloading datasets.

Student: Python standard library for generation and analysis, plus optional Matplotlib graph. Titanic: Pandas, Seaborn and scikit-learn. Extra plots and experiments are identified as supporting explanations rather than additional handout requirements.

For headless notebook validation:
```bash
jupyter nbconvert --to notebook --execute --output /tmp/student-checked.ipynb APDS/03_Student_Simulation_Analytics/main.ipynb
jupyter nbconvert --to notebook --execute --ExecutePreprocessor.timeout=300 --output /tmp/titanic-checked.ipynb APDS/08_Data_Preprocessing_and_Modeling/notebooks/02_titanic_end_to_end_pipeline.ipynb
```
