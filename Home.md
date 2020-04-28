
<!-- @import "[TOC]" {cmd="toc" depthFrom=1 depthTo=6 orderedList=true} -->

<!-- code_chunk_output -->

1. [Setting up Git](#setting-up-git)
2. [Git listing your remote repository](#git-listing-your-remote-repository)
3. [Listing Remote Branches after clone](#listing-remote-branches-after-clone)
4. [Git Discarding Local repository changes](#git-discarding-local-repository-changes)
5. [Create New Git Branch](#create-new-git-branch)
6. [Merging Git Branch](#merging-git-branch)
7. [Deleting merged GIT branch](#deleting-merged-git-branch)
8. [Tagging version](#tagging-version)
9. [Checking out Tags](#checking-out-tags)
10. [Viewing changes of a specific file](#viewing-changes-of-a-specific-file)
11. [Checking committed versions](#checking-committed-versions)
12. [If you want to see only one file version of the previous commit](#if-you-want-to-see-only-one-file-version-of-the-previous-commit)
13. [Reverting changes](#reverting-changes)
14. [Checking out latest version from head for a specific file](#checking-out-latest-version-from-head-for-a-specific-file)
15. [To recover Lost Head](#to-recover-lost-head)
16. [If there is no origin set](#if-there-is-no-origin-set)

<!-- /code_chunk_output -->

---


[GitHub](http://github.com/jaijujacob)


---

## Setting up Git 

```
	git config --global user.name "Jaiju Jacob"
	git config --global user.email "joeofcochin@gmail.com"
	git config --global branch.autosetuprebase always
	git config --global color.ui true
	git config --global color.status auto
	git config --global color.branch auto
	git config --global core.editor vim
	git config --global merge.tool vimdiff
	git config --list
```

## Git listing your remote repository

```
	git remote -v
```

> Setting different remote repo URL:
```
	git remote set-url origin https://JaijuJacob@bitbucket.org/jjtechlab/joeofcochinphp.git
```


## Listing Remote Branches after clone
```
	git branch -a (List all branches) 
	git branch -r (List remote branches) 
```

## Git Discarding Local repository changes
```	
	git checkout . 		- Removes Unstaged Tracked files ONLY [Type 2]
	git clean -f 		- Removes Unstaged UnTracked files ONLY [Type 3]
	git reset --hard 	- Removes Staged Tracked and UnStaged Tracked files ONLY[Type 1, 
```


## Create New Git Branch
```
	git checkout -b [name_of_your_new_branch]
	git push origin [name_of_your_new_branch]
```

## Merging Git Branch
```
	git checkout master
	git pull origin master
	git merge test
	git push origin master
```

## Deleting merged GIT branch

```
	git branch -d RatingRemoval
	git push --delete origin RatingRemoval
```

## Tagging version
```
	git tag -a v1.4 -m "my version 1.4 - description"
```
>	Show a specific tag details:
	
```
	git show v1.4
```
>	List tags:
```
	git tag
	git tag -l "v1.*"
```

## Checking out Tags

	You can’t really check out a tag in Git, since they can’t be moved around. 
	If you want to put a version of your repository in your working directory that looks like a specific tag, 
	you can create a new branch at a specific tag with git checkout -b [branchname] [tagname]:

Eg:-

```
	git checkout -b version2 v2.0.0
```
	Switched to a new branch 'version2'
	Pushing tags to repository:
```
	git push --tags
```

## Viewing changes of a specific file

	git status
	git diff filename #Shows last changes
	git log --follow -p -- file #Shows entire history


## Checking committed versions
```
	git log --oneline
```
	b7119f2 Continue doing crazy things
	872fa7e Try something crazy
	a1e8fb5 Make some important changes to hello.py
	435b61d Create hello.py
	9773e52 Initial import
```
	git checkout a1e8fb5
```
## If you want to see only one file version of the previous commit
```
	git checkout a1e8fb5 file.scala
	git reset --hard <commit> 
```
	Move the current branch tip backward to <commit> and reset both 
	the staging area and the working directory to match. 
	This obliterates not only the uncommitted changes, but all commits after <commit>, as well.

```
git reset --hard HEAD~2 :
```
The git reset HEAD~2 command moves the current branch backward by two commits
## Reverting changes
```
	git checkout branch/master
	git revert
	git reset
```
## Checking out latest version from head for a specific file
```
	git checkout HEAD hello.scala
```
## To recover Lost Head
```
	HEAD need to recreate it.
	echo ref: refs/heads/master >.git/HEAD
```

## If there is no origin set
```
	git push --set-upstream origin master
```

