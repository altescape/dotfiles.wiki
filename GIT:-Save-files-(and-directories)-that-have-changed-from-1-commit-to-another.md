### Create a zip archive of files and directories from 1 commit to another.

`git archive -o ../latest.zip some-commit $(git diff --name-only earlier-commit some-commit)`

or for files with spaces or special characters:

`git diff --name-only earlier-commit some-commit | xargs -d'\n' git archive -o ../latest.zip some-commit`


To create a command, add a new file, call it `ccf` or whatever and `chmod +x ccf`
(earlier commit, some-commit, location for zip)

**ccf.sh or ccf:**
```
#!/bin/bash

git archive -o $3 $2 $(git diff --name-only $1 $2)
```