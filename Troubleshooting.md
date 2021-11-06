## Cannot connect to Tor network

Network misconfigurations and DNS or Firewall settings may interfere with the program. In these cases archtorify returns errors related to the Tor connection. These are some errors you might encounter and the related steps for the solution:

**Tor service not running**

```term
Tor service is not running! exit
```

It means that the service related to the [tor](https://archlinux.org/packages/?name=tor) package failed to start.
Make sure that is configured correctly, see: [Tor: Troubleshooting](https://wiki.archlinux.org/title/Tor#Troubleshooting)

**System not using Tor**

```term
[!] Your system is not using Tor
```

This error can be caused by several factors:

    - curl fails request/time for request has expired (5s).

    - The Tor node you are connected to is excessively slow.

    - Problems related to Tor configuration (see above).

When you encounter this error, first try to restart archtorify with the command `--restart`, see: [archtorify Wiki: Usage](https://github.com/brainfucksec/archtorify/wiki/Usage)

If it doesn't work, make sure you don't have your Firewall active or DNS settings interfering with the program.

## Cannot connect to Internet after stop archtorify

If you cannot connect to Internet after archtorify has stopped, try restarting the iptables service:

```term
systemctl restart iptables.service
```

If you have iptables rules set up before archtorify starts, make a backup of these rules, see: [iptables: Configuration and usage](https://wiki.archlinux.org/title/Iptables#Configuration_and_usage)

## Restore system files

archtorify to run edits the following files:

```
/etc/iptables/iptables.rules
/etc/resolv.conf
/etc/tor/torrc
/usr/lib/systemd/system/tor.service
```

For the iptables rules you have to make a backup of your current rules (if you have set them) before starting archtorify, see: [iptables-save / iptables-restore](https://wiki.archlinux.org/title/Iptables#Configuration_and_usage).

While the backups of other files are located in the following directory:

`/usr/share/archtorify/backups`

```bash
/usr/share/archtorify/backups/
├── resolv.conf.backup
├── torrc.backup
└── tor.service.backup
```
