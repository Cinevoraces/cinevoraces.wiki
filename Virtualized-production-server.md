# Virtualization server for production environment
Current configuration: OVH VPS, monocore, 2Go RAM, 40Go SSD NVMe

## Debian image
[Debian images](https://www.debian.org/distrib/index.fr.html)

## Select a virtualization tool depending on your OS

### Windows :
[VirtualBox 7.0](https://www.virtualbox.org/)

### MacOS / Linux :
[UTM](https://mac.getutm.app/)

Note: After several tries, VirtualBox beta version (7.0) is compatible with Apple Silicon chips, but seems to be not fully supported, depending on the image we want to use (16/02/2023).
I tested it with versions arm64 - amd64 and x86.
That explained why I switched to UTM, which is fully supported.

## SSH connect to your VM
Depending on the tool you use you may activate an "advanced" network configuration.
In my case NAT didn't work, I had to switch to bridge.

Find out the public IP of your VM is with ```ip a``` and seek for `inet 192.XXX.X.XX`
This is the IP you will use for ssh connection and to reach the served HTML pages later.

## SSH connection to GitHub
[SSH key generation](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent)
[Adding the key on GitHub](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/adding-a-new-ssh-key-to-your-github-account)

## Packages and tools setting
[Docker install on Debian procedure](https://docs.docker.com/engine/install/debian/)

as SU :
```
apt-get update
curl -fsSL https://deb.nodesource.com/setup_18.x | bash - &&\
apt-get install -y nodejs\
&& apt-get install \
  git \
  curl \
  ca-certificates \
  gnupg \
  lsb-release
sudo mkdir -m 0755 -p /etc/apt/keyrings
curl -fsSL https://download.docker.com/linux/debian/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
echo \
  "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/debian \
  $(lsb_release -cs) stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
apt-get install docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin docker-compose
```

Optionnal :
Docker libraries install may fail, due to GPG /permission error and result in messages like `lib has no package susceptible to be installed` / `package has no available version` etc...
Add this step before relaunching docker packages install :
```
chmod a+r /etc/apt/keyrings/docker.gpg
apt-get update
```

Recommended test when the setting phase is over :
```
docker run hello-world
```

## Restore latest application data from production
Don't forget to install gdrive API to grab files from Google Drive.
[Import data backups](https://github.com/Cinevoraces/cinevoraces/wiki/DATA-BACKUP)

## Import both .env and .env.local from drive

## Build and rebuild with test labeled commands build-test rebuild-test

