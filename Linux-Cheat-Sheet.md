Resources

* [Setup WSL / Docker](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)

Commands

* switching password: `passwd`

### finding file system wide

```
sudo find / -name "*string-inside*"
```

# APT
### listing all installed packages by size 
```
dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -n
```