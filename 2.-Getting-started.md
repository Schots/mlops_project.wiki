Follow the steps below to be able to contribute to this project by creating scripts, packages, doing changes, and more. 

## Setting up the Git tool and your GitHub account 

This session is a guide for those who are not familiarized with Git & Github.com. If you are already familiar with these tools you can skip to the next session

**1. Download git**

    Git is a version control tool, allowing many people can change files simultaneously, without the risk of lost changes or overwriting it.

    https://git-scm.com/downloads

**2. Login or Create your github.com account**

    https://github.com/

**3. Create your access token**

    The support for password authentication was removed, you need to use a personal access token to manage your repositories via terminal.

    [creating-a-personal-access-token-tutorial](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

## Setting up a working copy of this project

If you already have Git downloaded on your computer and a GitHub account but this is the first time you contribute to a project, follow the steps below:

**1. Fork this repository**
    
    Go to the project repository.

    https://github.com/Schots/mlops_project 
    
    and fork by clicking on the upper-left button.
    
    <img width=350px src=https://github.com/Schots/mlops_project/blob/main/img/fork_button.png>

    This will make a [independent](https://docs.github.com/en/get-started/quickstart/fork-a-repo) copy of this repository in your GitHub, allowing you to make changes without affecting this repo, except via _**Pull Requests**_.

**2. Clone the forked repository**

    After forking, your copy will be listed on your repositories list.

    <img width=700px src=https://github.com/Schots/mlops_project/blob/main/img/repositories.png >

    open the repository

    <img width=700px src=https://github.com/Schots/mlops_project/blob/main/img/clone.png>
    
    copy the link provided by clicking on the button _Code_
    
    Open a bash terminal (if you are using Windows, make sure of using the git bash), navigate to the desired folder, and clone the forked repository to your machine:

    ```sh
    git clone https://github.com/<username>/mlops_project.git
    ```

**3. Create your branch**

    Create your branch open a terminal inside the repository forked and type:
    
    ```sh
    git checkout -b my_branch
    ```

    then push your branch to your forked repository:

    ```sh
    git push --set-upstream origin my_branch
    ```

**4. Set up the environment**

    Create a python environment, using venv or any tool you desire. ***With the environment activated***, install the dependencies running:

    ```sh
    make requirements
    ```

    This is a very important step, that will check the python version installed, install the requirements, and [pre-commit](https://pre-commit.com/)


**5. Make your contributions!** 

    Now you can start contributing to this project! Usually, it is easier to start contributing with the project’s documentation, Wiki or fixing a bug that you found or that it's in the project’s issue tracker. 

If you feel intimidated to contribute, check [the opensource guide on how to contribute]( https://opensource.guide/how-to-contribute/). 

When you feel ready, check these pages to learn more about the [project's struture](https://github.com/Schots/mlops_project/wiki/The-Project-Template) and to [how to contribute] to the MLops Project!  




 *******



This is a very important step, that will check the python version installed, install the requirements, and [pre-commit](https://pre-commit.com/)



 


Creating a Pull Request
    
    a) Make your contributions! 
    
    :warning: Before committing and pushing, **don't forget** of add the new **dependencies** to the right files. 

    :no_entry_sign: <span style="color:red">**In this project the requirements.txt and requirements-dev-in.txt will be generated, please don´t edit them.**</span>

    The project dependencies should be put into <span style="color:yellow">requirements.in</span> and <span style="color:yellow">requirements-dev.in</span> files (not the same dependency in both).
    
    - <span style="color:yellow">requirements.in</span> - you should put **scripts** and **modules** dependencies here.
    - <span style="color:yellow">requirements-dev.in</span> - you should put **development dependencies** like black, pylint and pytest here.

    <br>

    b) Committing your changes!
    
    This project uses [pre-commit](https://pre-commit.com/) which is a tool to of [Git hooks](https://git-scm.com/book/en/v2/Customizing-Git-Git-Hooks) scripting. As the name suggests, pre-commit will perform a series of scripting execution before committing the changes, **if all the hooks pass**, then the code will be committed.

    You can see these hooks configured in the root of the project inside a file _.pre-commit-config.yaml_. They're tasks like verifying trailing spaces in the files, verifying the code style and code errors.

    You can also run pre-commit manually using:

    ```sh
    pre-commit run --all-files
    ```

    b) Push to sync your local repository with your remote repository. 
    
    Now, you'll be able to create a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).








************************************************


If you already forked, cloned, and installed the requirements you can try this example:

The objective is to create your Branch and Pull Request, with a simple script as you will do when have been contributing to this project.

Before starting your new contributions don't forget to get the last version of this repository.

First, you need to add this repository as a remote:
    
    ```sh
    git remote add upstream https://github.com/Schots/mlops_project.git
    ```

Type `git remote -V` on the terminal, you will see the URLs from the origin (which is your fork), and the upstream (which is this).

Now you can get the latest version of this repo by typing:

    ```sh
    git pull upstream <branch>
    ```
So, let's go!

1.  Create a branch called new_branch
    
    If you want to help to create new functionalities or change anything inside this project, you will do the changes on your branch and at the end of the process request your changes to be merged into main.

    ```sh
    git checkout -b new_branch          # swith to the new_branch
    ```

2.  Create a Python script.py
    
    This script simulates how to start the process, first, you will create some code, like a script to clean data, or perform transformations.

    ```sh
    sudo nano script.py                 # to save type 'CRTL+X -> Yes or y -> Enter'
    ```

3.  Write the following program.
 
    Ignore the subject of this script, is just for teaching purposes.

    _script.py_ :

    ```Python
    from passlib.context import CryptContext

    pwd_context = CryptContext(schemes=["bcrypt"], deprecated="auto")

    hashed_password = pwd_context.hash("my_password")

    print(hashed_password)

    ```
    
4.  Make the script readable, writable, and executable by giving permissions.

    This step is just in case you're following this tutorial in the terminal, and to avoid problems. (Git hooks will try to read and edit this file, you don't grand the permissions, may your get some errors).

    ```sh
    sudo chmod +777 script.py           # add permission to the file
    ```

5.  Put dependencies on the right files. 

    As the script needs on ***passlib*** library, edit the _requirements. in_ file and include this dependency.

    _requirements.in_ :

    ```
    passlib
    ```
    
6.  Reinstall all dependencies of the project, which will also install the new dependencies that you have included in the requirements files.

    ```sh
    make requirements
    ```

7.  Test your script

    ```sh
    python3 script.py
    ```

    If everything works fine you will see something like this output, a hashed password

    ```sh
    $2b$12$B.Xs4nChoe87oXAFM.QHNe7UkSWBWHh0ZuShzs/weKzKPoMKB.cbi
    ```

8.  Now commit your changes.
    
    The pre-commit will be triggered and your code quality will be tested.

    If necessary the pre-commit will perform formatting in your code and you will need to add o these modifications before trying to commit again
    
    ```sh
    git add script.py                   # add the file created
    git add requirements.in             # add the requirements changes
    git commit -m "First commit"        # commit the changes
    ```

9.  Finally you can push your changes.

    Your modifications will be synced on your forked repo.
    
    ```sh
    git push
    ```

    after these few steps, the following message will be displayed on your repository.

    <img src=https://github.com/Schots/mlops_project/blob/main/img/pushed.png>

    now you can create your own [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request-from-a-fork)

See also the [Project Template](https://github.com/Schots/mlops_project/wiki/The-Project-Template), [Writing Good Commit Messages](https://github.com/Schots/mlops_project/wiki/Writing-Meaningful-Commit-Messages)
