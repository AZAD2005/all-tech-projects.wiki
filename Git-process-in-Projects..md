






### step1:
	clone the project.
		$ git clone <gitURL> ==> 


> **Note:** If you modified any file and want to commit that file.
We need to do below steps.
###  step1:
	statging: 
		$ git status
		$ git add <complete_file_path>   ==> single file staging.
		OR
		$ git add .   ==> all modified files staging.
		$ git status
		
### step2:
	committing: 
		$ git status
		$ git commit -m "<commit message>"
### step3:
	pushing: 
		$ git push


Switching from one branch to another brach?
	$ git pull
	$ git branch -r   ==> it fetch all branch names from remote repository.
	$ $ git checkout <branch_name>
		eg: $ git checkout kamal
	$ 

=============================================================================================

- based on your assigned work, every developer need to create a seperate "branch".
    Why because develpers should not use "master" branch. 

- who will create branch? ==> team leder? manager? CEO? 
	who ever working on that issue, they only need to create seperate branch for that work. means deveploers only creates branch.

- How to merge feature branch changes to master / higher branch? 
	We need to PR (Pull Request) from feature branch to master branch.


- How to avoid conflicts? 
	Our feature branch always should be synched/ up to date with master branch or its parent branch.
	Then most of the conflicts will be resolved at development time itself. Other wise we will get conflicts when we create PR.
- when ever we clone new angular/java project, by defaultly it will clone "master" branch only.
  Then to start work we need to switch to our feature branch.	
	$ git checkout <feature_branch_name>


