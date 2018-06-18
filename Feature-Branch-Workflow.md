The core idea is to separate the development into dedicated branches instead of the master branch.     
When starting a new feature, always make sure to start with

### 1. Latest codebase
  
`git checkout master`   
`git pull origin master`

commands will make sure that we will work with the most actual master branch and download the latest changes. After processing those two, for changes in the code it is mandatory to

### 2. Create and Issue in the GitHub repo
Always include the description of the Issue meaning the aim (and suggested solution). Make sure that the Issue is asigned to at least one person. 

### 3. Create feature branch
The feature term is vaguely defined, it can be anything from functionality add, code reformating, documentary and comment adding. It can be done by calling separately 

```
git branch branch_name   
git checkout branch_name
``` 

or on in one row as

`git checkout -b branch_name`.

Both ways lead to creation of new branch and connect to it. The `branch_name` should correspond with demanded work and raised Issue.   
Use `git status` to confirm that You are ready on working with the right branch.

### 4. Modify the code
Please check that the code meets the requirements set by **KVHEM RUsers Code style**.

### 5. Push feature branch to remote
When the code implementation is done, check & double check the changes and integrate them with the main code base.
For that use

`git push origin branch_name`.
