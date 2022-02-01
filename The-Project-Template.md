As you can see, these project has some directories and files, for organization purposes, this project is based on [coockiecuter template](https://github.com/cookiecutter/cookiecutter).

Below is a description of every folder, and some files.

### Project Organization


    ├── LICENSE
    ├── **Makefile**                     <- Makefile with commands like `make data` or `make train`
    ├── README.md                    <- The top-level README for developers using this project.
    │    
    ├── requirements-dev.in          <- The file where you should put the development dependencies like Black, Pytest, etc.
    ├── requirements.in              <- The file where you should put the modules and scripts dependencies.
    │
    ├── data
    │   ├── external                 <- Data from third-party sources.
    │   ├── interim                  <- Intermediate data that has been transformed.
    │   ├── processed                <- The final, canonical data sets for modeling.
    │   └── raw                      <- The original, immutable data dump.
    │
    ├── docs                         <- A default Sphinx project; see sphinx-doc.org for details
    │
    ├── models                       <- Trained and serialized models, model predictions, or model summaries
    │
    ├── notebooks                    <- Jupyter notebooks. The naming convention is a number (for ordering),
    │                                   the creator's initials, and a short `-` delimited description, e.g.
    │                                   `1.0-jqp-initial-data-exploration`.
    │
    ├── references                   <- Data dictionaries, manuals, and all other explanatory materials.
    │
    ├── reports                      <- Generated analysis as HTML, PDF, LaTeX, etc.
    │   └── figures                  <- Generated graphics and figures to be used in reporting
    │
    ├── requirements.txt             <- The requirements file for reproducing the analysis environment, e.g.
    │                                   generated with `pip freeze > requirements.txt`
    │
    ├── setup.py                     <- makes project pip installable (pip install -e .) so src can be imported
    ├── src                          <- Source code for use in this project.
    │   ├── __init__.py              <- Makes src a Python module
    │   │
    │   ├── data                     <- Scripts to download or generate data
    │   │   └── make_dataset.py
    │   │
    │   ├── features                 <- Scripts to turn raw data into features for modeling
    │   │   └── build_features.py
    │   │
    │   ├── models                   <- Scripts to train models and then use trained models to make
    │   │   │                           predictions
    │   │   ├── predict_model.py
    │   │   └── train_model.py
    │   │
    │   └── visualization            <- Scripts to create exploratory and results-oriented visualizations
    │       └── visualize.py
    │
    ├── **configs**.ini                  <- is a configuration file used by ConfigParser, to provide paths and
    │                                   information about the package
    │
    ├── setup.py                     <- pip will use setup.py to install your module.
    │
    └── **tox**.ini                      <- tox file with settings for running tox; see tox.readthedocs.io




see also the [ML experiment workflow](https://github.com/Schots/mlops_project/wiki/The-ML-Experiment-Workflow)