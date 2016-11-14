## Git backend

Wiki content could be saved into git, you just need to enable this in `content/config.py` file:
```
USE_GIT = True
GIT_LOCK_FILE = './git-lock'
```
Git lock file settings must points to file used for interprocess synchronization, as multiple simultaneous users may wants to work with the git repository at the same time.

Git must be initialized manually for now, so you need to run `git init` command inside the `content/` directory before first run.