In this version of the project, we will be using the [titanic](https://www.kaggle.com/c/titanic) dataset from the Kaggle competition. But first, you need to get Kaggle's API auth key.

#### Configuring the Kaggle's API

The Kaggle's beta API key allows you to interact with Competitions and Datasets to download data, make submissions, and more via the command line.

1. Download Kaggle's beta API key

- Go to your profile, click on your picture on the top left, and next click on "Account";
- Scroll down and click in "Create New API Token", it will download your Kaggle's key (you can expire the token anytime clicking in "Expire API Token");

2. Configure API Credentials

- Now, place this file in the location `~/.kaggle/kaggle.json` (on Windows in the location `C:\Users\<Windows-username>\.kaggle\kaggle.json` you can check the exact location, sans drive, with `echo %HOMEPATH%`);
- You can define a shell environment variable `KAGGLE_CONFIG_DIR` to change this location to `$KAGGLE_CONFIG_DIR/kaggle.json` (on Windows it will be `%KAGGLE_CONFIG_DIR%\kaggle.json`)
- For your security, ensure that other users of your computer do not have read access to your credentials. On Unix-based systems you can do this with the following command:
```sh
chmod 600 ~/.kaggle/kaggle.json
```

You can also choose to export your Kaggle username and token to the environment:

```sh
export KAGGLE_USERNAME=yourkaggleusername
export KAGGLE_KEY=xxxxxxxxxxxxxx
```
Check if everything is ok typing:

```sh
$KAGGLE_USERNAME   # or $KAGGLE_KEY
```

See also [The ML Experiment Workflow](https://github.com/Schots/mlops_project/wiki/The-ML-Experiment-Workflow)