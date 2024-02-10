# Issue known

This is a known issue that the maintainers refuse to fix.

### Bullseye `cat /etc/os-release`

```
PRETTY_NAME="Raspbian GNU/Linux 11 (bullseye)"
NAME="Raspbian GNU/Linux"
VERSION_ID="11"
VERSION="11 (bullseye)"
VERSION_CODENAME=bullseye
ID=raspbian
ID_LIKE=debian
HOME_URL="http://www.raspbian.org/"
SUPPORT_URL="http://www.raspbian.org/RaspbianForums"
BUG_REPORT_URL="http://www.raspbian.org/RaspbianBugs"
```

### Bookworm `cat /etc/os-release`

```
PRETTY_NAME="Debian GNU/Linux 12 (bookworm)"
NAME="Debian GNU/Linux"
VERSION_ID="12"
VERSION="12 (bookworm)"
VERSION_CODENAME=bookworm
ID=debian
HOME_URL="https://www.debian.org/"
SUPPORT_URL="https://www.debian.org/support"
BUG_REPORT_URL="https://bugs.debian.org/"
```

### This is how it should look like in "Bookworm" if the OS team had done its ...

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

### Bash for testing what version it is. But there is no way of using `/etc/os-release` to check if it is a Raspberry Pi.
```
version=$(awk -F "=" '/VERSION_CODENAME/ {print $2}' /etc/os-release)
#echo $version

if [ $version = bookworm ]
then
  echo "This is" $version
elif [ $version = bullseye ]
then
  echo "This is" $version
fi
```