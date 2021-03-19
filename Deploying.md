# Deploying

This page contains instructions to deploy the game on a public server users can ssh into.

## Creating a locked down user

Create a user which people will later be given access to.
(Based on [this serverfault answer](https://serverfault.com/a/998437))

```bash
sudo useradd cc --shell /bin/rbash # use restricted bash
sudo mkdir /home/cc
sudo mkdir /home/cc/bin
sudo touch /home/cc/.hushlogin # do not display motd
# Add allowed binaries:
sudo ln -s /usr/bin/clear /home/cc/bin/clear
```

Edit the sshd_config (`sudo vim /etc/ssh/sshd_config`):
```
Match User cc
  PasswordAuthentication yes
  AllowTcpForwarding no
  X11Forwarding no
  AllowAgentForwarding no
  PermitTunnel no
  ForceCommand rbash --norc
```
Now restart the daemon `sudo service ssh restart`.

Create the `.bashrc` (`sudo vim /home/cc/.bashrc`) with the following content:
```bash
export PATH=/home/cc/bin

# Needed for clear command to work
export TERM=xterm-256color

export PS1='$ '

NORMAL='\e[39m'
COMMAND='\e[31m'
DEFAULT='\e[49m\e[39m'

echo -e "
${NORMAL}
Welcome!

Type '${COMMAND}crossing_consoles [YOURNAME]${NORMAL}' to start the game (or the alias '${COMMAND}cc${NORMAL}').
You can also set your color using hexadecimal codes: '${COMMAND}cc [YOURNAME] #aa2211${NORMAL}'${DEFAULT}"
```

## Installing the game client

The crossing consoles client binary can now be placed in the `/home/cc/bin` directory.
Alternatively a simlink can be created:
```bash
sudo ln -s /path/to/crossing_consoles_main_client /home/cc/bin/crossing_consoles
sudo ln -s /home/cc/bin/crossing_consoles /home/cc/bin/cc
```

## Installing the game server

Create and run a script to start the server every time it exits.
(Based on [this stackoverflow answer](https://stackoverflow.com/a/697064/13623303))

```bash
SERVER_BIN=/path/to/crossing_consoles_main_server

until $SERVER_BIN; do
    echo "Server exited with exit code $?.  Respawning..." >&2
    sleep 0.1
done
```

