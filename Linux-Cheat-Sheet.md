Resources

* [Setup WSL / Docker](https://learn.microsoft.com/en-us/windows/wsl/setup/environment)

# environment
reload bashrc
```
source ~/.bashrc
```
* switching password: `passwd`

# FILES
### finding file system wide
```
sudo find / -name "*string-inside*"
```
### copying files to remote machince
```
sudo find / -name "*string-inside*"
```
### display directories by size
```
sudo du -sh ./* | sort -h
sudo du -sh /var/lib/* | sort -h
```
# APT
### listing all installed packages by size 
```
dpkg-query -Wf '${Installed-Size}\t${Package}\n' | sort -n
```

