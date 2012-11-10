# GitNotes

Notizen zu Git.

## Sonstiges

### How do I revert one file to the last commit in git?

    git checkout -- filename

You can do it without the `--` , but if the filename looks like a branch or tag (or other revision identifier), it may get confused, so using `--` is best.

    git checkout v1.2.3 -- filename         # tag v1.2.3
    git checkout stable -- filename         # stable branch
    git checkout origin/master -- filename  # upstream master
    git checkout HEAD -- filename           # the version from the most recent commit
    git checkout HEAD^ -- filename          # the version before the most recent commit

### Remove File(s) from staging index
 	
    git rm --cached FILE

    git rm -r --cached CVS */CVS

### Reset to State before the last Commit
    
    git reset --soft HEAD^

forgot something in your last commit? That's easy to fix. Undo your last
commit, but keep the changes in the staging area for editing.
 