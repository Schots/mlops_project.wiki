## The ML Experiment Workflow

In this version of the project, we will be using the [Titanic](https://www.kaggle.com/c/titanic) dataset from the Kaggle competition. But first, you need to get Kaggle's beta API auth key.

#### Prerequisites - Kaggle's beta API

The Kaggle's beta API key allows you to interact with Competitions and Datasets to download data, make submissions, and more via the command line.

1. Download Kaggle's beta API key

- Go to your profile, and click on your picture on top left, and next click in "Account";
- Scroll down and click in "Create New API Token", it will download your Kaggle's key (you can expire the token anytime clickin in "Expire API Token");

2. Configure API Credentials

- Now, place this file in the location `~/.kaggle/kaggle.json` (on Windows in the location `C:\Users\<Windows-username>\.kaggle\kaggle.json` you can check the exact location, sans drive, with `echo %HOMEPATH%`);
- You can define a shell environment variable `KAGGLE_CONFIG_DIR` to change this location to `$KAGGLE_CONFIG_DIR/kaggle.json` (on Windows it will be `%KAGGLE_CONFIG_DIR%\kaggle.json`)
- For your security, ensure that other users of your computer do not have read access to your credentials. On Unix-based systems you can do this with the following command:
```sh
chmod 600 ~/.kaggle/kaggle.json
```
- You can also choose to export your Kaggle username and token to the environment:
```sh
export KAGGLE_USERNAME=yourkaggleusername
export KAGGLE_KEY=xxxxxxxxxxxxxx
```

1. Download Kaggle's beta API key

#### Downloading Data

In this version of the project, we will be using the [Titanic](https://www.kaggle.com/c/titanic) dataset from the Kaggle competition. After getting the auth key, you can the script that is already integrated into the project model, and will download the dataset when you prompt the command:

```sh
make get_data
```
after this, the folders `data/raw` will be created on the root of the project, with the data inside it.

```
    ├── data
    |   └── raw 
    |       ├── train.csv
    |       └── test.csv
```

Now we have data in the project, but you may think "Ok, what's the next step?"

It's time for some Data Analysis, and the `notebooks` folder is there for that purpose!
Create a new notebook, import the raw data, then explore, understand, plot beautiful charts and get some insights!


```
    ├── notebooks
    |   └── 0-eda.ipynb 
    | 
```
 -Ok! I can also create a notebook to clean and transform data right? 

NO, you don't, you are an MLOps DS now!

All the code that you need for cleaning, process, and feature creation will be inside the `src` directory. Use that knowledge you get from DA to start building the data transforming pipeline!

Put the code to clean, validate, and fill missing in the src/data/make_dataset.py. Don't worry about how data will be transformed, just keep in mind that an automated tool will be in charge of getting data from the correct folder and applying the pipeline inside the script.

```
    ├── src
    |   ├── data
    |   |   └── make_dataset.py
    |   └── process
    |       └── build_features.py
```

Repeat the same process to feature creation, edit the `src/data/build_features.py` with the pipeline to create new features to the dataset. 

........CONTINUAR

 An automated tool will use the data inside the `data/raw` as a parameter to the make_dataset.py, and send the output to the folder (that will be created) `data/processed`.


