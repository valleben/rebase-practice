## visuality `REBASE` with `bash`

```bash
admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ git clone git@github.com:valleben/rebase-practice.git rebase-practice
Cloning into 'rebase-practice'...
warning: You appear to have cloned an empty repository.

admin@Vlad-PC MINGW64 ~/Desktop/valleben
$ cd rebase-practice/

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ echo "# rebase-practice" > README.md && git add . && git commit -m "add README.md"
printf "line 1\nline 2\nline 3\n" > app.txt && git add . && git commit -m "add app.txt"
git push -u origin main
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
[main (root-commit) de2737c] add README.md
 1 file changed, 1 insertion(+)
 create mode 100644 README.md
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
[main d031158] add app.txt
 1 file changed, 3 insertions(+)
 create mode 100644 app.txt
Enumerating objects: 6, done.
Counting objects: 100% (6/6), done.
Delta compression using up to 16 threads
Compressing objects: 100% (3/3), done.
Writing objects: 100% (6/6), 486 bytes | 486.00 KiB/s, done.
Total 6 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github-valleben:valleben/rebase-practice.git
 * [new branch]      main -> main
branch 'main' set up to track 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git log --oneline
d031158 (HEAD -> main, origin/main) add app.txt
de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git switch -c login
echo "login" > login.txt && git add . && git commit -m "add login.txt"
echo "login ui" > login-ui.txt && git add . && git commit -m "add login-ui.txt"
Switched to a new branch 'login'
warning: in the working copy of 'README.md', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'login.txt', LF will be replaced by CRLF the next time Git touches it
[login b950f95] add login.txt
 1 file changed, 1 insertion(+)
 create mode 100644 login.txt
warning: in the working copy of 'login.txt', LF will be replaced by CRLF the next time Git touches it
warning: in the working copy of 'login-ui.txt', LF will be replaced by CRLF the next time Git touches it
[login bc0c4f4] add login-ui.txt
 1 file changed, 1 insertion(+)
 create mode 100644 login-ui.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (login)
$ git switch main
echo "main 3" > main3.txt && git add . && git commit -m "add main3.txt"
git push
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
warning: in the working copy of 'main3.txt', LF will be replaced by CRLF the next time Git touches it
[main da5b75f] add main3.txt
 1 file changed, 1 insertion(+)
 create mode 100644 main3.txt
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 309 bytes | 309.00 KiB/s, done.
Total 3 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
To github-valleben:valleben/rebase-practice.git
   d031158..da5b75f  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git log --oneline --graph --all
* da5b75f (HEAD -> main, origin/main) add main3.txt
| * bc0c4f4 (login) add login-ui.txt
| * b950f95 add login.txt
|/
* d031158 add app.txt
* de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git switch login
Switched to branch 'login'

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (login)
$ git rebase main
Successfully rebased and updated refs/heads/login.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (login)
$ git log --oneline --graph --all
* a269e5c (HEAD -> login) add login-ui.txt
* 8fd8c66 add login.txt
* da5b75f (origin/main, main) add main3.txt
* d031158 add app.txt
* de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (login)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git merge login
Updating da5b75f..a269e5c
Fast-forward
 login-ui.txt | 1 +
 login.txt    | 1 +
 2 files changed, 2 insertions(+)
 create mode 100644 login-ui.txt
 create mode 100644 login.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git push
Enumerating objects: 7, done.
Counting objects: 100% (7/7), done.
Delta compression using up to 16 threads
Compressing objects: 100% (4/4), done.
Writing objects: 100% (6/6), 564 bytes | 564.00 KiB/s, done.
Total 6 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), done.
To github-valleben:valleben/rebase-practice.git
   da5b75f..a269e5c  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git log --oneline --graph --all
* a269e5c (HEAD -> main, origin/main, login) add login-ui.txt
* 8fd8c66 add login.txt
* da5b75f add main3.txt
* d031158 add app.txt
* de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git branch
  login
* main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git branch -d login
Deleted branch login (was a269e5c).

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git branch
* main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git switch -c title
sed -i 's/^line 2$/line 2 (feature)/' app.txt
git add . && git commit -m "change line 2 (feature)"
Switched to a new branch 'title'
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
[title a2ddc06] change line 2 (feature)
 1 file changed, 1 insertion(+), 1 deletion(-)

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (title)
$ git switch main
sed -i 's/^line 2$/line 2 (main)/' app.txt
git add . && git commit -m "change line 2 (main)"
git push
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
[main 9f501e6] change line 2 (main)
 1 file changed, 1 insertion(+), 1 deletion(-)
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 278 bytes | 278.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github-valleben:valleben/rebase-practice.git
   a269e5c..9f501e6  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git switch title
Switched to branch 'title'

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (title)
$ git rebase main
Auto-merging app.txt
CONFLICT (content): Merge conflict in app.txt
error: could not apply a2ddc06... change line 2 (feature)
hint: Resolve all conflicts manually, mark them as resolved with
hint: "git add/rm <conflicted_files>", then run "git rebase --continue".
hint: You can instead skip this commit: run "git rebase --skip".
hint: To abort and get back to the state before "git rebase", run "git rebase --abort".
hint: Disable this message with "git config advice.mergeConflict false"
Could not apply a2ddc06... change line 2 (feature)

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (title|REBASE 1/1)
$ printf "line 1\nline 2 (main + feature)\nline 3\n" > app.txt
git add app.txt
git rebase --continue
warning: in the working copy of 'app.txt', LF will be replaced by CRLF the next time Git touches it
[detached HEAD 09ce869] change line 2 (feature)
 1 file changed, 1 insertion(+), 1 deletion(-)
Successfully rebased and updated refs/heads/title.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (title)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git merge title
Updating 9f501e6..09ce869
Fast-forward
 app.txt | 2 +-
 1 file changed, 1 insertion(+), 1 deletion(-)

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git push
Enumerating objects: 5, done.
Counting objects: 100% (5/5), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 295 bytes | 295.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github-valleben:valleben/rebase-practice.git
   9f501e6..09ce869  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git log --oneline --graph --all
* 09ce869 (HEAD -> main, origin/main, title) change line 2 (feature)
* 9f501e6 change line 2 (main)
* a269e5c add login-ui.txt
* 8fd8c66 add login.txt
* da5b75f add main3.txt
* d031158 add app.txt
* de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git branch -d title
Deleted branch title (was 09ce869).

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git branch
* main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git log --oneline --graph --all
* 09ce869 (HEAD -> main, origin/main) change line 2 (feature)
* 9f501e6 change line 2 (main)
* a269e5c add login-ui.txt
* 8fd8c66 add login.txt
* da5b75f add main3.txt
* d031158 add app.txt
* de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git switch -c cleanup
echo "step 1" >> cleanup.txt && git add . && git commit -m "wip"
echo "step 2" >> cleanup.txt && git add . && git commit -m "fix typo"
echo "step 3" >> cleanup.txt && git add . && git commit -m "wip again"
Switched to a new branch 'cleanup'
warning: in the working copy of 'cleanup.txt', LF will be replaced by CRLF the next time Git touches it
[cleanup c98ca43] wip
 1 file changed, 1 insertion(+)
 create mode 100644 cleanup.txt
warning: in the working copy of 'cleanup.txt', LF will be replaced by CRLF the next time Git touches it
[cleanup 75189ba] fix typo
 1 file changed, 1 insertion(+)
warning: in the working copy of 'cleanup.txt', LF will be replaced by CRLF the next time Git touches it
[cleanup 84a9f21] wip again
 1 file changed, 1 insertion(+)

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (cleanup)
$ git rebase -i main
Successfully rebased and updated refs/heads/cleanup.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (cleanup)
$ git log --oneline
84a9f21 (HEAD -> cleanup) wip again
75189ba fix typo
c98ca43 wip
09ce869 (origin/main, main) change line 2 (feature)
9f501e6 change line 2 (main)
a269e5c add login-ui.txt
8fd8c66 add login.txt
da5b75f add main3.txt
d031158 add app.txt
de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (cleanup)
$ git rebase -i main
[detached HEAD 134bc17] add cleanup feature
 Date: Thu Dec 17 23:07:48 2026 +0200
 1 file changed, 3 insertions(+)
 create mode 100644 cleanup.txt
Successfully rebased and updated refs/heads/cleanup.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (cleanup)
$ git log --oneline
134bc17 (HEAD -> cleanup) add cleanup feature
09ce869 (origin/main, main) change line 2 (feature)
9f501e6 change line 2 (main)
a269e5c add login-ui.txt
8fd8c66 add login.txt
da5b75f add main3.txt
d031158 add app.txt
de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (cleanup)
$ git switch main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git merge cleanup
Updating 09ce869..134bc17
Fast-forward
 cleanup.txt | 3 +++
 1 file changed, 3 insertions(+)
 create mode 100644 cleanup.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git push
Enumerating objects: 4, done.
Counting objects: 100% (4/4), done.
Delta compression using up to 16 threads
Compressing objects: 100% (2/2), done.
Writing objects: 100% (3/3), 284 bytes | 284.00 KiB/s, done.
Total 3 (delta 1), reused 0 (delta 0), pack-reused 0 (from 0)
remote: Resolving deltas: 100% (1/1), completed with 1 local object.
To github-valleben:valleben/rebase-practice.git
   09ce869..134bc17  main -> main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git branch -d cleanup
Deleted branch cleanup (was 134bc17).

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git status
On branch main
Your branch is up to date with 'origin/main'.

nothing to commit, working tree clean

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git log --oneline --graph
* 134bc17 (HEAD -> main, origin/main) add cleanup feature
* 09ce869 change line 2 (feature)
* 9f501e6 change line 2 (main)
* a269e5c add login-ui.txt
* 8fd8c66 add login.txt
* da5b75f add main3.txt
* d031158 add app.txt
* de2737c add README.md

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git fetch

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ git diff origin/main

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ ls
README.md  app.txt  cleanup.txt  login-ui.txt  login.txt  main3.txt

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$ cat app.txt
line 1
line 2 (main + feature)
line 3

admin@Vlad-PC MINGW64 ~/Desktop/valleben/rebase-practice (main)
$
```