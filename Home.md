<h1 align=center> MLOps Project wiki! </h1>

## Troubleshooting / FAQ

### Prerequisites

Here are some tools that you will need to install before building this project.

* **Ubuntu/Debian/Mint:**
    
    The [GNU make](https://www.gnu.org/software/make/) automates the install process of this package following rules defined on a Makefile. In Linux-based OS's is likely that you already have `make` installed.

    ```sh
    ~$ make --version

    GNU Make 4.2.1
    Built for x86_64-pc-linux-gnu
    Copyright (C) 1988-2016 Free Software Foundation, Inc.
    License GPLv3+: GNU GPL version 3 or later <http://gnu.org/licenses/gpl.html>
    This is free software: you are free to change and redistribute it.
    There is NO WARRANTY, to the extent permitted by law.
    ```

    if you don't have, install using:

    ```sh
    sudo apt-get install build-essential
    ```

    You also will need to install Python 3.8.10 or higher.

    ```
    sudo apt-get install python3
    ```
    or download and install,

    ```
    https://www.python.org/downloads/
    ```
    
    you can also use [pyenv](https://github.com/pyenv/pyenv/) to manage different Python versions. Without messing with your development environment, pyenv allows you to taste different types of python just by typing a command in terminal.

<br>

### How to contribute?

Following the steps below you will be able to contribute to this project by creating scripts, packages, doing changes, and more. 

Steps  1 to 2 are just if you are not familiarized with Git & Github.com. If you already contribute to open source using these tools you can skip to step 3.

1. Download git

    Git is a version control tool, allowing many people can change files simultaneously, without the risk of lost changes or overwriting it.

    https://git-scm.com/downloads

2. Login or Create your github.com account

    https://github.com/

3. Create your personal access token

    The support for password authentication was removed, you need to use a personal access token to manage your repositories via terminal.

    [creating-a-personal-access-token-tutorial](https://docs.github.com/en/authentication/keeping-your-account-and-data-secure/creating-a-personal-access-token)

4. Fork the repository
    
    Go to the project repository.

    https://github.com/Schots/mlops_project 
    
    and fork by clicking on the upper-left button.
    
    <img width=350px src=https://github.com/Schots/mlops_project/blob/main/img/fork_button.png>

    this will make a [independent](https://docs.github.com/en/get-started/quickstart/fork-a-repo) copy of this repository in your GitHub, allowing you to make changes without affecting this repo, except via _**Pull Requests**_.

5. Clone the forked repository

    After forking, your copy will be listed on your repositories list.

    <img width=700px src=https://github.com/Schots/mlops_project/blob/main/img/repositories.png >

    open the repository

    <img width=700px src=https://github.com/Schots/mlops_project/blob/main/img/clone.png>
    
    copy the link provided by clicking on the button _Code_
    
    Open a bash terminal (if you are using Windows, make sure of using the git bash), navigate to the desired folder, and clone the forked repository to your machine:

    ```sh
    git clone https://github.com/<username>/mlops_project.git
    ```

6. Create your branch

    Create your own branch open a terminal inside the repository forked and type:
    
    ```sh
    git checkout -b my_branch
    ```

    then push your branch to your forked repository:

    ```sh
    git push --set-upstream origin my_branch
    ```

7. Set up the environment

    Create a python environment, using venv or any tool you desire. ***With the environment activated***, install the dependencies running:

    ```sh
    make requirements
    ```

    This is a very important step, that will check the python version installed, install the requirements, and [pre-commit](https://pre-commit.com/)


8. Creating a Pull Request
    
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

    b) Push to sync your local repository with your own remote repository. 
    
    Now, you'll be able to create a [Pull Request](https://docs.github.com/en/pull-requests/collaborating-with-pull-requests/proposing-changes-to-your-work-with-pull-requests/creating-a-pull-request).

---

See also [First Contribution Tutorial](https://github.com/Schots/mlops_project/wiki/First-contribution-tutorial), [How to Write Good Commit Messages](https://github.com/Schots/mlops_project/wiki/Writing-Meaningful-Commit-Messages)
