# Prerequisite:

1.1. Download and install:
* [Github Desktop](https://desktop.github.com/)
* [Vagrant](https://www.vagrantup.com/downloads.html)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

Clone foxbox with Github Desktop.

1.2. Start a Command Prompt as an Administrator

Click Start.
In the Start Search box, type cmd, and then press CTRL+SHIFT+ENTER.

1.3. Install vagrant-vbguest plugin in command line

If you use virtualbox as your VM, you need install guest addition before sharing with smb.

```
> vagrant plugin install vagrant-vbguest
```

1.4 Setup gaia path in command line

```
> set GAIA_PATH=C:\Users\lin\Documents\GitHub\foxbox\gaia
```

2. Run vagrant in command line

```
> vagrant up
```
