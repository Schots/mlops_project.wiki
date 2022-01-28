In this project version, we will be using the [Titanic](https://www.kaggle.com/c/titanic) dataset from the Kaggle competition. A script is already integrate to the project model, and will download the dataset when you prompt the command:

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

NO, you don't, you are a MLOps DS now!

All the code that you need for cleaning, process and feature creation will be inside the `src` directory. Use that knowledge you get from DA to start building the data transforming pipeline!

Put the code to clean, validate, and fill missing in the `src/data/make_dataset.py`. Don't worry about how data will be transformed, just keep in mind that an automated tool will be in charge that gets data from the correct folder and apply the pipeline inside the script.

```
    ├── src
    |   ├── data
    |   |   └── make_dataset.py
    |   └── process
    |       └── build_features.py
```

Repeate the same process to feature creation, edit the `src/data/build_features.py` with the pipeline to create new features to the dataset. 

........continuar
 An automated tool will use the data inside the `data/raw` as parameter to the make_dataset.py, and send the output the the folder (that will be created) `data/processed`.









Now its time to build some features. Still from the data analysis, you had discovered that two variables are highly correlated, and you decide to discard one of them, also discovered that you should normalize a variable to get better relationship with the target. 
You then build a pipeline inside the `src/features/build_features.py`

