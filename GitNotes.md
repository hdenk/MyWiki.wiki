# GitNotes

Notizen zu Git.

## Sonstiges

### How do I revert one file to the last commit in git?

    git checkout -- filename

You can do it without the `--` , but if the filename looks like a branch or tag (or other revision identifier), it may get confused, so using `--` is best.



`git reset`

    preformatted
    huhu
normal again
