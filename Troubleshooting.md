# My `ssh` connection is slow / Connectivity service does not start on `boot`

This is likely to do with your `ssh` configuration. Try using `drunc-ssh-doctor` to see if you can connect to all the hosts required by the given configuration. If this works slowly, try doing the following

```bash
ssh -o StrictHostKeyChecking=no -vv cern_username@host_name echo "HELLLOOOOOOO"
```
Slow connections will see
```bash
debug1: Next authentication method: gssapi-with-mic
debug1: Unspecified GSS failure.  Minor code may provide more information
Configuration file does not specify default realm


debug2: we sent a gssapi-with-mic packet, wait for reply
debug1: Authentications that can continue: publickey,gssapi-keyex,gssapi-with-mic,keyboard-interactive
```
Adding this to your `~/.ssh/config` will resolve the issue
```bash
Host *
  IdentitiesOnly yes
  PreferredAuthentications publickey
  ServerAliveInterval 5
  ServerAliveCountMax 6
  ForwardX11 no
  Protocol 2
```
To break this down:
 - IdentitiesOnly - only tries identities explicitly specified in your config file, instead of all identities loaded by the SSH agent or all available identity files.
 - PreferredAuthentications - restrics the authentication method to use `publickey` only instead of `password`, `keyboard-interactive`, or `GSSAPI`.
 - ServerAliveInterval - SSH client sends a keep-alive message every 5 seconds if no data is received from the server
 - ServerAliveCountMax - after the SSH client sends 6 unanswered keep-alives, it assumes the server is dead and disconnects
 - ForwardX11 - disables X11 forwarding
 - Protocol - for legacy support, forces use of SSH protocol version 2 which is more secure than protocol 1

# I cannot ssh from NP04 servers to `github`
Include this in your `.ssh/config` on your standard np04 server (I suggest `np04-srv-019`)
```bash
Host github.com
    ProxyCommand ssh -q lxplus nc %h %p
```

# I cannot ssh to `localhost`
To use `drunc`, you need to be able to `ssh` to localhost