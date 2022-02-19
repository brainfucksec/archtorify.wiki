## Install dependencies:

```term
sudo pacman -Syu

sudo pacman -S tor
```

## Install Package from AUR (recommended):

AUR: [`archtorify-git`](https://aur.archlinux.org/packages/archtorify-git)

## Manual installation:

Download with `git`:

```term
git clone https://github.com/brainfucksec/archtorify
```

Alternatively you can download [release package](https://github.com/brainfucksec/archtorify/tags) (package of the latest git version).

Install with make command:

```term
cd archtorify/

sudo make install
```

## Reboot:

Services and programs that use archtorify (such as iptables) work at the kernel level, at the end of the installation reboot the operating system to avoid conflicts.
