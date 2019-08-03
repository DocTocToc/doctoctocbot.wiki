Tested on Debian 10 Buster & Ubuntu 18.04

## Ansible (pip)
* python-setuptools

## pip packages with required deb packages
### M2Crypto

* build-essential
* python3-dev and/or python-dev
* libssl-dev
* swig 3.0


### tkinter (dependency of matplotlib)
* python3-tk

## locales
admin.py from conversation module requires at least locale en_US.utf8

locales are used to sort words alphabetically (alternatively, this could also be implemented with PyICU, feel free to send a pull request)
To install a new locale (for instance fr_FR.UTF8:

```$ locale-gen fr_FR.UTF-8```

To check your list of installed locales:

```
$ locale -a
C
C.UTF-8
POSIX
en_US.utf8
fr_FR.utf8
```