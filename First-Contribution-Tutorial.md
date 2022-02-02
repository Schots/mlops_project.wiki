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

    As the script needs on ***passlib*** library, edit the _requirements.in_ file and include this dependency.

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

See also the [Project Template](https://github.com/Schots/mlops_project/wiki/The-Project-Template), [How to Write goo Commit Messages](https://github.com/Schots/mlops_project/wiki/Writing-Meaningful-Commit-Messages)
