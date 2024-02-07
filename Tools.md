## Recording a terminal session

`asciinema`

Example: `asciinema rec neofetch.cast`

## Create menu

`dialogue`

https://bash.cyberciti.biz/guide/Bash_display_dialog_boxes

Set the TERM variable to "linux", ex. `TERM=linux` to ensure that the ASCII graphics works in the terminal.

![](https://github.com/mats-nk/pi-post/blob/main/images/Dialog-Linux.png)
![](https://github.com/mats-nk/pi-post/blob/main/images/Dialog-xterm.png)

```bash
#!/bin/bash
TERM_ORG=$TERM
TERM=linux
dialog --title "Hello" --msgbox 'Hello world!' 6 20
TERM=$TERM_ORG
echo $TERM
```




