Move branches X and Z from repository A to B.

Let `1234567` be the first commit in branch X and `89abcde` the first commit in branch Y.

```sh
git clone <RepoA>
git clone <RepoB>

cd RepoA

git checkout --orphan X
git reset --hard
git cherry-pick 1234567^..origin/X
# Resolve any merge conflicts that occur (i.e. when a commit changes a file that was already there before the branch)
# aka vim <file> and then git add <file> / or git remove <file>

git checkout --orphan Y
git reset --hard
git cherry-pick 89abcde^..origin/Y

git remote add new ../RepoB/.git/
git push new X
git push new Y

cd ../RepoB
# if master already has some commits (e.g. README and LICENSE created by github)
git checkout master
# else
git checkout --orphan master
echo "# RepoB" > README.md
echo "<license>" > LICENSE
git add README.md LICENSE
git commit -m "Init repo"
# endif

git checkout X
git rebase master
git checkout Y
git rebase master

git push --all
```