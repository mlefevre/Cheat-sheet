Trucs et astuces pour utiliser Git en ligne de commande

* Cherry pick a commit from an other branch : 
  `git cherry-pick -x <commitId>`
  
* Rebase the commits of a branch A on the top of a branch B:
  `git checkout B; git pull;`
  `git checkout A; git pull;`
  `git rebase B`    *will rebase current branch(=A) on the top of B*
  
* Delete a branch
  `git branch -d <branch_name>` (for a local branch)
  `git push -d origin <branch_name>` (for a branch on origin repo)
  
* Manage submodule
  `git rm path/to/submodulegit`
  
* Stop tracking file 
  add file to `.gitignore`  + `git update-index --skip-worktree <file>`
  
* Create a (release) branch from old commit
	1. `git checkout <id old commit>`
	2. `git checkout -b release/<new branch name>`          *# will create the new branch on current commit and move your HEAD pointer on top of this branch* 
	3. do your modification →→ `git commit -m "blahblah"`
	4. `git push origin release/<new branch name>`
	   
* Réorganiser les commit locaux : rebase interactif
  `git rebase --interactive <idCommit>` où `<idCommit` est l'id du dernier commit **conservé**.
  *Par exemple : pour reorganiser les 3 derniers commits, idCommit = HEAD~3 (=désigne le parent du 3e dernier commit)*