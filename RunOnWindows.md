# Prerequisite:

1.1. Download and install:
* [Github Desktop](https://desktop.github.com/)
* [Vagrant](https://www.vagrantup.com/downloads.html)
* [VirtualBox](https://www.virtualbox.org/wiki/Downloads)

Clone foxbox with Github Desktop.

1.2. Start a Command Prompt as an Administrator

Click Start.
In the Start Search box, type cmd, and then press CTRL+SHIFT+ENTER.

1.3. Install vagrant plugins in command line

If you use virtualbox as your VM, you need install guest addition before sharing with smb.

```
> vagrant plugin install vagrant-vbguest
```

And to use nfs as shared folder, you need install winnfsd on windows.

```
> vagrant plugin install vagrant-winnfsd
```

1.4 Setup gaia path

Open `Vagrantfile` and replace `GAIA_PATH` to your foxbox path for gaia. Such as "C:\Users\lin\Documents\GitHub\foxbox\gaia".

2. Run vagrant in command line

```
> vagrant up
```
