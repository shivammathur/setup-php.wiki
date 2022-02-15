_**Note:** This guide is for using self-hosted runners without docker. To set up a docker container with a self-hosted runner follow this [guide](https://github.com/shivammathur/setup-php/wiki/Dockerised-self-hosted-runner-on-ubuntu)._

---

To set up a self-hosted runner for setup-php, make sure the following requirements are met on your system.

## Linux/WSL

- `Ubuntu 20.04 (focal)`, `Ubuntu 18.04 (bionic)` and `Ubuntu 16.04 (xenial)` are supported.
- The action needs `sudo`, so make sure that is installed.

```bash
apt-get update
apt-get install sudo
```
- The runner needs a user account having password-less sudo access, otherwise, you would have to enter the password on each workflow run.

```bash
# Add your user to the sudo group and enable password-less sudo for all sudoers.
usermod -a -G sudo "$(id -un)"
echo "%sudo ALL = (ALL) NOPASSWD: ALL" | sudo tee -a /etc/sudoers
```
- If your workflow uses [services](https://help.github.com/en/actions/reference/workflow-syntax-for-github-actions#jobsjob_idservices), then make sure docker is installed.

```bash
curl https://get.docker.com | sh
sudo chmod o+rw /var/run/docker.sock
```
- If you are using `WSL`, check the `wsl` version of your distro using `wsl -l -v`.  
Connect your Windows docker service to a `WSL 1` distro using this [guide](https://github.com/jstarks/npiperelay#installation "Guide to setup docker on WSL 1"), for `WSL 2` distro follow this [guide](https://docs.docker.com/docker-for-windows/wsl/#install "Guide to setup docker on wsl 2").


## Windows

- `Windows 7` and above are supported.
- The runner needs a user account that has Administrative privileges.
```pwsh
# Check that it lists Administrators in Local Group Memberships
net user $env:USERNAME | findstr "Local Group Memberships"
```
- `Powershell Core 6.0` or newer needs to be installed and added to `PATH` environment variable.

```pwsh
# Setup Latest Powershell Core using windows Powershell.
Invoke-Expression "& { $(Invoke-RestMethod 'https://aka.ms/install-powershell.ps1') } -AddToPath"
```

- If you are using `composer`, installing `7z` will speed it up on `Windows`.

```pwsh
# Install choco
$installScript = Invoke-WebRequest -Uri "https://community.chocolatey.org/install.ps1" -UseBasicParsing
& ([scriptblock]::Create($installScript))
# Install 7-Zip
choco install -y --force 7zip.install
```

## MacOS

- `MacOS Catalina 10.15` and above are supported. Both Intel and ARM64 `macOS` are supported.
- The runner needs a user account having password-less sudo access, otherwise, you would have to enter the password on each workflow run.

 - Run `visudo`
   ``` bash
   sudo visudo
   ```
 - Make the following change
   ```diff
   - %admin ALL=(ALL) ALL
   + %admin ALL=(ALL) NOPASSWD: ALL
   ```