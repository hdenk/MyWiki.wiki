# GitNotes

Notizen zu Git.

## Keep a forked (github-)repo in sync

Once you have cloned your forked repo, you do need to add a remote pointing to the original like the previous answer said. They like to call it upstream, but it doesn't matter.

    git remote add upstream https://github.com/hdenk/logic-test.git

Then you fetch

    git fetch upstream    

and you'll see the versions available for merging

    From https://github.com/hdenk/logic-test.git
     * [new branch]      gh-pages   -> upstream/gh-pages
     * [new branch]      master     -> upstream/master

Then you just need to choose the branch you want to merge in. Mind you these aren't local branches, they are stored under remotes. But provided you don't have a local branch called upstream/master (which is allowed) you should be fine merging with the line below:

    git merge upstream/master

Alternatively you could shortcut the fetch/merge (after the initial fetch at least) with this line: 

    git pull upstream/master

Finally push the fetched changes to origin

    git push origin/master

## Create a Patch and apply it

A, Clone a forked repository and create a new branch for the fix you have in mind. 

      https://github.com/hdenk/logic-test.git
      git checkout -b mybranch

B, Create a Patchfile

      git format-patch master --stdout > mypatch.patch

This will create a new file mypatch.patch with all changes from the current branch (mybranch) against master. Normally, git would create a separate patch file for each commit, but that's not what we want. All we need is a single patch file ... thatwhy the output ist send via stdout to file. 

C, Transmit the Patchfile to the Receiver

D, To review the patchfile the Receiver does

    git apply --stat mypatch.patch

E, After that he does a simulated Apply to check for Problems (merge-conflicts etc.)

    git apply --check mypatch.patch

F, Finally, if the check is ok, the Patch is applied to the upstream repo

    git am --signoff < mypatch.patch    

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

### Wipe out the last Commit and on github also

Assuming you are sitting on that commit, then this command will wack it...

    git reset --hard HEAD~1

The HEAD~1 means the commit before head.

Or, you could look at the output of git log, find the commit id of the commit you want to back up to, and then do this:

    git reset --hard <sha1-commit-id>

If you already pushed it, you will need to do a force push to get rid of it...

    git push origin HEAD --force
However, if others may have pulled it, then you would be better off starting a new branch. Because when they pull, it will just merge it into their work, and you will get it pushed back up again.

If you already pushed, it may be better to use git revert, to create a "mirror image" commit that will undo the changes. However, both commits will both be in the log.
***
FYI -- git reset --hard HEAD is great if you want to get rid of WORK IN PROGRESS. It will reset you back to the most recent commit, and erase all the changes in your working tree and index.
***
Lastly, if you need to find a commit that you "deleted", it is typically present in git reflog unless you have garbage collected your repository.

### How to preview git-pull

    git fetch

    git log HEAD..origin

After doing a git fetch, do a git log HEAD..origin to show the log entries between your last common commit and the origin branch. To show the diffs, use either git log -p HEAD..origin to show each patch, or git diff HEAD...origin (three dots not two) to show a single diff.

There normally isn't any need to undo a fetch, because doing a fetch only updates the remote branch and none of your branches. If you're not prepared to do a pull and merge in all the remote commits, you can use git cherry-pick to accept only the specific remote commits you want. Later, when you're ready to get everything, a git pull will merge in the rest of the commits.

 