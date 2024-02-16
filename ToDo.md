# "This is planned additions

## Include other projects

https://github.com/lbussy/BASH-RaspberryPI-System-Backup




## Menu system if invoked, not by default


### Fix `/etc/os-release` because Raspberry Pi OS maintainer is unable to fix it.

```
PRETTY_NAME="Raspberry Pi OS GNU/Linux 12 (bookworm)"
NAME="Raspberry Pi OS GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=raspbian
ID_LIKE=debian
HOME_URL="https://www.raspberrypi.com/software/"
SUPPORT_URL="https://forums.raspberrypi.com/"
BUG_REPORT_URL="https://github.com/raspberrypi/bookworm-feedback/issues/"
```
Ref.:

https://github.com/raspberrypi/bookworm-feedback/issues/204

https://github.com/RPi-Distro/repo/issues/293




### Add Avahi/mDNS services

Templates for: ssh, samba, web and workstation

### Add samba


### Add Power off button


### Change logging behaviour


### Menu for "NTP" country??? or $1 arg?

And need to figure out how to detect Bookworm / Bullseye

Bullseye NTP config is stored in `/etc/ntp.conf`

Bookworm  NTP config is stored in `/etc/ntpsec/ntp.conf`