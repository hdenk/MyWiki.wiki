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

### How to preview git-pull

    git fetch

    git log HEAD..origin

After doing a git fetch, do a git log HEAD..origin to show the log entries between your last common commit and the origin branch. To show the diffs, use either git log -p HEAD..origin to show each patch, or git diff HEAD...origin (three dots not two) to show a single diff.

There normally isn't any need to undo a fetch, because doing a fetch only updates the remote branch and none of your branches. If you're not prepared to do a pull and merge in all the remote commits, you can use git cherry-pick to accept only the specific remote commits you want. Later, when you're ready to get everything, a git pull will merge in the rest of the commits.

 