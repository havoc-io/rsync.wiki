This repository is mirrored using `git-remote-hg`. Ensure that the `git`, `hg`, and `git-remote-hg` commands are all in your path.

The initial mirror was set up by creating a new repository on GitHub (https://github.com/havoc-io/rsync), and then doing:

    git clone --mirror hg::ssh://hg@bitbucket.org/kardianos/rsync
    git remote add mirror git@github.com:havoc-io/rsync.git
    git push mirror master

**Make sure never to use the `-u` flag to when doing a `git push mirror ...` or the repository will start tracking from the mirror!**

To update, go into the local Git repository and do:

    git fetch
    git push mirror master

The `git fetch` command will pull from the Mercurial repository and the `git push` command will push to the mirror.