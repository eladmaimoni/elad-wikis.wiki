## commands cheat sheet:

```
// connecting syntax
ssh username@ip-address
// generate public / private key pairs, putting them by default on ~/.ssh/id_rsa which is the User folder on windows / linux
ssh keygen -t rsa 
// copy the key to another machine such that you will be able to automatically connect without password
// note that an extra step is needed - adding the IdentityFile entry to the ssh config file on your system
ssh-copy-id -i ~/.ssh/id_rsa.pub dev@192.168.252.86

```

## ssh configuration file
your machine has a configuration file (`~/.ssh/config`) where it lists some known remote machines.

- example:
```
Host linux-nuc
     HostName 192.168.252.86
     User dev   
     IdentityFile ~/.ssh/id_rsa
```
- Note the IdentityFile. this lets you automatically connect