# **Research: Git**

Git is a version management system to track all the files and to develop collaboratively with other programmers. The main goals of git are achieving speed, compressing content, and avoiding duplicates. 

The essential commands to use git as follows:
1. First it should be checked if git exists in our computer. If there is not you need to visit [Git](https://git-scm.com/downloads):

> `git --version `

2. First reach the folder you want to use:

> `cd ~/--/--/--`

3. Then new directory needs to be initialized

> `git init`

4. All sub-directories can be seen with below:
> `ls -a`

5. Adding files to staging area:
> `git add file1 file2`

6. To store them permanently:
> `git commit -m "initial commit"`
(It is better to supply information.)

7. Check the files with git status:
> `git status`

8. Now, if we want to delete file2 to be deleted:
> `git add file2`

9. Committing the deletion:
> `git commit -m"Removed file2."`

