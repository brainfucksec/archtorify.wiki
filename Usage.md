## How to run archtorify

**Before starting archtorify:**

1 - Make sure you have read the section about [Security](#security).

2 - Disable your firewall or other applications related to DNS or proxy configurations.

3 - Make a backup of the iptables rules if they are present, see: [iptables](https://wiki.archlinux.org/index.php/Iptables)

Using the program is simple, the command-line options follow the [GNU Coding Standards](https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces.html), you can use the short and long options, the commands syntax is:

`archtorify --[option]`

or

`archtorify -[option]`

For example, to display the help menù, run command `archtorify` with the `--help` or `-h` option:
```bash
archtorify -h
```

To start the transparent proxy through Tor, use the option `--tor` or `-t`:
```bash
archtorify -t
```

The available commands are listed below:

### Options:

**-h, --help**

    show this help message and exit

**-t, --tor**

    start transparent proxy through tor

**-c, --clearnet**

    reset iptables and return to clearnet navigation

**-s, --status**

    check status of program and services

**-i, --ipinfo**

    show public IP

**-r, --restart**

    restart tor service and change IP
