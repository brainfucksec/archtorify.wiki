For uninstall archtorify see the instructions related to the installation method that you used.

If you have installed the AUR package, remove archtorify with `pacman`:

```term
sudo pacman -Rsn archtorify-git
```

If you have installed archtorify from git package (or release package) use `make uninstall` command inside the program git folder:

```term
cd archtorify/

sudo make uninstall
```

Note: If you have deleted the git folder after installation, you can remove the program manually:

```term
sudo rm -ri /usr/bin/archtorify \
/usr/share/archtorify \
/usr/share/licenses/archtorify \
/usr/share/doc/archtorify \
/var/lib/archtorify
```
