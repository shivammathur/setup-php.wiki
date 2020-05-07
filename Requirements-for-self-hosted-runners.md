Before you execute the `run` command of your self hosted runner, make sure the following requirements are met on your host system.

## Linux

- `Ubuntu 18.04 (bionic)` and `Ubuntu 16.04 (xenial)` are supported.
- If using docker you can use [shivammathur/node](https://github.com/shivammathur/node-docker) docker images as host.
- The action needs `sudo`, so make sure that is installed.

```bash
apt-get update
apt-get install sudo
```
- The runner needs a user account having password-less sudo access, otherwise you would have to enter the password on each run.

```bash
# Add user X to the sudo group and enable password-less sudo for all sudoers.
usermod -a -G sudo X
echo "%sudo ALL = (ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers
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

- `macOS X Catalina 10.15` is supported.
- The runner needs a user account having password-less sudo access, otherwise you would have to enter the password on each run.

``` bash
# Enable password-less sudo
echo "%admin ALL = (ALL) NOPASSWD: ALL" | sudo tee /etc/sudoers
```