# Notes

## `bash_history` fix

Fix for that bash_history isn't saved in ssh.

[https://superuser.com/questions/555310/bash-save-history-without-exit](https://superuser.com/questions/555310/bash-save-history-without-exit)

`export PROMPT_COMMAND='history -a'`
