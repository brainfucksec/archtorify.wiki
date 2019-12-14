## How to run archtorify

Please, before starting archtorify make sure you have read the section about [Security](#security).

**Before starting the program make sure to disable your firewall or other applications related to DNS or proxy configurations.**

Using the program is simple, the command-line options follow the [GNU Coding Standards](https://www.gnu.org/prep/standards/html_node/Command_002dLine-Interfaces.html), you can use the short and long options, the commands syntax is:

`<program name> --<option>`

For example, to display the help menù, run command `archtorify` with the `--help` or `-h` option:
```bash
archtorify -h
```

The available commands are listed below:

**archtorify [option]**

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
