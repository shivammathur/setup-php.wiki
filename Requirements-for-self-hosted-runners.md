_**Note:** This guide is for using self hosted runner without docker. To setup a docker container with a self hosted runner follow this [guide](https://github.com/shivammathur/setup-php/wiki/Dockerised-self-hosted-runner-on-ubuntu)._

---

To setup a self-hosted runner, make sure the following requirements are met on your system.

## Linux

- `Ubuntu 18.04 (bionic)` and `Ubuntu 16.04 (xenial)` are supported.
- The action needs `sudo`, so make sure that is installed.

```bash
apt-get update
apt-get install sudo
```
- The runner needs a user account having password-less sudo access, otherwise you would have to enter the password on each workflow run.

```bash
# Add user X to the sudo group and enable password-less sudo for all sudoers.
usermod -a -G sudo X
echo "%sudo ALL = (ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers
```

## Windows

- `Windows 7` and above are supported.
- The runner needs a user account which has Administrative privileges.
```Batch
:: In cmd type this and check that it lists Administrators in Local Group Memberships
net user "%username%" | findstr "Local Group Memberships"
```
- `Powershell Core 6.0` or newer needs to be installed and added to `PATH` environment variable.

```pwsh
# Setup Latest Powershell Core using windows Powershell.
Invoke-Expression "& { $(Invoke-RestMethod 'https://aka.ms/install-powershell.ps1') } -AddToPath"
```

## MacOS

- `MacOS X Catalina 10.15` is supported.
- The runner needs a user account having password-less sudo access, otherwise you would have to enter the password on each workflow run.

``` bash
# Enable password-less sudo
echo "%admin ALL = (ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers
```