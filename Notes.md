# Notes

## Saving the `bash_history` fix

Fix for that bash_history isn't saved in ssh.

For some reason the bash_history isn't save unless you type in "exit" in the SSH session to close it. It is so annoying that the last commands were not saved when I relogin.

The issue and the solution is here: [https://superuser.com/questions/555310/bash-save-history-without-exit](https://superuser.com/questions/555310/bash-save-history-without-exit)

`export PROMPT_COMMAND='history -a'`
