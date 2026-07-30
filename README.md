# setup-git-alias

A bash script that sets up some git aliases that I use regularly

```
#!/bin/bash

# Branch management
git config --global alias.bco "checkout -b"
git config --global alias.br "branch"
git config --global alias.co "checkout"
git config --global alias.del "branch -D"

# Version control
git config --global alias.cm "commit -m"
git config --global alias.fp "fetch --prune"
git config --global alias.rs "restore --staged"
git config --global alias.psu "push -u origin HEAD"
git config --global alias.sm "stash -m"

# Logging
git config --global alias.ss "status --short"
git config --global alias.lol "log --oneline"

# Alias management
git config --global alias.ls-alias "config --get-regexp ^alias"
git config --global alias.rm-alias "config --global --unset"
git config --global alias.set-alias "config --global"
```
